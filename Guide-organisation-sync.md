# Guide: syncing the organisation

Keep another system, an HRIS, a directory, a BI warehouse, an ERP, in step with Thrivea's people and organisation
structure. Two directions, both with the same resources.

## Reading from Thrivea

Scopes: `read:employees`, `read:org_units`, `read:org_unit_types`, `read:cost_centers`, and both `webhook_endpoints`
scopes.

1. **Initial load.** Page through `GET /v1/org_unit_types`, `GET /v1/org_units`, `GET /v1/employees` and
   `GET /v1/cost_centers` with `limit=100`. Store Thrivea's ids next to your own.
2. **Subscribe.** Create a [webhook endpoint](Webhook-endpoints) for `employee.created`, `org_unit.created`,
   `org_unit.updated`, `org_unit.deleted`, `org_unit_type.created`, `org_unit_type.updated`, `org_unit_type.deleted`.
   Keep the secret.
3. **React, then fetch.** On each event, verify it, convert the GUID in `data` to the prefixed id
   (`TypeId.FromUuid`), and `GET` the resource. Apply what the API returns; a `404` after a `*.deleted` event is the
   deletion. A unit's `manager_ids` / `employee_ids` change when someone's work history changes, which sends no
   `org_unit.updated`: re-read the units of the people named in `employee.*` events, or re-read units on a schedule.
4. **Cost centers by `updated_after`.** They have no event; poll `GET /v1/cost_centers?updated_after=<last run>`
   nightly or hourly.
5. **Employees you cannot be told about yet.** `employee.updated` and `employee.deleted` are not sent yet. Until they
   are, re-list employees on a schedule and diff on `status` and the fields you keep; the list is cheap at 100 per page.
6. **Reconcile.** Once a week, page through everything and compare with your copy. Webhooks are at least once and
   your receiver may have been down longer than the 45-hour retry window.

```csharp
app.MapPost("/thrivea/webhook", async (HttpRequest request, IThriveaClient client, ISyncStore store) =>
{
    var body = await new StreamReader(request.Body).ReadToEndAsync();
    var webhookEvent = WebhookEvent.ParseAndVerify(body, request.Headers[WebhookSignature.SignatureHeader], request.Headers[WebhookSignature.TimestampHeader], secret);

    if (await store.SeenAsync(webhookEvent.Id)) return Results.Ok();

    switch (webhookEvent.Type)
    {
        case WebhookEventTypes.EmployeeCreated:
        {
            var id = TypeId.FromUuid(ResourcePrefixes.Employee, webhookEvent.Data.GetProperty("EmployeeId").GetGuid()).ToString();
            await store.UpsertEmployeeAsync(await client.Employees.GetAsync(id));
            break;
        }
        case WebhookEventTypes.OrgUnitCreated:
        case WebhookEventTypes.OrgUnitUpdated:
        {
            var id = TypeId.FromUuid(ResourcePrefixes.OrgUnit, webhookEvent.Data.GetProperty("OrgUnitId").GetGuid()).ToString();
            await store.UpsertOrgUnitAsync(await client.OrgUnits.GetAsync(id));
            break;
        }
        case WebhookEventTypes.OrgUnitDeleted:
            await store.RemoveOrgUnitAsync(webhookEvent.Data.GetProperty("OrgUnitId").GetGuid());
            break;
    }

    await store.MarkSeenAsync(webhookEvent.Id);
    return Results.Ok();
});
```

Whose data you get is decided by the key's person: mint the key from an account that may see the whole organisation.

## Writing into Thrivea

Scopes: the `write:` scopes of what you write, plus the matching `read:` ones.

1. **Types first.** Create the org unit types your structure uses (`POST /v1/org_unit_types`), one `Idempotency-Key`
   per type from your own id.
2. **Units top-down.** Create parents before children so `parent_org_unit_ids` can be set; keep your id in
   `external_code`. Managers and members are not written on the unit: they come from each person's work history in
   Thrivea ([Org units](Org-units-and-org-unit-types#who-manages-and-who-belongs-from-each-persons-work-history)),
   and the API reads them back as `manager_ids` and `employee_ids`. A sync that owns people's placement writes it
   where Thrivea keeps it, the person's work history, which the public API does not expose yet.
3. **Changes as `PATCH`.** Send only the fields that changed. A unit that ends gets `active_to`, or `status: 2`
   (archived); a unit that must go, `DELETE`.
4. **Cost centers.** `POST` and `PATCH /v1/cost_centers` with the code and the job positions charged to it.
5. **Idempotency everywhere.** Every write carries an `Idempotency-Key` derived from your record and its version, so a
   retried run never creates twice.

What the API does not write: employees. People join Thrivea through its own screens, imports or identity provisioning
(SCIM); the public API reads them.

## Rate and volume

A full load of 5,000 employees is 50 requests. The limit is 600 per minute per key; a sync that walks pages
sequentially never reaches it. Watch `RateLimit-Remaining` if you run several syncs on one key.
