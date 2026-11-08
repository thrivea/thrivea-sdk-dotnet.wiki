# Org units and org unit types

The organisation structure: **org unit types** (department, team, division…) and **org units** (the units themselves,
each of one or more types, with parents, siblings, managers and members).

| Operation | Scope |
|---|---|
| `GET /v1/org_unit_types`, `GET /v1/org_unit_types/{id}` | `read:org_unit_types` |
| `POST /v1/org_unit_types`, `PATCH /v1/org_unit_types/{id}`, `DELETE /v1/org_unit_types/{id}` | `write:org_unit_types` |
| `GET /v1/org_units`, `GET /v1/org_units/{id}` | `read:org_units` |
| `POST /v1/org_units`, `PATCH /v1/org_units/{id}`, `DELETE /v1/org_units/{id}` | `write:org_units` |

Every write takes an `Idempotency-Key` ([Conventions](Conventions#idempotency)). Every change sends the matching
[webhook event](Webhook-events).

## Org unit type

```json
{
  "object": "org_unit_type",
  "id": "orgut_01h2xcejqtf2nbrexx3vqjhp41",
  "name": "Department",
  "description": "A functional department",
  "hex_color": "#4F46E5",
  "status": 1,
  "created_at": "2026-01-10T09:00:00Z",
  "updated_at": "2026-01-10T09:00:00Z"
}
```

| Field | Type | Notes |
|---|---|---|
| `name` | string | Required on create. |
| `description` | string or null | |
| `hex_color` | string | `#RRGGBB`. Required on create. |
| `status` | integer | `1` active, `2` archived. Settable on update. |

```shell
curl https://api.thrivea.com/v1/org_unit_types \
  -H "Authorization: Bearer tk_live_…" -H "Idempotency-Key: hris-type-department" \
  -H "Content-Type: application/json" \
  -d '{ "name": "Department", "description": "A functional department", "hex_color": "#4F46E5" }'
```

```csharp
var type = await client.OrgUnitTypes.CreateAsync(
    new OrgUnitTypeCreateOptions { Name = "Department", Description = "A functional department", HexColor = "#4F46E5" },
    new RequestOptions { IdempotencyKey = "hris-type-department" });

await client.OrgUnitTypes.UpdateAsync(type.Id, new OrgUnitTypeUpdateOptions { Status = OrgUnitTypeStatus.Archived });
await client.OrgUnitTypes.DeleteAsync(type.Id);
```

## Org unit

```json
{
  "object": "org_unit",
  "id": "orgu_01h2xcejqtf2nbrexx3vqjhp41",
  "name": "Engineering",
  "description": null,
  "org_unit_type_ids": ["orgut_01h2xcejqtf2nbrexx3vqjhp41"],
  "parent_org_unit_ids": [],
  "sibling_org_unit_ids": [],
  "managers_criteria": { "includes": [ { "type": "ByEmployeeIds", "employeeIds": ["0199a1b2-…"] } ], "excludes": [] },
  "employees_criteria": { "includes": [ { "type": "ReportsTo", "value": true } ], "excludes": [] },
  "status": 1,
  "active_from": null,
  "active_to": null,
  "external_code": "ENG",
  "created_at": "2026-01-10T09:00:00Z",
  "created_by": "emp_…",
  "updated_at": "2026-03-02T11:20:00Z",
  "updated_by": "emp_…"
}
```

| Field | Type | Notes |
|---|---|---|
| `name` | string | Required on create. Unique within the workspace. |
| `description` | string or null | |
| `org_unit_type_ids` | ids `orgut_` | One or more types. |
| `parent_org_unit_ids`, `sibling_org_unit_ids` | ids `orgu_` | The place in the hierarchy. |
| `managers_criteria`, `employees_criteria` | criteria | Who manages and who belongs, see below. Read-only through the API today. |
| `status` | integer | `1` active, `2` archived, `3` pending (not yet active), `4` deleted. Settable on update. |
| `active_from`, `active_to` | timestamp or null | A unit that starts or ends on a date. |
| `manager_ids`, `employee_ids` | ids `emp_` | Create and update only. **Accepted but not applied yet**: see "Who belongs" below. |
| `public_id` | string or null | Your own short code shown in Thrivea. Create and update only. |
| `external_code` | string or null | Your system's id for the unit; keep it to match units on sync. |
| `created_by`, `updated_by` | id `emp_` | |

### Who belongs: criteria

Membership is a rule, not a list: `includes` minus `excludes`, each a list of criteria. Every criterion has a `type` and
that type's own fields, in camelCase: `ByEmployeeIds` (`employeeIds`, named people), `ReportsTo` (everyone who reports to
the unit's managers), `IsInOrgUnit` (`orgUnitId`), `HasJobPosition` (`jobPositionId`), `Everyone`, `None`, and the other
rules the Thrivea screens offer. Inside criteria, ids are plain GUIDs today, not prefixed ids.

**Today the API reads criteria but does not write them.** `manager_ids` and `employee_ids` are accepted on create and
update but not applied, and `managers_criteria` / `employees_criteria` cannot be sent in a body. Create the unit through
the API and set its managers and members in Thrivea, or wait for the fix (tracked as thrivea-docs#4325); this page will
say when writes work.

```shell
curl https://api.thrivea.com/v1/org_units \
  -H "Authorization: Bearer tk_live_…" -H "Idempotency-Key: hris-unit-ENG" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Engineering",
        "org_unit_type_ids": ["orgut_01h2xcejqtf2nbrexx3vqjhp41"],
        "external_code": "ENG"
      }'
```

```csharp
var unit = await client.OrgUnits.CreateAsync(
    new OrgUnitCreateOptions
    {
        Name = "Engineering",
        OrgUnitTypeIds = { type.Id },
        ExternalCode = "ENG"
    },
    new RequestOptions { IdempotencyKey = "hris-unit-ENG" });

await client.OrgUnits.UpdateAsync(unit.Id, new OrgUnitUpdateOptions { Name = "Engineering and Data" });
await client.OrgUnits.DeleteAsync(unit.Id); // { "id": "orgu_…", "object": "org_unit", "deleted": true }
```

### Listing

`limit`, `starting_after`, `ending_before`. No `updated_after` yet: subscribe to `org_unit.*` events for changes.

## Matching your units to Thrivea's

Keep your own id in `external_code` when you create a unit, and on every sync look the unit up by it in your own
mapping table. There is no filter by `external_code` yet, so build the mapping once from a full list and keep it current
from the `org_unit.created` and `org_unit.deleted` events.
