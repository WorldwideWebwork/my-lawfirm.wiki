# Architecture & System Overview

## 1. System Topology

The **My Lawfirm** platform is engineered as a decoupled, multi-tenant legal practice management suite. It combines a client-side Single Page Application (SPA) with a high-throughput WordPress backend plugin and REST/RPC API gateway.

```
+-----------------------------------------------------------------------------+
|                          CLIENT APPLICATION TIERS                           |
+-----------------------------------------------------------------------------+
|  Standalone Web Route   |   COMPASS WebSpark   |     YouMeOS Webtop App     |
|  (/lawfirm, /my-lawfirm)|   (Dynamic Portal)   |    (Iframe Window Shell)   |
+-----------------------------------------------------------------------------+
                                       |
                                       | HTTP JSON RPC & Multipart Uploads
                                       v
+-----------------------------------------------------------------------------+
|                   WORDPRESS REST API GATEWAY & CONTROLLER                   |
|                        (/wp-json/my-lawfirm/v1)                             |
+-----------------------------------------------------------------------------+
|  class-diego-lawfirm-api.php   | Validates nonces, registers route handlers |
|  class-diego-lawfirm-rpc.php   | Authenticates sessions, dispatches actions |
|  class-diego-lawfirm-core.php  | Enforces multi-tenancy & prepared queries  |
|  class-diego-lawfirm-connectors.php | Resolves API keys & OAuth secrets     |
+-----------------------------------------------------------------------------+
                                       |
                                       | MySQLi Direct Prepared Queries
                                       v
+-----------------------------------------------------------------------------+
|                         MYSQL / MARIADB DATABASE                            |
|                          (35 Practice Tables)                               |
+-----------------------------------------------------------------------------+
```

---

## 2. Monorepo Structure

The workspace is organized as a pnpm monorepo linking the frontend SPA package, the WordPress backend plugin, and the wiki documentation:

```
lawfirm/
├── .env.example                               # Environment configuration template
├── docker-compose.yml                         # 4-container development orchestration
├── package.json                               # Monorepo root scripts (dev, build)
├── pnpm-workspace.yaml                        # Workspace membership definition
├── README.md                                  # Repository overview and quickstart
├── PROJECT.md                                 # Technical tracking and feature matrix
├── TEST_INFRA.md                              # Automated test infrastructure guide
├── TEST_READY.md                              # Validation checklist and test results
│
├── apps/
│   └── lawfirm/                               # Client SPA package (diego-lawfirm)
│       ├── app/                               # Application source code
│       │   ├── css/                           # Stylesheets and custom skins
│       │   ├── img/                           # Logos, avatars, and UI graphics
│       │   ├── js/                            # AngularJS controllers, services, app.js
│       │   │   ├── controllers/               # 35 feature controllers
│       │   │   │   ├── configuracoes/         # System settings controllers
│       │   │   │   └── relatorios/            # Reporting and audit controllers
│       │   │   ├── dictionaries/              # 4-locale translation catalogs
│       │   │   ├── i18n.js                    # Zero-reload i18n engine
│       │   │   └── services.js                # Shared message & loading services
│       │   ├── lib/                           # Vendor libraries (Angular, jQuery, Bootstrap)
│       │   ├── view/                          # 45 HTML view templates & partials
│       │   └── index.html                     # Main application shell
│       ├── scripts/                           # Tooling CLI scripts (audit, test, generate, build)
│       ├── package.json                       # Sub-app dependencies & build scripts
│       └── vite.config.js                     # Vite build and HMR configuration
│
├── plugins/
│   └── xophz-compass-diego-lawfirm/           # WordPress & YouMeOS backend plugin
│       ├── admin/
│       │   └── class-xophz-compass-diego-lawfirm-admin.php    # WP admin menu & settings
│       ├── includes/
│       │   ├── class-diego-lawfirm-api.php    # REST API routes & nonce bypass
│       │   ├── class-diego-lawfirm-connectors.php # WP Connectors API integration
│       │   ├── class-diego-lawfirm-core.php   # Tenancy enforcement & DB connection
│       │   ├── class-diego-lawfirm-db.php     # 35 database tables & seed data
│       │   └── class-diego-lawfirm-rpc.php    # RPC action controller & dispatcher
│       ├── public/
│       │   ├── class-xophz-compass-diego-lawfirm-public.php  # Public router & Dev proxy
│       │   └── dist/                          # Production compiled client bundle
│       ├── xophz-compass-diego-lawfirm.php    # Main plugin entrypoint & Spark hooks
│       └── package.json                       # Plugin package manifest
│
└── docs/                                      # my-lawfirm.wiki documentation library
```

---

## 3. Core Subsystems

### 3.1 Frontend Client Engine (`apps/lawfirm`)
* **Framework**: AngularJS 1.2+ running with native HTML5 routing and dynamic views.
* **Component Model**: Controller-as-view architecture supported by `$routeProvider`.
* **State Management**: Root scope state sharing (`$rootScope.userSession`, `$rootScope.currentEmpresa`) backed by browser `localStorage`.
* **Internationalization**: Pure semantic dictionary catalog (`UPPER_SNAKE_CASE`) with 4-locale runtime switching without browser reload.

### 3.2 Backend REST & RPC Gateway (`plugins/xophz-compass-diego-lawfirm`)
* **REST Endpoints**: Registered under `/wp-json/my-lawfirm/v1` with legacy compatibility on `/wp-json/diego-lawfirm/v1`.
* **RPC Dispatcher**: Centralized JSON-RPC processor (`/rpc`) handling authenticated transactions across 10 functional domains.
* **File Gateway**: Multipart document uploader (`/upload`) and secure streamed file downloader (`/download`) with company-level isolation.
* **Connectors Engine**: Seamless integration with WordPress Connectors API for sensitive credentials (Google Drive, AdvFinder, Webhooks).

### 3.3 Relational Database Layer (`includes/class-diego-lawfirm-db.php`)
* **Database Driver**: Direct MySQLi bridge connecting through WordPress database handles (`$wpdb->dbh`).
* **Table Count**: 35 specialized practice tables.
* **Multi-Tenancy**: Tenant isolation enforced by mandatory `idEmpresa` column filtering on all queries.

---

## 4. Multi-Tenancy Architecture

The platform operates on a **Shared-Database, Shared-Schema Multi-Tenant** model:

```
+-----------------------------------------------------------------------------+
|                           TENANCY ARCHITECTURE                              |
+-----------------------------------------------------------------------------+
| Tenant A (Law Firm Alpha)     -> idEmpresa = 1 -> Isolated Records          |
| Tenant B (Law Firm Beta)      -> idEmpresa = 2 -> Isolated Records          |
| Tenant C (Corporate Practice) -> idEmpresa = 3 -> Isolated Records          |
+-----------------------------------------------------------------------------+
```

1. **Authentication Token Binding**:
   * When a user logs in via `logarUsuario`, the system issues a secure 64-character token and validates their company association (`empresa.status = 1`).
   * The active `idEmpresa` is stored in the user's session record in the `usuario` table.
2. **Mandatory Query Scoping**:
   * Every RPC handler in `class-diego-lawfirm-rpc.php` extracts the authenticated `idEmpresa` from the session token.
   * All `SELECT`, `INSERT`, `UPDATE`, and `DELETE` queries strictly append `AND idEmpresa = ?` parameter binding.
3. **File Storage Segregation**:
   * Uploaded documents are stored in the WordPress uploads directory under `wp-content/uploads/diego-lawfirm-uploads/`.
   * Stored metadata in the `documentotarefa` table explicitly records `idEmpresa` and ownership permissions.

---

## 5. Request Lifecycle & Authentication Flow

```
User Action in SPA (e.g. Save Client)
   |
   +---> $http.post('/wp-json/my-lawfirm/v1/rpc', { action: 'salvarCliente', token: '...', data: {...} })
            |
            v
   WordPress REST API Router (class-diego-lawfirm-api.php)
      | (Bypasses invalid cookie nonce check for standalone app session)
      v
   RPC Controller (class-diego-lawfirm-rpc.php)
      | 1. Extracts token and verifies validity against usuario table
      | 2. Checks token expiration (tokenExpiracao > NOW())
      | 3. Resolves userId, idEmpresa, and user role
      | 4. Dispatches to action handler: handleSalvarCliente()
      v
   Database Execution (class-diego-lawfirm-core.php)
      | 1. Prepares parameterized SQL query
      | 2. Binds parameters including idEmpresa
      | 3. Executes via MySQLi connection
      v
   JSON Response Envelope
      | Returns: { sucesso: true, id: 123 } or { erro: { msg: '...' } }
      v
   AngularJS Controller & View Update
```
