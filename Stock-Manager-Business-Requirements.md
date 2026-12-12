# Business Requirements: Multi-Branch Stock Management System (Celeste Aesthetic Clinic)

**Version:** 2.0 (replaces the single-branch spreadsheet-based version)

**Source of current process:** `Celeste - Rajagiriya - Stock Manager.xlsx`
- Sheet1 is the "Main Product Store Manager Excel sheet".
- Sheet2 is the daily reception checklist that refers to it.

## 1. Purpose

Replace the single-branch Rajagiriya stock spreadsheet with a secure, multi-branch system. It must answer these questions for every branch:

- What stock do we hold now, and at what cost?
- When was stock received, at what unit price, and in which batch?
- Which room or reception took stock, when, and which user authorised it?
- Which items are low or out of stock and need re-ordering?
- How is stock being used?

## 2. Scope

**In scope**
- Authentication and role-based authorization (Owner, Admin, Employee).
- Multiple branches, created and managed by Owners.
- A Stock Management page with one tab per branch.
- Product stock tracked in batches, each with a unit price, added date and quantity.
- Stock distribution (release) records linked to user accounts.
- A per-item low-stock threshold with alerts.
- A dashboard showing low stock, out of stock and usage statistics.
- Migration of the existing Rajagiriya data.

**Out of scope (for this version)**
- Supplier management and purchase orders.
- Inter-branch stock transfers.
- Batch expiry tracking.
- Linking stock use to individual treatments or patients.
- Accounting integration.

## 3. Stakeholders and Roles

| Role | Description |
|---|---|
| **Owner** | Business owner(s). Full access across all branches, including branch and user management. |
| **Admin** | Branch manager or practice manager. Manages stock and employees for their assigned branch(es). |
| **Employee** | Reception and treatment staff. Day-to-day stock releases and read-only stock visibility for their branch. |

The receptionist, who acts as Practice Manager during opening hours, would normally hold the Admin or Employee role depending on the authority granted.

### 3.1 Permission matrix

(✔ = allowed, ✖ = not allowed. "Own branch" means a branch the user is assigned to.)

| Capability | Owner | Admin | Employee |
|---|---|---|---|
| Create, edit and deactivate branches | ✔ | ✖ | ✖ |
| Create and manage users and roles | ✔ (all) | ✔ (Employees in own branch) | ✖ |
| Assign users to branches | ✔ | ✖ | ✖ |
| Create and edit products (stock items) | ✔ | ✔ (own branch) | ✖ |
| Set low-stock threshold | ✔ | ✔ (own branch) | ✖ |
| Add stock batches (receipts) | ✔ | ✔ (own branch) | ✖ |
| Record stock distribution (release) | ✔ | ✔ (own branch) | ✔ (own branch) |
| Edit or void a recorded entry | ✔ | ✔ (own branch, with reason) | ✖ |
| View Stock Management tabs | ✔ (all branches) | ✔ (own branch) | ✔ (own branch, read-only except releases) |
| View dashboard | ✔ (all branches) | ✔ (own branch) | ✔ (own branch, alerts only) |
| View audit log | ✔ | ✔ (own branch) | ✖ |

> **Assumption:** This matrix is a proposed default and should be confirmed by the business (see Open Questions).

## 4. Business Process

```mermaid
flowchart TD
    A[User logs in] --> B{Role?}
    B -- Owner --> O[Manage branches, users and all stock]
    B -- Admin --> M[Manage stock for own branch]
    B -- Employee --> E[Release stock for own branch]

    E --> R1[Open Stock Management > branch tab]
    M --> R1
    O --> R1
    R1 --> R2[Record distribution<br/>item, qty, room, authorised by, date]
    R2 --> R3[System deducts from batches in FIFO order]
    R3 --> R4{Qty <= threshold?}
    R4 -- Yes --> R5[Low or out-of-stock alert on dashboard]
    R4 -- No --> R6[No alert]
    R5 --> R7[Admin or Owner re-orders from supplier]
    R7 --> R8[Delivery arrives]
    R8 --> R9[Admin records new batch<br/>qty, unit price, added date]
    R9 --> R4
```

### 4.1 Daily touchpoints (from the existing checklist)

| Time | Checklist step | System support |
|---|---|---|
| ~9:30 AM | Take room stock orders, release items, update the stock sheet | Record distributions |
| ~10:30 AM | Call suppliers for re-orders if necessary | Dashboard low-stock and out-of-stock list |
| ~10:50–11:30 AM | Check consumables and stationery needed for today and tomorrow | Stock tab and dashboard |
| ~3:30 PM | Second update of the stock sheet | Record distributions and new batches |

## 5. Authentication and Authorization

### 5.1 Authentication

| ID | Requirement |
|---|---|
| AUTH-1 | Users must sign in with a unique credential (email or username) and a password before accessing any page or data. |
| AUTH-2 | Passwords must be stored securely (salted hash only) and must meet a minimum complexity policy. |
| AUTH-3 | Sessions expire after a period of inactivity, and users can sign out. |
| AUTH-4 | After repeated failed sign-in attempts, the account is temporarily locked. |
| AUTH-5 | Users can change their own password, and Owners/Admins can reset a password for users they manage. |
| AUTH-6 | Deactivated users cannot sign in, but their historical records are preserved. |

### 5.2 Authorization

| ID | Requirement |
|---|---|
| AUTHZ-1 | Every user has exactly one role: Owner, Admin or Employee. |
| AUTHZ-2 | Access is enforced on the server for every action and data request, not only by hiding menu items. |
| AUTHZ-3 | Admins and Employees can access only the branches they are assigned to. Owners can access all branches. |
| AUTHZ-4 | Actions follow the permission matrix in section 3.1. |
| AUTHZ-5 | The system must always have at least one active Owner. |
| AUTHZ-6 | Security-relevant events are logged (sign-ins, failures, role changes, user changes, branch changes). |

## 6. Branch Management

| ID | Requirement |
|---|---|
| BR-1 | Only Owners can add, edit and deactivate branches (name, address, contact details, active status). |
| BR-2 | The existing Rajagiriya clinic is created as the first branch. |
| BR-3 | Each branch has its own stock, batches, distribution history, rooms and users. |
| BR-4 | Each branch maintains its own list of rooms or locations (for example Laser room, Hydra Facial Room, HIFU room, Reception, New room). Admins can edit this list for their branch. |
| BR-5 | A branch with history cannot be deleted, only deactivated. Deactivated branches are read-only. |
| BR-6 | Adding a branch creates a new tab on the Stock Management page. |

## 7. Stock Management Page

A single page with **one tab per branch**. Owners see a tab for every active branch. Admins and Employees see only their assigned branches. Each tab contains all stock details and functions for that branch.

```mermaid
flowchart LR
    P[Stock Management page] --> T1[Tab: Rajagiriya]
    P --> T2[Tab: Branch 2]
    P --> T3[Tab: Branch N]
    T1 --> S[Stock summary<br/>per item: balance, threshold, status]
    T1 --> I[Item detail]
    I --> BT[Batches<br/>added date, qty, unit price, remaining]
    I --> D[Distribution history<br/>date, room, authorised by, qty]
    T1 --> ACT[Actions<br/>add item, add batch, release stock, set threshold]
```

### 7.1 Each branch tab must provide

| ID | Requirement |
|---|---|
| STK-1 | A summary table of all stock items with: current balance, low-stock threshold, status (In stock / Low / Out of stock) and stock value. |
| STK-2 | Add and edit stock items (name, unit, threshold) with the permission rules in 3.1. |
| STK-3 | For each item, view all batches with added date, quantity received, unit price, quantity remaining and who added them. |
| STK-4 | Add a new batch (receipt) with quantity, unit price per item and added date (see section 8). |
| STK-5 | Record a distribution (release) with date, room or reception, authorising user and quantity (see section 9). |
| STK-6 | View the distribution history for each item, with filters by date range, room and user. |
| STK-7 | Visually flag items that are Low or Out of stock (for example colour or badge). |
| STK-8 | Search and filter the summary by name and status. |
| STK-9 | Export a branch's stock summary and history (for example CSV). |

## 8. Stock Items, Batches and Thresholds

### 8.1 Stock item

A stock item is a product tracked at a branch. The initial items migrated from the spreadsheet are:
- Moisturizing Mask (Collagen)
- Moisturizing Mask (Other)
- Paper Serviette
- Wet Wipes
- Bed Rolls (Paper)
- Bed Rolls (2 ply)
- Dr Pen A6 Cartridges
- Micro Needling Serums (Rejuvenation)
- Micro Needling Serums (Glow)
- Glove box
- Ultrasound Gel
- Shaving Razors
- Triticum Hair Serum
- Glow up Collagen Tablet Box
- Restor Gel
- Retinage
- Minogain

| Field | Rule |
|---|---|
| Name | Required and unique within a branch. A single consistent spelling is used everywhere. |
| Unit of measure | For example box, piece, roll, bottle. |
| Low-stock threshold quantity | Whole number ≥ 0, set **per stock item** (see 8.3). |
| Active flag | Inactive items are hidden from release but keep their history. |

### 8.2 Batch

Each stock item has one or more batches. A batch is created every time stock is received.

| Field | Rule |
|---|---|
| Stock item | Required. |
| Added date | Required. A valid date, defaulting to today. |
| Quantity received | Required. Positive whole number. |
| Unit price | Required. Cost per single item, ≥ 0, in the branch currency. |
| Quantity remaining | System-calculated: quantity received minus quantity released from the batch. |
| Added by | System-recorded user who created the batch. |

Rules:
- BAT-1: Batches are never merged. A different price or delivery means a new batch.
- BAT-2: When stock is released, quantity is deducted from batches in **first-in, first-out (FIFO)** order by added date, so the oldest batch is used first.
- BAT-3: Each release records which batch(es) it consumed, so the cost of each release is known.
- BAT-4: A batch's unit price and quantity cannot be edited once any stock has been released from it, except by an Admin or Owner with a recorded reason.

### 8.3 Low-stock threshold

| ID | Requirement |
|---|---|
| THR-1 | Each stock item has its own low-stock threshold quantity. |
| THR-2 | Current balance = sum of quantity remaining across all the item's batches. |
| THR-3 | Status is **Out of stock** when balance = 0. |
| THR-4 | Status is **Low stock** when 0 < balance ≤ threshold. |
| THR-5 | Status is **In stock** when balance > threshold. |
| THR-6 | Only Owners and Admins can change thresholds, and changes are logged. |

```mermaid
stateDiagram-v2
    [*] --> InStock
    InStock --> Low: balance <= threshold
    Low --> Out: balance = 0
    Low --> InStock: new batch, balance > threshold
    Out --> Low: new batch, balance <= threshold
    Out --> InStock: new batch, balance > threshold
    InStock --> Out: balance = 0
```

## 9. Stock Distribution (Release)

| Field | Rule |
|---|---|
| Stock item | Required, and must belong to the branch. |
| Date | Required. A valid date, defaulting to today. |
| Room or reception | Required. Chosen from the branch's room list. |
| **Authorised by** | Required. A **reference to a user account** in the branch (replaces the free-text name). Defaults to the signed-in user. |
| Quantity | Positive whole number. |
| Recorded by | System-recorded signed-in user and timestamp. |
| Batch allocation | System-assigned per BAT-2. |

| ID | Requirement |
|---|---|
| DIS-1 | A release cannot exceed the current balance. The system blocks it and shows the available quantity. |
| DIS-2 | "Authorised by" must be an active user assigned to the same branch. |
| DIS-3 | Releases cannot be deleted. An Admin or Owner can void or correct one with a reason, which restores the batch quantity and keeps an audit trail. |
| DIS-4 | If a release brings the balance to or below the threshold, the item's status updates immediately and appears on the dashboard. |

## 10. Dashboard

The dashboard is scoped by role. Owners see all branches and can switch between a combined view and a single branch. Admins and Employees see their own branch.

### 10.1 Alerts (all roles)

| ID | Requirement |
|---|---|
| DSH-1 | A list of **Out of stock** items by branch, showing the item and the date of the last release. |
| DSH-2 | A list of **Low stock** items by branch, showing balance versus threshold. |
| DSH-3 | Counts of in-stock, low and out-of-stock items. |
| DSH-4 | Alerts update as soon as stock changes. |

### 10.2 Usage and stock statistics (Owner and Admin)

| ID | Statistic |
|---|---|
| DSH-5 | Most-used items over a selectable period (day, week, month or custom). |
| DSH-6 | Usage over time for a selected item (trend chart). |
| DSH-7 | Usage by room or reception. |
| DSH-8 | Usage by authorising user. |
| DSH-9 | Total stock value on hand (remaining quantity × batch unit price) and value released in the period. |
| DSH-10 | Unit price history and average cost per item across batches. |
| DSH-11 | Estimated days of stock remaining for each item, based on recent average usage. |
| DSH-12 | Recent receipts (new batches) and recent releases. |
| DSH-13 | Items with no movement for a selectable period (slow-moving). |
| DSH-14 | Branch comparison of usage and stock value (Owner only). |

## 11. Data Model

```mermaid
erDiagram
    BRANCH ||--o{ USER_BRANCH : "has"
    USER ||--o{ USER_BRANCH : "assigned to"
    BRANCH ||--o{ ROOM : "has"
    BRANCH ||--o{ STOCK_ITEM : "stocks"
    STOCK_ITEM ||--o{ BATCH : "received as"
    STOCK_ITEM ||--o{ DISTRIBUTION : "released as"
    ROOM ||--o{ DISTRIBUTION : "receives"
    USER ||--o{ DISTRIBUTION : "authorises"
    USER ||--o{ BATCH : "adds"
    DISTRIBUTION ||--o{ DISTRIBUTION_BATCH : "allocated from"
    BATCH ||--o{ DISTRIBUTION_BATCH : "consumed by"

    BRANCH {
        id id PK
        string name
        string address
        bool is_active
    }
    USER {
        id id PK
        string name
        string login
        string password_hash
        enum role "Owner, Admin, Employee"
        bool is_active
    }
    USER_BRANCH {
        id user_id FK
        id branch_id FK
    }
    ROOM {
        id id PK
        id branch_id FK
        string name
    }
    STOCK_ITEM {
        id id PK
        id branch_id FK
        string name
        string unit
        int threshold_qty
        bool is_active
    }
    BATCH {
        id id PK
        id stock_item_id FK
        date added_date
        int qty_received
        int qty_remaining
        decimal unit_price
        id added_by FK
    }
    DISTRIBUTION {
        id id PK
        id stock_item_id FK
        date date
        id room_id FK
        id authorised_by FK "user"
        id recorded_by FK "user"
        int qty
    }
    DISTRIBUTION_BATCH {
        id distribution_id FK
        id batch_id FK
        int qty
    }
```

Derived values:
- **Current balance** = sum of `qty_remaining` across the item's batches.
- **Stock value** = sum of `qty_remaining × unit_price` across the item's batches.
- **Release cost** = sum of `qty × unit_price` across the release's batch allocations.

## 12. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Security | HTTPS only, secure password storage, server-side authorization checks, protection against common web attacks. |
| Auditability | Every create, edit, void and permission change records who did it and when. |
| Data integrity | Balances are always derived from batches, with no manually typed balances. Batch quantities cannot go negative. |
| Concurrency | Two users releasing the same item at the same time must not over-draw stock. |
| Usability | Releasing stock should take only a few steps, and work on a desktop at the reception and on a tablet. |
| Performance | The stock page and dashboard load within a few seconds for several branches and years of history. |
| Availability | Available during clinic opening hours, with regular backups. |
| Data retention | History is kept even when users, items or branches are deactivated. |

## 13. Migration from the Current Spreadsheet

| ID | Requirement |
|---|---|
| MIG-1 | Create the Rajagiriya branch, its rooms and the 17 stock items. |
| MIG-2 | Convert each historical "Stock Add-on" row into a batch. Unit price is **not recorded in the spreadsheet**, so it must be supplied by the business or marked "unknown" for history. |
| MIG-3 | Convert each historical distribution row into a release, mapped to a room and a user account. |
| MIG-4 | Map each staff name in the old "Authorised by" list (Awarjana, Rashmi, Piyumali, Nurasha, Dilki, Chathura sir, Lakmali) to a user account. Users who have left or have no login are created as inactive users so history is preserved. |
| MIG-5 | Clean the data before import: text dates (for example "26/10/2026"), missing dates (Moisturizing Mask (Collagen) release row 55, Shaving Razors row 369) and inconsistent product names. |
| MIG-6 | Reconcile balances after import. Each item's balance must equal the spreadsheet's total received minus total released. |
| MIG-7 | Opening thresholds must be provided by the business for each item. |

### 13.1 Known issues in the current spreadsheet that the new system removes

| Current issue | Resolved by |
|---|---|
| 7 balances are typed values, not formulas, and can go stale. | Balance derived from batches (THR-2). |
| Totals use fixed row ranges, so new rows below the range are missed. | Database-calculated totals. |
| Dates stored as text or missing. | Mandatory valid date fields. |
| "Authorised by" is a free-text or dropdown name. | Reference to a user account (section 9). |
| Product names spelled inconsistently. | Single item record with a unique name. |
| No low-stock indicator, and re-orders rely on judgement. | Per-item thresholds and dashboard alerts. |
| No unit cost or batch information. | Batches with unit price and added date. |
| Single branch only. | Multi-branch with a tab per branch. |
| No access control or audit trail. | Authentication, roles and audit log. |

## 14. Acceptance Criteria

1. A user cannot reach any page or data without signing in.
2. An Employee cannot create branches, users, items or batches, or change thresholds. An Admin cannot access other branches. Both are enforced on the server.
3. An Owner can add a branch and immediately sees a new tab for it on the Stock Management page.
4. Each branch tab shows only that branch's items, batches and history.
5. Adding a batch records quantity, unit price and added date, and increases the item's balance by the quantity.
6. A release deducts stock from the oldest batch first, and is blocked if it exceeds the balance.
7. "Authorised by" on a release is a user account and cannot be free text.
8. When a balance reaches the threshold or below, the item appears as Low stock on the dashboard. When it reaches 0, it appears as Out of stock.
9. The dashboard shows low-stock and out-of-stock items and the usage statistics in section 10, scoped to the viewer's role and branches.
10. Migrated balances for Rajagiriya match the spreadsheet totals.

## 15. Assumptions and Open Questions

| # | Question or assumption | Default used here |
|---|---|---|
| 1 | Permission matrix for Admin and Employee. | As in section 3.1. |
| 2 | Can one user be assigned to several branches? | Yes. |
| 3 | Is the product catalogue shared across branches or defined per branch? | Defined per branch, so each branch has its own items and thresholds. Owners may copy items to a new branch. |
| 4 | Costing method for releases. | FIFO. |
| 5 | Currency and unit price precision. | Single currency, two decimal places. |
| 6 | How should alerts be delivered? | On the dashboard only. Email or WhatsApp notifications are a possible future enhancement. |
| 7 | Should Employees record the "authorised by" user themselves, or is it always the signed-in user? | Defaults to the signed-in user, but can be changed to another user in the same branch. |
| 8 | Is unit price known for existing stock? | Not in the spreadsheet. It must be supplied by the business. |

## 16. Future Enhancements (optional)

- Inter-branch stock transfers.
- Supplier management and purchase orders, including suggested re-order quantities.
- Email or WhatsApp low-stock notifications.
- Batch expiry dates and expiry alerts.
- Link stock usage to treatments, to measure cost per treatment.
