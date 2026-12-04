# Sincronização ERP Novo Produto

Automação n8n para reconciliar registros de um banco SQL com uma planilha hospedada no Microsoft 365, aplicando apenas deltas e preservando colunas fora do escopo.

![n8n](https://img.shields.io/badge/n8n-Workflow-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Read--only-4479A1?style=for-the-badge)
![Microsoft Graph](https://img.shields.io/badge/Microsoft_Graph-API-0078D4?style=for-the-badge)
![Outlook](https://img.shields.io/badge/Outlook-Notifications-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)

## Visão rápida

| Etapa | Escopo |
|---|---|
| Entrada | Consulta agendada a uma origem SQL somente leitura. |
| Processamento | Validação de chave, diff idempotente e divisão de lotes. |
| Saída | Atualização delta em planilha Microsoft 365 e notificação por e-mail. |

## Arquitetura do fluxo

```mermaid
flowchart LR
  subgraph A[Agendamento e pré-flight]
    T[Schedule] --> P[Parâmetros e validação]
    P --> F[Validação de arquivo]
  end
  subgraph B[Origem e leitura]
    F --> Q[Consulta SQL]
    Q --> V[Validação da origem]
    V --> R[Leitura da planilha]
  end
  subgraph C[Reconciliação]
    R --> D[Diff e regras de integridade]
    D --> U[Updates em lote]
    U --> I[Inclusões]
  end
  subgraph D[Fechamento]
    I --> C[Fechar sessão]
    C --> N[Notificação]
  end
  D --> E[Tratamento de falhas]
```

- Bloqueia fontes vazias, chaves ausentes e duplicidades antes da escrita.
- Compara apenas o intervalo controlado e preserva colunas adicionais.
- Encadeia formatação e valores em requisições Graph `$batch`.
- Usa retentativas nativas em integrações externas e encerra sessões nos ramos de falha.

## Stack & integrações

| Componente | Tecnologia | Papel |
|---|---|---|
| Orquestração | n8n | Agendamento, ramificações e observabilidade. |
| Origem | SQL Database | Leitura parametrizada de registros ativos. |
| Destino | Microsoft Graph Excel API | Leitura e escrita delta em planilha. |
| Notificação | Microsoft Outlook | Resumo operacional da execução. |
| Observabilidade | Execute Workflow | Telemetria assíncrona e tratamento centralizado de falhas. |

## Como rodar

> [!IMPORTANT]
> Crie no n8n as credenciais e referências externas abaixo antes de importar o fluxo:
> - `SQL_ReadOnly` (`oracleCredentials`): conta SQL somente leitura.
> - `Microsoft_Graph_OAuth2` (`oAuth2Api`): acesso mínimo ao site e arquivo de teste no Microsoft Graph.
> - `Outlook_Mail_Send` (`microsoftOutlookOAuth2Api`): permissão de envio de e-mail.
> - `{{WORKFLOW_ID_ERROR_HANDLER}}` e `{{WORKFLOW_ID_TELEMETRY}}`: IDs de workflows externos de erro e telemetria.

```env
SOURCE_COMPANY_ID=
CLOUD_FILE_NAME=
CLOUD_WORKSHEET_NAME=
CLOUD_TENANT_HOSTNAME=
CLOUD_SITE_PATH=
CLOUD_FILE_PATH=
CLOUD_DESTINATION_LABEL=
CLOUD_FILE_URL=
CLOUD_FOLDER_URL=
NOTIFY_FROM=
NOTIFY_TO=
NOTIFY_BCC=
```

> [!NOTE]
> O gatilho é agendado; não há webhook nem payload HTTP de entrada. `DATA_MANUAL` é um parâmetro interno, útil apenas em execuções manuais/reprocessamentos.

1. Importe [`fluxo.json`](./fluxo.json), associe as três credenciais e mantenha o fluxo inativo durante a homologação.
2. Disponibilize as variáveis de ambiente na instância n8n. Se `N8N_BLOCK_ENV_ACCESS_IN_NODE` estiver ativo, substitua as expressões `$env` por um mecanismo seguro de configuração.
3. Substitua os placeholders dos workflows externos e aponte as variáveis `CLOUD_*` para uma planilha de teste.
4. Execute manualmente, defina `DATA_MANUAL` se necessário e valide os ramos com e sem alterações antes de ativar o agendamento.

---

## Aprofundamento técnico

<details>
<summary>📦 Payload de exemplo (mock seguro)</summary>

Não há payload externo: o fluxo inicia em um agendamento. Para um reprocessamento manual, preencha temporariamente o parâmetro interno abaixo no nó **Definir Parâmetros**:

```text
DATA_MANUAL=01/01/2026
```
</details>

<details>
<summary>🛡️ Segurança, resiliência e limitações conhecidas</summary>

- **Segredos e identidade:** não há segredos, IDs de instância ou credenciais reais. Os vínculos n8n usam nomes técnicos e `{{CREDENTIAL_ID}}`; associe credenciais válidas após a importação.
- **Resiliência:** integrações externas usam retentativas nativas. O fluxo encerra a sessão do workbook também nos ramos de falha e delega incidentes ao workflow de erro configurado.
- **Consistência:** a reconciliação bloqueia fontes vazias, chaves ausentes e duplicidades antes de gravar. Updates e inclusões usam Graph `$batch`, mas não há rollback transacional entre lotes já aplicados.
- **Permissões e contrato:** limite o OAuth ao menor escopo possível para o arquivo-alvo. A origem SQL deve manter o contrato de aliases genéricos esperado pelo workflow.
- **Dependências externas:** variáveis `$env` e os dois workflows auxiliares são obrigatórios para uma operação completa; valide regras de negócio e destinatários antes de produção.
</details>
