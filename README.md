<div align="center">

# Calimax ERP

### Trading, Wholesale and Distribution, from purchase order to payment collected

A full-stack ERP for distributors: multi-warehouse inventory, serial and batch traceability,
credit-controlled sales, delivery management and double-entry accounting.

![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4?logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB%20%2F%20MySQL-60%20tables-003545?logo=mariadb&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-0B6E7F)

**Designed and built by [Mohammed Jamaal Rushdi](https://github.com/mojamaal), AI Full Stack Engineer**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jamaal-rushdi-54ab27282)
[![Email](https://img.shields.io/badge/Email-Contact%20me-EA4335?logo=gmail&logoColor=white)](mailto:jamaalrushdi@gmail.com)

![Executive dashboard](docs/screenshots/dashboard.png)

</div>

---

## About Me

Hi, I'm **Mohammed Jamaal Rushdi**, an **AI Full Stack Engineer**.

I like turning messy, real-world business operations into software that people can use without a manual. Calimax shows how I work: start from how the business actually runs, model it faithfully in the database, protect the rules in the backend, and make every screen tell the user what to do next.

| What I bring | Where you can see it in this project |
|---|---|
| **Domain modelling** | Orders, deliveries, invoices and payments are separate events, so shortages, rejections and part-payments are never lost |
| **Backend engineering** | Transactional stock and ledger engines with row locking and balanced journal posting |
| **Database design** | A 60-table relational schema covering procurement, inventory, sales, traceability and finance |
| **UI / UX design** | Guided workflows, live credit and stock checks, and role-specific work queues |
| **Attention to correctness** | Stock, receivables and payables are designed to reconcile with the general ledger |

**Interested in working together? Let's talk.**

| | |
|---|---|
| **Email** | [jamaalrushdi@gmail.com](mailto:jamaalrushdi@gmail.com) |
| **LinkedIn** | [linkedin.com/in/jamaal-rushdi-54ab27282](https://www.linkedin.com/in/jamaal-rushdi-54ab27282) |
| **GitHub** | [github.com/mojamaal](https://github.com/mojamaal) |

---

## The Problem It Solves

A distributor does not run on checkout transactions. It runs on **customer orders, bulk purchasing, stock availability, credit terms, deliveries and collections**. Spreadsheets struggle to answer questions such as *"Who owes us money, which customers received this batch, and where is serial number DELL-SN-0003 now?"* Calimax answers them in a few clicks.

```mermaid
flowchart LR
    A[Purchase order] --> B[Approval] --> C["Goods received<br/>batch / serial"] --> D[Supplier invoice matched] --> E[Supplier payment]
    C --> F[(Warehouse stock)]
    G["Sales order<br/>credit check"] --> H["Pick (FEFO)"] --> I[Dispatch] --> J[Proof of delivery] --> K[Invoice] --> L[Collection]
    F --> H
    K --> M[(General ledger)]
    D --> M
```

---

## Product Tour

### Sales that protect cash flow
Customer-specific pricing, live stock availability and a live credit-exposure panel. Orders that break a credit rule are routed to a manager.

![New sales order with live credit check](docs/screenshots/new-sales-order.png)

| Approval workflow | Customer credit and ageing |
|---|---|
| ![Order awaiting approval](docs/screenshots/order-approval.png) | ![Customer account](docs/screenshots/customer-credit.png) |

### Warehouse operations
Earliest-expiry batches are suggested first, serial numbers are validated as they are scanned, and every delivery moves through pick, pack, dispatch and confirmation.

| FEFO picking | Goods receiving |
|---|---|
| ![FEFO picking screen](docs/screenshots/picking-fefo.png) | ![Goods receiving](docs/screenshots/goods-receiving.png) |
| **Fulfilment queue** | **Stock by warehouse** |
| ![Fulfilment queue](docs/screenshots/fulfilment-queue.png) | ![Multi-warehouse stock](docs/screenshots/stock-warehouses.png) |

### End-to-end traceability
Every serial number has a complete life story. A recalled batch shows which customers received it and what is still outstanding.

| Serial number lifecycle | Batch recall |
|---|---|
| ![Serial history and warranty](docs/screenshots/serial-history.png) | ![Batch recall report](docs/screenshots/batch-recall.png) |

![Expiry monitor](docs/screenshots/expiry-monitor.png)

### Finance and management insight

| Profit and loss | Receivables ageing |
|---|---|
| ![Profit and loss](docs/screenshots/profit-loss.png) | ![Receivables ageing](docs/screenshots/receivables.png) |
| **Sales representative performance** | **Printable tax invoice** |
| ![Sales reps](docs/screenshots/sales-reps.png) | ![Invoice](docs/screenshots/invoice.png) |

![Sign in](docs/screenshots/login.png)

<sub>All names and figures shown are fictional demo data.</sub>

---

## Features

| Module | Highlights |
|---|---|
| **Products and pricing** | Packaging conversions (1 carton = 24 bottles), customer-category and negotiated prices, bulk discounts, minimum order quantities |
| **Procurement** | Approval thresholds, partial and short deliveries, supplier invoice matching, returns to supplier |
| **Inventory** | Multiple warehouses, reservations, in-transit transfers, adjustments with approval, stock counts, low-stock alerts, valuation |
| **Batch / lot** | Expiry control, FEFO or FIFO allocation, quarantine, recalls with customer tracing |
| **Serial numbers** | Registration at receiving, allocation at picking, lifecycle timeline, warranty claims and replacements |
| **Sales and delivery** | Credit control, partial fulfilment, driver and vehicle assignment, proof of delivery, rejected-goods handling |
| **Receivables** | Cash and credit invoices, payment allocation, credit notes, statements, ageing |
| **Accounting** | Double-entry general ledger, trial balance, profit and loss, balance sheet, tax summary, expenses, cash and bank |
| **Management** | Filterable dashboard, sales targets, CSV exports, audit log |

---

## Engineering Highlights

- **One stock ledger.** Quantity changes pass through a central engine that records each movement with a running balance.
- **Accounting by design.** Receipts, dispatches, invoices, payments, returns and write-offs post balanced journal entries automatically.
- **Safe under concurrency.** Database transactions, row-level locks and atomic document numbering.
- **Security.** PDO prepared statements, password hashing, CSRF protection, output escaping, hardened sessions, login throttling and role-based permissions for seven roles.
- **Realistic demo data.** The seeder runs the real business workflows to build its history.
- **Lightweight.** No framework and no build step: PHP, SQL, CSS and vanilla JavaScript.

```
includes/    domain engines: inventory, sales, purchasing, accounting, reporting, auth
catalog/     products, categories, price lists
sales/       customers, orders, deliveries, invoices, collections, returns
warehouse/   fulfilment, stock, transfers, adjustments, counts
trace/       serials, batches, expiry, recalls, warranty
purchasing/  suppliers, purchase orders, receiving, bills, payments
finance/     expenses, cash book, ageing, ledger, statements
reports/     sales, inventory and tax reports
reps/        sales representative performance
api/         search, pricing, credit and serial validation endpoints
database/    schema, installer and demo seeder
```

---

## Running Locally (evaluation only)

Requires PHP 8.1+ and MariaDB or MySQL (for example XAMPP), with the project in `htdocs/calimax`.

```bash
php database/install.php          # creates the calimax database with demo data
```

Open `http://localhost/calimax/`.

| Role | Username | Password |
|---|---|---|
| Owner / Director | `admin` | `admin123` |
| Sales Manager | `nimal` | `demo123` |
| Sales Representatives | `kasun`, `dilani`, `ruwan` | `demo123` |
| Procurement | `sanduni` | `demo123` |
| Warehouse Manager / Staff | `mahesh` / `pradeep` | `demo123` |
| Accounts | `ayesha` | `demo123` |

These are demo credentials for local use only.

---

## License

**Copyright (c) 2026 Mohammed Jamaal Rushdi. All Rights Reserved.**

This repository is published for **portfolio viewing only**. It is **not open source**. Commercial use, copying, modification, redistribution and deployment are prohibited without prior written permission. See [LICENSE](LICENSE).
