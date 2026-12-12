# Celeste Requirements

Business requirements for the Celeste Aesthetic Clinic software, starting with a multi-branch stock management system. The current Rajagiriya branch tracks stock in a spreadsheet, and these documents define the system that replaces it.

## Documents

| Document | Description |
|---|---|
| [Stock-Manager-Business-Requirements.md](./Stock-Manager-Business-Requirements.md) | Requirements for the multi-branch stock management system (version 2.0) |

## What the stock system covers

- **Authentication and authorization** with Owner, Admin and Employee roles.
- **Multiple branches**, added and managed by Owners.
- **Stock Management page** with one tab per branch.
- **Batches** for each stock item, recording unit price, added date and quantity.
- **Low-stock thresholds** per item.
- **Dashboard** for low-stock and out-of-stock items, plus usage statistics.
- **Distribution records** where "authorised by" is linked to a user account.
- **Migration** of the existing Rajagiriya spreadsheet data.

## Where to find things in the stock requirements

| Section | Topic |
|---|---|
| 3 | Roles and permission matrix |
| 4 | Business process |
| 5–6 | Authentication, authorization and branches |
| 7–9 | Stock page, batches and thresholds, distribution |
| 10 | Dashboard |
| 11 | Data model |
| 13 | Migration from the spreadsheet |
| 14 | Acceptance criteria |
| 15 | Assumptions and open questions |

## Status

Draft. Section 15 of the requirements lists assumptions that the business needs to confirm, such as the Admin and Employee permissions, the FIFO costing method and unit prices for existing stock.

## Source material

The original process is documented in `Celeste - Rajagiriya - Stock Manager.xlsx`, which sits one level above this folder:
- **Sheet1:** the stock ledger.
- **Sheet2:** the daily reception checklist.

## Conventions

- Documents are written in Markdown.
- Diagrams use [Mermaid](https://mermaid.js.org/), which renders on GitHub and in VS Code with a Mermaid-capable Markdown preview.
