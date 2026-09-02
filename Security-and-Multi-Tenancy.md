# Security & Multi-Tenancy

The **My Lawfirm** platform enforces enterprise security practices, strict multi-tenant isolation, cryptographic session management, and comprehensive audit logging.

---

## 1. Multi-Tenancy Isolation Model

The architecture utilizes a **Shared-Database, Tenant-Scoped Architecture**:

* **Tenant Identifier (`idEmpresa`)**:
  * Every practice entity in the database (`cliente`, `processo`, `tarefa`, `agenda`, `receber`, `pagar`, etc.) contains an `idEmpresa` foreign key referencing the law firm's root account in `empresa`.
* **Server-Side Enforcement**:
  * The authenticated user's `idEmpresa` is retrieved directly from their validated session token in `class-diego-lawfirm-rpc.php`.
  * The client cannot override or forge the `idEmpresa` in API request payloads.
  * Every SQL query automatically injects `AND idEmpresa = ?` into the prepared statement binding.

---

## 2. Authentication & Session Security

### 2.1 Cryptographic Token Generation
* Upon successful authentication (`logarUsuario`), the backend generates a cryptographically secure 64-character hexadecimal token using `bin2hex(random_bytes(32))`.
* Tokens are stored in `usuario.token` with a defined validity expiration (`usuario.tokenExpiracao`).

### 2.2 Token Validation Pipeline (`Diego_Lawfirm_Core::validarToken`)
Every state-mutating RPC request and file access verifies:
1. Token exists and matches the active user session ID.
2. `usuario.tokenExpiracao` is greater than `NOW()`.
3. The user's account is active (`status = 1` and `excluido = 0`).
4. The user's associated law firm is active (`empresa.status = 1`).

---

## 3. SQL Injection Prevention & Prepared Statements

All database interactions pass through `Diego_Lawfirm_Core::preparedQuery()`:

```php
// Example: Safe parameterized query execution
$sql = 'SELECT id, nomeRazaoSocial FROM cliente WHERE status = ? AND idEmpresa = ?';
$stmt = Diego_Lawfirm_Core::preparedQuery($link, $sql, 'ii', $status, $idEmpresa);
$result = $stmt->get_result();
```

* Zero string concatenation in SQL queries.
* Strict type binding (`i` for integer, `s` for string, `d` for double, `b` for blob).

---

## 4. Role-Based Access Control (RBAC)

The system supports four distinct staff roles:

| Role ID | Role Name | Description | Key Permissions |
|---|---|---|---|
| `1` | **Administrador** | Managing Partner / Practice Admin | Full system access, billing, master configuration, user management |
| `2` | **Advogado** | Lead Attorney / Associate Lawyer | Case management, court filings, client CRM, agenda, task supervision |
| `3` | **Assistente** | Legal Assistant / Paralegal | Client intake, document uploads, task execution, calendar scheduling |
| `4` | **Controlador** | Financial Controller / Auditor | Accounts payable/receivable, ledger reconciliation, expense reports |

* **Granular Resource Matrix (`tipousuariorecurso`)**: Permissions for individual menu items, actions, and features are validated via the `checarRecurso` RPC action.

---

## 5. File Upload & Document Security

* **Path Traversal Protection**: Uploaded filenames are sanitized with `preg_replace('/[^a-zA-Z0-9._-]/', '_', $file['name'])` and assigned unique cryptographic prefixes (`uniqid('doc_', true)`).
* **Storage Location**: Stored in `wp-content/uploads/diego-lawfirm-uploads/` with direct execution disabled.
* **Download Access Verification**: File streaming (`/wp-json/my-lawfirm/v1/download`) validates token authentication and company tenancy before transmitting binary data.

---

## 6. Brute Force Protection & Password Security

* **Login Rate Limiting (`tentativalogin`)**: Records failed login attempts by client IP address and enforces progressive backoff delays.
* **Password Hashing**: Passwords are encrypted using modern one-way hashing algorithms.
* **Password Recovery (`passwordreset`)**: Recovery tokens are single-use, cryptographically random, and expire after 60 minutes.

---

## 7. Audit Logging (`acaolog`)

All critical business transactions (entity creation, status updates, client modifications, and record deletions) are logged in the `acaolog` table:

| Field | Description |
|---|---|
| `usuario` | Staff member ID who initiated the change |
| `acao` | Action descriptor (e.g. `INSERT`, `UPDATE`, `DELETE`) |
| `tabela` | Target database table name |
| `registroId` | Primary key ID of the affected record |
| `data` | Timestamp of the event |
| `idEmpresa` | Tenancy ID |
