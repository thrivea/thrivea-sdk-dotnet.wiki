# Webhook events

Thrivea posts an event to every enabled [webhook endpoint](Webhook-endpoints) subscribed to its type. This page is the
catalogue, a sample body per event, how a delivery is signed and retried, and how to verify one in C#, Node.js and Python.

## The catalogue

| Event | Sent when | Sent today |
|---|---|---|
| `employee.created` | A person is added to the workspace, by hand, by an import or by identity provisioning. | yes |
| `employee.updated` | Reserved. Accepted in a subscription; nothing sends it yet. | not yet |
| `employee.deleted` | Reserved. Accepted in a subscription; nothing sends it yet. | not yet |
| `org_unit.created` | An org unit is created. | yes |
| `org_unit.updated` | An org unit changes: name, types, parents, members, status, dates. | yes |
| `org_unit.deleted` | An org unit is deleted. | yes |
| `org_unit_type.created` | An org unit type is created. | yes |
| `org_unit_type.updated` | An org unit type changes. | yes |
| `org_unit_type.deleted` | An org unit type is deleted. | yes |
| `job_opening.created` | A job opening is created, in Thrivea or through `POST /v1/job_openings`. | rolling out |
| `job_opening.updated` | A job opening's title, description, workplace type, sites or positions change. | rolling out |
| `job_opening.published` | A job opening goes on Thrivea's careers page. | rolling out |
| `job_opening.unpublished` | A job opening comes off Thrivea's careers page. | rolling out |
| `job_opening.closed` | A job opening is closed: it takes no more applications. | rolling out |
| `job_opening.reopened` | A closed job opening is opened again. | rolling out |
| `job_opening.archived` | A job opening is archived. | rolling out |

An event is raised whichever door made the change: a screen, the assistant, the public API, an import. New types are
added over time and listed by `GET /v1/webhook_endpoints/event_types`; subscribe by name, and ignore a type you do not
handle.

*Rolling out* means the type is on its way to production: it can be subscribed to once
`GET /v1/webhook_endpoints/event_types` lists it, and until then a subscription to it is refused with `400`.

A status change sends its own event, not `job_opening.updated`: closing a job sends `job_opening.closed` only.

## The delivery

```http
POST /thrivea/webhook HTTP/1.1
Host: www.example.com
Content-Type: application/json
User-Agent: Thrivea-Webhooks/1.0
Thrivea-Webhook-Timestamp: 1762597530
Thrivea-Webhook-Signature: 5f1a…c3e9
Idempotency-Key: 0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5b

{"id":"0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5b","created":"2026-11-08T10:15:30.1234567+00:00","type":"org_unit_type.created","data":{…}}
```

| Part | Meaning |
|---|---|
| `id` | The event's id, a GUID: the same on every attempt, and repeated in the `Idempotency-Key` header. Dedupe on it. |
| `created` | When the event happened, with offset. |
| `type` | One of the catalogue above. |
| `data` | For `job_opening.*`, the job opening exactly as the API returns it (snake_case, a `job_…` id). For the older events, the event as Thrivea records it: **property names are PascalCase** and ids are bare GUIDs. See the samples. |

Thrivea waits **10 seconds** for an answer and does not follow redirects. Any `2xx` is a delivery. Anything else, or no
answer, is tried again after 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours and 24 hours: eight attempts
over about 45 hours, then the event is marked failed and the endpoint stays on, so the next event is tried as usual.
Answering **`410 Gone`** switches the endpoint off; switch it back on with `PATCH { "enabled": true }`.

Delivery is **at least once and not ordered**. Two attempts of one event carry the same `id`; two events about one
resource may arrive in either order. Keep the last `created` you applied per resource, or better, fetch the resource
after each event and apply what the API returns.

## Samples

### `employee.created`

```json
{
  "id": "0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5b",
  "created": "2026-11-08T10:15:30.1234567+00:00",
  "type": "employee.created",
  "data": {
    "EmployeeId": "0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5c",
    "EmailAddress": "ana.anic@example.com"
  }
}
```

Then `GET /v1/employees/emp_<id>` for the person. The event says who; the API says what.

### `job_opening.*`

Every job opening event carries the job opening as `GET /v1/job_openings/{id}` returns it, **after** the change:

```json
{
  "id": "0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5b",
  "created": "2026-11-09T10:15:30.1234567+00:00",
  "type": "job_opening.closed",
  "data": {
    "object": "job_opening",
    "id": "job_01k9m3z4r7f8n9pq2s3t4v5w6x",
    "title": "Frontend Engineer",
    "status": "closed",
    "workplace_type": "onsite",
    "published": true,
    "external_ref": "cms-ad-42",
    "created_at": "2026-11-03T09:12:44+00:00"
  }
}
```

The fields are the [job opening's](Job-openings), with the same meaning. No conversion is needed: the id is the one the
API takes, and the SDK reads the data as a `JobOpening`.

```csharp
if (webhookEvent.Type is WebhookEventTypes.JobOpeningClosed or WebhookEventTypes.JobOpeningUnpublished or WebhookEventTypes.JobOpeningArchived)
{
    var job = webhookEvent.GetData<JobOpening>()!;
    await ads.TakeDownAsync(job.Id, job.ExternalRef);
}
```

Events about one job may arrive out of order. Act on `data.status` and `data.published`, which say what the job is now,
or fetch the job, rather than on the event's type alone.

### `org_unit_type.created` and `org_unit_type.updated`

```json
{
  "id": "…",
  "created": "2026-11-08T10:15:30.1234567+00:00",
  "type": "org_unit_type.created",
  "data": {
    "OrgUnitTypeId": "0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5c",
    "Name": "Department",
    "Description": "A functional department",
    "HexColor": "#4F46E5",
    "CreatedAt": "2026-11-08T10:15:30.1234567+00:00",
    "CreatedBy": "0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5d",
    "TenantId": "…"
  }
}
```

`org_unit_type.updated` carries the same fields with `UpdatedAt` and `UpdatedBy` in place of `CreatedAt` and `CreatedBy`.

### `org_unit_type.deleted`

```json
{
  "id": "…",
  "created": "…",
  "type": "org_unit_type.deleted",
  "data": {
    "OrgUnitTypeId": "0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5c",
    "DeletedAt": "2026-11-08T10:15:30.1234567+00:00",
    "DeletedBy": "0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5d",
    "TenantId": "…"
  }
}
```

### `org_unit.created` and `org_unit.updated`

```json
{
  "id": "…",
  "created": "…",
  "type": "org_unit.created",
  "data": {
    "OrgUnitId": "0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5c",
    "Name": "Engineering",
    "Description": null,
    "OrgUnitTypeIds": ["0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5e"],
    "ParentOrgUnitIds": [],
    "SiblingOrgUnitIds": [],
    "ManagersCriteria": { … },
    "EmployeesCriteria": { … },
    "ActiveFrom": null,
    "ActiveTo": null,
    "Status": 1,
    "CreatedAt": "2026-11-08T10:15:30.1234567+00:00",
    "CreatedBy": "0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5d",
    "PublicId": null,
    "ExternalCode": "ENG",
    "TenantId": "…"
  }
}
```

`org_unit.updated` carries the same fields with `UpdatedAt` and `UpdatedBy`. Rely on `OrgUnitId`, `Name`,
`OrgUnitTypeIds`, `ParentOrgUnitIds`, `Status` and `ExternalCode`; for the membership criteria, which have an internal
shape here, fetch the org unit from the API. `data` may carry further internal fields; ignore what is not documented.

### `org_unit.deleted`

```json
{
  "id": "…",
  "created": "…",
  "type": "org_unit.deleted",
  "data": {
    "OrgUnitId": "0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5c",
    "DeletedAt": "2026-11-08T10:15:30.1234567+00:00",
    "DeletedBy": "0199a1b2-c3d4-7e5f-8a9b-0c1d2e3f4a5d",
    "TenantId": "…"
  }
}
```

### From a GUID in `data` to an API id

Ids inside `data` are bare GUIDs; the API wants the prefixed form. It is the same value encoded: prefix, underscore,
and the GUID in Crockford base32.

```csharp
using Thrivea.Ids;

var orgUnitId = TypeId.FromUuid(ResourcePrefixes.OrgUnit, webhookEvent.Data.GetProperty("OrgUnitId").GetGuid());
var orgUnit = await client.OrgUnits.GetAsync(orgUnitId.ToString());
```

## Verifying the signature

Every delivery is signed. Verify before you trust the body.

1. Take the raw request body, byte for byte as received. Do not parse and re-serialise it first.
2. Read `Thrivea-Webhook-Timestamp` (Unix seconds) and `Thrivea-Webhook-Signature`.
3. Compute `HMAC-SHA256( key = your endpoint's secret as UTF-8, message = "{timestamp}.{raw body}" )` and encode it as
   lowercase hex.
4. Compare with the header in constant time.
5. Reject a timestamp more than 5 minutes from now, to stop a captured delivery from being replayed later.

### C# with the SDK

```csharp
using Thrivea.Webhooks;

app.MapPost("/thrivea/webhook", async (HttpRequest request, IWebhookQueue queue) =>
{
    using var reader = new StreamReader(request.Body);
    var body = await reader.ReadToEndAsync();

    WebhookEvent webhookEvent;
    try
    {
        webhookEvent = WebhookEvent.ParseAndVerify(
            body,
            request.Headers[WebhookSignature.SignatureHeader],
            request.Headers[WebhookSignature.TimestampHeader],
            secret);
    }
    catch (ThriveaWebhookSignatureException)
    {
        return Results.Unauthorized();
    }

    await queue.EnqueueAsync(webhookEvent); // answer first, work later
    return Results.Ok();
});
```

`WebhookSignature.IsValid(body, signature, timestamp, secret)` answers true or false instead of throwing;
`WebhookSignature.Compute(body, timestamp, secret)` gives you the expected value for your own tests.

### C# without the SDK

```csharp
using System.Security.Cryptography;
using System.Text;

static bool IsValid(string body, string signature, string timestamp, string secret, TimeSpan tolerance)
{
    if (!long.TryParse(timestamp, out var seconds)) return false;
    var drift = DateTimeOffset.UtcNow - DateTimeOffset.FromUnixTimeSeconds(seconds);
    if (drift.Duration() > tolerance) return false;

    using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(secret));
    var expected = Convert.ToHexString(hmac.ComputeHash(Encoding.UTF8.GetBytes($"{timestamp}.{body}"))).ToLowerInvariant();
    return CryptographicOperations.FixedTimeEquals(Encoding.UTF8.GetBytes(expected), Encoding.UTF8.GetBytes(signature));
}
```

### Node.js

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function isValid(rawBody, signature, timestamp, secret, toleranceSeconds = 300) {
  const age = Math.abs(Math.floor(Date.now() / 1000) - Number(timestamp));
  if (!Number.isFinite(age) || age > toleranceSeconds) return false;
  const expected = createHmac("sha256", secret).update(`${timestamp}.${rawBody}`).digest("hex");
  const a = Buffer.from(expected, "utf8");
  const b = Buffer.from(signature ?? "", "utf8");
  return a.length === b.length && timingSafeEqual(a, b);
}

// Express: keep the raw body. app.post("/thrivea/webhook", express.raw({ type: "application/json" }), handler)
```

### Python

```python
import hmac, hashlib, time

def is_valid(raw_body: bytes, signature: str, timestamp: str, secret: str, tolerance_seconds: int = 300) -> bool:
    try:
        if abs(int(time.time()) - int(timestamp)) > tolerance_seconds:
            return False
    except ValueError:
        return False
    message = f"{timestamp}.".encode("utf-8") + raw_body
    expected = hmac.new(secret.encode("utf-8"), message, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature or "")
```

## Processing an event well

- **Answer `2xx` within 10 seconds, then do the work.** Put the event on a queue and return. A slow handler is retried
  and you receive the event twice.
- **Dedupe on `id`.** Keep the ids you have processed for a few days; a retry after your `2xx` was lost carries the same id.
- **React, then fetch.** Treat the event as "this changed", and read the current state from the API. It is simpler than
  applying partial payloads in order, and it is right even when events arrive out of order.
- **Verify first, log second.** Never log a body you have not verified as if it were Thrivea's.
- **Return `410 Gone` on purpose only.** It switches your endpoint off.

## Trying it out

There is no test button in the API. To exercise a receiver, subscribe it to `org_unit_type.created` and
`org_unit_type.deleted`, then create and delete an org unit type in Thrivea (or through
`POST /v1/org_unit_types` and `DELETE /v1/org_unit_types/{id}`); each sends one event. With a key that has `write:job_openings`,
subscribe to `job_opening.created` and create a job through `POST /v1/job_openings`; a recruiter closing it in Thrivea
then sends `job_opening.closed`. During development, expose a
local receiver through a tunnelling tool that gives an `https` URL on a public host; a `localhost` or private URL is
refused when the endpoint is saved.
