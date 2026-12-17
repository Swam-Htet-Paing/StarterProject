# Migration Plan — `inventory`: `StockQuantity` → `OnHandQuantity, ReservedQuantity`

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
| Migration name               | ExpandInventory                                             |
| DDL we expect EF to generate | ALTER TABLE Products                                        |
| ADD OnHandQuantity int NULL, |                                                             |
| ReservedQuantity int NULL;   |                                                             |
| Nullable? Default?           | Nullable                                                    |
| Application behaviour change | **None**                                              |

**How we prove the previous version still works** (command and expected last line):

```bash
bash scripts/verify-backward-compat.sh staging <image>@sha256:<previous digest> ends with PASS the previous version still works on the new schema.
```

Previous digest (from the Staging deployment record): `sha256:3f85cbdda8879a8d964fe351d697f6e53cbe2db713710569a9d56b801bd2286d________________`

## 3. Phase 2 · Migrate

|                                         |                                                                                                                                                                             |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pull request title                      | `feat(inventory): add on-hand and reserved quantities (expand)`                                                                                                           |
| Backfill statement                      | `UPDATE Products SET OnHandQuantity = StockQuantity, ReservedQuantity = 0 WHERE OnHandQuantity IS NULL`                                                                   |
| Is the backfill safe to run twice? Why? | **Yes.** After the first run, `OnHandQuantity` is no longer `NULL` for those rows, so running it again makes no further changes.                                  |
| What the new code **writes**      | Old column: `StockQuantity = OnHandQuantity - ReservedQuantity`; new columns: `OnHandQuantity` and `ReservedQuantity`.                                                |
| What the new code **reads**       | Read `OnHandQuantity` and `ReservedQuantity`;when they are `NULL`, fall back to `StockQuantity` and `0`, respectively. Available stock is on-hand minus reserved. |

**Why the old version keeps working during this phase:**

The old version still reads and writes `StockQuantity`, and we do not remove
that column during Migrate. The new version keeps `StockQuantity` in sync
with `OnHandQuantity - ReservedQuantity`. If either new value is `NULL`,
the new version falls back to `StockQuantity` and `0`.

## 4. Phase 3 · Contract

|                    |                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------- |
| Pull request title | ``refactor(inventory): drop StockQuantity (contract)``                                |
| DDL                | ``Make `OnHandQuantity` and `ReservedQuantity` NOT NULL; drop `StockQuantity```   |
| Earliest date      | `After Session 11, once every Contract precondition below is proven; before v1.0.0` |

**Preconditions — every box ticked, with evidence, before the pull request is merged:**

- [ ] No version that reads the old column is deployed in any environment — evidence: ________
- [ ] Drift query returns 0 in Staging — run on ________ by ________
- [ ] Drift query returns 0 in Production — run on ________ by ________
- [ ] Verified backup from the deployment that runs the Contract — file: ________

## 5. Drift

**Drift query** (copy from your brief):

```sql
SELECT COUNT(*) FROM Products
WHERE OnHandQuantity IS NULL
   OR ReservedQuantity IS NULL
   OR StockQuantity <> OnHandQuantity - ReservedQuantity;
```

**If it returns rows:** which column is the truth, and which statement repairs them?

**If it returns rows:** `OnHandQuantity` is the physical stock count. For rows where the old version changed `StockQuantity` by reserving stock, treat `StockQuantity` as the truth for available stock and repair the reservation:

```sql
UPDATE Products
SET ReservedQuantity = OnHandQuantity - StockQuantity
WHERE OnHandQuantity IS NOT NULL
  AND StockQuantity IS NOT NULL
  AND StockQuantity <= OnHandQuantity;
```

Investigate any rows where StockQuantity > OnHandQuantity; don’t apply this repair to those rows because it would make ReservedQuantity negative.

## 6. Evidence log

| Phase    | Pull request | Digest promoted                                                             | Staging    | Production | Proof                                                                                                                    |
| -------- | ------------ | --------------------------------------------------------------------------- | ---------- | ---------- | ------------------------------------------------------------------------------------------------------------------------ |
| Expand   | #26          | `sha256:3f85cbdda8879a8d964fe351d697f6e53cbe2db713710569a9d56b801bd2286d` | 2026-12-17 | 2026-12-17 | `verify-backward-compat.sh` PASS as in Run `50011443938`: “Previous version still works on the new schema” passed |
| Migrate  | #            | `sha256:…`                                                               | date       | date       | drift = 0                                                                                                                |
| Contract | #            | `sha256:…`                                                               | date       | date       | preconditions ticked                                                                                                     |
