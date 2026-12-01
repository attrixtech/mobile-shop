# thrumble.mobile-shop — India Pricing & Plans (Thrumble)

> **Purpose-built for Indian Mobile Retailers, Multi-Brand Smartphone Dealers, Buyback/Exchange Desks & Repair Centers**  
> **Free Managed Indian Cloud Hosting Included on All Plans** · **All prices in INR (`₹`), exclusive of 18% GST (SAC `998314`)**

---

## 1. Pricing Plans Overview (Monthly & Annual)

**Annual Billing Advantage:** Pay for **10 months, get 12 months** (**2 Months Free — ~16.7% savings**) **PLUS 50% OFF the One-Time Setup Fee**.

| Plan | Ideal For | Monthly Price *(excl. GST)* | Annual Price *(2 Months Free + Effective/Mo)* | Standard Setup Fee *(Monthly Plan)* | Annual Setup Fee *(50% OFF)* | Free Managed Hosting Tier |
|---|---|---:|---:|---:|---:|---|
| **Starter** | Single Mobile Shop *(IMEI POS & GST Billing)* | **₹449/mo** | **₹4,490/yr** *(~₹374/mo effective, save ₹898/yr)* | ₹1,199 | **₹600** | Indian Cloud (`*.thrumble.in`), SSL, 5 GB SSD, 7-day backups |
| **Growth ⭐ MOST POPULAR** | Retail + Trade-In Exchange + 11-Stage Repair Desk + Storefront | **₹899/mo** | **₹8,990/yr** *(~₹749/mo effective, save ₹1,798/yr)* | ₹2,399 | **₹1,200** | Indian Cloud, Custom Domain + SSL, 25 GB SSD, 30-day backups |
| **Enterprise** | Multi-Branch Electronics Chain *(Transfers & Double-Entry GL)* | **₹1,649/mo** | **₹16,490/yr** *(~₹1,374/mo effective, save ₹3,298/yr)* | ₹4,499 | **₹2,250** | High-Priority Indian Node, Wildcard SSL, 100 GB SSD, 90-day backups + Priority SLA |

> **GST & ITC Note:** A compliant Tax Invoice under SAC `998314` (18% GST) is issued for every subscription and setup fee so GST-registered mobile dealerships can claim **100% Input Tax Credit (ITC)**.

---

## 2. Free Managed Cloud Hosting Included (₹0 Server Bills)

Unlike legacy desktop billing software (that traps data on one shop PC) or self-hosted ERPs (that force you to buy a VPS, configure SSL, and hire IT help), **every `thrumble.mobile-shop` plan includes fully managed cloud hosting in India at ₹0 extra cost**:

| Hosting & Infrastructure Benefit | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **Cloud Server Region** | India (Mumbai / Hyderabad) | India (Mumbai / Hyderabad) | High-Priority Indian Cloud Node |
| **Domain & URL** | Free `yourbusiness.thrumble.in` subdomain | Free custom domain mapping (e.g., `shop.yourdomain.in`) | Custom domain + Wildcard SSL |
| **SSL Encryption (HTTPS)** | ✅ Auto-renewed SSL included | ✅ Auto-renewed SSL included | ✅ Wildcard SSL included |
| **Included SSD Storage** | **5 GB SSD** | **25 GB SSD** | **100 GB SSD** |
| **Automated Daily DB Backups** | Daily encrypted (**7-day retention**) | Daily encrypted (**30-day retention**) | Daily encrypted (**90-day retention**) + On-demand snapshots |
| **Monitoring & Security Updates** | Zero-downtime security patches | Automated uptime monitoring & zero-downtime updates | Priority SLA, proactive monitoring & updates |

### What This Saves Your Mobile Business Every Year: **₹18,000 – ₹60,000/yr**
Running your own Indian cloud server, SSL certificates, automated off-site encrypted database backups, uptime monitoring, and Laravel/PHP security maintenance typically costs **₹1,500–₹5,000/month** in VPS bills and part-time DevOps support—**completely eliminated** with Thrumble Managed Hosting.

---

## 3. Detailed Feature Comparison Across Plans

Every capability listed below reflects modules **genuinely implemented** in the `thrumble.mobile-shop` codebase (14 operational modules, 43 models, 5 transactional domain services).

### A. Store, Staff & Storage Quotas
| Capability | Starter | Growth ⭐ | Enterprise |
|---|---:|---:|---:|
| **Included Store / Branch Locations** | **1 store** | **Up to 2 stores** | **Unlimited stores** |
| **Included Staff Logins** *(owner, manager, cashier, sales, inventory, accountant, repair tech)* | **Up to 4 staff** | **Up to 12 staff** | **Unlimited staff** |
| **Cloud SSD Storage** | **5 GB** | **25 GB** | **100 GB** |
| **Multi-Branch Header Switcher** *(live branch context across POS, stock, sales, repairs)* | ❌ *(Single store)* | ✅ *(Up to 2 stores)* | ✅ *(Unlimited branches)* |

### B. Product Catalog, Variants & 15-Digit IMEI Lifecycle
| Implemented Feature | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **4 Product Types** *(Serialized Phones, Standard Accessories, Repair Services, Bundles)* | ✅ | ✅ | ✅ |
| **Smartphone Hardware Specs** *(Processor, Display, Battery, OS, Network, Warranty Months)* | ✅ | ✅ | ✅ |
| **RAM / Storage / Color Variants** *(Independent per-branch stock & pricing per variant)* | ✅ | ✅ | ✅ |
| **15-Digit IMEI1 / IMEI2 & Serial Registry** *(Duplicate IMEI rejection & double-sale prevention)* | ✅ | ✅ | ✅ |
| **Immutable `imei_movements` Audit Timeline** *(PO receipt, transfer, sale, return, status change)* | ✅ | ✅ | ✅ |
| **8 IMEI Lifecycle Statuses** *(In Stock, Reserved, Sold, Returned, Under Repair, Damaged, Transferred, Written Off)* | ✅ | ✅ | ✅ |

### C. High-Density POS Counter, GST Invoicing & Returns
| Implemented Feature | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **1-Scan IMEI Auto-Add POS Terminal** *(Live search by IMEI1/IMEI2, Serial, Barcode, SKU, or Name)* | ✅ | ✅ | ✅ |
| **Indian Payment Modes** *(Cash, UPI QR/Ref, Card Auth, NEFT/RTGS, Cheque, EMI, Split Payments)* | ✅ | ✅ | ✅ |
| **Auto CGST + SGST vs. IGST Engine** *(Compares company & customer 2-digit GST state codes)* | ✅ | ✅ | ✅ |
| **Indian GST Slabs & HSN/SAC Support** *(0%, 5%, 12%, 18%, 28%; default HSN `85171300` / SAC `998713`)* | ✅ | ✅ | ✅ |
| **80mm Thermal POS Receipt** *(Auto-print monospace layout with GSTIN, HSN & IMEIs)* | ✅ | ✅ | ✅ |
| **Section 31 CGST Act A4 Tax Invoice** *(Seller/Buyer GSTIN, PAN, Place of Supply, Save-as-PDF print)* | ✅ | ✅ | ✅ |
| **Partial / Full Sales Returns** *(Per-IMEI return & inspection checkbox before restoring sellable stock)* | ✅ | ✅ | ✅ |
| **Trade-In Exchange Voucher Redemption on POS** *(Instant Net Payable deduction)* | ❌ | ✅ | ✅ |

### D. Purchasing, GRN, Suppliers & Multi-Branch Transfers
| Implemented Feature | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **Supplier Directory & Payables Tracking** *(GSTIN, state code, opening/current balance)* | ✅ | ✅ | ✅ |
| **Purchase Order / GRN with Strict IMEI Count Check** *(Blocks receipt if IMEI count ≠ quantity)* | ✅ | ✅ | ✅ |
| **Post-Purchase Supplier Settlements** *(Partial/full payments via NEFT/RTGS, Cheque, UPI, Cash)* | ✅ | ✅ | ✅ |
| **Real-Time Stock Balances & Negative-Stock Prevention** | ✅ | ✅ | ✅ |
| **Stock Movements Ledger & Stock Adjustments** *(Damage, loss, write-off, count correction)* | ✅ | ✅ | ✅ |
| **Inter-Branch Stock & IMEI Transfers** *(Source-branch filter, checkbox IMEI selection, atomic transfer)* | ❌ | ✅ *(2 branches)* | ✅ *(Unlimited branches)* |

### E. Buyback Exchange, 11-Stage Repair Desk, Warranty & CRM
| Implemented Feature | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **Instant IMEI / Serial Warranty Lookup** *(Live validity status, customer, invoice & days remaining)* | ✅ | ✅ | ✅ |
| **Active Warranties Registry** *(Highlights devices expiring within 30 days)* | ✅ | ✅ | ✅ |
| **Customer CRM & 360° Profile** *(Retail/Wholesale/Corporate, B2B GSTIN, credit balance, purchases)* | ✅ | ✅ | ✅ |
| **Customer Loyalty Points** *(Auto-earned 1 point per ₹100 spent on POS checkout)* | ✅ | ✅ | ✅ |
| **Mobile Exchange Trade-In Grading** *(4-point Screen/Battery/Body/Functional matrix + `A_flawless` to `defective` grading)* | ❌ | ✅ | ✅ |
| **Dedicated Used Phone Inventory** *(Segregated `used_devices` lifecycle, refurbishment cost & resale margin)* | ❌ | ✅ | ✅ |
| **11-Stage Repair & Service Center** *(Intake `REP-` ticket to `delivered`/`cancelled` with immutable status log)* | ❌ | ✅ | ✅ |
| **Auto Spare-Part Stock Deduction & Restoration** *(Linked parts deduct on add, restore on removal)* | ❌ | ✅ | ✅ |
| **Printable A4 Repair Job Card & Quick Tech Onboarding** *(Parts/labor breakdown, advance vs. balance due)* | ❌ | ✅ | ✅ |

### F. Storefront, Reports, GST Filing & Double-Entry Accounting
| Implemented Feature | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **Operations Dashboard & Chart.js Analytics** *(7-day sales trend, brand doughnut, low-stock & expiry alerts)* | ✅ | ✅ | ✅ |
| **Sales Performance, Stock Valuation & Profitability Reports** *(Gross/Net Margin %, COGS, Overhead Ratio)* | ✅ | ✅ | ✅ |
| **Store Expenses & Shift Cash Register Reconciliation** *(Opening float, counted close & cash discrepancy audit)* | ✅ | ✅ | ✅ |
| **Indian GSTR-1 Report & Table 12 HSN Summary** *(HSN/SAC aggregation + B2B/B2C Place-of-Supply register)* | ❌ | ✅ | ✅ |
| **Public Storefront Catalog (`/shop` & `/store`)** *(Brand/category filters, variant pricing, `wa.me/+91` WhatsApp inquiry links)* | ❌ | ✅ | ✅ |
| **14-Account Indian Chart of Accounts & Balanced Double-Entry GL** *(Strictly balanced `Debit == Credit` auto-posted on sales & purchases)* | ❌ *(Standard reports)* | ❌ *(Standard reports)* | ✅ *(Full GL & Journal Audit)* |
| **Priority Onboarding & Dedicated Account Support** | ❌ | ❌ | ✅ |

> **Transparency Note on Current Scope:** Out-of-the-box documents (80mm Thermal Receipts, A4 GST Invoices, Repair Job Cards) use browser-native print / Save-as-PDF, and the storefront uses click-to-chat WhatsApp (`wa.me/91...`) deep links. Shift cash registers track opening/closing floats and cash discrepancy manually per shift. Need automated WhatsApp Business API/DLT SMS alerts, live Razorpay/UPI webhook settlement, Excel/Tally exports, or custom role-lock rules? See **Section 5 (Optional Add-Ons)**.

---

## 4. One-Time Setup & Onboarding Fee Breakdown

Your one-time setup fee ensures your showroom or service chain goes live cleanly without disrupting counter billing:

| Onboarding Deliverable | What Our Team Configures for Your Mobile Business |
|---|---|
| **1. Tenant & Cloud Provisioning** | Provision dedicated Indian cloud space, SSL certificate, `*.thrumble.in` or custom domain DNS mapping, and automated daily encrypted backups. |
| **2. GST & Store Profile Configuration** | Configure legal name, 15-char GSTIN, PAN, 2-digit State Code (for CGST/SGST vs. IGST split), invoice prefix (`INV`), UPI/bank details for A4 Tax Invoices, and branch codes. |
| **3. Master Catalog & Opening IMEI Import** | Import your smartphone brands, categories, RAM/Storage/Color variants, HSN/SAC codes (`85171300`, `998713`), GST slabs, supplier directory, and opening in-stock IMEI1/IMEI2 inventory. |
| **4. Print & Hardware Verification** | Test 80mm thermal receipt printer alignment, A4 GST Tax Invoice layout, A4 Repair Job Card printing, and barcode/IMEI scanner 1-scan auto-add at your counter. |
| **5. Bilingual Staff Training & Go-Live Support** | Live remote training in **Hindi & English** for cashiers, inventory staff, and repair technicians, plus **14-day WhatsApp go-live handholding**. |

- **Standard Setup Fees:** **₹1,199** *(Starter)* · **₹2,399** *(Growth)* · **₹4,499** *(Enterprise)*
- **Annual Plan Offer (50% OFF Setup):** **₹600** *(Starter — Save ₹599)* · **₹1,200** *(Growth — Save ₹1,199)* · **₹2,250** *(Enterprise — Save ₹2,249)*

---

## 5. Optional Add-Ons & Customizations

Only pay for extra scale or third-party integrations if your business needs them:

| Add-On / Customization | Pricing *(excl. 18% GST)* | Details |
|---|---:|---|
| **Additional Store / Branch** *(for Starter or Growth)* | **₹299/branch/month** | Add extra showroom or service kiosk locations without jumping tiers *(Enterprise includes unlimited branches)*. |
| **Additional Staff User Pack** *(5 extra logins)* | **₹99/month** | Add 5 more staff accounts for seasonal festival rushes or expanded service teams. |
| **Extra Cloud SSD Storage** *(+25 GB block)* | **₹149/month** *(or ₹1,490/year)* | Expand SSD capacity for high-volume multi-year invoice, IMEI, and device records. |
| **WhatsApp Business Cloud API & DLT SMS Setup** | **₹1,499 one-time** *(+ actual Meta/DLT credits)* | Automated WhatsApp/SMS notifications for POS bills, repair job-stage updates (`ready` / `delivered`), and warranty alerts *(replaces manual click-to-chat links)*. |
| **Razorpay / PayU / UPI Gateway Live Integration** | **₹1,199 one-time** | Live payment link / dynamic UPI QR webhook reconciliation directly inside POS & repair invoices. |
| **Legacy Data Migration** *(Marg / Busy / Vyapar / Excel)* | **₹1,499 – ₹2,999 one-time** | Cleanup & import of historical customer/supplier ledgers, multi-year IMEI history, and SKU catalogs from legacy software. |
| **Custom Print Format / Report / Workflow Tweak** *(Tally Export & Role Locks)* | **₹1,499 – ₹4,499 per deliverable** | Custom A5/thermal/sticker templates, Excel/CSV/Tally XML export endpoints, or custom route-level role restrictions for cashiers/techs. |
| **Dedicated On-Site Showroom Training & Setup** *(Major Cities)* | **₹2,999/day** *(+ travel & stay at actuals)* | In-person engineer visit for multi-counter POS, scanner, thermal printer, and repair desk rollout. |

---

## 6. Indian Market Positioning & ROI Justification

### How `thrumble.mobile-shop` Compares in India

| Solution | Typical Price Range | Cloud Hosting | 15-Digit IMEI Lifecycle + Transfers | Trade-In Grading + 11-Stage Repair | GST + Double-Entry GL |
|---|---|---|---|---|---|
| **Vyapar** | ~₹1,000–₹1,500/mo *(single-device/basic)* | Desktop / limited sync | Basic serials; no branch IMEI transfers | ❌ No diagnostic buyback or 11-stage repair | Basic billing only |
| **Busy / Marg Mobile** | ~₹1,500–₹3,500/mo *(+ AMC / server)* | Local PC or paid RDP/cloud | Dated UI; complex multi-branch setup | ❌ Add-on/rudimentary repair tracking | Complex legacy UI |
| **SwilERP** | ~₹2,000–₹3,500+/mo *(+ hosting/support)* | Paid cloud / local server | Yes, higher learning curve | Limited trade-in & storefront workflows | Retail ERP focus |
| **`thrumble.mobile-shop`** | **₹449 – ₹1,649/mo** *(~₹374–₹1,374/mo annual)* | **✅ Free Indian Cloud Hosting** | **✅ End-to-end IMEI1/2 audit + transfers** | **✅ Built-in 4-pt Buyback + 11-Stage Repair + Storefront** | **✅ GSTR-1 Table 12 + Balanced Double-Entry GL** |

### Concrete ROI for an Indian Mobile Retailer (Growth Plan: ₹899/mo or ~₹749/mo Annual)
Even a mid-sized single or 2-branch mobile showroom handling **120–250 handsets/month** and **40–80 repairs/month** sees immediate payback (less than **₹30/day** on Monthly or **~₹25/day** on Annual):
1. **Stop Just 1 Missing/Double-Sold IMEI or Stock Leak per Year:** A single mid-range smartphone error (₹18,000–₹25,000) equals **20–28 months** of Growth subscription (or **2+ years** on the ₹8,990/yr annual plan). Strict GRN IMEI count validation and immutable `imei_movements` logs prevent duplicate entry and staff shrinkage.
2. **Capture Just 1 Extra Trade-In / Refurbished Deal per Month:** Structured 4-point buyback grading (`A_flawless` to `defective`) and instant POS voucher deduction typically protect **₹1,500–₹3,000 extra margin per phone**—just **1 deal/month** pays for the entire ₹899/mo Growth subscription with profit to spare.
3. **Eliminate Repair Spare-Part Leakage:** Automatic stock deduction when a screen/battery is added to a `REP-` job card recovers **₹3,000–₹8,000/month** in unbilled spare parts.
4. **Save ₹1,500–₹3,000/month in Server & CA Reconciliation Hours:** Free Indian managed hosting + ready-to-file GSTR-1 Table 12 HSN summaries cut hosting bills to **₹0** and slash monthly GST filing effort.

---

## 7. Billing Terms, GST & Frequently Asked Questions

### Billing & Commercial Terms
- **Currency & GST:** All listed prices are in **INR (`₹`)**, exclusive of **18% GST** (SAC `998314`). Full GST Tax Invoices with your GSTIN are issued for 100% Input Tax Credit (ITC).
- **Accepted Payment Modes:** UPI, NEFT / RTGS / IMPS, Debit & Credit Cards, and Account-Payee Cheque *(Cheque accepted for Annual plans only; activation upon clearance)*.
- **Upgrades & Downgrades:** Upgrade anytime (Starter → Growth → Enterprise) with pro-rata credit for your unused billing days and **zero data loss**. Downgrades take effect at the next billing renewal cycle.
- **100% Data Ownership & Exit Guarantee:** Your customer list, IMEI records, invoices, and accounting entries belong strictly to you. Upon cancellation, we provide a clean database/table export upon request within 15 days.
- **Cancellation Policy:** Monthly subscriptions can be cancelled anytime before the next renewal date (no lock-in contracts). Annual plans are billed upfront at the discounted 10-month rate and remain active until the end of the 12-month term.

### Frequently Asked Questions (FAQ)

**1. Can I start on Starter (₹449/mo) and add Repair & Trade-In later when I upgrade to Growth (₹899/mo)?**  
Yes. Your existing products, 15-digit IMEI history, suppliers, customers, and GST invoices carry over seamlessly when you upgrade to **Growth** or **Enterprise**—no re-installation or re-import required.

**2. Does `thrumble.mobile-shop` work with my existing 80mm thermal printer and barcode/IMEI scanner?**  
Yes. Any standard USB/Bluetooth barcode scanner (which acts as keyboard input) works out of the box with our **1-Scan IMEI Auto-Add POS**, and both **80mm thermal receipts** and **A4 Section 31 GST Tax Invoices** print cleanly via browser print / Save-as-PDF without needing special proprietary hardware.

**3. Is my IMEI, customer, and GST billing data safe if my shop computer crashes or loses internet temporarily?**  
Because your data lives on **Thrumble's Free Managed Indian Cloud** (Mumbai/Hyderabad) with **daily encrypted backups**, a damaged shop PC or laptop will never lose a single IMEI record or invoice—just log in from another PC, tablet, or phone and resume billing immediately.

**4. How does the Public Storefront WhatsApp catalog work? Do I need a paid WhatsApp Business API?**  
On **Growth** and **Enterprise**, your `/shop` storefront works immediately out of the box with **zero extra API fees** using pre-filled `wa.me/+91` click-to-chat inquiry links for product sales, trade-in quotes, and repair bookings. If you later want automated background WhatsApp/DLT SMS notifications sent automatically on invoice or repair completion, you can add our **WhatsApp Business Cloud API & DLT SMS Add-On**.

**5. My CA asks for HSN-wise GSTR-1 Table 12 summaries and proper CGST/SGST vs. IGST splits. Is that included?**  
Yes. Automatic intra-state (`CGST + SGST`) vs. inter-state (`IGST`) tax calculation by 2-digit state code is built into **all plans**, and **Growth / Enterprise** include the dedicated **Indian GSTR-1 Report & Table 12 HSN/SAC Summary** (`85171300`, `998713`, etc.) ready for your CA.
