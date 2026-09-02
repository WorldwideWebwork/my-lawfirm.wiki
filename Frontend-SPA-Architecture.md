# Frontend SPA Architecture

The **My Lawfirm** client application (`apps/lawfirm`) is an enterprise-grade Single Page Application (SPA) built on **AngularJS 1.2+** with modular routing, dynamic modal dialogs, and a responsive legal dashboard UI.

---

## 1. Directory Structure

```
apps/lawfirm/app/
├── index.html                                 # Single-page application shell
├── css/                                       # Application stylesheets and themes
│   ├── app.css                                # Core dashboard layout and styling
│   ├── bootstrap.min.css                      # Bootstrap 3 grid and components
│   └── font-awesome.min.css                   # FontAwesome icon catalog
├── img/                                       # Brand logos, avatars, icons
├── lib/                                       # Vendor JavaScript dependencies
│   ├── angular.min.js                         # AngularJS 1.2 runtime
│   ├── angular-route.min.js                   # Client-side routing engine
│   ├── jquery.min.js                          # DOM utilities
│   └── bootstrap.min.js                       # Modal and dropdown behaviors
├── js/
│   ├── app.js                                 # Main module, routes, permission constants
│   ├── services.js                            # UI feedback services (MyMessage, MyLoading)
│   ├── i18n.js                                # Zero-reload 4-locale localization engine
│   ├── dictionaries/                          # Translation key catalogs
│   └── controllers/                           # 35 feature controllers
│       ├── configuracoes/                     # Master setting controllers (11 files)
│       └── relatorios/                        # Reporting controllers (1 file)
└── view/                                      # 45 HTML view templates and partials
    ├── home.html                              # Executive dashboard
    ├── clientes.html                          # Client list and search
    ├── cadastrar-cliente.html                 # Client registration form
    ├── processos.html                         # Lawsuits list and filters
    ├── processo.html                          # Lawsuit details and timeline
    ├── importar-processos.html                # Court process importer
    ├── agenda.html                            # Calendar and hearing scheduler
    ├── tarefas.html                           # Task list and kanban-style filters
    ├── receber.html                           # Accounts receivable
    ├── pagar.html                             # Accounts payable
    ├── meu-perfil.html                        # User account settings
    ├── meu-plano.html                         # Subscription management
    └── configuracoes/                         # Master data management views
```

---

## 2. Route Matrix (`apps/lawfirm/app/js/app.js`)

All client-side navigation is managed by AngularJS `$routeProvider`:

| Route | Controller | Template | Required Feature / Role |
|---|---|---|---|
| `/home` | `HomeCtrl` | `view/home.html` | Authenticated |
| `/login` | `LoginCtrl` | `view/login.html` | Public |
| `/redefinir-senha` | `RedefinirSenhaCtrl` | `view/redefinir-senha.html` | Public |
| `/clientes` | `ClientesCtrl` | `view/clientes.html` | Recurso: Clientes |
| `/cadastrar-cliente` | `CadastrarClienteCtrl` | `view/cadastrar-cliente.html` | Recurso: Cadastrar Cliente |
| `/editar-cliente/:id` | `CadastrarClienteCtrl` | `view/cadastrar-cliente.html` | Recurso: Editar Cliente |
| `/documentos-cliente/:id` | `DocumentosClienteCtrl` | `view/documentos-cliente.html` | Recurso: Documentos |
| `/financeiro-cliente/:id` | `FinanceiroClienteCtrl` | `view/financeiro-cliente.html` | Recurso: Financeiro |
| `/processos-cliente/:id` | `ProcessosClienteCtrl` | `view/processos-cliente.html` | Recurso: Processos |
| `/parceiros` | `ParceirosCtrl` | `view/parceiros.html` | Recurso: Parceiros |
| `/cadastrar-parceiro` | `CadastrarParceiroCtrl` | `view/cadastrar-parceiro.html` | Recurso: Cadastrar Parceiro |
| `/editar-parceiro/:id` | `CadastrarParceiroCtrl` | `view/cadastrar-parceiro.html` | Recurso: Editar Parceiro |
| `/processos` | `ProcessosCtrl` | `view/processos.html` | Recurso: Processos |
| `/cadastrar-processo` | `ProcessoCtrl` | `view/cadastrar-processo.html` | Recurso: Cadastrar Processo |
| `/editar-processo/:id` | `ProcessoCtrl` | `view/cadastrar-processo.html` | Recurso: Editar Processo |
| `/importar-processos` | `ImportarProcessosCtrl` | `view/importar-processos.html` | Feature: Court Importer |
| `/agenda` | `AgendaCtrl` | `view/agenda.html` | Recurso: Agenda |
| `/tarefas` | `TarefasCtrl` | `view/tarefas.html` | Recurso: Tarefas |
| `/cadastrar-tarefa` | `CadastrarTarefaCtrl` | `view/cadastrar-tarefa.html` | Recurso: Cadastrar Tarefa |
| `/editar-tarefa/:id` | `CadastrarTarefaCtrl` | `view/cadastrar-tarefa.html` | Recurso: Editar Tarefa |
| `/receber` | `ReceberCtrl` | `view/receber.html` | Recurso: Financeiro Receber |
| `/cadastrar-receber` | `CadastrarReceberCtrl` | `view/cadastrar-receber.html` | Recurso: Cadastrar Receber |
| `/editar-receber/:id` | `CadastrarReceberCtrl` | `view/cadastrar-receber.html` | Recurso: Editar Receber |
| `/pagar` | `PagarCtrl` | `view/pagar.html` | Recurso: Financeiro Pagar |
| `/cadastrar-pagar` | `CadastrarPagarCtrl` | `view/cadastrar-pagar.html` | Recurso: Cadastrar Pagar |
| `/editar-pagar/:id` | `CadastrarPagarCtrl` | `view/cadastrar-pagar.html` | Recurso: Editar Pagar |
| `/relatorios` | `RelatoriosCtrl` | `view/relatorios.html` | Recurso: Relatórios |
| `/relatorios/compromissos-clientes` | `CompromissosClientesCtrl` | `view/relatorios/compromissos-clientes.html` | Feature: `FF_COMPROMISSOS_CLIENTES` |
| `/usuarios` | `UsuariosCtrl` | `view/usuarios.html` | Role: Admin |
| `/cadastrar-usuario` | `CadastrarUsuarioCtrl` | `view/cadastrar-usuario.html` | Role: Admin |
| `/editar-usuario/:id` | `CadastrarUsuarioCtrl` | `view/cadastrar-usuario.html` | Role: Admin |
| `/configuracoes` | `ConfiguracoesCtrl` | `view/configuracoes/index.html` | Role: Admin |
| `/configuracoes/tipo-processo` | `TipoProcessoCtrl` | `view/configuracoes/tipo-processo.html` | Role: Admin |
| `/configuracoes/tipo-tarefa` | `TipoTarefaCtrl` | `view/configuracoes/tipo-tarefa.html` | Role: Admin |
| `/configuracoes/status-processo` | `StatusProcessoCtrl` | `view/configuracoes/status-processo.html` | Role: Admin |
| `/configuracoes/status-tarefa` | `StatusTarefaCtrl` | `view/configuracoes/status-tarefa.html` | Role: Admin |
| `/configuracoes/formas-pagamento` | `FormaPagamentoCtrl` | `view/configuracoes/formas-pagamento.html` | Role: Admin |
| `/configuracoes/tipo-ocorrencia` | `TipoOcorrenciaCtrl` | `view/configuracoes/tipo-ocorrencia.html` | Role: Admin |
| `/configuracoes/status-agendamento` | `StatusAgendamentoCtrl` | `view/configuracoes/status-agendamento.html` | Role: Admin |
| `/configuracoes/sistema-protocolo` | `SistemaProtocoloCtrl` | `view/configuracoes/sistema-protocolo.html` | Role: Admin |
| `/configuracoes/tipo-usuario-recurso` | `TipoUsuarioRecursoCtrl` | `view/configuracoes/tipo-usuario-recurso.html` | Role: Admin |
| `/configuracoes/mensagem-compromisso` | `MensagemCompromissoCtrl` | `view/configuracoes/mensagem-compromisso.html` | Feature: `FF_COMPROMISSOS_CLIENTES` |
| `/meu-perfil` | `MeusDadosCtrl` | `view/meus-dados.html` | Authenticated |
| `/meu-plano` | `MeuPlanoCtrl` | `view/meu-plano.html` | Authenticated |
| `/notificacoes` | `NotificacoesCtrl` | `view/notificacoes.html` | Authenticated |

---

## 3. Controllers Catalog (35 Controllers)

### 3.1 Core Navigation & Dashboards
* **`HomeCtrl.js`**: Renders executive overview dashboard cards (Active Clients, Open Lawsuits, Overdue Tasks, Accounts Receivable/Payable).
* **`DetalhesDashBoardCtrl.js`**: Manages modal drilldowns displaying granular record lists when a dashboard card is clicked.
* **`LoginCtrl.js`**: Handles authentication form submission, multi-company dropdown selection, and session storage.
* **`RedefinirSenhaCtrl.js`**: Validates password recovery tokens and handles new password creation.
* **`NotificacoesCtrl.js`**: Displays real-time task alerts, calendar reminders, and hearing notifications.

### 3.2 Client CRM
* **`ClientesCtrl.js`**: Provides paginated list of clients with search, type toggle (Individual / Corporate), and status filters.
* **`CadastrarClienteCtrl.js`**: Form controller for client onboarding, tax ID (CPF/CNPJ) validation, address auto-fill via postal code lookup, and assigned attorney selection.
* **`DocumentosClienteCtrl.js`**: Manages uploaded client files and Google Drive cloud folder synchronization.
* **`FinanceiroClienteCtrl.js`**: Displays client-specific financial ledger (invoices, fee retainers, payments).
* **`ProcessosClienteCtrl.js`**: Displays all lawsuits associated with the selected client.
* **`ParceirosCtrl.js`**: Manages referring partners and affiliate lawyers.
* **`CadastrarParceiroCtrl.js`**: Partner onboarding and editing form.

### 3.3 Lawsuit & Case Lifecycle
* **`ProcessosCtrl.js`**: Lawsuit inventory list with stage badges, attorney assignments, and court process filtering.
* **`ProcessoCtrl.js`**: Multi-tab lawsuit manager (General Details, Court Filing Systems, Status History Log, Tasks, Files).
* **`ImportarProcessosCtrl.js`**: Integrates with AdvFinder legal API to search and batch-import active lawsuits by lawyer OAB number.

### 3.4 Tasks & Collaboration
* **`TarefasCtrl.js`**: Deadline tracking task board with priority badges, overdue indicators, and staff filters.
* **`CadastrarTarefaCtrl.js`**: Task creation modal with supervisor assignment, file attachments, and completion milestones.

### 3.5 Calendar & Scheduling
* **`AgendaCtrl.js`**: Daily and weekly hearing agenda, consultation scheduling, and conflict detection.
* **`CompromissosClientesCtrl.js`**: Client appointment report generator with multilingual dynamic token substitution (`{cliente}`, `{data}`, `{hora}`).

### 3.6 Financial Administration
* **`ReceberCtrl.js`**: Accounts receivable registry with monthly billing tabs and settlement status.
* **`CadastrarReceberCtrl.js`**: Fee invoice creator with installment generator.
* **`PagarCtrl.js`**: Accounts payable expense registry with category filtering.
* **`CadastrarPagarCtrl.js`**: Expense voucher creator with receipt upload.

### 3.7 Master Data Settings (`controllers/configuracoes/`)
* **`ConfiguracoesCtrl.js`**: Master settings navigation dashboard.
* **`TipoProcessoCtrl.js`**: Practice areas and lawsuit classifications.
* **`TipoTarefaCtrl.js`**: Task categories.
* **`StatusProcessoCtrl.js`**: Lawsuit stages and badge color codes.
* **`StatusTarefaCtrl.js`**: Task lifecycle statuses.
* **`FormaPagamentoCtrl.js`**: Accepted payment methods (Boleto, Pix, Credit Card, Bank Transfer).
* **`TipoOcorrenciaCtrl.js`**: Case occurrence types.
* **`StatusAgendamentoCtrl.js`**: Appointment status codes.
* **`SistemaProtocoloCtrl.js`**: Court protocol filing platforms.
* **`TipoUsuarioRecursoCtrl.js`**: Role-based permissions matrix editor.
* **`MensagemCompromissoCtrl.js`**: Appointment SMS/Email notification templates.

### 3.8 User Profiles & Subscriptions
* **`UsuariosCtrl.js`**: Staff roster and account management.
* **`CadastrarUsuarioCtrl.js`**: User creation form with role assignment and OAB license number.
* **`MeusDadosCtrl.js`**: User profile editor and password changer.
* **`MeuPlanoCtrl.js`**: Subscription plan details, active user limits, and plan renewal.
* **`RelatoriosCtrl.js`**: Central reporting launchpad.

---

## 4. UI Feedback Services (`apps/lawfirm/app/js/services.js`)

* **`MyMessage`**:
  * `MyMessage.success(msg)`: Displays animated green success toast.
  * `MyMessage.error(msg)`: Displays animated red error alert with translation key fallback.
  * `MyMessage.confirm(msg, callback)`: Displays standardized modal confirmation dialog.
* **`MyLoading`**:
  * `MyLoading.start()`: Triggers full-screen glassmorphic loading spinner during async RPC operations.
  * `MyLoading.stop()`: Dismisses loading indicator upon request completion.
