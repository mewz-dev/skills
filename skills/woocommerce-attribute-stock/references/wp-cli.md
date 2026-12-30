# WP-CLI Commands

> Inspect, create, update, adjust, match-test, import/export, and sync WooCommerce Attribute Stock from the command line with wp attribute-stock.

Attribute Stock registers a native **`wp attribute-stock`** WP-CLI command suite so developers, operations scripts, cron jobs, and AI coding agents can manage shared inventory directly over SSH or in local environments — without needing WooCommerce REST API keys.

All stock quantity changes made via `wp attribute-stock` are automatically recorded in **Stock History** with the `cli` (`WP-CLI`) source and trigger standard low-stock/out-of-stock notifications and Multisite fan-out when applicable.

---

## Edition availability (Lite vs. Pro)

| Command / Capability | Lite | Pro |
| --- | :---: | :---: |
| `list`, `get`, `create`, `update`, `adjust`, `delete` | Included | Included |
| `match` (rules, filters, multipliers, components & deduction preview) | Included | Included + storefront limits & holds |
| `history`, `export`, `import` (including `--dry-run`), `status` | Included | Included |
| Pro item flags (`--backorders`, `--internal`, `--product-sku`, `--product-image`) | — | Included |
| `holds list`, `holds release`, `holds prune` | — | Included |
| `sync` (synchronous catalog visibility & lookup table sync) | — | Included |

Passing a Pro-only flag (`--internal`, `--backorders`, `--product-sku`, `--product-image`) on Attribute Stock Lite exits with a clear error instead of silently ignoring the option.

---

## Listing & inspecting stock items

### List stock items

```bash
wp attribute-stock list [options]
```

| Option | Default | Description |
| --- | --- | --- |
| `--status=<status>` | `any` | Comma-separated post statuses (`any`, `publish`, `draft`, `pending`, `private`, `trash`). |
| `--enabled=<bool>` | — | Filter by enabled (`true` = `publish`) or disabled (`false` = `draft`). Overrides `--status`. |
| `--sku=<sku>` | — | Filter by exact SKU. |
| `--search=<term>` | — | Case-insensitive substring search across title and SKU. |
| `--tag=<tag>` | — | Filter by `product_tag` slug or term ID. |
| `--low-stock` | — | Only show items at or below their low stock threshold. |
| `--out-of-stock` | — | Only show items at or below WooCommerce's out-of-stock threshold. |
| `--internal=<bool>` | — | *(Pro only)* Filter internal-only stock items (`true` or `false`). |
| `--orderby=<field>` | `title` | Sort by `id`, `title`, `sku`, `quantity`, `date`, or `modified`. |
| `--order=<dir>` | `asc` | Sort direction: `asc` or `desc`. |
| `--limit=<n>` / `--page=<n>` | all / `1` | Paginate results. |
| `--fields=<fields>` | varies | Comma-separated fields to output (e.g. `id,title,sku,quantity,reserved,available`). |
| `--format=<format>` | `table` | Output format: `table`, `json`, `csv`, `yaml`, `ids`, or `count`. |

```bash
# List all out-of-stock items as JSON
wp attribute-stock list --out-of-stock --format=json

# Show lowest-quantity pools including active checkout holds (Pro)
wp attribute-stock list --orderby=quantity --order=asc --fields=id,title,sku,quantity,reserved,available
```

### Get a single stock item

```bash
wp attribute-stock get <id-or-sku> [--field=<field>] [--fields=<fields>] [--format=table|json|csv|yaml]
```

Accepts either a numeric post ID or an exact SKU. In `json` and `yaml` formats, `match_rules`, `filters`, `components`, and `tags` are emitted as structured JSON matching the `/wc/v3/attribute-stock` REST API schema.

```bash
# Inspect full details by SKU
wp attribute-stock get BLK-TEE-L --format=json

# Read a single field for shell scripts
wp attribute-stock get BLK-TEE-L --field=quantity
```

---

## Creating, updating, adjusting & deleting

### Create a stock item

```bash
wp attribute-stock create --title=<title> [options]
```

| Option | Description |
| --- | --- |
| `--title=<title>` | *(Required)* Stock item title. |
| `--sku=<sku>` | Stock item SKU. |
| `--quantity=<number>` | Initial stock quantity (supports decimals like `12.5`). |
| `--low-stock=<number>` | Per-item low stock threshold (blank inherits WooCommerce default). |
| `--enabled=<bool>` | `true` (default, `publish`) or `false` (`draft`). |
| `--status=<status>` | Explicit post status (`publish`, `draft`, `pending`, `private`). Overrides `--enabled`. |
| `--multiplex=<bool>` | Allow multiple rules on this item to match and sum multipliers. |
| `--lock-multipliers=<bool>` | Ignore product/variation multipliers for this stock item. |
| `--image-id=<id>` | WordPress media attachment ID. |
| `--notes=<text>` | Internal notes. |
| `--tags=<tags>` | Comma-separated `product_tag` names or IDs. |
| `--match-rules=<rules>` | Match rules as a REST JSON array (`[{"multiplier":"","conditions":{"1":[14]}}]`) or CSV DSL (`color: black, size: large`). |
| `--filters=<filters>` | Scope filters as a REST JSON object (`{"categories":[12]}`) or CSV DSL (`categories: apparel`). |
| `--components=<components>` | Child components as JSON (`{"child":{"12":2}}` or `{"12":2}`) or CSV DSL (`JAR-RAW, WAX-SOY (0.25)`). |
| `--backorders=<mode>` | *(Pro only)* Per-item backorder mode: `""`, `no`, `notify`, or `yes`. |
| `--internal=<bool>` | *(Pro only)* Track internally without limiting storefront availability. |
| `--product-sku=<bool>` | *(Pro only)* Inherit stock SKU on matched products/variations. |
| `--product-image=<bool>` | *(Pro only)* Inherit stock image on matched products/variations. |
| `--porcelain` | Output only the new stock item ID. |

```bash
# Create a shared blank shirt pool with human-readable match rule DSL
wp attribute-stock create \
  --title="Black Tee — Large" \
  --sku=BLK-TEE-L \
  --quantity=50 \
  --match-rules="color: black, size: large"

# Create an internal mailer box pool (Pro) and capture its ID
BOX_ID=$(wp attribute-stock create \
  --title="Mailer Box" \
  --sku=PKG-BOX \
  --quantity=500 \
  --internal=true \
  --lock-multipliers=true \
  --porcelain)
```

### Update a stock item

```bash
wp attribute-stock update <id-or-sku> [options]
```

Accepts all the same optional flags as `create`. Only fields explicitly passed are modified. Pass an empty string (`""`), `[]`, or `{}` to clear `match_rules`, `filters`, `components`, `tags`, `sku`, `low_stock`, or `notes`.

```bash
# Update quantity and enable backorders with notification (Pro)
wp attribute-stock update BLK-TEE-L --quantity=120 --low-stock=10 --backorders=notify

# Disable a stock item without deleting it
wp attribute-stock update BLK-TEE-L --enabled=false
```

### Relatively adjust quantity

```bash
wp attribute-stock adjust <id-or-sku> [<delta>] [--delta=<amount>] [--note=<text>] [--porcelain]
```

Adds or subtracts an exact decimal amount without floating-point drift, logs a `cli` entry in Stock History (storing `--note` in metadata), and triggers low/out-of-stock notifications when stock decreases.

> **Passing negative adjustments:**
Use `--delta=-2.5` or place `--` before a negative positional argument (`wp attribute-stock adjust 42 -- -2.5`) so WP-CLI does not interpret `-2.5` as a flag.

```bash
# Receive a warehouse delivery
wp attribute-stock adjust BLK-TEE-L +25 --note="PO-2041 delivery"

# Write off 2.5 kg of damaged raw stock
wp attribute-stock adjust COFFEE-RAW --delta=-2.5 --note="Damaged bag"
```

### Delete (move to Trash)

```bash
wp attribute-stock delete <id-or-sku>...
```

Moves stock items to **Trash** so changes remain reversible.

```bash
# Safe reversible trash
wp attribute-stock delete 42
```

---

## Testing match rules & component deductions

```bash
wp attribute-stock match <product-id-or-sku> [--attr=<pairs>] [--qty=<number>] [--variations] [--fields=<fields>] [--format=table|json|csv|yaml]
```

Evaluates match rules, filters, stop rules (`-1`), multipliers, and nested components against a WooCommerce product or variation. In Pro, also reports active checkout holds (`reserved`), `available`, and the effective storefront `limit_qty`.

```bash
# Check which pools match a product by ID or SKU
wp attribute-stock match PROD-BLK-TEE

# Test an "Any" variation combination and simulate buying 4 units (including component fallback)
wp attribute-stock match 108 --attr="color=black,size=large" --qty=4

# Audit every variation of a variable product as JSON
wp attribute-stock match 100 --variations --format=json
```

---

## Stock History audit log

```bash
wp attribute-stock history [<id-or-sku>] [--source=<sources>] [--object-type=<type>] [--object-id=<id>] [--after=<date>] [--before=<date>] [--orderby=<field>] [--order=asc|desc] [--limit=<n>] [--page=<n>] [--format=table|json|csv|yaml|count]
```

Queries the `wcas_stock_history` audit table (available in both Lite and Pro).

```bash
# Latest 20 stock changes across the store
wp attribute-stock history

# Audit every stock movement caused by order #1234
wp attribute-stock history --object-type=order --object-id=1234 --format=json

# Review recent WP-CLI and REST API changes for one SKU
wp attribute-stock history BLK-TEE-L --source=cli,rest_api --limit=50
```

---

## CSV Export & Import

### Export to CSV

```bash
wp attribute-stock export [<file>] [--status=<status>] [--enabled=<bool>] [--ids=<ids>] [--fields=<fields>]
```

Writes the exact same UTF-8 CSV format as **Products → Attribute Stock → Export** (omit `<file>` or pass `-` to stream to stdout).

```bash
# Take a full backup CSV before restructuring rules
wp attribute-stock export attribute-stock-backup.csv

# Stream title, SKU, and quantity to stdout
wp attribute-stock export --fields=title,sku,quantity
```

### Import from CSV

```bash
wp attribute-stock import <file> [--dry-run] [--format=text|json]
```

Uses the exact same importer as WordPress Admin (supporting partial updates, `add_quantity`, human-readable or JSON `match_rules`/`filters`, `components`, and `-` for stdin). Pass `--dry-run` to preview added, updated, and skipped rows before writing to the database.

```bash
# Preview an import safely first
wp attribute-stock import restock.csv --dry-run

# Apply import and emit machine-readable JSON summary
wp attribute-stock import restock.csv --format=json
```

---

## Diagnostics & system status

```bash
wp attribute-stock status [--format=table|json|csv|yaml]
```

Outputs the same diagnostics as **WooCommerce → Status → Attribute Stock**: edition and version, database tables, global settings, item/rule/component/hold/history counts, active broad zero-stock warnings (Pro), Multisite status, and cron/background task health.

---

## Pending checkout holds (Pro) (v3)

Manage temporary pending-order stock holds in `wcas_reserved_stock` (and `wcas_network_reserved_stock` on Multisite):

```bash
# List active holds (or pass --expired / --all / --network / --stock=<id-or-sku> / --order=<id>)
wp attribute-stock holds list
wp attribute-stock holds list --stock=BLK-TEE-L --format=json

# Immediately release holds for a stuck pending order
wp attribute-stock holds release 1234

# Prune expired hold rows on demand
wp attribute-stock holds prune
```

---

## Catalog visibility sync (Pro) (v3)

```bash
wp attribute-stock sync [--all] [--products=<ids>] [--stock=<ids-or-skus>] [--format=text|json]
```

Synchronously updates WooCommerce `product_visibility` (`outofstock` term) and `wc_product_meta_lookup` from current Attribute Stock availability without waiting for background tasks.

```bash
# Re-sync catalog out-of-stock visibility for all products
wp attribute-stock sync --all

# Re-sync only products matched by specific stock pools
wp attribute-stock sync --stock=BLK-TEE-L,WHT-TEE-L
```

## Related developer docs

- [REST API & Webhooks](https://attributestock.com/docs/developers/rest-api) — Manage shared stock over HTTP via /wc/v3/attribute-stock, /wc/v3/products ERP mode, and WooCommerce webhooks.
- [AI Agent Skill](https://attributestock.com/docs/developers/agent-skill) — Install the official woocommerce-attribute-stock agent skill for Antigravity/Gemini, Codex/ChatGPT, Claude Code/Desktop, Grok Build, Hermes, and more.
- [Hooks Reference](https://attributestock.com/docs/developers/hooks) — Browse curated PHP actions and filters for stock lifecycle events, matching, multipliers, and Multisite.
