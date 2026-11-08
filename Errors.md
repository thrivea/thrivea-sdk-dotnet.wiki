# Errors

Every error is one object, with the HTTP status that matches its `type`:

```json
{
  "error": {
    "type": "invalid_request_error",
    "message": "email is not a valid e-mail address.",
    "param": "email",
    "code": null,
    "doc_url": null,
    "request_id": "req_6f1c2b5a9d3e4f7081a2b3c4d5e6f708"
  }
}
```

| Field | Meaning |
|---|---|
| `type` | The stable category. Branch on this. |
| `message` | For people and logs. Specific and actionable, never parsed by a client. |
| `param` | The offending field or header, when there is one: `email`, `job_opening_id`, `Idempotency-Key`. |
| `code` | A finer, stable reason, when one exists. Null today for most errors. |
| `doc_url` | A link to more, when one exists. |
| `request_id` | The same value as the `Request-Id` response header. Quote it to support. |

## Types

| HTTP | `type` | When | SDK exception |
|---|---|---|---|
| 400 | `invalid_request_error` | A parameter is missing, malformed or not allowed; an id has the wrong prefix; an `Idempotency-Key` was reused with a different request. `param` names it. | `ThriveaInvalidRequestException` |
| 401 | `authentication_error` | No key, a wrong key, an expired or revoked key. | `ThriveaAuthenticationException` |
| 403 | `permission_error` | The key lacks the scope, the person it acts for lacks the permission, or the workspace's plan does not include the module. The message says which. | `ThriveaPermissionException` |
| 404 | `resource_missing` | No such resource in this workspace. | `ThriveaNotFoundException` |
| 409 | `conflict_error` | The same `Idempotency-Key` is being processed right now; retry shortly. | `ThriveaConflictException` |
| 429 | `rate_limit_error` | Over the per-key limit; wait `Retry-After` seconds. | `ThriveaRateLimitException` (`RetryAfter`) |
| 500 | `api_error` | Something failed on our side. Retry with the same `Idempotency-Key`; report the `request_id` if it persists. | `ThriveaApiException` |
| none | | The request got no answer: DNS, connection, timeout. | `ThriveaNetworkException` |

Types are permanent; new ones are added deliberately and announced in the [Changelog](Changelog).

## Handling errors in the SDK

```csharp
using Thrivea.Errors;

try
{
    await client.JobOpenings.GetAsync(id);
}
catch (ThriveaNotFoundException)
{
    // No such job in this workspace.
}
catch (ThriveaInvalidRequestException exception)
{
    // exception.Error.Param names the field; exception.Error.Message says what is wrong with it.
}
catch (ThriveaRateLimitException exception)
{
    // exception.RetryAfter says how long to wait; the SDK already waited for reads.
}
catch (ThriveaException exception)
{
    // exception.StatusCode, exception.Error.Type, exception.RequestId.
}
```

The SDK also throws `ArgumentException` before a request leaves when an id has the wrong prefix for the parameter, so a
candidate id passed where a job id belongs never reaches the API.

## Validation messages worth knowing

| Message | Fix |
|---|---|
| `status is one of: open, closed, archived.` | The `status` filter on job openings. |
| `email is not a valid e-mail address.` | The application's `email`. |
| `cv is empty or larger than 10 MB.` | The CV file. Allowed types: PDF, Word (`.doc`, `.docx`), plain text. |
| `Invalid event type: … Valid event types are: …` | `event_types` on a webhook endpoint. |
| `The URL must use https.` / `… must not point to a private, loopback, link-local or cloud metadata address.` | A webhook URL. |
| `Unknown scope '…'. Known scopes: …` | `scopes` when minting a key. |
