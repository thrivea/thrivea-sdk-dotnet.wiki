# Webhook endpoints

Where Thrivea posts [webhook events](Webhook-events). An endpoint is an `https` URL, the event types it wants, and a
signing secret you get once.

| Operation | Scope |
|---|---|
| `GET /v1/webhook_endpoints`, `GET /v1/webhook_endpoints/{id}` | `read:webhook_endpoints` |
| `GET /v1/webhook_endpoints/event_types` | `read:webhook_endpoints` |
| `POST /v1/webhook_endpoints`, `PATCH /v1/webhook_endpoints/{id}`, `DELETE /v1/webhook_endpoints/{id}` | `write:webhook_endpoints` |

## The object

```json
{
  "object": "webhook_endpoint",
  "id": "we_01h2xcejqtf2nbrexx3vqjhp41",
  "url": "https://www.example.com/thrivea/webhook",
  "description": "Org structure sync",
  "enabled": true,
  "event_types": ["org_unit.created", "org_unit.updated", "org_unit.deleted", "job_opening.closed"],
  "created_at": "2026-11-08T08:00:00Z",
  "updated_at": null
}
```

| Field | Notes |
|---|---|
| `url` | `https` only, at most 2048 characters, and its host must resolve to **public** addresses only. A URL that points to a private, loopback, link-local or cloud metadata address is refused with `400` (`param: "url"`), and the check runs again before every delivery. |
| `description` | Optional, for your own records. |
| `event_types` | One or more of the types `GET /v1/webhook_endpoints/event_types` lists. An unknown one is `400` (`param: "event_types"`). An integration key asking for an `employee.*` event gets `403` with `permission_error` (`param: "event_types"`), on create and on update. |
| `enabled` | A disabled endpoint receives nothing; events raised meanwhile are not queued for it. Thrivea sets it to `false` itself when your endpoint answers `410 Gone`. |

## Create, and keep the secret

```shell
curl -i https://api.thrivea.com/v1/webhook_endpoints \
  -H "Authorization: Bearer tk_live_…" -H "Idempotency-Key: org-sync-endpoint" \
  -H "Content-Type: application/json" \
  -d '{
        "url": "https://www.example.com/thrivea/webhook",
        "description": "Org structure sync",
        "event_types": ["org_unit.created", "org_unit.updated", "org_unit.deleted", "job_opening.closed"],
        "enabled": true
      }'
```

The `201` response carries the signing secret **once**, in the header `Thrivea-Webhook-Secret`. Store it where you keep
secrets; Thrivea keeps it in a vault and cannot show it again. If it is lost, delete the endpoint and create it again.

```csharp
var endpoint = await client.WebhookEndpoints.CreateAsync(new WebhookEndpointCreateOptions
{
    Url = "https://www.example.com/thrivea/webhook",
    Description = "HRIS sync",
    EventTypes = { WebhookEventTypes.EmployeeCreated, WebhookEventTypes.OrgUnitCreated, WebhookEventTypes.OrgUnitUpdated, WebhookEventTypes.OrgUnitDeleted }
});
secrets.Store("thrivea-webhook-secret", endpoint.Secret!); // populated on create only
```

## Update, disable, delete

```shell
curl -X PATCH https://api.thrivea.com/v1/webhook_endpoints/we_01h2xcejqtf2nbrexx3vqjhp41 \
  -H "Authorization: Bearer tk_live_…" -H "Content-Type: application/json" \
  -d '{ "enabled": false }'
```

`PATCH` changes only the fields you send. Re-enable an endpoint Thrivea switched off with `{ "enabled": true }`. The
secret does not change on update.

```csharp
await client.WebhookEndpoints.UpdateAsync(endpoint.Id, new WebhookEndpointUpdateOptions { Enabled = false });
await client.WebhookEndpoints.DeleteAsync(endpoint.Id);
```

## Event types

```shell
curl https://api.thrivea.com/v1/webhook_endpoints/event_types -H "Authorization: Bearer tk_live_…"
```

```json
{
  "object": "webhook_event_types",
  "data": [
    "employee.created", "employee.updated", "employee.deleted",
    "org_unit.created", "org_unit.updated", "org_unit.deleted",
    "org_unit_type.created", "org_unit_type.updated", "org_unit_type.deleted",
    "job_opening.created", "job_opening.updated", "job_opening.published", "job_opening.unpublished",
    "job_opening.closed", "job_opening.reopened", "job_opening.archived"
  ]
}
```

The list is the one **this key** may subscribe to. For an integration key it leaves out the `employee.*` events.

```csharp
var eventTypes = await client.WebhookEndpoints.ListEventTypesAsync();
```

What each one carries, and how deliveries are signed and retried: [Webhook events](Webhook-events).
