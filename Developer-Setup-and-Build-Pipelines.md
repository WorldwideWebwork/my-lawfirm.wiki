# Developer Setup & Build Pipelines

This guide covers local environment setup, container orchestration, build workflows, and automated testing utilities for the **My Lawfirm** repository.

---

## 1. Prerequisites

* **Node.js**: `v18.x` or `v20.x` LTS
* **pnpm**: `v9.x` or higher (`npm install -g pnpm`)
* **Docker & Docker Compose**: Docker Engine `v24+` with Compose `v2+`
* **PHP**: `8.1+` with `mysqli`, `curl`, and `json` extensions

---

## 2. Docker Compose Environment (`docker-compose.yml`)

The repository includes a 4-container development environment:

| Service | Container | Internal Port | Host Port | Purpose |
|---|---|---|---|---|
| `wordpress` | `w4-lawfirm-wp` | `80` | `80` | WordPress 6.x runtime with Apache & PHP 8.1 |
| `db` | `w4-lawfirm-db` | `3306` | `3306` | MariaDB 10.6 practice database |
| `node` | `w4-lawfirm-node` | `8090` | `8090` | Vite HMR frontend development server |
| `pma` | `w4-lawfirm-pma` | `80` | `8080` | phpMyAdmin web database manager |

### Starting the Environment
```bash
# 1. Copy environment variables
cp .env.example .env

# 2. Launch container stack
docker-compose up -d

# 3. View container logs
docker-compose logs -f
```

---

## 3. Monorepo Scripts (`package.json`)

All commands can be executed from the repository root:

| Command | Action | Description |
|---|---|---|
| `pnpm dev` | `pnpm --filter diego-lawfirm dev` | Starts Vite HMR dev server on port `8090` |
| `pnpm dev:lawfirm` | `pnpm --filter diego-lawfirm dev` | Alias for frontend dev mode |
| `pnpm build` | `pnpm --filter diego-lawfirm build` | Compiles production assets and syncs to `plugins/.../public/dist/` |
| `pnpm build:lawfirm`| `pnpm --filter diego-lawfirm build` | Alias for production build |

---

## 4. Frontend Build & Asset Sync Pipeline

The client compilation workflow is orchestrated by `vite.config.js` and `apps/lawfirm/scripts/build.js`:

```
apps/lawfirm/app/ (Source)
       |
       v
  Vite Compiler (vite build)
       |
       +---> Output: plugins/xophz-compass-diego-lawfirm/public/dist/
               ├── index.html
               ├── css/ (app.css, bootstrap.min.css, font-awesome.min.css)
               ├── js/ (app.js, i18n.js, services.js, controllers/, dictionaries/)
               ├── lib/ (angular.min.js, jquery.min.js, bootstrap.min.js)
               ├── img/
               └── view/ (45 HTML view templates & partials)
```

---

## 5. Automated Testing & Verification Suite

Located under `apps/lawfirm/scripts/`:

### 5.1 Run i18n Test Suite (152 Tests)
Verifies dictionary completeness, fallback chain, interpolation, pluralization, and DOM updates:
```bash
node apps/lawfirm/scripts/test-i18n.js
```

### 5.2 Run Translation Parity Audit
Scans all 45 HTML templates and 35 JS controllers for unmapped keys or parity gaps across all 4 locales:
```bash
node apps/lawfirm/scripts/i18n-audit.js
```

### 5.3 Scaffold a New Language
Generates a new locale dictionary with 100% key parity:
```bash
node apps/lawfirm/scripts/i18n-generate.js it_IT
```

---

## 6. Troubleshooting & Common Issues

* **404 on `/lawfirm` or `/my-lawfirm`**:
  * Navigate to **WordPress Admin > Settings > Permalinks** and click **Save Changes** to flush rewrite rules.
  * Alternatively, toggle the deployment mode in **Settings > Diego Lawfirm**.
* **Database Tables Missing**:
  * Open **Settings > Diego Lawfirm** in WP Admin and click **Verify & Install DB Tables**.
* **CORS or Cookie Nonce Errors**:
  * Ensure requests target `/wp-json/my-lawfirm/v1` which includes the automatic cookie nonce bypass for standalone browser sessions in `class-diego-lawfirm-api.php`.
