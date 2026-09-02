# Database Schema Reference

The **My Lawfirm** backend utilizes a relational schema consisting of **35 database tables** managed by [class-diego-lawfirm-db.php](file:///home/xopher/www/x/w4/lawfirm/plugins/xophz-compass-diego-lawfirm/includes/class-diego-lawfirm-db.php).

All queries interface with the active WordPress MySQL/MariaDB database instance via direct MySQLi prepared statements. Multi-tenant scoping is enforced across all tables using the `idEmpresa` tenancy foreign key.

---

## 1. Schema Domain Groups

```
+-----------------------------------------------------------------------------+
|                          DATABASE DOMAIN GROUPS                             |
+-----------------------------------------------------------------------------+
| 1. Tenancy & Auth        | empresa, usuario, tipousuario, tipousuariorecurso|
|                          | recurso, tentativalogin, passwordreset, acaolog  |
| 2. Client Management     | cliente, enderecocliente, clientetag, parceiro   |
| 3. Case & Lawsuits       | processo, processosistemaprotocolo, tipoprocesso |
|                          | tipoprocessogrupo, statusprocesso, statuslog     |
| 4. Tasks & Workflows     | tarefa, tarefastatuslog, tipotarefa, statustarefa|
|                          | comentario, documentotarefa, ocorrencia          |
| 5. Calendar & Agenda     | agenda, statusagendamento, mensagemcompromisso   |
| 6. Financial Ledger      | receber, pagar, formapagamento, statusconta      |
| 7. Geographic Master     | uf, cidade                                       |
| 8. Integrations & Plans  | config, gdriveoauthstate, notificacao            |
+-----------------------------------------------------------------------------+
```

---

## 2. Table Specifications

### 2.1 Tenancy & Authentication

#### `empresa` (Law Firm Tenancy Root)
Stores registered law firms, company details, visual branding, and root Google Drive folder mapping.

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `int(11)` | NO | `AUTO_INCREMENT` | Primary Key |
| `cnpj` | `varchar(30)` | YES | `NULL` | Company tax identification number |
| `nome` | `varchar(150)` | YES | `NULL` | Trading name (Nome Fantasia) |
| `razaoSocial` | `varchar(150)` | YES | `NULL` | Corporate legal name |
| `status` | `tinyint(1)` | YES | `1` | Active status (1 = Active, 0 = Disabled) |
| `cep` | `varchar(20)` | YES | `NULL` | Postal code |
| `endereco` | `varchar(150)` | YES | `NULL` | Street address |
| `numero` | `varchar(20)` | YES | `NULL` | Street number |
| `bairro` | `varchar(100)` | YES | `NULL` | Neighborhood / District |
| `cidade` | `varchar(100)` | YES | `NULL` | City |
| `uf` | `varchar(2)` | YES | `NULL` | State code (e.g. SP, RJ) |
| `fone` | `varchar(30)` | YES | `NULL` | Primary office telephone |
| `chave` | `varchar(100)` | YES | `NULL` | Unique registration license key |
| `corBase` | `varchar(30)` | YES | `NULL` | Brand primary accent hex color |
| `logo` | `varchar(255)` | YES | `NULL` | File path or URL to practice logo |
| `folderId` | `varchar(255)` | YES | `NULL` | Root Google Drive storage folder ID |

* **Indexes**: `PRIMARY KEY (id)`, `UNIQUE KEY chave (chave)`.

#### `usuario` (System Users & Legal Staff)
Stores lawyers, legal assistants, administrators, and session credentials.

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `int(11)` | NO | `AUTO_INCREMENT` | Primary Key |
| `nome` | `varchar(150)` | YES | `NULL` | Full name of the user |
| `email` | `varchar(150)` | YES | `NULL` | Login email address |
| `senha` | `varchar(255)` | YES | `NULL` | Bcrypt password hash |
| `status` | `tinyint(1)` | YES | `1` | Account status (1 = Active, 0 = Inactive) |
| `tipo` | `int(11)` | YES | `1` | Role ID (1: Admin, 2: Lawyer, 3: Assistant, 4: Controller) |
| `dataCadastro`| `datetime` | YES | `NULL` | Registration timestamp |
| `master` | `varchar(1)` | YES | `'0'` | Superadmin flag ('1' = Superadmin) |
| `excluido` | `tinyint(1)` | YES | `0` | Soft delete flag |
| `idEmpresa` | `int(11)` | NO | None | Tenancy ID linking to `empresa.id` |
| `token` | `varchar(255)` | YES | `NULL` | Active session authentication token |
| `tokenExpiracao` | `datetime` | YES | `NULL` | Session expiration timestamp |
| `foto` | `varchar(255)` | YES | `NULL` | Profile picture filename |

* **Indexes**: `PRIMARY KEY (id)`, `KEY idEmpresa (idEmpresa)`, `KEY email (email)`.

#### `tipousuario` (User Roles)
System role definitions.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `nome` | `varchar(50)` | Role title (Administrador, Advogado, Assistente, Controlador) |
| `dataCadastro` | `datetime` | Creation timestamp |

#### `tipousuariorecurso` (Role-Resource Permissions Matrix)
Maps access permissions for each user role to specific system resources.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `tipoUsuario` | `int(11)` | Foreign key to `tipousuario.id` |
| `recurso` | `int(11)` | Foreign key to resource ID |
| `dataCadastro` | `datetime` | Assignment timestamp |

#### `tentativalogin` (Brute Force Protection)
Tracks failed login attempts to lock out repeated malicious attempts.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `ip` | `varchar(45)` | Client IP address |
| `data` | `datetime` | Attempt timestamp |

#### `passwordreset` (Password Recovery Tokens)
Stores single-use timed tokens for password recovery.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `usuario` | `int(11)` | User ID |
| `token` | `varchar(255)` | Secure single-use token |
| `expiracao` | `datetime` | Token validity expiration timestamp |
| `usado` | `tinyint(1)` | Flag indicating if token was consumed |

#### `acaolog` (System Audit Trail)
Comprehensive audit logger capturing user actions, modifications, and deletions.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `usuario` | `int(11)` | User who executed the action |
| `acao` | `varchar(255)` | Action description |
| `tabela` | `varchar(100)` | Affected database table |
| `registroId` | `int(11)` | Target record primary key ID |
| `data` | `datetime` | Execution timestamp |
| `idEmpresa` | `int(11)` | Tenancy ID |

---

### 2.2 Client Relationship Management (CRM)

#### `cliente` (Clients & Legal Entities)
Stores individual and corporate clients.

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `int(11)` | NO | `AUTO_INCREMENT` | Primary Key |
| `nomeRazaoSocial` | `varchar(150)` | YES | `NULL` | Client name or corporate entity name |
| `fantasia` | `varchar(150)` | YES | `NULL` | Trade name |
| `email` | `varchar(100)` | YES | `NULL` | Contact email |
| `celular` | `varchar(30)` | YES | `NULL` | Mobile phone number |
| `telefone` | `varchar(30)` | YES | `NULL` | Landline phone number |
| `usuarioCadastro`| `int(11)` | YES | `NULL` | Staff member who registered the client |
| `status` | `tinyint(1)` | YES | `1` | Client status (1 = Active, 0 = Inactive) |
| `dataCadastro` | `datetime` | YES | `NULL` | Registration timestamp |
| `tipo` | `varchar(1)` | YES | `'F'` | Type ('F' = Individual / Física, 'J' = Corporate / Jurídica) |
| `cpfCnpj` | `varchar(45)` | YES | `NULL` | National tax identifier (CPF / CNPJ) |
| `rgIe` | `varchar(45)` | YES | `NULL` | State registry ID (RG / IE) |
| `dataNascimento` | `date` | YES | `NULL` | Date of birth or founding |
| `parceiro` | `int(11)` | YES | `NULL` | Referring partner ID (`parceiro.id`) |
| `folderId` | `varchar(255)` | YES | `NULL` | Dedicated Google Drive folder ID |
| `obs` | `text` | YES | `NULL` | Internal notes and observations |
| `advogado` | `int(11)` | YES | `NULL` | Primary assigned attorney (`usuario.id`) |
| `contrato` | `tinyint(1)` | YES | `NULL` | Contract signed indicator (1 = Signed, 0 = Pending) |
| `idEmpresa` | `int(11)` | NO | None | Tenancy ID |

* **Indexes**: `PRIMARY KEY (id)`, `KEY idEmpresa (idEmpresa)`, `KEY nomeRazaoSocial (nomeRazaoSocial)`.

#### `enderecocliente` (Client Addresses)
Normalized physical addresses linked to clients.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `cliente` | `int(11)` | Foreign key to `cliente.id` |
| `cep` | `varchar(20)` | Postal code |
| `logradouro` | `varchar(150)` | Street / Avenue |
| `numero` | `varchar(20)` | Number |
| `complemento` | `varchar(100)` | Suite / Apartment / Unit |
| `bairro` | `varchar(100)` | Neighborhood |
| `cidade` | `int(11)` | Foreign key to `cidade.id` |
| `uf` | `int(11)` | Foreign key to `uf.id` |
| `idEmpresa` | `int(11)` | Tenancy ID |

#### `clientetag` (Client Segmentation Tags)
Tagging system for grouping clients.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `cliente` | `int(11)` | Foreign key to `cliente.id` |
| `tag` | `varchar(50)` | Tag label |
| `idEmpresa` | `int(11)` | Tenancy ID |

#### `parceiro` (Referring Partners)
External referring legal partners and affiliate contacts.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `nome` | `varchar(150)` | Partner name |
| `email` | `varchar(100)` | Email address |
| `telefone` | `varchar(30)` | Phone number |
| `celular` | `varchar(30)` | Mobile number |
| `obs` | `text` | Commission or referral terms |
| `status` | `tinyint(1)` | Active status |
| `idEmpresa` | `int(11)` | Tenancy ID |

---

### 2.3 Case & Lawsuit Management (Processos)

#### `processo` (Lawsuits & Legal Cases)
Central lawsuit repository tracking court cases, CNJ identifiers, stages, and assigned attorneys.

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `int(11)` | NO | `AUTO_INCREMENT` | Primary Key |
| `numero` | `varchar(45)` | YES | `NULL` | CNJ standard legal process number |
| `titulo` | `varchar(150)` | YES | `NULL` | Descriptive title / caption |
| `pasta` | `varchar(45)` | YES | `NULL` | Physical folder or archive identification |
| `cliente` | `int(11)` | YES | `NULL` | Primary client ID (`cliente.id`) |
| `advogado` | `int(11)` | YES | `NULL` | Lead attorney ID (`usuario.id`) |
| `tipo` | `int(11)` | YES | `NULL` | Process type ID (`tipoprocesso.id`) |
| `status` | `int(11)` | YES | `NULL` | Current status ID (`statusprocesso.id`) |
| `dataAbertura` | `date` | YES | `NULL` | Case opening date |
| `obs` | `text` | YES | `NULL` | General case notes |
| `excluido` | `tinyint(1)` | YES | `0` | Soft delete flag |
| `dataCadastro` | `datetime` | YES | `NULL` | Creation timestamp |
| `idEmpresa` | `int(11)` | NO | None | Tenancy ID |

* **Indexes**: `PRIMARY KEY (id)`, `KEY idEmpresa (idEmpresa)`, `KEY numero (numero)`.

#### `processosistemaprotocolo` (Court Protocol Systems)
Cross-reference table linking lawsuits to electronic court filing platforms (PJe, e-SAJ, Projudi, Epoc).

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `processo` | `int(11)` | Foreign key to `processo.id` |
| `sistemaProtocolo`| `int(11)` | Foreign key to `sistemaprotocolo.id` |
| `idEmpresa` | `int(11)` | Tenancy ID |

#### `processostatuslog` (Case Status Timeline History)
Historical audit log tracking every stage change of a legal process.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `processo` | `int(11)` | Foreign key to `processo.id` |
| `status` | `int(11)` | Status transitioned into (`statusprocesso.id`) |
| `usuario` | `int(11)` | Staff member who updated the status |
| `data` | `datetime` | Transition timestamp |
| `idEmpresa` | `int(11)` | Tenancy ID |

#### `tipoprocesso` (Process Types)
Categories of legal practice (e.g. Trabalhista, Cível, Tributário, Família, Criminal).

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `nome` | `varchar(100)` | Category name |
| `grupo` | `int(11)` | Parent group ID (`tipoprocessogrupo.id`) |
| `status` | `tinyint(1)` | Active flag |
| `idEmpresa` | `int(11)` | Tenancy ID |

#### `statusprocesso` (Process Statuses)
Lifecycle stages of legal processes (e.g. Em Andamento, Aguardando Audiência, Recurso, Julgado, Arquivado).

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `nome` | `varchar(100)` | Stage name |
| `cor` | `varchar(30)` | Badge color |
| `final` | `tinyint(1)` | Indicates terminal status |
| `status` | `tinyint(1)` | Active flag |
| `idEmpresa` | `int(11)` | Tenancy ID |

---

### 2.4 Tasks & Workflows (Tarefas)

#### `tarefa` (Task Management)
Task tracking system for legal deadlines, court filings, document preparations, and audits.

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `int(11)` | NO | `AUTO_INCREMENT` | Primary Key |
| `titulo` | `varchar(150)` | YES | `NULL` | Task title |
| `descricao` | `text` | YES | `NULL` | Detailed task instructions |
| `cliente` | `int(11)` | YES | `NULL` | Associated client (`cliente.id`) |
| `processo` | `int(11)` | YES | `NULL` | Associated lawsuit (`processo.id`) |
| `tipo` | `int(11)` | YES | `NULL` | Task category (`tipotarefa.id`) |
| `status` | `int(11)` | YES | `NULL` | Current status (`statustarefa.id`) |
| `prioridade` | `varchar(20)` | YES | `'media'` | Priority ('baixa', 'media', 'alta', 'urgente') |
| `responsavel` | `int(11)` | YES | `NULL` | Assigned staff member (`usuario.id`) |
| `supervisor` | `int(11)` | YES | `NULL` | Supervising attorney (`usuario.id`) |
| `criador` | `int(11)` | YES | `NULL` | Creator user ID (`usuario.id`) |
| `prazo` | `date` | YES | `NULL` | Target deadline |
| `dataCadastro` | `datetime` | YES | `NULL` | Creation timestamp |
| `dataConclusao` | `datetime` | YES | `NULL` | Completion timestamp |
| `excluido` | `tinyint(1)` | YES | `0` | Soft delete flag |
| `idEmpresa` | `int(11)` | NO | None | Tenancy ID |

* **Indexes**: `PRIMARY KEY (id)`, `KEY idEmpresa (idEmpresa)`, `KEY responsavel (responsavel)`, `KEY prazo (prazo)`.

#### `tarefastatuslog` (Task Status History)
Audit trail tracking workflow progression of tasks.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `tarefa` | `int(11)` | Foreign key to `tarefa.id` |
| `status` | `int(11)` | Status code transitioned into |
| `usuario` | `int(11)` | User who updated the status |
| `data` | `datetime` | Transition timestamp |
| `idEmpresa` | `int(11)` | Tenancy ID |

#### `comentario` (Task Comments & Discussions)
Internal team collaboration and notes attached to tasks.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `tarefa` | `int(11)` | Foreign key to `tarefa.id` |
| `usuario` | `int(11)` | Author (`usuario.id`) |
| `comentario` | `text` | Comment text content |
| `data` | `datetime` | Creation timestamp |
| `idEmpresa` | `int(11)` | Tenancy ID |

#### `documentotarefa` (Document Metadata & File Attachments)
Stores uploaded case documents, evidence, contracts, and briefs.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `caminho` | `varchar(255)` | Stored filename on server |
| `nome` | `varchar(255)` | Original uploaded filename |
| `cliente` | `int(11)` | Associated client ID |
| `processo` | `int(11)` | Associated lawsuit ID |
| `tarefa` | `int(11)` | Associated task ID |
| `usuario` | `int(11)` | Uploader (`usuario.id`) |
| `dataCadastro` | `datetime` | Upload timestamp |
| `idEmpresa` | `int(11)` | Tenancy ID |

---

### 2.5 Calendar, Agenda & Scheduling

#### `agenda` (Appointments & Hearings)
Court hearings, client consultations, meetings, and milestone reminders.

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `int(11)` | NO | `AUTO_INCREMENT` | Primary Key |
| `titulo` | `varchar(150)` | YES | `NULL` | Appointment title |
| `descricao` | `text` | YES | `NULL` | Details, location, or video conference URL |
| `data` | `date` | YES | `NULL` | Scheduled date |
| `horaInicio` | `time` | YES | `NULL` | Start time |
| `horaFim` | `time` | YES | `NULL` | End time |
| `cliente` | `int(11)` | YES | `NULL` | Associated client (`cliente.id`) |
| `processo` | `int(11)` | YES | `NULL` | Associated lawsuit (`processo.id`) |
| `usuario` | `int(11)` | YES | `NULL` | Responsible attorney (`usuario.id`) |
| `status` | `int(11)` | YES | `NULL` | Appointment status (`statusagendamento.id`) |
| `tipo` | `varchar(50)` | YES | `'Compromisso'` | Appointment type |
| `dataCadastro` | `datetime` | YES | `NULL` | Creation timestamp |
| `idEmpresa` | `int(11)` | NO | None | Tenancy ID |

* **Indexes**: `PRIMARY KEY (id)`, `KEY idEmpresa (idEmpresa)`, `KEY data (data)`, `KEY usuario (usuario)`.

#### `mensagemcompromisso` (Notification Message Templates)
Custom templates used for emailing or texting clients regarding upcoming hearings or appointments.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `titulo` | `varchar(100)` | Template title |
| `mensagem` | `text` | Template body with dynamic placeholders |
| `idEmpresa` | `int(11)` | Tenancy ID |

---

### 2.6 Financial Ledger (Contas a Pagar / Receber)

#### `receber` (Accounts Receivable)
Fee agreements, retainer installments, success fees, and client billing.

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `int(11)` | NO | `AUTO_INCREMENT` | Primary Key |
| `descricao` | `varchar(150)` | YES | `NULL` | Billing description |
| `valor` | `decimal(10,2)`| YES | `NULL` | Total invoice / fee amount |
| `valorPago` | `decimal(10,2)`| YES | `0.00` | Amount received to date |
| `dataVencimento`| `date` | YES | `NULL` | Due date |
| `dataPagamento` | `date` | YES | `NULL` | Payment settlement date |
| `cliente` | `int(11)` | YES | `NULL` | Billed client (`cliente.id`) |
| `processo` | `int(11)` | YES | `NULL` | Associated lawsuit (`processo.id`) |
| `formaPagamento`| `int(11)` | YES | `NULL` | Payment method (`formapagamento.id`) |
| `status` | `int(11)` | YES | `1` | Payment status (1 = Pending, 2 = Paid, 3 = Cancelled) |
| `obs` | `text` | YES | `NULL` | Payment notes |
| `usuarioCadastro`| `int(11)`| YES | `NULL` | Creator user ID |
| `dataCadastro` | `datetime` | YES | `NULL` | Creation timestamp |
| `idEmpresa` | `int(11)` | NO | None | Tenancy ID |

#### `pagar` (Accounts Payable)
Practice operating expenses, expert fees, court filing costs, rent, and vendor invoices.

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `int(11)` | NO | `AUTO_INCREMENT` | Primary Key |
| `descricao` | `varchar(150)` | YES | `NULL` | Expense description |
| `valor` | `decimal(10,2)`| YES | `NULL` | Amount owed |
| `valorPago` | `decimal(10,2)`| YES | `0.00` | Amount paid |
| `dataVencimento`| `date` | YES | `NULL` | Due date |
| `dataPagamento` | `date` | YES | `NULL` | Settlement date |
| `fornecedor` | `varchar(150)` | YES | `NULL` | Vendor / Payee name |
| `formaPagamento`| `int(11)` | YES | `NULL` | Payment method |
| `status` | `int(11)` | YES | `1` | Status (1 = Pending, 2 = Paid, 3 = Cancelled) |
| `obs` | `text` | YES | `NULL` | Invoice notes |
| `usuarioCadastro`| `int(11)`| YES | `NULL` | Creator user ID |
| `dataCadastro` | `datetime` | YES | `NULL` | Creation timestamp |
| `idEmpresa` | `int(11)` | NO | None | Tenancy ID |

---

### 2.7 Geographic Master Data

#### `uf` (States)
ISO-standard Brazilian Federation Units (27 records).

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `sigla` | `varchar(2)` | Two-letter state abbreviation (SP, RJ, MG, etc.) |
| `nome` | `varchar(45)` | Full state name (São Paulo, Rio de Janeiro, etc.) |

#### `cidade` (Municipalities)
Normalized Brazilian cities indexed by state foreign key.

| Column | Type | Description |
|---|---|---|
| `id` | `int(11)` | Primary Key |
| `nome` | `varchar(100)` | Municipality name |
| `uf` | `int(11)` | Foreign key to `uf.id` |
