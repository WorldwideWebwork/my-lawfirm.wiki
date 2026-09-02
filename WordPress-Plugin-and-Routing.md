# WordPress Plugin & Routing

The **My Lawfirm** backend plugin (`plugins/xophz-compass-diego-lawfirm`) provides seamless integration with WordPress, **Xophz COMPASS**, and **YouMeOS**, featuring a multi-mode frontend router, dev-server HMR proxy, and Spark manifest gateway.

---

## 1. Plugin Architecture

```
plugins/xophz-compass-diego-lawfirm/
├── xophz-compass-diego-lawfirm.php            # Main plugin bootstrap & spark filters
├── admin/
│   └── class-xophz-compass-diego-lawfirm-admin.php   # WP admin menus & settings page
├── includes/
│   ├── class-diego-lawfirm-api.php            # REST API endpoints controller
│   ├── class-diego-lawfirm-connectors.php     # WP Connectors API integration
│   ├── class-diego-lawfirm-core.php           # DB connection & token validation
│   ├── class-diego-lawfirm-db.php             # Database tables & schema migrations
│   └── class-diego-lawfirm-rpc.php            # RPC action dispatcher
└── public/
    ├── class-xophz-compass-diego-lawfirm-public.php  # Public router & shell renderer
    └── dist/                                  # Compiled production SPA assets
```

---

## 2. Deployment & Routing Modes

The plugin supports four distinct frontend delivery modes configurable via **Settings > Diego Lawfirm** in the WordPress admin panel:

| Mode | Option Value | Behavior |
|---|---|---|
| **Default Routes** | `routes_only` | Application is accessible at `/lawfirm` and `/my-lawfirm` without interfering with standard WordPress pages. |
| **Custom Slug** | `custom_slug` | Application mounts at a custom URL path (e.g. `/advocacia` or `/portal-juridico`). |
| **Homepage Takeover**| `homepage` | Overrides the site front page (`/`) to serve the Lawfirm SPA directly. |
| **Specific Page** | `specific_page` | Targets an existing WordPress Page ID (e.g. Page ID 42) and replaces its content with the SPA shell. |

### Rewrite Rule Engine (`public/class-xophz-compass-diego-lawfirm-public.php`)
When active, the plugin registers top-priority rewrite rules:
```php
add_rewrite_rule( '^lawfirm(/.*)?$', 'index.php?xophz_compass_diego_lawfirm=1', 'top' );
add_rewrite_rule( '^my-lawfirm(/.*)?$', 'index.php?xophz_compass_diego_lawfirm=1', 'top' );
```
Upon changing settings, rewrite rules are flushed automatically via `flush_rewrites_on_save()`.

---

## 3. Dev Server Proxy vs Production Mode

The shell renderer in `class-xophz-compass-diego-lawfirm-public.php` dynamically selects between local Vite HMR development and static production builds:

```
                          Incoming HTTP Request (/lawfirm)
                                         |
                                         v
                         template_redirect Action Handler
                                         |
                     +-------------------+-------------------+
                     |                                       |
             is_dev_mode() = true                    is_dev_mode() = false
                     |                                       |
                     v                                       v
         Fetch from Vite Dev Server               Load public/dist/index.html
          (http://node:8090/)                                |
                     |                                       |
          Rewrite asset URLs to //host:8090                  |
          Inject Vite @vite/client script                    |
                     |                                       |
                     +-------------------+-------------------+
                                         |
                                         v
                          Inject window.wpApiSettings Payload
                          (Root REST URL, Nonce, App Base, i18n)
                                         |
                                         v
                                Render HTML Shell
```

### Injected `window.wpApiSettings` Payload
```javascript
window.wpApiSettings = {
  root: "https://yoursite.com/wp-json/",
  nonce: "a1b2c3d4e5",
  pluginUrl: "https://yoursite.com/wp-content/plugins/xophz-compass-diego-lawfirm/",
  distUrl: "https://yoursite.com/wp-content/plugins/xophz-compass-diego-lawfirm/public/dist/",
  version: "26.9.2-565",
  userId: 1,
  appBase: "/lawfirm/",
  locale: "pt_BR",
  i18n: { ... }
};
```

---

## 4. Xophz COMPASS & YouMeOS Spark Integration

The plugin registers itself with the **COMPASS Bedrock Ecosystem** and **YouMeOS Spark Registry**:

```php
// Registration Hook in xophz-compass-diego-lawfirm.php
$register_spark_callback = function( $sparks ) {
    $spark_definition = array(
        'id'          => 'my-lawfirm',
        'title'       => 'My Lawfirm',
        'description' => 'Legal management, case tracking, and client portal',
        'icon'        => 'fal fa-balance-scale',
        'color'       => '#2563eb',
        'brandColor'  => '#2563eb',
        'url'         => '/lawfirm',
        'manifestUrl' => rest_url( 'my-lawfirm/v1/manifest' ),
        'category'    => 'productivity',
        'type'        => 'webspark',
        'status'      => 'pi',
        'weight'      => 110,
        'active'      => true,
        'version'     => XOPHZ_COMPASS_DIEGO_LAWFIRM_VERSION,
    );
    $sparks['my-lawfirm']    = $spark_definition;
    $sparks['diego-lawfirm'] = $spark_definition;
    return $sparks;
};
add_filter( 'xophz_register_sparks', $register_spark_callback );
add_filter( 'youmeos_register_sparks', $register_spark_callback );
```

* **Dynamic Portal Route**: The COMPASS main menu links directly to the sandboxed portal window at `admin.php?page=xophz-compass#/portal/my-lawfirm`.
