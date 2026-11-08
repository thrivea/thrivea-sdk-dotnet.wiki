# Employees

The people in the workspace, as the key's person may see them. Read-only.

| Operation | Scope |
|---|---|
| `GET /v1/employees` | `read:employees` |
| `GET /v1/employees/{id}` | `read:employees` |

## The object

```json
{
  "object": "employee",
  "id": "emp_01h2xcejqtf2nbrexx3vqjhp41",
  "first_name": "Ana",
  "middle_name": null,
  "last_name": "Anić",
  "display_name": "Ana Anić",
  "email_address": "ana.anic@example.com",
  "profile_picture_url": "https://…",
  "birth_date": null,
  "profile_cover_picture_url": null,
  "status": 2
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | id `emp_` | |
| `first_name`, `last_name`, `display_name` | string | |
| `middle_name`, `birth_date` | string or null | Returned only when the key's person may see those fields in Thrivea (field-level permissions); otherwise null. |
| `email_address` | string | The work e-mail the person signs in with. |
| `profile_picture_url`, `profile_cover_picture_url` | string or null | |
| `status` | integer | `1` invited, `2` active, `3` deactivated, `4` pending deactivation (still working, with a deactivation date set). A value you do not know is a status added later; treat it as "other". |

## List

```shell
curl "https://api.thrivea.com/v1/employees?limit=100" -H "Authorization: Bearer tk_live_…"
```

Paging: `limit` (1–100), `starting_after`, `ending_before`. No filters yet; for a sync, subscribe to the `employee.*`
[webhook events](Webhook-events) and fetch the employee the event names.

```csharp
await foreach (var employee in client.Employees.ListAutoPagingAsync())
{
    if (employee.Status == EmployeeStatus.Active) { … }
}
```

## Retrieve

```shell
curl https://api.thrivea.com/v1/employees/emp_01h2xcejqtf2nbrexx3vqjhp41 -H "Authorization: Bearer tk_live_…"
```

```csharp
var employee = await client.Employees.GetAsync("emp_01h2xcejqtf2nbrexx3vqjhp41");
```

## Whose employees you see

The list is filtered by what the key's person may see in Thrivea, decided by the workspace's permission groups. A key
minted by an administrator with company-wide access lists everyone; a key minted by a manager lists their part of the
organisation. If people you expect are missing, the key's person lacks the permission, not the key the scope.
