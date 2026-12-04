# Sincronização SFTP

Automação enterprise em n8n para extração agendada de arquivos D-1 em servidor SFTP, upload serializado e idempotente via Microsoft Graph API no SharePoint e notificação consolidada por e-mail via Outlook.

[![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![SFTP](https://img.shields.io/badge/SFTP-Secure_Transfer-2C3E50?style=for-the-badge&logo=gnubash&logoColor=white)](https://datatracker.ietf.org/doc/html/draft-ietf-secsh-filexfer-13)
[![Microsoft Graph](https://img.shields.io/badge/Microsoft_Graph-SharePoint_API-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/graph/)
[![Outlook](https://img.shields.io/badge/Microsoft_Outlook-HTML_Notify-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](https://learn.microsoft.com/graph/api/resources/mail-api-overview)
[![JavaScript](https://img.shields.io/badge/JavaScript-Code_Nodes-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)

---

## Visão Rápida

| Etapa | Escopo |
| :--- | :--- |
| **Entrada** | Disparo diário (`07:00`) ou execução manual, lendo arquivos do diretório remoto configurado no servidor SFTP. |
| **Processamento** | Pre-flight check no SharePoint, filtragem por competência D-1 (ou `DATA_MANUAL`), padronização de nomes e consolidação de lote multi-arquivo. |
| **Saída** | Upload serializado no SharePoint (`conflictBehavior=replace`), envio de 1 e-mail HTML consolidado (ou aviso *Sem Movimento*) e telemetria assíncrona. |

---

## Arquitetura do Fluxo

```mermaid
flowchart TD
    subgraph G1["01 · Orquestração & Fail-Fast"]
        A["Gatilho 07:00 + Parâmetros ($env)"] --> B{"Pre-Flight Check<br/>SharePoint Graph"}
        B -- "Erro 4xx/5xx" --> C["Stop and Error<br/>(Fail-Fast)"]
    end

    subgraph G2["02 · Coleta & Filtragem SFTP"]
        B -- "HTTP 2xx" --> D["Listar & Filtrar SFTP<br/>(D-1 ou DATA_MANUAL)"]
        D --> E{"Arquivos<br/>Encontrados?"}
    end

    subgraph G3["03 · Transferência & Carga"]
        E -- "Sim (1..N)" --> F["Nomeação D-1 +<br/>Download Binário SFTP"]
        F --> G["Upload SharePoint<br/>(Batch 1 / 2s · Replace)"]
        G --> H["Consolidação de Lote<br/>(N itens → 1 resumo)"]
    end

    subgraph G4["04 · Notificação & Observabilidade"]
        H --> I["E-mail HTML Consolidado<br/>(Outlook + BCC)"]
        E -- "Não (0)" --> J["E-mail Sem Movimento<br/>(Outlook + BCC)"]
        I --> K["Subfluxo Telemetria<br/>(Assíncrono)"]
        J --> K
    end
```

- **Fail-Fast Pre-Flight Gate:** valida token OAuth2 e existência da pasta destino via Graph API antes de abrir conexão ou trafegar binários do SFTP.
- **Blindagem Anti-409 (`eTag` Lock):** envia arquivos com `batchSize: 1` e `batchInterval: 2000ms` e nomeação indexada por item, evitando colisões de concorrência no SharePoint.
- **Idempotência & Reprocessamento:** utiliza `@microsoft.graph.conflictBehavior=replace` e suporta override via `DATA_MANUAL` (`DD/MM/AAAA` ou `AAAA-MM-DD`) para backfills seguros.
- **Consolidação Multi-Arquivo & Rota Sem Movimento:** agrega `N` arquivos em 1 único e-mail corporativo e trata dias sem movimento sem disparar alertas falsos de erro.

---

## Stack & Integrações

| Componente | Tecnologia | Papel |
| :--- | :--- | :--- |
| **Orquestrador** | n8n (`executionOrder: v1`, `binaryMode: separate`) | Agendamento, retries, roteamento condicional e manipulação binária em disco/memória. |
| **Origem de Arquivos** | SFTP (`n8n-nodes-base.ftp` v1) | Listagem e download autenticado dos arquivos diários. |
| **Destino em Nuvem** | Microsoft Graph API (`HTTP Request` v4.2) | Pre-flight `GET` e upload `PUT` binário idempotente no SharePoint. |
| **Transformação** | JavaScript (`Code` v2 + `Set` v2) | Filtro multi-formato de datas por fuso horário e consolidação de metadados do lote. |
| **Notificação** | Microsoft Outlook (`microsoftOutlook` v2) | Envio de relatórios HTML responsivos com suporte a cópia oculta (`BCC`). |
| **Observabilidade** | Subworkflows n8n (`executeWorkflow` v1.3) | Captura assíncrona de telemetria de execução e tratamento global via `errorWorkflow`. |

---

## Como Rodar

> [!IMPORTANT]
> Configure previamente no n8n **3 credenciais** com nomes compatíveis (ou associe as suas após importar):
> - `SFTP_Source_Server` (SFTP)
> - `Microsoft_Graph_OAuth2` (OAuth2 API com escopo `Files.ReadWrite.All`)
> - `Microsoft_Outlook_OAuth2` (Microsoft Outlook OAuth2 com permissão `Mail.Send`)
>
> Substitua também os placeholders `{{WORKFLOW_ID_OBSERVABILITY}}` (nó `[OBSERVABILIDADE] Registrar Execução`) e `{{WORKFLOW_ID_ERROR_HANDLER}}` (`Settings → Error Workflow`) pelos IDs dos seus subfluxos, ou desative o nó final caso não utilize observabilidade externa.

> [!NOTE]
> Este workflow lê variáveis via `{{ $env.* }}` no nó `[CONFIG] Definir Parâmetros`. Certifique-se de que `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` esteja configurado na instância; caso o acesso a `$env` seja bloqueado por política, substitua as expressões diretamente por valores literais no nó de configuração.

```env
# SFTP & Nomenclatura
SFTP_SOURCE_PATH=/uploads
OUTPUT_FILE_PREFIX=DAILY_SYNC_
WORKFLOW_TIMEZONE=America/Sao_Paulo

# SharePoint / Microsoft Graph
SHAREPOINT_DRIVE_ID=b!replace-with-your-sharepoint-drive-id
SHAREPOINT_TARGET_FOLDER=/Integrations/DailySync
SHAREPOINT_FOLDER_WEB_URL=https://contoso.sharepoint.com/sites/Operations/Shared%20Documents/Integrations/DailySync
PORTAL_BASE_URL=https://contoso.sharepoint.com/sites/Operations

# Notificações Outlook
NOTIFY_FROM_EMAIL=automation@example.com
NOTIFY_TO_EMAILS=ops-team@example.com,analyst@example.com
NOTIFY_BCC_EMAILS=monitoring@example.com
```

1. Defina as variáveis de ambiente acima na sua instância n8n e crie as três credenciais exigidas.
2. Importe [`fluxo.json`](./fluxo.json) pelo menu **Import from File** (o fluxo é importado com `active: false`).
3. Vincule suas credenciais nos nós de SFTP, HTTP Request (Graph API) e Outlook, ajustando os IDs dos subfluxos de observabilidade/erro.
4. Para validar com uma data específica, preencha `DATA_MANUAL` em `[CONFIG] Definir Parâmetros` (ex.: `21/10/2026`), execute **Test Workflow** e limpe o campo antes de ativar o agendamento.

---

## Aprofundamento Técnico

<details>
<summary>📦 Payload de exemplo (mock seguro)</summary>

**Exemplo de entrada recebida do nó SFTP List (2 arquivos na mesma competência):**

```json
[
  {
    "name": "export_20261106_batch1.txt",
    "type": "-",
    "size": 148290,
    "modifyTime": "2026-11-06T22:15:00.000Z"
  },
  {
    "name": "export_20261106_batch2.txt",
    "type": "-",
    "size": 92410,
    "modifyTime": "2026-11-06T22:18:12.000Z"
  }
]
```

**Exemplo de saída produzida pelo consolidador antes do disparo de e-mail único:**

```json
{
  "totalArquivos": 2,
  "refDateBR": "06/11/2026",
  "processedAt": "07/11/2026 07:00:18",
  "destFileNameSummary": "DAILY_SYNC_20261106_1.txt (144.8 KB)<br/>DAILY_SYNC_20261106_2.txt (90.2 KB)",
  "originalFileNameSummary": "export_20261106_batch1.txt<br/>export_20261106_batch2.txt",
  "fileSizeSummary": "235.1 KB (2 arquivos)",
  "status": "SUCESSO_CONSOLIDADO"
}
```

</details>

<details>
<summary>🛡️ Segurança, resiliência e limitações conhecidas</summary>

- **Autenticação e segredos:** todas as conexões utilizam o cofre de credenciais nativo do n8n; nenhum token, senha ou chave é armazenado no JSON.
- **Retries e timeouts:** retentativas automáticas (`maxTries: 3`) ativas no Pre-Flight (`3s`), SFTP List (`4s`), SFTP Download (`3s`) e Upload SharePoint (`5s` + `timeout: 30000ms`), além de `retryOnFail` no nó de observabilidade.
- **Limitação de tamanho no upload simples:** o endpoint `PUT .../root:{path}:/content` da Microsoft Graph API suporta arquivos de até **4 MB**; arquivos maiores exigem migração para *Resumable Upload Session* (`createUploadSession`).
- **Timezone do agendamento:** o `settings` do workflow não fixa `timezone` explicitamente; o `Schedule Trigger` (`0 7 * * *`) depende da variável `GENERIC_TIMEZONE` da instância n8n, embora o cálculo D-1 use `WORKFLOW_TIMEZONE`.
- **Pasta SFTP vazia:** o nó `[SFTP] Listar Arquivos Uploads` não ativa `alwaysOutputData: true`; se o diretório remoto estiver completamente vazio (zero arquivos históricos), a execução encerra antes do filtro sem disparar o aviso *Sem Movimento*.
- **Ordem de índices multi-arquivo:** a indexação (`_1`, `_2`) segue a ordem retornada pelo servidor SFTP (sem ordenação alfabética explícita no filtro) e não há arquivamento automático de arquivos antigos no SharePoint.

</details>
