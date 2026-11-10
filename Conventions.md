# Conventions

What every resource shares. Read this once; the resource pages assume it.

## Base URL, format, encoding

- Base URL `https://api.thrivea.com`. Paths start with `/v1/`.
- Requests and responses are JSON, UTF-8, `snake_case` fields. Send `Content-Type: application/json`. The one exception
  is `POST /v1/candidate_applications`, which also takes `multipart/form-data` so a CV can travel with the form.
- Timestamps are ISO 8601 in UTC, `2026-11-08T08:00:00Z`.
- Unknown fields in a request are ignored. Fields you do not send are left as they are (`PATCH`) or take their default
  (`POST`).

## Identifiers

Every id is a **prefix, an underscore and 26 characters**: `emp_01h2xcejqtf2nbrexx3vqjhp41`. The prefix names the kind,
so an employee id passed where a job id belongs fails at once with `400`, not with a silent miss. Store ids as strings,
never parse them, and send them back exactly as you got them; a bare GUID is not accepted where a prefixed id is expected.

| Object | Prefix |
|---|---|
| employee | `emp_` |
| org_unit | `orgu_` |
| org_unit_type | `orgut_` |
| cost_center | `cc_` |
| job_opening | `job_` |
| candidate | `cand_` |
| candidate_application | `capp_` |
| webhook_endpoint | `we_` |
| job position (referenced by cost centers) | `pos_` |

The SDK parses and checks them: `TypeId.Parse("job_01h…")`, `TypeId.IsValid(value, ResourcePrefixes.JobOpening)`,
`TypeId.FromUuid("orgu", guid)` ([SDK reference](SDK-reference#identifiers)).

## Objects and lists

Every resource has `object` (its kind) and `id`. A list is an envelope:

```json
{
  "object": "list",
  "url": "/v1/employees",
  "has_more": true,
  "data": [ { "object": "employee", "id": "emp_…", … } ]
}
```

A delete answers `{ "id": "orgu_…", "object": "org_unit", "deleted": true }`.

## Paging

Lists are cursor-paged. `limit` is between 1 and 100; `starting_after=<id>` returns the items after that id in the list's
order, and, where a resource offers it, `ending_before=<id>` the items before. There is no total count. Walk a list
until `has_more` is `false`:

```csharp
var page = await client.Employees.ListAsync(new EmployeeListOptions { Limit = 100 });
while (page.HasMore)
{
    page = await client.Employees.ListAsync(new EmployeeListOptions { Limit = 100, StartingAfter = page.Data[^1].Id });
}

// or
await foreach (var employee in client.Employees.ListAutoPagingAsync()) { … }
```

## Filtering

Filters are query parameters named after fields. Each resource page lists its filters; today they are `status` on job
openings, `email` on candidates, and `updated_after` on candidates and cost centers. An unknown value for a filter is a
`400` naming the parameter.

## Incremental sync

`updated_after=<timestamp>` on candidates and cost centers returns only what changed at or after that instant. Pair it
with webhooks: receive the event, then fetch with `updated_after = last sync time`. Where a resource has no
`updated_after` yet (employees, org units), subscribe to its [webhook events](Webhook-events) and fetch the resource the
event names.

## Idempotency

Every `POST` and `PATCH` accepts an `Idempotency-Key` header, 1 to 255 characters of your choosing. The first `2xx`
answer is kept for **24 hours** and replayed to a request with the same key, with the header `Idempotent-Replayed: true`,
so a client that timed out and retried never creates twice.

- The same key with a different method, path or body is `400` (`param: "Idempotency-Key"`).
- The same key while the first request is still running is `409 conflict_error`.
- A non-`2xx` answer releases the key: the next attempt runs again.
- Use a key that names the thing being created, such as your form submission id, not a random value per attempt.

The Hiring resources are also idempotent by nature: a job opening with the same `external_ref` is returned instead of
created again, and the same candidate applying to the same job updates and returns the first application (`updated`
says whether the request changed it).

In the SDK, a `POST` or `PATCH` is retried after a network failure only when it has a key:

```csharp
await client.CandidateApplications.CreateAsync(options, new RequestOptions { IdempotencyKey = form.SubmissionId });
```

## Rate limits

Limits are per API key: **600 requests per minute**, counted in a fixed one-minute window. Every response says where
you stand:

| Header | Meaning |
|---|---|
| `RateLimit-Limit` | Requests allowed in the window (600). |
| `RateLimit-Remaining` | Requests left in the current window. |
| `RateLimit-Reset` | Seconds until the window resets. |
| `RateLimit-Policy` | `600;w=60`. |

Over the limit is `429` with `rate_limit_error` and a `Retry-After` header. The headers are on every response today;
the `429` is being phased in after the limit has been measured against live integrations, so build for it now. The SDK
waits for `Retry-After` and retries reads automatically. A full sync is paginated, never one request, so it stays well under the limit.

## Request ids

Every response carries `Request-Id: req_…`, and every error repeats it as `request_id`. Log it with your own request;
it is the id Thrivea's logs carry, and the first thing support asks for.

## Versioning and compatibility

`/v1` only adds. Within it we never remove or rename a field, resource or URL, never change a field's type, meaning or
format, never tighten validation on an existing field, and never remove an enum value. We do add fields, resources,
filters and enum values; write your client so that an unknown field or enum value is ignored, not an error. The SDK
does: an enum value it does not know arrives as the string the API sent or as the enum's `Unknown` member.

A change that cannot follow these rules would be `/v2`, and we would exhaust alternatives first. The SDK follows semantic
versioning; its major version changes only with the API's.
