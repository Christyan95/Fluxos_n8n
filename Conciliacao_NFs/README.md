# Conciliação NFs

Pipeline **Incremental Stateful ETL** em n8n que concilia comprovantes fiscais (PDF) em bibliotecas distribuídas do SharePoint contra uma planilha central no Excel, empacotando apenas pendências inéditas em um `.ZIP` único com rastreabilidade transacional.

![n8n](https://img.shields.io/badge/n8n-v1.80%2B%20%2F%202.x-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Microsoft Graph API](https://img.shields.io/badge/Microsoft%20Graph%20API-v1.0-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![SharePoint Online](https://img.shields.io/badge/SharePoint%20Online-Drives%20%26%20Workbook-038387?style=for-the-badge&logo=microsoftsharepoint&logoColor=white)
![Microsoft Outlook](https://img.shields.io/badge/Microsoft%20Outlook-HTML%20MSO-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)
![JavaScript](https://img.shields.io/badge/Node.js-JS%20%2B%20Luxon-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

---

## Visão Rápida

| Etapa | Escopo |
| :--- | :--- |
| **Entrada** | Disparo agendado em dias úteis (`08:00`, `America/Sao_Paulo`) ou override manual (`DATA_MANUAL`), planilha `.xlsx` no SharePoint (Cols `C`=NF, `E`=Unidade, `I`=Status, `J`=Rastreio) e pastas de PDFs por filial. |
| **Processamento** | *Pre-flight* multi-site, filtro delta (ignora `ENCONTRADA`/`ENVIADA`), agrupamento 1:1 por filial via `BRANCH_MAP_JSON`, conciliação por regex `^NF__{NF}_.*\.pdf$`, download em lote e reconciliação pós-download. |
| **Saída** | Pacote `.ZIP` único no SharePoint (`conflictBehavior=rename`), write-back em lote nas Colunas `I` e `J`, arquivamento anual progressivo, e-mail HTML com link direto e telemetria assíncrona. |

---

## Arquitetura do Fluxo

```mermaid
flowchart TD
    subgraph S1["1 · Ingestão & Pre-flight"]
        A["Gatilho Diário + Parâmetros ($env)"] --> B["Pre-flight Multi-Site (Graph API)"]
        B -- "Inacessível" --> ERR["Stop & Error → Error Workflow"]
    end

    subgraph S2["2 · Leitura Delta & Conciliação"]
        B -- "OK" --> C["Leitura Workbook (usedRange) & Filtro Delta"]
        C -- "Com pendências" --> D["Busca Agrupada por Filial + Regex PDF"]
    end

    subgraph S3["3 · Empacotamento, Write-Back & Higiene"]
        D -- "PDFs localizados" --> E["Download em Lote + Consolidação Transacional"]
        E --> F["Compactação .ZIP + Upload Seguro (rename)"]
        F --> G["Write-Back Colunas I/J + Higiene Anual"]
    end

    subgraph S4["4 · Notificação & Observabilidade"]
        C -- "Sem pendências" --> H["E-mail HTML Outlook (Link ZIP ou Sem Movimento)"]
        D -- "0 PDFs (grava NÃO ENCONTRADA)" --> H
        G --> H
        H --> I["Telemetria Assíncrona (Sub-workflow)"]
    end
```

- **Idempotência orientada a estado (Delta ETL):** linhas já marcadas como `ENCONTRADA`/`ENVIADA` na Coluna `I` são ignoradas; pendências ausentes permanecem `NÃO ENCONTRADA` para rebusca automática nos ciclos seguintes.
- **Agrupamento anti-throttling:** reduz listagens na Graph API de `O(N_nfs)` para **1 `GET /children` por filial pendente** e aplica *batching* no download binário (`batchSize: 10`, intervalo `1000 ms`, `maxTries: 5`).
- **Consistência transacional pós-download:** somente NFs com binário efetivamente incorporado ao `.ZIP` têm status mantido como `ENCONTRADA`; falhas individuais de download são revertidas automaticamente para `NÃO ENCONTRADA` antes do `PATCH range`.
- **Upload sem sobrescrita + entrega por link:** salva lotes diários com `@microsoft.graph.conflictBehavior=rename`, registra o nome real retornado (`$json.name`) na Coluna `J` e envia o link do SharePoint no e-mail para evitar limites de anexo/throttling (`IncomingBytes`) do Exchange Online.
- **Higiene progressiva não-bloqueante:** move 1 `.ZIP` antigo de dias anteriores por ciclo para subpasta anual (`{AAAA}`) com `continueRegularOutput`, isolando erros de housekeeping da entrega do relatório.

---

## Stack & Integrações

| Componente | Tecnologia | Papel |
| :--- | :--- | :--- |
| **Orquestração** | n8n (`v1.80+ / 2.x`, `executionOrder: v1`, `binaryMode: separate`) | Agendamento, controle de fluxo, compactação `.ZIP` e gestão de credenciais OAuth2. |
| **Storage & Planilha** | Microsoft Graph API v1.0 (Drives, Files & Excel Workbook API) | Resolução multi-site, leitura `usedRange`, download/upload binário, `PATCH range` e arquivamento anual. |
| **Transformação** | Node.js + Luxon (`Code` v2) | Filtro incremental, mapa De-Para dinâmico, regex estrito de PDF, reconciliação binária e renderização HTML. |
| **Mensageria** | Microsoft Outlook API (`v2`) | Envio de notificações HTML responsivas compatíveis com Outlook (MSO) com cópia oculta (`BCC`). |
| **Observabilidade** | Sub-workflows n8n (`errorWorkflow` + `executeWorkflow` v1.3) | Captura centralizada de falhas críticas e registro assíncrono de execuções bem-sucedidas. |

---

## Como Rodar

> [!IMPORTANT]
> Antes de ativar o workflow, cadastre e vincule duas credenciais OAuth2 no n8n: **`Microsoft_Graph_OAuth2`** (*Generic OAuth2 API* com `Sites.ReadWrite.All` ou `Sites.Selected`) e **`Microsoft_Outlook_OAuth2`** (*Microsoft Outlook OAuth2 API* com `Mail.Send`). Substitua também os placeholders `{{WORKFLOW_ID_ERROR_HANDLER}}` (em *Workflow Settings*) e `{{WORKFLOW_ID_EXECUTION_TELEMETRY}}` (no nó final de telemetria) pelos IDs da sua instância.

> [!NOTE]
> Como o nó de parâmetros consome `$env.*`, habilite `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` na instância n8n (ou migre as chaves abaixo para *n8n Variables* `$vars.*`).

```env
# SharePoint — Site de Controle (Planilha & Saída de Lotes)
SP_HOSTNAME=contoso.sharepoint.com
SP_CONTROL_SITE_PATH=/sites/controle-fiscal
SP_CONTROL_LIBRARY_NAME=Documentos Compartilhados
SP_CONTROL_FOLDER_NAME=Conciliacao_Documentos
SP_CONTROL_FILE_GUID=00000000-0000-0000-0000-000000000000
SP_CONTROL_FOLDER_WEB_URL=https://contoso.sharepoint.com/sites/controle-fiscal/Shared%20Documents/Conciliacao_Documentos
SP_OUTPUT_SUBFOLDER=Lotes_Enviados
BATCH_FILE_PREFIX=lote_nfs_

# SharePoint — Site de Documentos (Pastas das Filiais)
SP_DOCS_SITE_PATH=/sites/documentos-filiais
SP_DOCS_ROOT_FOLDER_GUID=00000000-0000-0000-0000-000000000000

# Mapeamento De-Para (Código da Coluna E -> Nome da Pasta da Filial)
BRANCH_MAP_JSON={"101":"FILIAL_NORTE","102":"FILIAL_SUL","103":"FILIAL_LESTE","104":"FILIAL_OESTE","105":"FILIAL_CENTRO","106":"UNIDADE_CSC"}

# Notificações Outlook
MAIL_FROM=notificacoes@example.com
MAIL_TO=operacoes@example.com
MAIL_BCC=auditoria@example.com
MAIL_SUBJECT_PREFIX=CONCILIAÇÃO FISCAL
```

1. **Importar:** no n8n, importe `fluxo.json` (*Import from File*) — o workflow inicia desativado (`active: false`).
2. **Configurar ambiente:** defina as variáveis acima no `.env` do servidor n8n e vincule `Microsoft_Graph_OAuth2` e `Microsoft_Outlook_OAuth2` aos respectivos nós.
3. **Ajustar sub-workflows:** aponte `{{WORKFLOW_ID_ERROR_HANDLER}}` e `{{WORKFLOW_ID_EXECUTION_TELEMETRY}}` para seus fluxos de observabilidade (ou desative o nó final durante o teste).
4. **Validar em homologação:** execute via *Test workflow* usando uma planilha de teste (veja o mock abaixo) apontando `MAIL_TO`/`MAIL_BCC` para sua caixa de testes e verifique a criação do `.ZIP` e a atualização das Colunas `I` e `J`.

---

## Aprofundamento Técnico

<details>
<summary>📦 Payload de exemplo (mock seguro)</summary>

**Entrada opcional para override de data (execução manual/externa):**
```json
{
  "DATA_MANUAL": "26/11/2026"
}
```

**Estrutura mínima esperada no `usedRange` da planilha `.xlsx` (Colunas `A`..`J`):**
```json
{
  "address": "Planilha1!A1:J4",
  "values": [
    ["ID", "DATA", "NF", "SERIE", "N LOJA", "OBS", "REF", "LOTE_ERP", "STATUS CANHOTO", "RASTREIO / LOTE"],
    ["1", "2026-11-25", "900001", "1", "101", "", "", "", "", ""],
    ["2", "2026-11-25", "900002", "1", "101", "", "", "", "NÃO ENCONTRADA", "Buscado em 25/11/2026 08:00:00"],
    ["3", "2026-11-20", "900003", "1", "102", "", "", "", "ENCONTRADA", "20/11/2026 | lote_nfs_20261120.zip"]
  ]
}
```

- **Linha 2 (`900001`):** elegível; com `NF__900001_CANHOTO.pdf` em `FILIAL_NORTE`, entra no `.ZIP` e é atualizada para `ENCONTRADA`.
- **Linha 3 (`900002`):** reprocessada automaticamente; sem PDF na pasta, permanece `NÃO ENCONTRADA` com novo timestamp.
- **Linha 4 (`900003`):** ignorada pelo filtro incremental e preservada intacta no `PATCH range`.

</details>

<details>
<summary>🛡️ Segurança, resiliência e limitações conhecidas</summary>

**Segurança e resiliência efetivamente implementadas:**
- **Zero segredos no JSON:** autenticação delegada ao cofre OAuth2 do n8n; nenhum domínio, e-mail, GUID ou dicionário real de unidades hardcoded.
- **Sanitização de entrada e saída:** validação estrita de NF (`^[A-Za-z0-9_-]+$`), `escapeRegex(...)` na conciliação, `encodeURIComponent(...)` nas URLs Graph API, `escapeHtml(...)` nos templates de e-mail e remoção de caracteres inválidos em nomes internos do `.ZIP`.
- **Retries, timeouts e fail-fast:** `retryOnFail` (`maxTries: 3` a `5`, `waitBetweenTries: 5000 ms`), timeouts dedicados (`30 s` metadados, `60 s` Workbook/downloads, `120 s` upload `.ZIP`), *pre-flight* com `Stop & Error` e propagação explícita de erros Graph API diferentes de `404`/`itemNotFound`.
- **Auditoria de execução:** `saveDataErrorExecution: "all"`, `saveDataSuccessExecution: "all"` e `saveExecutionProgress: true`.

**Limitações conhecidas e evoluções recomendadas:**
- **Paginação em pastas grandes (`$top=999`):** filiais com mais de 999 arquivos no diretório ativo exigem ativar paginação via `@odata.nextLink` no nó de listagem.
- **Teto de upload simples (250 MB):** lotes `.ZIP` muito volumosos exigem migrar `PUT .../content` para *Upload Session* (`createUploadSession`) com envio em blocos.
- **Contenção de lock no Excel Online:** edições humanas simultâneas durante o `PATCH range` podem gerar conflito; para alta concorrência, recomenda-se migrar o estado para PostgreSQL mantendo o Excel apenas como visão exportada.
- **Concorrência de execuções:** execuções manuais paralelas ao agendamento podem competir pelo mesmo lote; recomenda-se adicionar trava distribuída (*lock* via Redis ou banco) em ambientes de alta frequência.

</details>
