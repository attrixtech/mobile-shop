# thrumble.mobile-shop — Complete Feature Guide

**Product:** `thrumble.mobile-shop`  
**Brand:** **Thrumble**  
**Category:** Multi-Tenant Mobile Shop Management, POS, IMEI Tracking & Repair Center ERP  
**Target Market:** Indian Mobile Phone Retailers, Multi-Brand Smartphone Dealers, Repair & Service Centers, and Multi-Branch Electronics Businesses  

---

## 1. Executive Overview

**thrumble.mobile-shop** is a multi-tenant, high-density retail ERP and Point of Sale (POS) platform under the **Thrumble** banner, purpose-built for Indian mobile phone dealerships, multi-brand smartphone and accessory retailers, buyback/exchange desks, and mobile repair service centers.

Unlike generic billing software, **thrumble.mobile-shop** tracks individual devices by **15-digit Primary & Secondary IMEI and Serial Number** from distributor Goods Receipt Note (GRN) through inter-branch transfers, POS checkout, customer warranty registration, sales returns, and repair job cards—while generating Indian GST-compliant invoices (`CGST`, `SGST`, `IGST`, HSN/SAC) and balanced double-entry accounting journal entries automatically.

### Ideal Target Businesses in India
- Single-store and multi-branch mobile retail showrooms
- Multi-brand smartphone & accessories dealerships (Apple, Samsung, OnePlus, Xiaomi, Vivo, Realme, Nothing, Google Pixel, etc.)
- Mobile repair & chip-level service centers requiring job-card intake, spare-part consumption tracking, and printable tickets
- Used/refurbished phone & trade-in exchange counters
- Retail + B2B/wholesale mobile & accessories dealers requiring GSTIN invoicing and GSTR-1 HSN summaries

### Core Value Proposition
- **End-to-End Serialized IMEI Traceability:** Prevents duplicate IMEI entry and double-selling; records an immutable `imei_movements` audit log across purchases, transfers, sales, returns, and manual status updates.
- **Rapid Barcode/IMEI POS Counter:** Live product/IMEI/barcode search, split/multi-mode payments (Cash, UPI, Card, Split), direct trade-in voucher deduction, 80mm thermal receipt auto-print, and A4 GST Tax Invoice.
- **Indian GST & Double-Entry Finance:** Automatic intra-state (`CGST` + `SGST`) vs. inter-state (`IGST`) tax split by state code, GSTR-1 Table 12 HSN summary, Indian Chart of Accounts, strictly balanced (`Debit == Credit`) journal posting, and shift cash drawer reconciliation.
- **Integrated Repair & Trade-In Desks:** Dedicated 11-stage repair job pipeline with parts inventory deduction and printable job cards, plus a diagnostic buyback grading workflow (`A_flawless`, `B_good`, `C_fair`, `defective`) feeding a separate `used_devices` inventory.
- **Public Storefront with WhatsApp Lead Capture:** Out-of-the-box online product catalog (`/shop` and `/store`) with brand/category filters, variant pricing display, and pre-filled WhatsApp inquiry links.

### Codebase Metrics Summary

| Metric | Verified Count / Value |
|---|---|
| **Functional Modules** | 14 core operational & platform modules (Auth/Tenancy, Dashboard, Catalog & Variants, IMEI Registry, Purchases & Suppliers, Inventory & Transfers, POS & Sales/Returns, Mobile Exchange & Used Devices, Repair Center, Warranty Lookup, Expenses & Accounting/Cash Register, Customer CRM, Reports & GSTR-1, Public Storefront & SaaS Super Admin) |
| **Eloquent Models** | 43 models in `app/Models/` |
| **Database Migrations** | 11 migration files (25+ relational tables) |
| **Controllers** | 19 HTTP controllers in `app/Http/Controllers/` |
| **Domain Services** | 5 service classes (`SaleService`, `PurchaseService`, `InventoryService`, `AccountingService`, `GstService`) |
| **Web Routes** | 92 routes in `routes/web.php` (+ `/up` health route; 5 default resource routes have no controller method — see Section 9) |
| **Defined User Roles** | 8 role identifiers (`super_admin`, `business_owner`, `store_manager`, `cashier`, `sales_executive`, `inventory_manager`, `accountant`, `repair_technician`) |
| **Tech Stack** | PHP `^8.3`, Laravel Framework `^13.17`, Laravel Sanctum `^4.5`, Tailwind CSS `^4.0`, Alpine.js `^3.17.5`, Chart.js `^4.6.1`, Vite `^8.0` |

---

## 2. Technology Stack & Architecture

All stack details below are verified directly from `composer.json`, `package.json`, `bootstrap/app.php`, `.env.example`, and `resources/`:

### Backend & Runtime
- **Language & Framework:** PHP `^8.3` with **Laravel Framework `^13.17`** (`laravel/tinker ^3.0`)
- **API / Token Package:** `laravel/sanctum ^4.5` (`User` model includes `Laravel\Sanctum\HasApiTokens`, migration `create_personal_access_tokens_table` is present; see Section 8 & Section 9 for endpoint coverage)
- **Dev & Quality Tooling:** `phpunit/phpunit ^12.5.12`, `mockery/mockery ^1.6`, `laravel/pint ^1.27`, `laravel/pail ^1.2.5`, `laravel/pao ^1.0.6`, `nunomaduro/collision ^8.6`, `fakerphp/faker ^1.23`
- **Service Layer Architecture:** Core transactional workflows are encapsulated in `app/Services/`:
  - `SaleService` — atomic DB transactions for POS checkout, IMEI verification, GST calculation, stock deduction, loyalty accrual, exchange settlement, and accounting journal posting
  - `PurchaseService` — atomic DB transactions for supplier purchases/GRN, IMEI registration, GST input calculation, supplier payable balances, and journal posting
  - `InventoryService` — stock balance adjustments (with negative-stock prevention), IMEI uniqueness enforcement, and inter-branch stock + IMEI transfers
  - `AccountingService` — automatic Chart of Accounts provisioning (`getOrCreateAccounts()`), strict debit/credit balance enforcement (`postJournalEntry()`), and sale revenue/tax posting
  - `GstService` — static GST tax calculator (`calculate()`) determining intra-state vs. inter-state supply

### Frontend & UI
- **Templating:** Server-rendered **Laravel Blade** views (`resources/views/`) with a compact, high-density slate/indigo administrative layout (`layouts/app.blade.php`) and public storefront templates (`storefront/`)
- **Styling:** **Tailwind CSS v4** (`@tailwindcss/vite ^4.0.0`, `tailwindcss ^4.0.0`) compiled via **Vite `^8.0.0`** and `laravel-vite-plugin ^3.1`
- **Interactivity:** **Alpine.js `^3.17.5`** (`window.Alpine`) for interactive POS cart & scanner handling, dynamic purchase line items, branch transfer modals, product variant rows, cash register modals, and 1-click login demo fill
- **Data Visualization:** **Chart.js `^4.6.1`** (`chart.js/auto` bound to `window.Chart`) rendering the 7-day sales trend line chart and brand sales doughnut chart on the main dashboard
- **Typography:** Google Fonts (`Inter` for ERP UI; `Plus Jakarta Sans` + `Inter` for storefront)
- **Printing:** Browser-native print stylesheets (`@media print` / `window.print()`) for 80mm thermal POS receipts, A4 GST Tax Invoices, and A4 Repair Job Cards. *Note: No server-side PDF generator (e.g., DomPDF/Snappy) or Excel/CSV package (e.g., Maatwebsite Excel) is installed in `composer.json`.*

### Multi-Tenancy & Data Isolation
- **Shared-Database Tenancy (`tenant_id`):** Implemented via `App\Traits\BelongsToTenant` and `App\Http\Middleware\TenantMiddleware` (registered globally on the `web` middleware group in `bootstrap/app.php`).
- **Automatic Scoping:** `BelongsToTenant` automatically sets `tenant_id` on model creation and applies a `tenant` global Eloquent scope using `session('active_tenant_id', $user->tenant_id)` (bypassed for `super_admin` when no `active_tenant_id` is in session).
- **Branch Context:** `TenantMiddleware` initializes `session('active_branch_id')` from `auth()->user()->branch_id` or falls back to the tenant's `is_main = true` branch.

### Database, Session & Queue Setup (`.env.example`)
- Default development `.env.example` configures `DB_CONNECTION=sqlite`, `SESSION_DRIVER=database`, `QUEUE_CONNECTION=database`, `CACHE_STORE=database`, and `MAIL_MAILER=log`.
- Migrations use standard Laravel Schema Builder compatible with MySQL/MariaDB and SQLite with foreign key constraints and composite unique indexes per `tenant_id`.

---

## 3. User Roles & Access Control

### Authentication & Session Portal
- **Guard:** Standard Laravel `web` session authentication (`Auth::attempt()` with optional `remember` token and session regeneration in `AuthController`).
- **Login & Redirects:**
  - `GET /` redirects authenticated users to `/dashboard` and guests to the public storefront (`/shop`).
  - `GET /login` provides the sign-in screen (`resources/views/auth/login.blade.php`) with 1-click demo credential buttons for 5 seeded personas (`owner@thrumble.com`, `manager@thrumble.com`, `sales@thrumble.com`, `tech@thrumble.com`, `superadmin@thrumble.com`).
  - `super_admin` users without a `tenant_id` are redirected to `superadmin.dashboard` upon login; tenant users are redirected to `dashboard`.

### Roles Defined in Codebase
Verified across `database/migrations/0001_01_01_000000_create_core_platform_tables.php`, `app/Models/User.php`, `app/Http/Controllers/SettingController.php`, and `database/seeders/DatabaseSeeder.php`:

| Role Slug | Scope | Verified Capabilities / Usage in Code |
|---|---|---|
| `super_admin` | Platform | Redirected to `/superadmin` on login; bypasses `BelongsToTenant` global scope when no `active_tenant_id` is set; `isSuperAdmin()`, `isOwner()`, `isManager()` return `true`; sees "SaaS Platform Admin" link in user dropdown. |
| `business_owner` | Tenant-wide | `isOwner()` and `isManager()` return `true`; `canAccessBranch()` returns `true` for all tenant branches (can switch between branches via top bar switcher). |
| `store_manager` | Branch / Store | `isManager()` returns `true`; assignable via Settings -> Team & Staff; included in repair technician dropdowns (`RepairJobController::create()` / `show()`). |
| `cashier` | Branch | Assignable via Settings -> Team & Staff (default role option in form); tested in `PosSaleTest`. |
| `sales_executive` | Branch | Database default role on `users.role`; seeded for counter sales/cashier demo user (`sales@thrumble.com`). |
| `inventory_manager` | Branch | Assignable via Settings -> Team & Staff; tested in `InventoryAndImeiTest`. |
| `accountant` | Branch | Assignable via Settings -> Team & Staff. |
| `repair_technician` | Branch | Assignable via Settings -> Team & Staff and quick-created via `POST /repairs/technicians`; listed in technician assignment selectors and Repair Center index. |

### Branch & Access Enforcement Notes
- **Branch Switching (`POST /switch-branch`):** `AuthController::switchBranch()` checks `$user->canAccessBranch($branchId)`. `business_owner` and `super_admin` can switch to any active branch; other roles are restricted to their assigned `$user->branch_id`.
- **RBAC Enforcement Gap (Important):** While 8 roles exist in the database and `User` exposes `isSuperAdmin()`, `isOwner()`, `isManager()`, and `canAccessBranch()`, there are **no route middleware checks, Laravel Gates, or Policies** restricting individual ERP routes or `/superadmin/*` routes by role (only `auth` middleware is applied). Any authenticated user can access `/superadmin`, accounting, settings, or sales deletion/return routes if navigated directly.

---

## 4. Detailed Module-by-Module Feature Breakdown

### 4.1 Multi-Tenant Core, Company & Branch Settings
- **Company Tax Profile (`GET/POST /settings/company`):**
  - Configures display `name`, `legal_name`, 15-character Indian `gstin`, `phone`, `email`, `address`, `city`, `state`, 2-digit GST `state_code` (default `27` for Maharashtra), `pincode`, and `invoice_prefix` (default `INV`, max 10 chars).
  - Data model (`companies`) also stores `pan`, `logo_path`, and `currency` (default `INR`).
- **Branch Management (`GET/POST /settings/branches`):**
  - Lists active/configured branches with live aggregate counts (`users_count`, `stock_balances_count`, `sales_count`) and Head Office (`is_main`) vs. Branch Store badge.
  - Creates new branches with unique `code` per tenant (`unique(['tenant_id', 'code'])`), `name`, `phone`, `email`, `address`, `city`, `state`, `state_code`, `pincode`.
- **Team & Staff Management (`GET/POST /settings/users`):**
  - Lists all tenant users with assigned branch, role badge, and active status.
  - Creates staff accounts with `name`, unique `email`, `phone`, `role` (from the 6 operational roles), optional `branch_id`, and hashed `password` (min 6 chars).
- **Multi-Branch Header Switcher:** Persistent dropdown in the top header (`layouts/app.blade.php`) switches `active_branch_id` in session across dashboards, POS, inventory, sales, purchases, repairs, and expenses.

### 4.2 Product Catalog, Smartphone Specs & Variants
Implemented in `ProductController`, `Product`, `ProductVariant`, `Category`, `Brand`:
- **4 Product Types (`products.type`):**
  1. `serialized` — Smartphones, tablets, or devices tracked unit-by-unit via IMEI/serial numbers
  2. `standard` — Non-serialized accessories (chargers, cables, earbuds, cases, smartwatches, spare batteries/flex cables)
  3. `service` — Repair services & labor charges (e.g., OLED replacement, ultrasonic motherboard cleaning)
  4. `bundle` — Product combo bundles (supported in schema & product create/edit validation)
- **Catalog Classification:** Tenant-scoped `categories` (supports `parent_id` hierarchy in schema) and `brands` (`slug`, `is_active`).
- **Smartphone Hardware Specifications (shown dynamically when `type === 'serialized'`):**
  - `processor`, `display_size`, `battery`, `os`, `network`, `warranty_months` (default `12`).
- **Pricing, GST & Reorder Controls:**
  - `purchase_price`, `selling_price`, `mrp`, `wholesale_price`, `unit` (default `pcs`).
  - Indian `hsn_code` (default `85171300` for mobile phones; `998713` for repair services, etc.) and `gst_rate` dropdown (`18.00%`, `12.00%`, `28.00%`, `5.00%`, `0.00%`).
  - `min_stock` (default `2`) and `reorder_qty` (default `5`) for low-stock dashboard alerts.
- **Multi-Variant Support (`product_variants`):**
  - Create form supports dynamically adding RAM / Storage / Color variant rows (`name`, `ram`, `storage`, `color`, `purchase_price`, `selling_price`, `mrp`, `sku`, `alert_qty`).
  - Independent `StockBalance` rows per `(tenant_id, branch_id, product_id, variant_id)`.
- **Search & Filtering (`GET /products`):** Filter by `category_id`, `brand_id`, `type`, or search across `name`, `code`, `barcode`, and `sku`. Full Create, Edit, Update, and Delete supported.

### 4.3 IMEI & Serial Number Registry
Implemented in `ImeiController`, `InventoryService::registerImei()`, `ImeiRecord`, `ImeiMovement`:
- **Tracked Identifiers & Metadata:**
  - `imei1` (unique per tenant: `unique(['tenant_id', 'imei1'])`), `imei2` (dual-SIM), `serial_number`.
  - Links to `branch_id`, `product_id`, `variant_id`, `supplier_id`, `purchase_id`, `purchase_cost`, `sale_id`, `customer_id`, `sold_at`, `warranty_months`, `warranty_start`, `warranty_end`.
- **8 Lifecycle Statuses (`imei_records.status`):**
  - `in_stock`, `reserved`, `sold`, `returned`, `under_repair`, `damaged`, `transferred`, `written_off` (schema enum).
  - Manual status updates (`POST /imei/{id}/status`) support transitioning to `in_stock`, `reserved`, `under_repair`, `damaged`, or `written_off` with audit notes.
- **Duplicate IMEI & Double-Sale Protection:**
  - `InventoryService::registerImei()` checks for existing `imei1` within the tenant and throws an exception prohibiting duplicate registration.
  - `SaleService::processSale()` verifies each IMEI exists in the active `branch_id` and has `status === 'in_stock'`, blocking sales of already-sold, reserved, damaged, or missing IMEIs.
- **Manual IMEI Entry (`POST /imei`):** Allows registering an opening/manual IMEI directly into branch stock and automatically increments `StockBalance` by `+1` via `InventoryService::adjustStock()`.
- **Chronological Audit Timeline (`GET /imei/{id}`):** Displays hardware specs, supplier/PO origin, customer/sale ownership, warranty validity, and every `ImeiMovement` event (`purchase_received`, `transfer`, `sold`, `returned`, `status_changed`) with timestamp, source/destination branch, reference, and acting user.
- **Multi-Field Search (`GET /imei`):** Filter by `status` and search by `imei1`, `imei2`, `serial_number`, product name, or customer name/phone.

### 4.4 Purchases, GRN & Supplier Management
Implemented in `PurchaseController`, `SupplierController`, `PurchaseService`:
- **Supplier Directory (`suppliers` resource):**
  - Captures `name`, `business_name`, `gstin`, `contact_person`, `phone`, `email`, `address`, `city`, `state`, `state_code`, `pincode`, `opening_balance`, `current_balance`, and `bank_details` (JSON in schema).
  - Searchable by name, business name, GSTIN, or phone; detail page shows recent purchases and payments.
- **Purchase Order / Goods Receipt Note (`GET /purchases/create`, `POST /purchases`):**
  - Multi-line item entry with product selector (auto-fills `purchase_price` and detects serialized products), quantity, unit cost, and newline/comma-separated IMEI scanner textarea.
  - **Strict Serial Count Validation:** `PurchaseService` rejects serialized receipts if `count($imeis) !== $quantity`.
  - **GST Split on Purchase:** Calculates `GstService::calculate()` comparing supplier `state_code` against company `state_code` (CGST+SGST for intra-state; IGST for inter-state).
  - **Grand Total Formula:** `max(0, round(($totalSubtotal + $totalTax + $freight) - $discount, 2))`.
  - **Atomic Side Effects on Save:**
    1. Creates `Purchase` (`PO-YYYYMMDD-XXXX`, status `received`) and `PurchaseItem` rows.
    2. Increments `StockBalance` and logs `StockMovement` (`type = 'purchase'`).
    3. Registers every IMEI via `InventoryService::registerImei()` and logs `purchase_received` in `imei_movements`.
    4. Records initial `PurchasePayment` (if `paid_amount > 0`), sets `payment_status` (`unpaid`, `partial`, `paid`), and adds unpaid balance to `supplier.current_balance`.
    5. Posts balanced double-entry journal entry: Debits `Inventory Asset (1004)` + `GST Account (2002)`; Credits `Cash (1001)`/`Bank (1002)` for paid amount + `Accounts Payable (2001)` for unpaid balance.
- **Post-Purchase Supplier Payments (`POST /purchases/{id}/payment`):**
  - Supports partial or full settlement via `bank_transfer` (NEFT/RTGS), `cheque`, `upi`, or `cash` with reference/UTR number, updating `purchase.paid_amount`, `payment_status`, and decrementing `supplier.current_balance`.

### 4.5 Inventory, Stock Movements, Branch Transfers & Adjustments
Implemented in `InventoryController`, `InventoryService`, `StockBalance`, `StockMovement`, `StockTransfer`, `StockAdjustment`:
- **Real-Time Branch Stock Overview (`GET /inventory`):** Displays per-branch, per-product/variant `quantity` and `reserved_qty` with search by product name, code, SKU, or barcode.
- **Negative Stock Safeguard:** `InventoryService::adjustStock()` blocks any deduction that would result in `quantity < 0` and throws an exception.
- **Stock Ledger (`GET /inventory/movements`):** Filterable chronological log of all stock changes (`purchase`, `sale`, `return_in`, `return_out`, `transfer_in`, `transfer_out`, `adjustment`, `exchange`, `repair`) with acting user and reference ID.
- **Inter-Branch Stock Transfers (`GET/POST /inventory/transfers`):**
  - Alpine.js interactive transfer modal dynamically filters in-stock products by selected source branch (`from_branch_id`) and prevents transferring to the same branch.
  - For serialized products, displays available `in_stock` IMEIs at the source branch as selectable checkboxes ("Select All" / "Clear") and locks transfer quantity to the selected IMEI count.
  - `InventoryService::executeTransfer()` atomically deducts source `StockBalance`, increments destination `StockBalance`, updates `ImeiRecord.branch_id` to destination branch, records `transfer` in `imei_movements`, and marks the transfer `received`.
- **Stock Adjustments (`GET/POST /inventory/adjustments`):**
  - Records adjustments (`ADJ-YYYYMMDD-XXXX`) typed as `increase`, `decrease`, `damage`, `loss`, or `write_off` with mandatory reason, updating `StockBalance` and `StockMovement`.

### 4.6 Point of Sale (POS), Sales Invoices & Sales Returns
Implemented in `PosController`, `SaleController`, `SaleService`:
- **High-Density POS Terminal (`GET /pos`):**
  - Live debounced search (`GET /pos/search-products`) by product name, SKU, code, barcode, or **exact IMEI 1 / IMEI 2 / Serial Number**.
  - **1-Scan Auto-Add:** Scanning an exact `in_stock` IMEI immediately adds the device to the cart with that exact IMEI pre-selected.
  - Category filter pills, stock badges, serialized vs. standard badges, inline IMEI picker per serialized cart line, and quantity guard for serialized items (enforces 1 unique IMEI per row/unit).
  - Customer name & 10-digit mobile capture (auto-creates customer profile if `customer_phone` does not exist yet for the tenant).
  - **Approved Exchange Voucher Selector:** Lists unredeemed `approved` trade-in vouchers at the active branch and deducts `approved_value` live from Net Payable.
  - **Bill Discount & Tax Calculation:** Real-time Subtotal, GST, Trade-In deduction, and Net Payable calculation.
  - **Payment Modes:** `Cash`, `UPI QR`, `Card`, and `Split` buttons, plus UPI Reference / Card Auth Code input. (Backend `SaleService` also supports multi-row `payments[]` arrays to split a single bill across multiple methods, e.g., Cash + UPI + Card, storing each row in `sale_payments`).
- **Checkout Transaction (`POST /pos/checkout`):**
  - Generates invoice number (`<invoice_prefix>-YYYYMMDD-XXXX`).
  - Validates IMEI availability (`status === 'in_stock'` in active branch).
  - Calculates per-item GST via `GstService` using company `state_code` vs. customer `state_code`.
  - Computes `grand_total = max(0, round(($totalSubtotal + $totalTax) - $totalDiscount - $exchangeAllowance, 2))`.
  - Sets `payment_status` (`paid`, `partial`, `due`) and `payment_method` (`split` if >1 payment rows).
  - Deducts `StockBalance`, updates sold IMEIs (`status = 'sold'`, `sale_id`, `customer_id`, `sold_at`, `warranty_start`, `warranty_end`), and logs `sold` in `imei_movements`.
  - Awards **Loyalty Points** to the customer (`floor($grandTotal / 100)` points, 1 point per ₹100 spent) and records `LoyaltyTransaction` (`earned`); adds any `due_amount` to `customer.current_balance`.
  - Marks linked `ExchangeTransaction` as `completed` with `sale_id`.
  - Posts balanced double-entry journal entry via `AccountingService::recordSale()`.
  - Redirects directly to the **80mm Thermal Receipt** (`sales.thermal`) for instant printing.
- **Invoices & Print Views (`GET /sales`, `/sales/{id}`, `/sales/{id}/thermal`, `/sales/{id}/invoice`):**
  - Filterable invoice register by search (invoice #, customer name/phone), date, and payment status (`paid`, `partial`, `due`).
  - **80mm Thermal Receipt (`sales.thermal`):** Monospace 80mm print layout auto-triggering `window.print()`, showing branch header, GSTIN, cashier, customer, HSN, IMEIs, tax split, exchange allowance, payment mode, and due balance.
  - **A4 GST Tax Invoice (`sales.invoice`):** CGST Act Section 31 header, Seller GSTIN/PAN/State Code, Place of Supply, Buyer GSTIN, line-item HSN/SAC, IMEI badges, CGST/SGST/IGST breakdown, bank & UPI ID details, terms, and signatory block with "Print / Save as PDF" button.
- **Sales Returns (`GET/POST /sales/{id}/return`):**
  - Supports full or partial line-item returns with IMEI checkboxes, return quantity, editable refund amount, physical condition (`good`, `damaged`, `defective`), and an explicit **"Restore returned item into active sellable store inventory"** checkbox.
  - Only restores `StockBalance` (`return_in`) and flips `ImeiRecord.status` back to `in_stock` (logging `returned` in `imei_movements`) when the inspection restore option is checked; updates `sale.status = 'returned'`.

### 4.7 Mobile Exchange, Buyback Grading & Used Phone Inventory
Implemented in `ExchangeController`, `ExchangeTransaction`, `UsedDevice`:
- **Trade-In Evaluation (`GET /exchange/create`, `POST /exchange`):**
  - Captures Customer, Branch, Old Brand, Old Model/Storage, `imei1`, `imei2`, `serial_number`, and accessories received.
  - **4-Point Diagnostic Grading Matrix:**
    - Screen Condition (`Flawless`, `Minor Scratches`, `Deep Scratches`, `Cracked Glass`, `Display Bleeding`)
    - Battery Health (`Healthy (>85%)`, `Moderate (75-85%)`, `Service Required (<75%)`)
    - Body / Frame (`Like New`, `Normal Wear`, `Dented / Bent`)
    - Functional Status (`Fully Functional`, `Camera Defect`, `Speaker/Mic Defect`, `Network/WiFi Defect`, `Dead / No Power`)
  - **Valuation & Resale Setup:** Captures `estimated_value`, `approved_value`, inventory grading (`A_flawless`, `B_good`, `C_fair`, `defective`), and `expected_selling_price`.
  - Automatically approves the exchange voucher (`status = 'approved'`) for immediate redemption on the POS screen AND creates a separate `UsedDevice` record (`status = 'in_stock'`) so trade-ins are segregated from new distributor stock.
- **Used Phone Inventory Management (`GET /exchange`, `POST /exchange/used-device/{id}`):**
  - Dual-tab/section overview of Exchange Evaluations and Used Devices.
  - Supports updating used device lifecycle (`in_stock`, `under_inspection`, `refurbished`, `sold`, `scrapped`), logging `repair_cost` (refurbishment cost), `sold_price`, and notes.

### 4.8 Mobile Repair & Service Center
Implemented in `RepairJobController`, `RepairJob`, `RepairJobItem`, `RepairStatusHistory`:
- **Repair Job Card Intake (`GET /repairs/create`, `POST /repairs`):**
  - Generates unique ticket `REP-YYYYMMDD-XXXX`.
  - Captures Customer, Brand, Model, IMEI, Serial Number, `device_condition` at reception, `reported_problem`, `accessories_received`, `warranty_status` (`out_of_warranty`, `under_store_warranty`, `under_brand_warranty`), `technician_id`, `estimated_cost`, `advance_paid`, and `estimated_delivery_at`.
- **11-Stage Status Pipeline (`POST /repairs/{id}/status`):**
  - `received` → `under_inspection` → `estimate_pending` → `approval_pending` → `approved` → `parts_required` → `under_repair` → `testing` → `ready` → `delivered` (sets `delivered_at`) or `cancelled`.
  - Every transition writes an immutable `RepairStatusHistory` log with notes, timestamp, and acting staff user.
- **Spare Parts Consumption & Labor Billing (`POST /repairs/{id}/add-item`, `DELETE /repairs/{id}/items/{itemId}`):**
  - Add `part` or `labor` rows with description, quantity, and unit price.
  - When `type === 'part'` and a `product_id` is linked, `InventoryService::adjustStock()` automatically deducts stock (`movementType = 'repair'`). Removing a part item automatically restores stock (`movementType = 'return_in'`).
  - Automatically recalculates `repair_jobs.final_cost` from sum of `repair_job_items.total_amount`.
- **Quick Service Engineer Registration (`POST /repairs/technicians`):** AJAX/form endpoint to add a `repair_technician` user directly from the repair module.
- **Printable A4 Job Card (`GET /repairs/{id}/print`):** Auto-prints ticket with job metadata, customer & device info, diagnosis, itemized parts/labor, Final Bill vs. Advance Paid vs. Balance Due, 30-day spare-part warranty terms, and dual signature blocks.

### 4.9 Warranty Tracking & Verification
Implemented in `WarrantyController`, `ImeiRecord::isUnderWarranty()`:
- **Instant IMEI / Serial Warranty Lookup (`GET /warranty?imei=...`):**
  - Searches across `imei1`, `imei2`, and `serial_number`.
  - Displays live status (`DEVICE IS UNDER VALID WARRANTY` vs. `DEVICE WARRANTY HAS EXPIRED` using `warranty_end->isFuture()`), linked customer, linked sales invoice, warranty start/end dates, and duration (`warranty_months` Standard Brand Warranty).
- **Active Warranties Registry:** Paginated table of all `sold` devices with `warranty_end >= today`, showing days remaining (highlighted in amber when `<= 30 days`).

### 4.10 Customer CRM & Loyalty
Implemented in `CustomerController`, `Customer`, `LoyaltyTransaction`:
- **Customer Profiles (`customers`):**
  - Stores `name`, `phone`, `email`, `gstin` (for B2B input tax credit), `address`, `city`, `state`, `state_code`, `pincode`, `customer_type` (`retail`, `wholesale`, `corporate`), `date_of_birth`, `credit_limit`, `opening_balance`, `current_balance`, `loyalty_points`, and `notes`.
- **Live Customer Search (`GET /customers/search`):** JSON endpoint searching by name, phone, email, or GSTIN.
- **Customer 360° Profile (`GET /customers/{id}`):**
  - Summary KPIs: Total Purchases (₹ & invoice count), Loyalty Points balance, Repair Jobs count, and Registered IMEI Devices count.
  - Displays full Purchase History with A4 invoice links and Linked IMEI Devices with status. *(Note: Customers index, create, and show views exist; `edit`, `update`, and `destroy` methods are not implemented on `CustomerController`.)*

### 4.11 Expenses, Cash Register & Double-Entry Accounting
Implemented in `ExpenseController`, `AccountingController`, `AccountingService`:
- **Store Expenses (`GET/POST /expenses`):**
  - Records operational expenses by `category_id` (`ExpenseCategory`), `branch_id`, `amount`, `expense_date`, `vendor_name`, `payment_method` (`cash`, `upi`, `bank_transfer`, `card`), `reference_no`, and `notes`.
- **14-Account Indian Chart of Accounts (`GET /accounting`):**
  - Auto-provisioned per tenant via `AccountingService::getOrCreateAccounts()`:
    - **Assets:** `1001` Cash in Hand, `1002` Bank Account, `1003` Accounts Receivable (Customers), `1004` Inventory Asset
    - **Liabilities:** `2001` Accounts Payable (Suppliers), `2002` GST Output Tax Payable (CGST), `2003` GST Output Tax Payable (SGST), `2004` GST Output Tax Payable (IGST)
    - **Equity:** `3001` Owner Capital
    - **Revenue:** `4001` Smartphone Sales Revenue, `4002` Accessories Sales Revenue, `4003` Repair Service Revenue
    - **Expenses:** `5001` Cost of Goods Sold, `5002` Store Operating Expenses
- **Balanced Double-Entry Journal (`GET /accounting/journal`):**
  - `AccountingService::postJournalEntry()` enforces `round($totalDebit, 2) === round($totalCredit, 2)` and throws an exception on any imbalance.
  - Automatically updates account balances according to normal balance rules (Asset/Expense: `+debit - credit`; Liability/Equity/Revenue: `+credit - debit`).
  - Journal audit view displays `entry_number` (`JE-YYYYMMDD-XXXXX`), narration, reference link, `Balanced`/`Unbalanced` badge, and line-level debits/credits.
- **Daily Cash Register / Shift Reconciliation (`GET /accounting/cash-register`, `/open`, `/close`):**
  - Tracks `opening_balance` float, `cash_sales`, `cash_expenses`, `system_expected_cash` (`opening_balance + cash_sales - cash_expenses`), `closing_balance` (counted cash), and overage/shortage `discrepancy` (`actual - expected`).

### 4.12 Public Storefront & WhatsApp Catalog
Implemented in `StorefrontController`, `resources/views/storefront/index.blade.php`, `show.blade.php`:
- **Public Routes:** `/shop`, `/shop/{id}`, `/store`, `/store/{id}` (no login required).
- **Catalog Browsing & Filtering:** Displays active products for the storefront tenant with search, brand strip filter, category filter pills with product counts, pagination (16 per page), and variant summaries.
- **Product Detail Page (`/shop/{id}`):** Shows brand, SKU, HSN code, GST rate, selling price, approximate savings vs. MRP, available RAM/Storage/Color variant tiles, and product overview.
- **Click-to-Chat WhatsApp Integration:** Pre-fills `https://wa.me/91<phone>?text=...` links on the header, product cards, product detail CTA, trade-in quote box, and repair booking CTA.

### 4.13 SaaS Super Admin Portal
Implemented in `SuperAdminController`, `Tenant`, `SubscriptionPlan`, `SubscriptionPayment`:
- **Platform KPI Dashboard (`GET /superadmin`):** Total Tenants, Active vs. Trial Tenants, Total Platform Users, Total Platform Subscription Revenue (`SubscriptionPayment::sum('amount')`), Recent Tenants table, and Plan Distribution breakdown.
- **Tenant Directory (`GET /superadmin/tenants`, `POST /superadmin/tenants/{id}`):** Lists tenants with branch counts, plan assignment, and status updates (`active`, `trial`, `suspended`, `cancelled`). *(See Section 9 for view/route mismatch notes in `tenants.blade.php`.)*
- **Subscription Plans (`GET/POST /superadmin/plans`):** Create and view SaaS tiers with `name`, `slug`, `price` (₹), `billing_interval` (`monthly`, `yearly`), `branch_limit`, `user_limit`, and `product_limit`. *(Seeded tiers: Free Trial ₹0, Starter ₹499, Professional ₹999, Business ₹1,999.)*

---

## 5. Dashboards, Analytics, Reports & Exports

### 5.1 Main Operations Dashboard (`GET /dashboard`)
Branch-scoped (when `active_branch_id` is set) or tenant-wide live metrics computed directly from database records:
- **6 Financial KPI Cards:**
  1. Today's Sales (`grand_total`)
  2. Today's Purchases (`invoice_date = today`)
  3. Gross Profit (`totalRevenue - COGS`, where COGS = `SUM(sale_items.cost_price * sale_items.quantity)`)
  4. Customer Dues (`SUM(customers.current_balance)`)
  5. Supplier Dues (`SUM(suppliers.current_balance)`)
  6. Inventory Valuation (`SUM(product.purchase_price * stock_balances.quantity)`)
- **4 Operational Cards:** Smartphones In Stock (unique `in_stock` IMEIs), Accessories In Stock (`type = 'standard'`), Active Repair Jobs (`received`, `under_inspection`, `parts_required`, `under_repair`, `testing`), and Expiring Warranties (next 30 days).
- **IMEI Lifecycle Status Bar:** Total IMEIs, In Stock, Sold, Reserved, Under Repair, and Damaged/Loss counts.
- **Interactive Chart.js Visualizations:**
  - **7-Day Sales Performance Line Chart** (`salesTrendChart`)
  - **Sales by Brand Doughnut Chart** (`brandDistributionChart`)
- **Actionable Feeds:** Recent 5 Transactions (with direct Thermal Receipt & A4 Invoice links) and Low Stock Alerts (`totalStockForBranch <= min_stock`, up to 6 items, with direct link to create a PO).

### 5.2 Dedicated Business Reports (`ReportController`)
All 4 reports support date-range (`start_date`, `end_date`) and/or `branch_id` filtering:
1. **Sales Performance Report (`GET /reports/sales`):** Invoices Issued, Total Revenue (Gross), Total GST Collected, Total Discounts, Top Selling Items aggregate table (`total_qty`, `total_amount`), and paginated Sales Invoices table.
2. **Inventory Stock Valuation Report (`GET /reports/inventory`):** Total Units in Stock, Total Inventory Valuation at purchase cost, Active Branches count, and per-product/variant/branch asset valuation table.
3. **Profitability & Margin Analysis (`GET /reports/profitability`):** Total Sales Revenue, COGS, Gross Profit & Gross Margin %, Operating Expenses, Net Profit & Net Margin %, P&L Summary card, and Operational Overhead Ratio (`expenses / revenue`).
4. **Indian GSTR-1 Tax Summary (`GET /reports/gst`):**
   - Summary cards: Taxable Value, CGST (Central), SGST (State), IGST (Integrated), Total Tax Liability.
   - **HSN / SAC Wise Summary Table (GSTR-1 Table 12 format):** Groups `sale_items` by `products.hsn_code` with `total_qty`, `taxable_value`, `total_cgst`, `total_sgst`, `total_igst`, and `total_value`.
   - **GSTR-1 Invoice Register:** Invoice #, Date, Customer, Customer GSTIN, Place of Supply (POS State), Taxable, CGST, SGST, IGST, and Invoice Total.

### 5.3 Printable Documents & Export Capabilities
- **Implemented Print / Save-as-PDF Views (Browser `window.print()`):**
  - 80mm Thermal POS Receipt (`/sales/{id}/thermal`)
  - A4 Indian GST Tax Invoice (`/sales/{id}/invoice`)
  - A4 Device Repair Job Card (`/repairs/{id}/print`)
- **Not Implemented:** No CSV/Excel file download endpoints or server-side PDF file download generation exist in the current codebase.

---

## 6. Indian Business & Compliance Features

Verified in migrations, services, controllers, seeders, and views:
- **INR (`₹`) Currency & Indian Number Formatting:** `currency` defaults to `INR`; Blade templates and Chart.js axes format amounts with `₹` and `toLocaleString('en-IN')` / `number_format(..., 2)`.
- **Indian GST Engine (`GstService`):**
  - Compares seller `state_code` (from `companies.state_code`, default `27` Maharashtra) with buyer/supplier `state_code`.
  - **Intra-State Supply:** Splits tax equally into `CGST` (`gst_rate / 2`) + `SGST` (`gst_rate - cgst` to avoid rounding drift).
  - **Inter-State Supply:** Assigns 100% of tax to `IGST` (`gst_rate`).
  - Supports Indian GST slabs in product UI (`0%`, `5%`, `12%`, `18%`, `28%`) and default smartphone HSN `85171300`, accessory HSNs (`85044030`, `85183000`, `39269099`), and repair SAC `998713`.
- **GSTIN & PAN Compliance Fields:** 15-character `gstin` and 10-character `pan` on `companies`, `gstin` on `suppliers` and `customers` (for B2B Input Tax Credit invoices), and Section 31 CGST Act A4 Tax Invoice layout with Place of Supply & Reverse Charge indicators.
- **GSTR-1 Ready Reporting:** Dedicated `/reports/gst` screen featuring GSTR-1 Table 12 HSN/SAC aggregation and B2B/B2C invoice register.
- **15-Digit IMEI & Dual-SIM Tracking:** `imei1`, `imei2`, and `serial_number` enforced unique per tenant for Indian telecom/retail compliance and warranty verification.
- **Indian Local Payment Modes:** Cash, UPI (with UPI Ref ID/QR label), Debit/Credit Card, Bank Transfer / NEFT / RTGS (with UTR reference), Cheque, EMI, Wallet, Split payments, and Trade-In Exchange allowance.
- **WhatsApp Inquiry Hooks:** Public storefront uses `https://wa.me/91...` click-to-chat deep links pre-populated with product names, prices, trade-in valuation prompts, and repair inquiry messages. *(No automated WhatsApp Business API, SMS gateway, or Razorpay SDK webhook is wired in backend code.)*

---

## 7. Data Model & Core Entities

There are **43 Eloquent models** in `app/Models/` backed by 11 migrations:

| Domain | Models (`app/Models/`) | Key Relationships & Notes |
|---|---|---|
| **SaaS & Multi-Tenancy** | `Tenant`, `SubscriptionPlan`, `SubscriptionPayment`, `Company`, `Branch`, `User`, `CompanySetting`, `ActivityLog`, `SupportTicket` | `Tenant` belongsTo `SubscriptionPlan`, hasOne `Company`, hasMany `Branch`/`User`/`Product`. All tenant-owned models use `BelongsToTenant`. |
| **Catalog & Pricing** | `Category`, `Brand`, `Product`, `ProductVariant` | `Category` supports `parent_id` self-reference; `Product` belongsTo `Category` & `Brand`, hasMany `ProductVariant`, `StockBalance`, `ImeiRecord`. |
| **Purchasing & Suppliers** | `Supplier`, `Purchase`, `PurchaseItem`, `PurchasePayment` | `Purchase` belongsTo `Supplier` & `Branch`, hasMany `PurchaseItem` & `PurchasePayment`. Tracks `cgst`/`sgst`/`igst` and unpaid AP balance. |
| **Inventory & IMEI** | `StockBalance`, `StockMovement`, `StockTransfer`, `StockTransferItem`, `StockAdjustment`, `StockAdjustmentItem`, `ImeiRecord`, `ImeiMovement` | `StockBalance` unique on `(tenant_id, branch_id, product_id, variant_id)`. `ImeiRecord` unique on `(tenant_id, imei1)`, hasMany `ImeiMovement`. |
| **POS, Sales & Returns** | `Sale`, `SaleItem`, `SalePayment`, `SalesReturn`, `SalesReturnItem` | `Sale` belongsTo `Branch`, `Customer`, `User` (`creator`), `ExchangeTransaction`; hasMany `SaleItem`, `SalePayment`, `SalesReturn`, `ImeiRecord`. |
| **Exchange & Repairs** | `ExchangeTransaction`, `UsedDevice`, `RepairJob`, `RepairJobItem`, `RepairStatusHistory` | `ExchangeTransaction` links to `UsedDevice` & `Sale`. `RepairJob` belongsTo `Customer`, `Branch`, `User` (`technician`); hasMany `RepairJobItem` & `RepairStatusHistory`. |
| **CRM & Loyalty** | `Customer`, `LoyaltyTransaction` | `Customer` hasMany `Sale`, `RepairJob`, `ImeiRecord`, `LoyaltyTransaction`. |
| **Finance & Accounting** | `Account`, `JournalEntry`, `JournalEntryLine`, `ExpenseCategory`, `Expense`, `CashRegister` | `JournalEntry` hasMany `JournalEntryLine` (each belongsTo `Account`). `Expense` belongsTo `ExpenseCategory`, `Branch`, `User`. `CashRegister` tracks branch shift cash. |

---

## 8. APIs, Automation & Integrations

### JSON / AJAX Endpoints (`routes/web.php`)
While there is no `routes/api.php` file, several web routes serve JSON responses for frontend interactivity or `Accept: application/json` requests:
- `GET /pos/search-products` (`PosController::searchProducts`) — Fast product, barcode, SKU, and exact IMEI lookup returning JSON.
- `POST /pos/checkout` (`PosController::checkout`) — Supports JSON checkout (`$request->expectsJson() || $request->is('api/*')`) returning `sale_id`, `invoice_number`, `receipt_url`, and `invoice_url`.
- `GET /customers/search` (`CustomerController::search`) — JSON autocomplete search by name, phone, email, or GSTIN.
- `POST /customers` (`CustomerController::store`) — Returns JSON when `$request->wantsJson() || $request->ajax()`.
- `POST /repairs/technicians` (`RepairJobController::storeTechnician`) — Returns JSON technician payload on AJAX requests.

### Multi-Branch & Multi-Tenant Capabilities
- Full shared-database multi-tenancy (`tenant_id` global scope + auto-injection via `BelongsToTenant`).
- Multi-branch stock isolation (`StockBalance`, `ImeiRecord`, `Sale`, `Purchase`, `RepairJob`, `Expense`, `CashRegister`) with inter-branch stock + IMEI transfer execution.

### Console Commands, Queues, Notifications & External Webhooks
- `routes/console.php` contains only the default Laravel `inspire` command; no scheduled tasks, custom Artisan commands, `app/Jobs/`, `app/Notifications/`, `app/Mail/`, or payment gateway/SMS/WhatsApp Business API webhooks are implemented.
- External integration is limited to **WhatsApp click-to-chat (`wa.me`) URLs** on the public storefront.

---

## 9. Deployment & Hosting Readiness

### Compatibility with Thrumble Managed Hosting
- **Zero-Extension Runtime:** Requires only standard PHP `^8.3`, PDO (SQLite/MySQL/MariaDB), and built Vite assets (`npm run build`). No specialized system binaries (e.g., headless Chrome, wkhtmltopdf, Redis) are required—sessions, cache, and queues default to the `database` driver in `.env.example`, and all printable documents render cleanly via browser print CSS.
- **One-Command Bootstrap (`composer.json`):** Includes a `setup` script (`composer install`, `.env` copy, `key:generate`, `migrate --force`, `npm install`, `npm run build`).

### Demo Data & Seeders
- `database/seeders/DatabaseSeeder.php` seeds:
  - 4 SaaS Subscription Plans (`Free Trial`, `Starter`, `Professional`, `Business`)
  - 1 Platform Super Admin (`superadmin@thrumble.com` / `password123`)
  - 1 Demo Tenant (`thrumble.mobile-shop Flagship Care & Retail`), Company (`GSTIN: 27AABCU9603R1ZM`), and 2 Mumbai branches (`Andheri West Mega Store`, `Bandra Retail Hub`)
  - 4 Tenant Staff Accounts (`owner@thrumble.com`, `manager@thrumble.com`, `sales@thrumble.com`, `tech@thrumble.com`, all password `password123`)
  - 14 Chart of Accounts, Categories, Brands, Smartphones with variants, Accessories, Repair Services, Suppliers (`Ingram Micro`, `Redington`), Customers (`retail` & `corporate`), Purchases with IMEIs, POS Sales (UPI & Exchange), Repair Job Card, and Cash Register session.
- `database/seeders/MoreProductsAndRepairsSeeder.php` expands the catalog with additional flagship smartphones (Pixel 8, Vivo V30 Pro, Nothing Phone 2a, Realme 12 Pro+, Galaxy S23 FE, iPhone 14, OnePlus Nord CE4), accessories, spare parts, 6 varied-status repair jobs, and 7 exchanged/refurbished used devices.

### Automated Test Coverage
- 6 test files in `tests/Feature/`: `AuthTest.php`, `ExampleTest.php`, `InventoryAndImeiTest.php`, `PosSaleTest.php`, `RepairJobTest.php`, `TenantIsolationTest.php` (covering auth login/logout, duplicate IMEI rejection, inter-branch transfer, POS sale with IMEI & GST, unavailable IMEI exception, repair job intake/status update, and cross-tenant data isolation). *(Note: `vendor/` is not installed in this workspace snapshot, so `artisan` / `phpunit` were not executed during this scan.)*

### Honest Implementation Notes & Known Gaps
1. **No Role/Permission Middleware or Policies:** Roles are stored on `users.role` and `User` defines `isSuperAdmin()`, `isOwner()`, `isManager()`, and `canAccessBranch()`, but routes in `routes/web.php` only apply `auth` middleware. Role-based route restrictions (e.g., guarding `/superadmin` to `super_admin` or restricting `Accountant`/`Cashier` modules) are not enforced yet.
2. **Super Admin Tenant View Mismatch (`resources/views/superadmin/tenants.blade.php`):** The Blade template references `route('superadmin.tenants.status', ...)` (route in `routes/web.php` is named `superadmin.tenants.update`), `$t->subdomain` (table column is `slug` / `domain`), and `$t->subscription_plan_id` (table column is `plan_id`).
3. **Customer View Column Typo (`resources/views/customers/show.blade.php`):** Line 148 references `$device->warranty_expiry_date`, whereas the `imei_records` migration column is `warranty_end`.
4. **Partial Resource Controllers:** `routes/web.php` registers full `Route::resource` for `products`, `suppliers`, and `customers`, but `ProductController::show()`, `SupplierController::destroy()`, and `CustomerController::edit()`, `update()`, `destroy()` are not implemented.
5. **Cash Register Auto-Sync:** `AccountingController` handles opening, closing, and calculating discrepancies on `cash_registers`, and `DatabaseSeeder` seeds initial drawer totals, but `SaleService` and `ExpenseController` do not automatically increment `cash_registers.cash_sales` or `cash_registers.cash_expenses` during live transactions.
6. **Accounting Purchase & Expense Journal Coverage:** `SaleService` and `PurchaseService` post balanced journal entries, whereas `ExpenseController::store()`, `PurchaseController::recordPayment()`, and `SaleController::processReturn()` do not post automatic journal entries.
7. **Stubbed / Schema-Only Models & Plan Limits:** `ActivityLog`, `SupportTicket`, and `CompanySetting` have migrations and Eloquent models without UI/controllers; `SubscriptionPlan` limits (`branch_limit`, `user_limit`, `product_limit`) are stored and displayed in Super Admin, but not enforced when creating branches, users, or products; `StorefrontController::index()` loads `Tenant::first()` rather than resolving by domain/slug.
8. **No Built-in API Routes or Export Packages:** `Laravel Sanctum` is installed and `User` uses `HasApiTokens`, but there is no `routes/api.php` or token auth endpoint; PDF invoices and job cards rely on browser `window.print()`, with no server-side PDF or Excel/CSV export packages installed.
