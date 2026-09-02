# Internationalization & i18n Engine

The **My Lawfirm** platform features a zero-reload, multi-tier internationalization (i18n) engine implemented in [i18n.js](file:///home/xopher/www/x/w4/lawfirm/apps/lawfirm/app/js/i18n.js) and declarative dictionary catalogs under `apps/lawfirm/app/js/dictionaries/`.

---

## 1. Core Architectural Capabilities

* **Zero-Reload Dynamic Switching**: Switching languages instantly re-renders all DOM text, form placeholders, titles, aria labels, and select options across all open views without requiring a page refresh.
* **4-Locale Catalog with 100% Key Parity**:
  * 🇺🇸 **English** (`en_US`): 1,051 semantic keys (Base standard)
  * 🇧🇷 **Portuguese** (`pt_BR`): 1,051 semantic keys
  * 🇪🇸 **Spanish** (`es_ES`): 1,051 semantic keys
  * 🇫🇷 **French** (`fr_FR`): 1,051 semantic keys
* **Pure Semantic Keys**: 100% of hardcoded strings and legacy raw Portuguese text replaced with structured `UPPER_SNAKE_CASE` tokens.
* **Multi-Tier Fallback Hierarchy**:
  ```
  Active Locale -> WordPress wp.i18n -> en_US -> pt_BR -> Raw Key String
  ```
  * Prevents application crashes or blank UI elements if a key is omitted.
* **Pluralization & Parameter Interpolation**:
  * Resolves singular vs plural variants based on numeric count.
  * Replaces named tokens (`{name}`, `{count}`) and printf specifiers (`%s`, `%d`).

---

## 2. Translation Key Taxonomy

Keys follow a strict prefix naming convention:

| Prefix | Domain / Purpose | Example |
|---|---|---|
| `APP_` | Application title and meta information | `APP_NAME`, `APP_SUBTITLE` |
| `NAV_` | Navigation links and menu titles | `NAV_CLIENTS`, `NAV_LAWSUITS`, `NAV_AGENDA` |
| `BTN_` | Interactive buttons and actions | `BTN_SAVE`, `BTN_CANCEL`, `BTN_DELETE`, `BTN_NEW` |
| `LABEL_` | Form labels and table header columns | `LABEL_NAME`, `LABEL_EMAIL`, `LABEL_CPF_CNPJ` |
| `INPUT_` | Input placeholder prompts | `INPUT_SEARCH_PLACEHOLDER`, `INPUT_TYPE_PASSWORD` |
| `DASHBOARD_` | Executive metric cards and lists | `DASHBOARD_CARD_ACTIVE_CLIENTS`, `DASHBOARD_CARD_CASES` |
| `CLIENT_` | Client CRM fields and messages | `CLIENT_TITLE_NEW`, `CLIENT_MODAL_CONFIRM_DELETE` |
| `CASE_` | Lawsuit and court process tracking | `CASE_TITLE_EDIT`, `CASE_FIELD_CNJ_NUMBER` |
| `TASK_` | Task deadlines and comments | `TASK_PRIORITY_URGENT`, `TASK_COMMENT_SAVED` |
| `FINANCE_` | Accounts payable and receivable | `FINANCE_RECEIVABLE_TITLE`, `FINANCE_STATUS_PAID` |
| `CONFIG_` | Master settings and admin panels | `CONFIG_PAYMENT_METHODS`, `CONFIG_PROCESS_TYPES` |
| `ALERT_` | Warning alerts and validation feedback | `ALERT_REQUIRED_FIELDS`, `ALERT_INVALID_CPF` |
| `SUCCESS_` | Success toast notifications | `SUCCESS_SAVED`, `SUCCESS_DELETED` |
| `ERROR_` | Error and failure messages | `ERROR_SERVER_FAILURE`, `ERROR_UNAUTHORIZED` |
| `MONTHS_` | Calendar month translations | `MONTHS_JANUARY`, `MONTHS_FEBRUARY` |

---

## 3. AngularJS Directives & Filters

### 3.1 Directives

* **`i18n` (Text Content)**:
  ```html
  <button class="btn btn-primary" i18n="BTN_SAVE">Save</button>
  ```
* **`i18n-placeholder` (Input Placeholders)**:
  ```html
  <input type="text" i18n-placeholder="INPUT_SEARCH_PLACEHOLDER" />
  ```
* **`i18n-title` (Tooltips & Titles)**:
  ```html
  <a href="#/editar" i18n-title="BTN_EDIT">...</a>
  ```
* **`i18n-aria-label` (Accessibility)**:
  ```html
  <button i18n-aria-label="BTN_CLOSE" class="close">&times;</button>
  ```
* **`i18n-switcher` (Header Language Dropdown)**:
  ```html
  <div i18n-switcher></div>
  ```

### 3.2 Filters

* **Standard Translation (`| __`)**:
  ```html
  <h2>{{ 'CLIENT_TITLE_NEW' | __ }}</h2>
  ```
* **Pluralization (`| _n:pluralKey:count`)**:
  ```html
  <span>{{ 'TASK_COUNT_SINGULAR' | _n:'TASK_COUNT_PLURAL':taskCount }}</span>
  ```
* **Contextual Translation (`| _x:context`)**:
  ```html
  <span>{{ 'BTN_POST' | _x:'verb' }}</span>
  ```

---

## 4. JavaScript Controller Usage

The global `I18n` object and helper functions are accessible throughout all controllers and services:

```javascript
// Basic translation
MyMessage.success(__('SUCCESS_SAVED'));

// Dynamic interpolation
var message = I18n.format(__('ALERT_DELETE_CLIENT_CONFIRM'), { name: client.nome });
MyMessage.confirm(message, function() {
    // Delete action
});

// Programmatic language switching
I18n.setLocale('es_ES');
```

---

## 5. Developer & Audit CLI Suite (`apps/lawfirm/scripts/`)

### 5.1 Automated Audit Scanner (`i18n-audit.js`)
Scans all 45 HTML templates and 35 JS controllers against the active dictionary catalogs. Verifies 100% key parity across all 4 locales and flags missing or unmapped keys.

```bash
node apps/lawfirm/scripts/i18n-audit.js
```

### 5.2 Locale Scaffolding Generator (`i18n-generate.js`)
Automatically generates a new language dictionary catalog with 100% key parity from the base `en_US` dictionary:

```bash
node apps/lawfirm/scripts/i18n-generate.js de_DE
```

### 5.3 Automated Test Runner (`test-i18n.js`)
Executes 152 unit and integration tests verifying fallback resolution, interpolation, pluralization, and DOM updates:

```bash
node apps/lawfirm/scripts/test-i18n.js
```
