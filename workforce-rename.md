# Renaming the Workforce module (proposal 2026-11-07, not decided, not coded)

The user asked on 2026-11-07 whether "Workforce" is the right name, because it is easily confused with **ONESIS Workspace** (the company
application) and it says more than the module holds. This document gathers the proposal of that conversation, checked against the code and
the benchmark of the same day (`benchmark-erp-workforce.md`, with SunFish). Nothing here is decided until the user answers section 7.

## 1. Why rename

- **Collision.** ONESIS Workforce (a licensed module) and ONESIS Workspace (an application) both start with "Work" and have the same length;
  they get mixed up in speech, in documents and in a code search.
- **Too broad.** The context holds two things only: **manpower plans** (`Plan`, `PlanLine`, months) and **requisitions** (`Requisition`,
  amendments, counters, documents). Employee data is the separate module Employee (#13), so "workforce" promises more than it delivers.
- **The menu.** The Workspace group "Workforce" is the only English group of a sidebar that is otherwise Indonesian, and the item
  "Permintaan" can be mistaken for approval requests or check requests.

## 2. What the benchmark platforms call it

| Platform | Plan | Request to hire |
|---|---|---|
| Mekari Talenta | Manpower Planning | Requisition (new headcount, replacement) |
| SunFish HR (DataOn) | Manpower Planning | Recruitment Request |
| Workday | Headcount Plan | Job Requisition |
| SAP SuccessFactors | Workforce Planning, Position Management | Job Requisition |
| Oracle Fusion Cloud HCM | Workforce (EPM), Workforce Structures | Job Requisition |

The two local platforms say **manpower planning**; Indonesian HR practice says **MPP** (rencana kebutuhan tenaga kerja) and **FPTK** (formulir
permintaan tenaga kerja). The global platforms say **headcount** or **workforce planning**.

## 3. Candidates

| Name | For | Against |
|---|---|---|
| **Headcount** (proposed) | Exact for both halves (headcount plan, headcount requisition; Workday's term); unlike any other ONESIS name; one word like Talent, Assessment, Learning | Less familiar to local HR than MPP (solved by the Indonesian labels, section 4) |
| Manpower | The local term (MPP; Talenta and SunFish) | Old-fashioned and gendered; clashes with the brand ManpowerGroup, risky as a product module name |
| Workforce Planning | The SAP and Oracle term; keeps the old word | Still starts with "Work", the collision stays |
| Staffing | Common abroad | In Indonesia it means outsourcing agencies; confused with Talent |
| Planning | Short | Too generic: Learning and Employee may plan too |
| Requisition | Exact for half the content | Leaves out the plan |

**Proposal: Headcount.** It stays right for the whole of `workforce-gap-analysis.md`: plans (N2, N3, B3, B14, S6, S7), requisitions (M2 to M5,
B2, B7, B9, B15, B17, B19, N7), monitoring and forecast (S2, S3, N4, B1: "headcount against actual", "headcount scenario"), costs (B13, B16,
B20: people costs, not the company budget, which would be a Finance module that receives the people costs). FTE (B8) and evergreen
requisitions (B10) fit too: headcount products support both.

## 4. Three layers, three names

| Layer | Today | Proposed |
|---|---|---|
| Product and licence (licence file, Console card, price list) | ONESIS Workforce, `workforce` | **ONESIS Headcount**, `headcount` |
| Code (context, namespace, tables, keys) | `src/Workforce`, `Src\Workforce`, `workforce_*`, `workforce.*` | `src/Headcount`, `Src\Headcount`, `headcount_*`, `headcount.*` |
| What users read (Workspace menu, page titles) | group "Workforce"; "Rencana tenaga kerja", "Permintaan", "Rencana dan permintaan grup" | group **"Perencanaan SDM"**; **"Rencana tenaga kerja"**, **"Permintaan tenaga kerja"**, **"Perencanaan SDM grup"**; the page titles add the local abbreviation: "Rencana tenaga kerja (MPP)", "Permintaan tenaga kerja (FPTK)" |

Other label sets for the user's choice: "Kebutuhan tenaga kerja" with "Rencana (MPP)" and "Permintaan (FPTK)", for customers used to the
abbreviations; or "Manpower planning" with "Rencana MPP" and "FPTK", for corporate HR teams. The module name appears to users only on the
licence card, the read-only notice and the product pages.

## 5. Boundary of the context (unchanged by the rename)

Items of the gap analysis that belong to other contexts stay there whatever the name: approval rules (S1, S5, N5, B5, B12, B18, B21) in
**Approval**; creating a new position (B3, its second half) in **Organization**, on an event "plan approved"; the pipeline and time to hire (B1,
S3) from **Recruitment** through a port, shown by **Dashboard**; current headcount and leavers (S4, B4, B11) from **Employee** through the
contract of `erp-employee-handoff.md` section 12. The rename does not move any of them.

## 6. What changes (inventory 2026-11-07)

| Area | Today | Count | How |
|---|---|---|---|
| PHP code | `src/Workforce` (88 files) and 55 files outside it (`src/Shared`, `app`, `routes`, `config`, `database`, `tests`) | 143 | Move the folder, rename the namespace and the classes named `Workforce*` |
| Tables | `workforce_plans`, `workforce_plan_lines`, `workforce_plan_line_months`, `workforce_requisitions`, `workforce_requisition_amendments`, `workforce_requisition_counters`, `workforce_requisition_documents` and their named indexes | 7 | New migration renaming the tables and the indexes (schema decision gate) |
| Company permissions | `workforce.plans.manage`, `.plans.view`, `.requisitions.create`, `.requisitions.view`, `.costs.view` | 5 | Data migration of the role grants and the **permission presets** of the companies, then `identity:sync-permissions` |
| Group permissions | `group.workforce.view`, `.manage`, `.costs.view` | 3 | Data migration of the group roles |
| Settings | `workforce.fiscal_year_start_month`, `workforce.requisition_number_mode`, `workforce.requisition_number_format` | 3 | Data migration of the stored values (group default and company override) |
| Approval subject types | `workforce.plan`, `workforce.requisition`, `workforce.requisition_amendment` | 3 | Data migration of the flows, their conditions and the instances |
| Audit actions and notification types | `workforce.plan_<action>`, `workforce.requisition_<action>` (built from the action of each event in `RecordWorkforceAuditEntries`) | one per action | Data migration of the audit log and of the notifications, or keep the old values readable (section 7, Q4) |
| Licence | `Module::Workforce` (`'workforce'`), `module:workforce` middleware, `modules` of `GET company/me` | 1 | New key; licence files issued again (they are issued again anyway for D8, `schema_version` 2) |
| Routes | `company/workforce/options`, `company/workforce/plans*`, `organization/workforce/plans*` (the `requisitions` routes have no prefix) | 3 groups | `company/headcount/*`, `organization/headcount/*`; Scramble cache, `pnpm api:refresh` |
| Front end (Workspace) | `components/workforce` (prefix `Workforce*`), `utils`, the store, the menu, i18n keys `workspace.menu.workforce*`, the module key `module: 'workforce'` | 50 files | Rename with the API; the page paths (`/rencana-tenaga-kerja`, `/permintaan`) stay |
| Console | the licence card and the group page read the module key | few | With the API |
| Docs | 28 files mention Workforce | 28 | Design docs updated; analysis docs keep their dated text with a note |
| Arch test | `tests/Arch/LayersTest.php` maps the context | 1 | With the move; the module map of K1 (`module-contracts.md`) |

## 7. Timing

Now is the cheapest moment: no go-live, no customer licence, and the licences are issued again for D8 in any case. After go-live every key of
section 6 sits in production data and in licence files, and the rename needs a transition period.

Proposed order, one coding session: (1) the code move and the namespace (no behaviour change; Arch tests); (2) one migration for the tables and
one for the stored keys; (3) the licence key, the routes and the API documents; (4) the front end and the Console; (5) the design docs.

## 8. Open (for the user)

- **Q1. Name:** Headcount (proposed), or another candidate of section 3.
- **Q2. Labels:** "Perencanaan SDM" set (proposed), the "Kebutuhan tenaga kerja" set, or the "Manpower planning" set (section 4).
- **Q3. Depth:** the whole of section 6 (proposed: product, code, tables, keys and routes together), or the product name and the labels only,
  leaving `workforce` in the code.
- **Q4. Stored history:** rewrite the old audit actions and notifications to the new keys (proposed: one consistent vocabulary), or keep them
  and map both when reading.
