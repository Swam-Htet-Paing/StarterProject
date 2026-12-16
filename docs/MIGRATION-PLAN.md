# Migration Plan — `<track>`: `<old column>` → `<new columns>`

Copy this file to `docs/MIGRATION-PLAN.md` in your team repository and fill in
every section. It is reviewed on MS Teams before Session 10 and graded in Lab 4.

Team: _1_____________________   Authors: Swam-Htet-Paing, Min Kaung San, Thar Linn Htet, Thu Ta Lin   Reviewed by: Swam Htet Paing

---

## 1. The change

|                                         |                                                                                                    |
| --------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Table                                   | `Products`                                                                                       |
| Old column                              | ``StockQuantity``                                                                                  |
| New column(s)                           | ``OnHandQuantity`` , ``ReservedQuantity``                                                         |
| Why the change is needed (one sentence) | Separate products physically available from the warehouse from units set for delivery or shipping. |

**What would happen if we did it in one step and then rolled the image back?**
Dropping `StockQuantity` would break the previous application because it reads and writes `StockQuantity`. Product requests, reserve requests and stock checks can fail after the rollback.


## 2. Phase 1 · Expand

|                              |                                                             |
| ---------------------------- | ----------------------------------------------------------- |
| Pull request title           | `feat(Inventory): add onhand and reserved units (expand)` |
| Migration name               | AddOnHandAndReservedUnits                                   |
| DDL we expect EF to generate | `ALTER TABLE Products ADD …`                             |
| Nullable? Default?           | Nullable                                                    |
| Application behaviour change | **None**                                              |

**How we prove the previous version still works** (command and expected last line):

```bash
bash scripts/verify-backward-compat.sh staging <image>@sha256:<previous digest> ends with PASS the previous version still works on the new schema.
```

Previous digest (from the Staging deployment record): `sha256:fb5c87e431e7861a6631c3243911a5a7cfdcdd2e4425e3a986af529be6cba1f6________________`

## 3. Phase 2 · Migrate

|                                         |                                                |
| --------------------------------------- | ---------------------------------------------- |
| Pull request title                      | `feat(product-status): … (migrate)`         |
| Backfill statement                      | `UPDATE Products SET … WHERE … IS NULL`    |
| Is the backfill safe to run twice? Why? |                                                |
| What the new code **writes**      | old column = … ; new column(s) = …           |
| What the new code **reads**       | new column(s); when `NULL`, falls back to … |

**Why the old version keeps working during this phase:**

## 4. Phase 3 · Contract

|                    |                                                  |
| ------------------ | ------------------------------------------------ |
| Pull request title | `refactor(<track>): drop … (contract)`        |
| DDL                | `ALTER COLUMN … NOT NULL`; `DROP COLUMN …` |
| Earliest date      |                                                  |

**Preconditions — every box ticked, with evidence, before the pull request is merged:**

- [ ] No version that reads the old column is deployed in any environment — evidence: ________
- [ ] Drift query returns 0 in Staging — run on ________ by ________
- [ ] Drift query returns 0 in Production — run on ________ by ________
- [ ] Verified backup from the deployment that runs the Contract — file: ________

## 5. Drift

**Drift query** (copy from your brief):

```sql

```

**If it returns rows:** which column is the truth, and which statement repairs them?

## 6. Evidence log

| Phase    | Pull request | Digest promoted | Staging | Production | Proof                              |
| -------- | ------------ | --------------- | ------- | ---------- | ---------------------------------- |
| Expand   | #            | `sha256:…`   | date    | date       | `verify-backward-compat.sh` PASS |
| Migrate  | #            | `sha256:…`   | date    | date       | drift = 0                          |
| Contract | #            | `sha256:…`   | date    | date       | preconditions ticked               |
