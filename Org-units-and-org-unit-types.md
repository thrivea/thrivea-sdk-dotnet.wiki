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
  "managers_criteria": { "includes": [ { "type": "by_employee_ids", "employee_ids": ["emp_01h2xcejqtf2nbrexx3vqjhp41"] } ], "excludes": [] },
  "employees_criteria": { "includes": [ { "type": "reports_to" } ], "excludes": [ { "type": "by_employee_ids", "employee_ids": ["emp_01h2xcejqtf2nbrexx3vqjhp49"] } ] },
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
| `managers_criteria`, `employees_criteria` | criteria | Who manages and who belongs, as rules. See below. |
| `status` | integer | `1` active, `2` archived, `3` pending (not yet active), `4` deleted. Settable on update. |
| `active_from`, `active_to` | timestamp or null | A unit that starts or ends on a date. |
| `manager_ids`, `employee_ids` | ids `emp_` | Create and update only. The shortcut for "these people": each becomes one `by_employee_ids` rule. |
| `public_id` | string or null | Your own short code shown in Thrivea. Create and update only. |
| `external_code` | string or null | Your system's id for the unit; keep it to match units on sync. |
| `created_by`, `updated_by` | id `emp_` | |

### Who manages and who belongs: criteria

Membership is a rule, not a list: the people matched by any rule in `includes`, minus the people matched by any rule in
`excludes`. Every rule is `{ "type": "…" }` plus, for the rules that take one, a single argument field. The fields a rule
does not take are left out.

| `type` | Argument | Matches |
|---|---|---|
| `everyone` | | everyone in the workspace |
| `none` | | nobody |
| `by_employee_ids` | `employee_ids`, `emp_` ids | the people named |
| `reports_to` | | the people who report to the unit's managers |
| `is_in_org_unit` | `org_unit_id`, an `orgu_` id | the members of that unit |
| `has_job_position` | `job_position_id`, a `pos_` id | the people in that job position |
| `works_at_same_site` | `site_id`, a `site_` id | the people at that site |
| `is_direct_manager`, `is_indirect_manager`, `is_org_unit_manager`, `is_hrbp`, `is_buddy`, `is_it_admin`, `is_self` | | the role-based rules the Thrivea screens offer |
| `is_in_permission_group` | `permission_group_id`, a GUID | the members of that permission group |
| `has_permission` | `permission_name` | the people who hold that permission |
| `has_erb_scalar_field` | `erb_field_id`, a GUID | the people with a value in that employee record field |

A rule added to Thrivea later reads back under its own snake_case name; ignore a `type` you do not know. Sending an
unknown `type`, or a rule without its argument, is `400` naming the field, such as `employees_criteria.includes[0].employee_ids`.

**Writing.** On create and update, send `managers_criteria` / `employees_criteria`, or the shortcuts `manager_ids` /
`employee_ids` (lists of `emp_` ids; each becomes one `by_employee_ids` rule). Criteria and the shortcut for the same side
together is `400` (`param: manager_ids`). A unit created with neither has no managers and no members until you set them.

```shell
curl https://api.thrivea.com/v1/org_units \
  -H "Authorization: Bearer tk_live_…" -H "Idempotency-Key: hris-unit-ENG" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Engineering",
        "org_unit_type_ids": ["orgut_01h2xcejqtf2nbrexx3vqjhp41"],
        "manager_ids": ["emp_01h2xcejqtf2nbrexx3vqjhp41"],
        "employee_ids": ["emp_01h2xcejqtf2nbrexx3vqjhp42", "emp_01h2xcejqtf2nbrexx3vqjhp43"],
        "external_code": "ENG"
      }'
```

```csharp
var unit = await client.OrgUnits.CreateAsync(
    new OrgUnitCreateOptions
    {
        Name = "Engineering",
        OrgUnitTypeIds = { type.Id },
        ManagerIds = { "emp_01h2xcejqtf2nbrexx3vqjhp41" },
        EmployeeIds = { "emp_01h2xcejqtf2nbrexx3vqjhp42", "emp_01h2xcejqtf2nbrexx3vqjhp43" },
        ExternalCode = "ENG"
    },
    new RequestOptions { IdempotencyKey = "hris-unit-ENG" });

await client.OrgUnits.UpdateAsync(unit.Id, new OrgUnitUpdateOptions { Name = "Engineering and Data" });
await client.OrgUnits.DeleteAsync(unit.Id); // { "id": "orgu_…", "object": "org_unit", "deleted": true }
```

### Updating

`PATCH` merges with the stored unit: a field you do not send keeps its value, a list you do not send keeps its members,
and who manages or belongs changes only when you send criteria or the shortcut for that side. `status` (`1` active, `2`
archived, `3` pending) is honoured when the unit has no `active_from` / `active_to`; with dates, the dates decide, as on
the screens. Deleting is `DELETE`, and `"status": 4` is `400`. A unit that does not exist or was deleted is `404`.

```shell
curl -X PATCH https://api.thrivea.com/v1/org_units/orgu_01h2xcejqtf2nbrexx3vqjhp41 \
  -H "Authorization: Bearer tk_live_…" -H "Idempotency-Key: hris-unit-ENG-v7" \
  -H "Content-Type: application/json" \
  -d '{ "employees_criteria": { "includes": [ { "type": "is_in_org_unit", "org_unit_id": "orgu_01h2xcejqtf2nbrexx3vqjhp50" } ], "excludes": [] } }'
```

### Listing

`limit`, `starting_after`, `ending_before`. No `updated_after` yet: subscribe to `org_unit.*` events for changes.

## Matching your units to Thrivea's

Keep your own id in `external_code` when you create a unit, and on every sync look the unit up by it in your own
mapping table. There is no filter by `external_code` yet, so build the mapping once from a full list and keep it current
from the `org_unit.created` and `org_unit.deleted` events.
