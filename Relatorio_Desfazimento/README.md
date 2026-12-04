# Relatório de Desfazimento

Automação em n8n que extrai termos de desfazimento de um banco Oracle ERP, consolida registros em memória `O(N)`, sincroniza em lote uma tabela Excel no SharePoint via Microsoft Graph API e notifica stakeholders via Outlook com telemetria centralizada.

![n8n](https://img.shields.io/badge/n8n-v1.x-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle_DB-SQL-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Microsoft Graph](https://img.shields.io/badge/Microsoft_Graph-REST_v1.0-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![SharePoint Excel](https://img.shields.io/badge/SharePoint-Excel_Batch-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Outlook](https://img.shields.io/badge/Microsoft_Outlook-HTML_Email-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)

---

## Visão Rápida

| Etapa | Descrição |
| :--- | :--- |
| **Entrada** | Agendamento semanal (`0 8 * * 1`) + consulta relacional no Oracle ERP (esquema genérico de termos, itens, produtos, clientes, unidades e notas fiscais). |
| **Processamento** | Pre-flight fail-fast na Microsoft Graph API, validação de volume e agregação linear `O(N)` em JavaScript (deduplicação de notas por termo e normalização de data `pt-BR`). |
| **Saída** | Limpeza e carga em lote (batch) em tabela Excel no SharePoint, disparo de e-mail HTML responsivo via Outlook (sucesso, sem movimento ou alertas de TI) e telemetria assíncrona via subfluxo. |

---

## Arquitetura do Fluxo

```mermaid
flowchart TD
    subgraph S1["Agendamento e Config"]
        A["Gatilho Semanal"] --> B["Parâmetros Globais"]
    end

    subgraph S2["Gate Fail-Fast"]
        B --> C{"Planilha Acessível?"}
        C -- "Não / Erro" --> D["Alerta TI"]
    end

    subgraph S3["Extração e Transformação"]
        C -- "Sim" --> E["Consulta Oracle"]
        E -- "Erro" --> D
        E -- "0 linhas" --> F["Aviso Sem Movimento"]
        E -- "Linhas > 0" --> G["Deduplicação O(N)"]
    end

    subgraph S4["Carga e Entrega"]
        G --> H["Sync Excel Batch"]
        H --> I["Relatório Outlook"]
    end

    subgraph S5["Observabilidade"]
        D --> J["Subfluxo Telemetria"]
        F --> J
        I --> J
    end
```

- **Fail-Fast Pre-flight:** valida conectividade OAuth2 e existência da tabela Excel no Microsoft Graph antes de abrir consulta pesada no banco Oracle.
- **Deduplicação linear `O(N)`:** agrupa múltiplas notas fiscais por código de termo em passagem única de memória, com formatação de data imune a deslocamento UTC.
- **Sincronização em lote:** limpa o corpo da tabela (`continueRegularOutput` absorve erro caso já esteja vazia) e grava todas as linhas consolidadas em uma única requisição `POST .../rows`.
- **Modo de homologação seguro:** o parâmetro `EMAIL_TESTE_OVERRIDE` redireciona todos os e-mails e suprime cópias ocultas (BCC) durante testes.
- **Observabilidade desacoplada:** todas as rotas terminais acionam o subfluxo de telemetria de forma assíncrona (`waitForSubWorkflow: false`) com `retryOnFail: true`.

---

## Stack & Integrações

| Componente | Tecnologia | Papel |
| :--- | :--- | :--- |
| **Orquestração** | n8n (nós v1.2–v4.2; compatível v1.x) | Agendamento cron, roteamento condicional, transformação JS e subfluxos. |
| **Origem de Dados** | Oracle DB (`n8n-nodes-oracle-database-parameterization`) | Community node para leitura consolidada de cabeçalho, itens e notas fiscais. |
| **Armazenamento** | Microsoft Graph API v1.0 (SharePoint / Excel) | Pre-flight check, limpeza (`dataBodyRange/delete`) e inserção em lote (`rows`). |
| **Mensageria** | Microsoft Outlook (OAuth2) | Entrega de resumo executivo, aviso sem movimento e alertas de erro para TI. |
| **Observabilidade** | Subfluxo n8n (`Execute Workflow` v1.3) | Registro centralizado de metadados (`workflow.id`, `execution.id`, contagem de itens). |

---

## Como Rodar

> [!IMPORTANT]
> Antes de executar o fluxo, instale o community node `n8n-nodes-oracle-database-parameterization`, configure o subfluxo de observabilidade substituindo o placeholder `{{WORKFLOW_ID_OBSERVABILITY}}` e crie as 4 credenciais abaixo no n8n:
> - `Oracle_ERP_ReadOnly` (`oracleCredentials`) — leitura no banco Oracle ERP.
> - `Microsoft_Excel_OAuth2` (`microsoftExcelOAuth2Api`) — pre-flight check e limpeza da tabela Excel.
> - `Microsoft_Graph_OAuth2` (`oAuth2Api`) — inserção em lote via Microsoft Graph API.
> - `Microsoft_Outlook_OAuth2` (`microsoftOutlookOAuth2Api`) — envio de relatórios e alertas HTML.

Defina as variáveis de ambiente utilizadas pelo fluxo:

```env
# Microsoft Graph / SharePoint Excel
GRAPH_DRIVE_ID=seu_drive_id_sharepoint
GRAPH_ITEM_ID=seu_item_id_workbook_excel
EXCEL_TABLE_NAME=TabelaDesfazimento
SHAREPOINT_PORTAL_URL=https://sua-organizacao.sharepoint.com/sites/relatorios/planilha.xlsx

# Destinatários de E-mail
REPORT_RECIPIENTS=gestao@exemplo.com,operacoes@exemplo.com
REPORT_BCC_RECIPIENTS=auditoria@exemplo.com
IT_ALERT_EMAIL=ti-alertas@exemplo.com

# Identidade Visual e Links dos Templates HTML
COMPANY_NAME=Sua Organização
COMPANY_LOGO_URL=https://cdn.exemplo.com/assets/logo.png
SUPPORT_PORTAL_URL=https://suporte.exemplo.com
COMPANY_SITE_URL=https://www.exemplo.com
COMPANY_INTRANET_URL=https://intranet.exemplo.com
```

> [!NOTE]
> Este fluxo acessa variáveis de ambiente via `$env`. Certifique-se de que `N8N_BLOCK_ENV_ACCESS_IN_NODE` esteja definido como `false` na instância n8n (ou substitua as expressões `$env` diretamente no nó `Definir Parâmetros Globais` e nos templates HTML).

1. Importe [`fluxo.json`](./fluxo.json) no n8n (o fluxo inicia com `active: false`) e associe as 4 credenciais configuradas.
2. Adapte os nomes genéricos de tabelas/colunas na consulta SQL do nó Oracle ao esquema real do seu ERP, preservando os aliases de saída (`COD_DESFAZIMENTO`, `EMPRESA`, `CLIENTE`, `DT_EMISSAO`, `TOTAL_DESFAZIMENTO`, `NF_NUMERO`).
3. Substitua `{{WORKFLOW_ID_OBSERVABILITY}}` no nó `Subfluxo Observabilidade` pelo ID do seu fluxo de telemetria (ou desconecte-o caso não utilize).
4. Preencha `EMAIL_TESTE_OVERRIDE` em `Definir Parâmetros Globais` com seu e-mail, execute manualmente para validar a carga na planilha e, após homologação, limpe o override e ative o fluxo.

---

## Aprofundamento Técnico

<details>
<summary>📦 Payload de exemplo (mock seguro)</summary>

O gatilho do fluxo é cron (`0 8 * * 1`), sem webhook de entrada. Abaixo estão o mock de retorno esperado do nó Oracle (entrada da etapa de consolidação) e o payload gerado para a carga em lote no Microsoft Graph:

**Entrada da etapa de consolidação (retorno do Oracle):**
```json
{
  "rows": [
    {
      "COD_DESFAZIMENTO": 10042,
      "COD_EMPRESA": 1,
      "EMPRESA": "UNIDADE MATRIZ",
      "COD_CLIENTE": 5001,
      "CLIENTE": "CLIENTE EXEMPLO LTDA",
      "DT_EMISSAO": "2026-10-15T00:00:00.000Z",
      "TOTAL_DESFAZIMENTO": 14500.5,
      "COD_PRODUTO": 301,
      "PRODUTO": "ITEM COMERCIAL A",
      "QTD_DESFEITA": 10,
      "VLR_UNITARIO": 1250.05,
      "TOTAL_ITEM": 12500.5,
      "NF_NUMERO": "000123456",
      "TOTAL_DESFAZ_NF": 12500.5
    },
    {
      "COD_DESFAZIMENTO": 10042,
      "COD_EMPRESA": 1,
      "EMPRESA": "UNIDADE MATRIZ",
      "COD_CLIENTE": 5001,
      "CLIENTE": "CLIENTE EXEMPLO LTDA",
      "DT_EMISSAO": "2026-10-15T00:00:00.000Z",
      "TOTAL_DESFAZIMENTO": 14500.5,
      "COD_PRODUTO": 302,
      "PRODUTO": "ITEM COMERCIAL B",
      "QTD_DESFEITA": 5,
      "VLR_UNITARIO": 400.0,
      "TOTAL_ITEM": 2000.0,
      "NF_NUMERO": "000123457",
      "TOTAL_DESFAZ_NF": 2000.0
    }
  ]
}
```

**Saída enviada ao Microsoft Graph (`POST .../tables/{table}/rows`):**
```json
{
  "values": [
    [
      "CLIENTE EXEMPLO LTDA",
      10042,
      "000123456, 000123457",
      "UNIDADE MATRIZ",
      "15/10/2026"
    ]
  ]
}
```

</details>

<details>
<summary>🛡️ Segurança, resiliência e limitações conhecidas</summary>

- **Isolamento de falhas parciais:** o pre-flight no Graph e a consulta Oracle usam `onError: continueErrorOutput` para disparar alertas específicos à TI; a limpeza da tabela usa `onError: continueRegularOutput` para não falhar quando a planilha já estiver vazia.
- **Segredos externalizados:** nenhuma credencial, e-mail, URL corporativa ou ID de recurso SharePoint permanece hardcoded no JSON; o uso de credenciais OAuth2 nativas e usuário Oracle somente leitura (`ReadOnly`) reduz a superfície de ataque.
- **Limitação — Sem rollback na carga Excel:** o nó de inserção em lote (`POST .../rows`) não possui `onError` ou `retryOnFail`. Se ocorrer falha após a limpeza (`dataBodyRange/delete`), a tabela permanecerá vazia até reexecução manual.
- **Limitação — Extração integral (Full Load):** a consulta SQL não aplica cláusula `WHERE`. Os parâmetros `FILTRAR_PERIODO`, `DIAS_HISTORICO` e `DATA_MANUAL` existem no nó inicial como estrutura preparatória, mas não filtram a query atualmente.
- **Limitação — Fuso horário do agendamento:** `settings.timezone` não está fixado no JSON importável. O gatilho cron (`0 8 * * 1`) herda o fuso da instância n8n (recomenda-se configurar `America/Sao_Paulo` ou `GENERIC_TIMEZONE`), enquanto datas nos e-mails e no nó Code já fixam `America/Sao_Paulo`.
- **Limitação — Texto do template de sucesso:** o corpo HTML de sucesso menciona periodicidade quinzenal e anexo offline por legado visual, embora o disparo seja semanal e a entrega ocorra via link direto no SharePoint (sem anexo).
- **Limitação — Duas credenciais Graph OAuth2:** leitura/limpeza usam `microsoftExcelOAuth2Api` e a inserção usa `oAuth2Api` genérico; é recomendável padronizar em uma única credencial OAuth2 conforme as permissões do tenant.

</details>
