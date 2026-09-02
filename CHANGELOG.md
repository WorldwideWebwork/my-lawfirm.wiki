# Changelog

All notable changes to the **My Lawfirm** platform will be documented in this file.

---

## [26.9.2-565] (2026-09-02)

### Added
* **4-Locale Internationalization Engine**:
  * Integrated zero-reload multilingual switching for English (`en_US`), Portuguese (`pt_BR`), Spanish (`es_ES`), and French (`fr_FR`).
  * 1,051 semantic keys with 100% key parity across all 4 catalogs.
  * Added automated audit CLI (`i18n-audit.js`), generator CLI (`i18n-generate.js`), and 152 automated tests (`test-i18n.js`).
* **WP Connectors API Integration**:
  * Centralized credentials management via the native WordPress Connectors API for Google Drive OAuth, AdvFinder legal registry, and Webhook secrets.
* **Vite HMR Dev Server Proxy**:
  * Dynamic dev-server proxying supporting real-time Hot Module Replacement on port `8090` under active WordPress admin sessions.

### Changed
* **Route & Namespace Migration to `my-lawfirm`**:
  * Updated primary REST API namespace to `/wp-json/my-lawfirm/v1` (`/manifest`, `/status`, `/rpc`, `/upload`, `/download`) while preserving `/wp-json/diego-lawfirm/v1` aliases.
  * Updated COMPASS admin portal route to `admin.php?page=xophz-compass#/portal/my-lawfirm`.
  * Added frontend rewrite and template redirect support for `/my-lawfirm` alongside `/lawfirm`.
  * Updated client SPA API root in `apps/lawfirm/app/js/app.js` to dispatch to `my-lawfirm/v1`.

### Fixed
* **AngularJS Recursive Compile Crash**:
  * Resolved infinite compilation recursion bug when mounting templates with dynamic directive wrappers.
* **REST Cookie Invalid Nonce 403 Forbidden**:
  * Added authentication bypass filter on `rest_authentication_errors` for `my-lawfirm/v1` and `diego-lawfirm/v1` namespaces during standalone SPA sessions.

---

## [26.9.1] (2026-08-30)

### Added
* **Standalone WordPress Plugin Conversion**:
  * Packaged `apps/lawfirm` legal practice manager into the `xophz-compass-diego-lawfirm` WordPress plugin.
  * Created 35-table database management engine with automatic schema creation and preliminary data seeding.
  * Built JSON-RPC controller (`/rpc`) handling authentication, CRM, lawsuits, tasks, calendar, and finance.
* **YouMeOS & COMPASS Spark Registration**:
  * Integrated Spark registration hooks (`xophz_register_sparks`, `youmeos_register_sparks`) and structural manifest generator.
