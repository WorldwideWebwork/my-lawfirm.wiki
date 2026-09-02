# REST API & RPC Specification

The **My Lawfirm** backend exposes a standardized REST and RPC API gateway under the namespace:
`/wp-json/my-lawfirm/v1` *(with `/wp-json/diego-lawfirm/v1` preserved for backward compatibility)*.

All endpoints are implemented in [class-diego-lawfirm-api.php](file:///home/xopher/www/x/w4/lawfirm/plugins/xophz-compass-diego-lawfirm/includes/class-diego-lawfirm-api.php) and dispatched by [class-diego-lawfirm-rpc.php](file:///home/xopher/www/x/w4/lawfirm/plugins/xophz-compass-diego-lawfirm/includes/class-diego-lawfirm-rpc.php).

---

## 1. Gateway Endpoints Overview

| Method | Endpoint | Purpose | Access Control |
|---|---|---|---|
| `GET` | `/manifest` | YouMeOS & COMPASS Spark structural manifest | Public |
| `GET` | `/status` | System diagnostics, DB connection health, connectors status | Public |
| `POST` | `/rpc` | Central authenticated JSON-RPC dispatcher | Session Token |
| `POST` | `/upload` | Multipart case document and user photo upload | Session Token |
| `POST` | `/download` | Secure binary stream download of case files | Session Token |

---

## 2. Authentication & Request Envelopes

### 2.1 RPC Request Protocol
All RPC requests are dispatched via HTTP `POST` to `/wp-json/my-lawfirm/v1/rpc` with a JSON body:

```json
{
  "action": "salvarCliente",
  "token": "a1b2c3d4e5f6...",
  "user_session_id": 14,
  "data": {
    "nomeRazaoSocial": "Acme Legal Corp",
    "tipo": "J",
    "cpfCnpj": "12.345.678/0001-90"
  }
}
```

* Alternatively, payload data can be passed as a URL-encoded string under the `data` parameter.

### 2.2 Response Envelopes
* **Success Envelope**:
```json
{
  "sucesso": true,
  "id": 142,
  "msg": "Operação realizada com sucesso!"
}
```

* **Error Envelope**:
```json
{
  "erro": {
    "msg": "Preencha todos os campos obrigatórios.",
    "invalidToken": false
  }
}
```

* **Invalid Session Token (HTTP 401)**:
```json
{
  "erro": {
    "invalidToken": true,
    "msg": "Login inválido ou expirado!"
  }
}
```

---

## 3. Dedicated REST Endpoints

### 3.1 `GET /manifest`
Returns the YouMeOS Spark structural manifest describing window dimensions, capabilities, navigation items, and iframe source URLs.

* **Response**:
```json
{
  "success": true,
  "data": {
    "id": "my-lawfirm",
    "meta": {
      "title": "My Lawfirm",
      "icon": "fal fa-balance-scale",
      "color": "#2563eb",
      "brandColor": "#2563eb",
      "version": "26.9.2-565",
      "dimensions": { "width": 1200, "height": 850 }
    },
    "capabilities": {
      "cases": true,
      "calendar": true,
      "finance": true,
      "clients": true,
      "documents": true,
      "courtSearch": true
    },
    "navigation": {
      "items": [
        { "id": "dashboard", "title": "Dashboard", "icon": "fal fa-chart-line" },
        { "id": "cases", "title": "Processos", "icon": "fal fa-gavel" },
        { "id": "agenda", "title": "Agenda", "icon": "fal fa-calendar-alt" },
        { "id": "tasks", "title": "Tarefas", "icon": "fal fa-tasks" },
        { "id": "finance", "title": "Financeiro", "icon": "fal fa-coins" },
        { "id": "settings", "title": "Configurações", "icon": "fal fa-cog" }
      ],
      "defaultActive": "dashboard"
    }
  }
}
```

### 3.2 `GET /status`
Returns database connectivity status, active table count, routing base, and WP Connector health.

* **Response**:
```json
{
  "success": true,
  "data": {
    "status": "active",
    "database_ready": true,
    "app_base": "lawfirm",
    "load_mode": "routes_only",
    "connectors": {
      "gdrive": true,
      "advfinder": true
    }
  }
}
```

### 3.3 `POST /upload`
Handles multipart form uploads for case attachments, evidence files, and user avatars.

* **Parameters (FormData)**:
  * `token` *(string)*: Active user session token.
  * `user_session_id` *(int)*: Active user ID.
  * `file` *(binary)*: The file payload.
  * `clienteId` *(int, optional)*: Associated client ID.
  * `processoId` *(int, optional)*: Associated lawsuit ID.
  * `tarefaId` *(int, optional)*: Associated task ID.
* **Response**:
```json
{
  "sucesso": {
    "id": 89,
    "caminho": "doc_66d5_brief_appeal.pdf",
    "nome": "brief_appeal.pdf"
  }
}
```

### 3.4 `POST /download`
Streams binary attachment files with tenant isolation checks.

* **Parameters**:
  * `token` *(string)*: User token.
  * `user_session_id` *(int)*: User ID.
  * `fileId` *(string)*: Stored file path hash.
  * `name` *(string, optional)*: Download filename displayed in browser.
* **Response**: Binary file stream with `Content-Disposition: attachment`.

---

## 4. RPC Actions Reference Catalog

### 4.1 Authentication & Session Management

| Action | Parameters | Description |
|---|---|---|
| `logarUsuario` | `email`, `senha` | Authenticates email/password, issues 64-char token, checks company status |
| `obterSessaoWp` | none | Auto-authenticates active logged-in WordPress user (`is_user_logged_in()`) |
| `checkToken` | `token`, `user_session_id` | Verifies if session token is valid and unexpired |
| `checarRecurso` | `recurso` | Verifies if active user role possesses a specific permission resource |
| `pegarParametros` | none | Returns system metadata (current user, company branding, cities, states) |
| `pegarFeatureFlags`| none | Returns active feature flags (e.g. `FF_COMPROMISSOS_CLIENTES`) |
| `getMeuPlano` | none | Returns subscription status, user limits, and expiration date |

---

### 4.2 User Management & Profiles

| Action | Parameters | Description |
|---|---|---|
| `pegarUsuarios` | `status` | Lists all users for the active law firm |
| `pegarAdvogados` | none | Lists all active attorneys (`tipo = 2`) |
| `pegarAdvogadosMaisAssistentes` | none | Lists attorneys and legal assistants |
| `cadastrarUsuario` | User payload object | Creates a new user account with hashed password |
| `salvarUsuario` | User payload object | Updates profile, contact info, OAB number, or role |
| `deletarUsuario` | `id` | Soft deletes user account (`excluido = 1`) |

---

### 4.3 Client CRM (Clientes)

| Action | Parameters | Description |
|---|---|---|
| `pegarClientes` | `status`, `tipo`, `search` | Lists clients with pagination, status filters, and search query |
| `checarClienteNaBase`| `cpfCnpj` | Checks if a CPF/CNPJ is already registered in the firm |
| `cadastrarCliente` | Client payload object | Registers new client entity (Individual or Corporate) |
| `salvarCliente` | Client payload object | Updates client details, contract status, assigned attorney |
| `deletarCliente` | `id` | Removes client if no linked lawsuits or debts exist |
| `pegarEnderecoCliente`| `clienteId` | Retrieves normalized street, neighborhood, city, state |
| `salvarEndereco` | Address payload object | Upserts client address in `enderecocliente` table |

---

### 4.4 Lawsuits & Case Lifecycle (Processos)

| Action | Parameters | Description |
|---|---|---|
| `pegarProcessos` | `status`, `tipo`, `advogado`, `cliente` | Fetches filtered lawsuit list with court stages |
| `cadastrarProcesso`| Lawsuit payload object | Creates new lawsuit record with CNJ number and client |
| `salvarProcesso` | Lawsuit payload object | Updates lawsuit status, physical folder, assigned attorney |
| `deletarProcesso` | `id` | Soft deletes lawsuit record |
| `salvarProcessoStatusLog` | `processoId`, `statusId` | Appends historical stage transition to audit log |

---

### 4.5 Task & Workflow Engine (Tarefas)

| Action | Parameters | Description |
|---|---|---|
| `pegarTarefas` | `status`, `responsavel`, `prioridade`, `prazo` | Lists tasks with deadline filtering |
| `cadastrarTarefa` | Task payload object | Creates new task with supervisor, assignee, and deadline |
| `salvarTarefa` | Task payload object | Updates task details, priority, or completion status |
| `deletarTarefa` | `id` | Soft deletes task if no interactions exist |
| `pegarHistoricoTarefa` | `tarefaId` | Retrieves status timeline history for a task |
| `pegarTotalTarefasPorResponsavel` | none | Aggregate count of pending tasks per staff member |
| `pegarComentarios` | `tarefaId` | Fetches discussion thread comments for a task |
| `salvarComentario` | `tarefaId`, `comentario` | Appends a comment to task discussion thread |
| `deletarComentario`| `id` | Removes a comment record |

---

### 4.6 Calendar, Agenda & Court Hearings

| Action | Parameters | Description |
|---|---|---|
| `pegarAgenda` | `dataInicio`, `dataFim`, `usuarioId` | Fetches calendar appointments for date range |
| `pegarAgendamentos`| `data`, `usuarioId` | Fetches daily or weekly appointments |
| `pegarAgendamentoById` | `id` | Retrieves full appointment details |
| `salvarAgendamento`| Appointment payload object | Creates or updates appointment / hearing |
| `deletarAgendamento`| `id` | Cancels and removes an appointment |
| `pegarAniversariantes` | `data` | Retrieves clients and staff with birthdays in date range |
| `pegarOcorrencias` | `processoId` | Lists case milestone occurrences |
| `salvarOcorrencia` | Occurrence payload object | Appends a case occurrence event |

---

### 4.7 Financial Management (Contas a Pagar / Receber)

| Action | Parameters | Description |
|---|---|---|
| `pegarContasReceber` | `mes`, `ano`, `status`, `clienteId` | Lists accounts receivable filtered by billing period |
| `salvarContaReceber` | Receivable payload object | Creates/updates fee invoice or payment installment |
| `pegarContasPagar` | `mes`, `ano`, `status` | Lists accounts payable operating expenses |
| `salvarContaPagar` | Payable payload object | Creates/updates expense record or vendor bill |

---

### 4.8 Dashboard & Executive Metrics

| Action | Parameters | Description |
|---|---|---|
| `pegarDashBoards` | none | Aggregates summary cards (active clients, open cases, pending tasks, monthly cash flow) |
| `pegarDetalhesDashBoard` | `tipoCard` | Fetches drilldown data records for a selected metric card |

---

### 4.9 External Integrations

| Action | Parameters | Description |
|---|---|---|
| `buscarProcessosAdvFinder` | `oab`, `uf` | Queries AdvFinder legal registry for lawsuits by lawyer OAB number |
| `conectarGoogleDrive` | `authCode` | Exchanges OAuth code for Google Drive refresh tokens |
| `desconectarGoogleDrive` | none | Revokes Google Drive access and clears tokens |
