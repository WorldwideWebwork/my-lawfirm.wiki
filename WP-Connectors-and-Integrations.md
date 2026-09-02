# WP Connectors & Integrations

The **My Lawfirm** platform leverages the **WordPress Connectors API** (standardized in WP 7.0+ and the Xophz COMPASS Connectors Gateway) to manage third-party API credentials, OAuth tokens, and webhook secrets securely.

Implementation is encapsulated in [class-diego-lawfirm-connectors.php](file:///home/xopher/www/x/w4/lawfirm/plugins/xophz-compass-diego-lawfirm/includes/class-diego-lawfirm-connectors.php).

---

## 1. Registered Connectors Catalog

| Connector Key | Type | Description | Security Tier |
|---|---|---|---|
| `gdrive_client_id` | `oauth_client_id` | Google Cloud OAuth Client ID for Google Drive file storage integration | Restricted |
| `gdrive_client_secret`| `password` | Google Cloud OAuth Client Secret | Encrypted |
| `advfinder_api_key` | `api_key` | AdvFinder API key for Brazil OAB lawyer registry and court lawsuit lookups | Encrypted |
| `advfinder_api_url` | `url` | AdvFinder API gateway base endpoint | Public/Config |
| `email_api_key` | `api_key` | Transactional email delivery service API key (SendGrid/Mailgun/SES) | Encrypted |
| `webhook_secret` | `secret` | Shared secret token for authenticating billing and payment gateway callbacks | Encrypted |
| `plans_pricing_token`| `secret` | Token for syncing remote subscription pricing tiers and plan limits | Encrypted |

---

## 2. Multi-Tier Credential Resolution Hierarchy

To guarantee zero downtime and maximum compatibility across environments (Docker, production servers, local CLI), credential resolution follows a 3-tier fallback strategy:

```
[Request for Credential (e.g. gdrive_client_id)]
                     |
                     v
   Tier 1: Native WP Connectors API
   (wp_get_connector_credential() / WP_Connectors::get_instance())
                     | (If not found or Connectors not active)
                     v
   Tier 2: Environment Variables
   ($_ENV['DIEGO_LAWFIRM_GDRIVE_CLIENT_ID'] / getenv())
                     | (If not found)
                     v
   Tier 3: WordPress Options Table
   (get_option('xophz_compass_diego_lawfirm_gdrive_client_id'))
```

---

## 3. Third-Party Integration Details

### 3.1 Google Drive Cloud Storage
* **Purpose**: Synchronizes case documents, client folders, and contracts directly to Google Drive.
* **Flow**:
  1. The law firm links their Google Workspace account via the setup screen.
  2. The backend exchanges the OAuth authorization code for permanent refresh tokens.
  3. Client folders (`folderId` in `cliente`) and company folders (`folderId` in `empresa`) are automatically generated in Drive.

### 3.2 AdvFinder Court Lawsuit Lookup
* **Purpose**: Automates the search and batch importation of active court processes across Brazilian state and federal courts (TJSP, TRF, TST, etc.).
* **Flow**:
  1. The lawyer enters their OAB license number and state (e.g. `123456 / SP`).
  2. The RPC action `buscarProcessosAdvFinder` queries the AdvFinder API.
  3. The returned list of active court processes is presented to the user for 1-click batch import into the `processo` table.

### 3.3 Payment & Webhook Gateway
* **Purpose**: Receives real-time payment notifications for subscription renewals and client invoices.
* **Security**: All incoming webhook payloads are validated against `webhook_secret` using HMAC-SHA256 signature verification.

---

## 4. Configuration Interfaces

Credentials can be managed through two centralized administrator interfaces:

1. **WordPress Connectors Manager**: Accessible at `wp-admin/options-connectors.php`.
2. **COMPASS Connectors Gateway**: Accessible at `wp-admin/admin.php?page=xophz-compass#/compass/connectors`.
