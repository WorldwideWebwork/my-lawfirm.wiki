# My Lawfirm Platform Wiki

Welcome to the **My Lawfirm** (`my-lawfirm` / `xophz-compass-diego-lawfirm`) technical documentation library and knowledge base.

My Lawfirm is an enterprise legal practice management, case lifecycle tracking, client relationship CRM, financial administration, and document orchestration system. It is packaged as both a standalone web application and a WordPress plugin integrated with the **Xophz COMPASS** and **YouMeOS** Spark ecosystems.

---

## 📚 Documentation Index

| Section | Document | Description |
|---|---|---|
| **Overview** | [Architecture & System Overview](Architecture-and-System-Overview.md) | Monorepo layout, Docker topology, system components, and tenancy model |
| **Database** | [Database Schema Reference](Database-Schema-Reference.md) | Complete schema dictionary for 35 database tables, constraints, and seeds |
| **API & Protocol** | [REST API & RPC Specification](REST-API-and-RPC-Specification.md) | Endpoint catalog, RPC dispatcher actions, request/response schemas |
| **Frontend** | [Frontend SPA Architecture](Frontend-SPA-Architecture.md) | Client application structure, routing matrix, 35 controllers, and UI views |
| **i18n Engine** | [Internationalization & i18n Engine](Internationalization-and-i18n-Engine.md) | Zero-reload 4-locale runtime engine, semantic keys, directives, CLI tools |
| **WordPress Plugin** | [WordPress Plugin & Routing](WordPress-Plugin-and-Routing.md) | Plugin architecture, deployment modes, rewrite rules, Spark manifests |
| **Integrations** | [WP Connectors & Integrations](WP-Connectors-and-Integrations.md) | WP Connectors API, Google Drive OAuth, AdvFinder OAB registry, Webhooks |
| **Developer Guide** | [Developer Setup & Build Pipelines](Developer-Setup-and-Build-Pipelines.md) | Local environment, Vite dev proxy, pnpm monorepo commands, Docker setup |
| **Security** | [Security & Multi-Tenancy](Security-and-Multi-Tenancy.md) | Multi-tenant company scoping, token auth, SQL preparation, RBAC |
| **Releases** | [i18n Release Summary](I18N_RELEASE_SUMMARY.md) | Audit results and verification summary for 4-locale i18n release |
| **History** | [Changelog](CHANGELOG.md) | Chronological release and modification history |

---

## ⚡ Quick Architecture Summary

* **Frontend SPA (`apps/lawfirm`)**:
  * AngularJS 1.2 responsive single-page application with modular routing.
  * 4-language zero-reload localization engine (English, Portuguese, Spanish, French).
  * Real-time case tracking, calendar agenda, accounts payable/receivable, court process importer.
* **Backend Gateway & Plugin (`plugins/xophz-compass-diego-lawfirm`)**:
  * WordPress REST API controller registered under `/wp-json/my-lawfirm/v1` (with `diego-lawfirm/v1` alias).
  * High-performance single-endpoint RPC action dispatcher handling 60+ business operations.
  * Direct MySQLi bridge for high-speed multi-tenant operations.
  * Flexible URL router (`/lawfirm`, `/my-lawfirm`, custom slug, homepage takeover, specific WP page).
  * Native YouMeOS Spark registration with structural UI manifest generator.
* **Integrations & Infrastructure**:
  * WordPress Connectors API integration for secure OAuth and credential storage.
  * Multi-container Docker Compose environment (WordPress, MySQL, Node, phpMyAdmin).
