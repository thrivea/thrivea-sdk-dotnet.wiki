# Cost centers

Cost centers and the job positions charged to them.

| Operation | Scope |
|---|---|
| `GET /v1/cost_centers`, `GET /v1/cost_centers/{id}` | `read:cost_centers` |
| `POST /v1/cost_centers`, `PATCH /v1/cost_centers/{id}` | `write:cost_centers` |

There is no delete; a cost center that is no longer used is reported with `active: false`.

## The object

```json
{
  "object": "cost_center",
  "id": "cc_01h2xcejqtf2nbrexx3vqjhp41",
  "code": "CC-1200",
  "job_position_ids": ["pos_01h2xcejqtf2nbrexx3vqjhp41"],
  "active": true,
  "created_at": "2026-02-01T08:00:00Z",
  "updated_at": "2026-02-01T08:00:00Z"
}
```

| Field | Type | Notes |
|---|---|---|
| `code` | string | The code finance knows. Required on create. |
| `job_position_ids` | ids `pos_` | The job positions charged to this cost center. |
| `active` | boolean | |
| `updated_at` | timestamp | Bumped on every change, including a change to `job_position_ids`. |

## List, with incremental sync

```shell
curl "https://api.thrivea.com/v1/cost_centers?updated_after=2026-11-01T00:00:00Z&limit=100" \
  -H "Authorization: Bearer tk_live_…"
```

`updated_after` returns the cost centers whose `updated_at` is at or after that instant, so a nightly sync asks only for
what changed. Paging: `limit`, `starting_after`.

```csharp
await foreach (var costCenter in client.CostCenters.ListAutoPagingAsync(new CostCenterListOptions { UpdatedAfter = lastSync }))
{
    …
}
```

## Create and update

```shell
curl https://api.thrivea.com/v1/cost_centers \
  -H "Authorization: Bearer tk_live_…" -H "Idempotency-Key: erp-cc-1200" \
  -H "Content-Type: application/json" \
  -d '{ "code": "CC-1200", "job_position_ids": ["pos_01h2xcejqtf2nbrexx3vqjhp41"] }'
```

```csharp
var costCenter = await client.CostCenters.CreateAsync(
    new CostCenterCreateOptions { Code = "CC-1200", JobPositionIds = { "pos_01h2xcejqtf2nbrexx3vqjhp41" } },
    new RequestOptions { IdempotencyKey = "erp-cc-1200" });

await client.CostCenters.UpdateAsync(costCenter.Id, new CostCenterUpdateOptions { Code = "CC-1201" });
```
