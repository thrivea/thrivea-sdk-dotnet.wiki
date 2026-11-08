# Authentication and API keys

Every request to `/v1` carries an API key as a bearer token:

```
Authorization: Bearer tk_live_…
```

A missing, wrong, expired or revoked key answers `401` with `authentication_error`. A key that is valid but lacks the
scope the operation needs, or whose person lacks the permission, answers `403` with `permission_error`; the message says
which ([Errors](Errors)).

## What a key is

- **It belongs to one workspace.** The workspace is encoded in the key; a key can never reach another workspace's data.
- **It acts as the person who minted it.** Thrivea applies that person's permissions to every call, exactly as if they
  were using the screens. A key minted by an administrator who may see every employee lists every employee; a key minted
  by a recruiter who may manage candidates may send applications. Mint integration keys from an account that stays, not
  from a person who may leave.
- **It carries scopes.** Scopes cap what the key may touch regardless of the person's permissions. Both must allow a call.
- **It may expire.** An optional expiry date; after it the key answers `401`.
- **It can be revoked** at any time; the next call answers `401`.
- **The secret is shown once**, when the key is minted. Thrivea stores a hash and cannot show it again. The `tk_live_`
  prefix is there for secret scanners: a leaked key in a repository is found by tooling.

## Scopes

A scope is `read:<resource>` for `GET` or `write:<resource>` for every change. Every operation on this wiki names the
scope it needs. A key created without naming scopes gets every scope that exists on that day; a scope added later reaches
only keys minted with it. Scopes are a permanent part of the contract: a scope is added with a new resource, never
renamed or removed.

| Scope | Lets the key |
|---|---|
| `read:employees` | List and read [employees](Employees). |
| `read:org_units` / `write:org_units` | Read, and create, update, delete [org units](Org-units-and-org-unit-types). |
| `read:org_unit_types` / `write:org_unit_types` | Read, and create, update, delete org unit types. |
| `read:cost_centers` / `write:cost_centers` | Read, and create, update [cost centers](Cost-centers). |
| `read:job_openings` / `write:job_openings` | List and read, and create [job openings](Job-openings). |
| `write:candidate_applications` | Send a [candidate application](Candidates-and-applications). |
| `read:candidates` | List and read candidates. |
| `read:webhook_endpoints` / `write:webhook_endpoints` | Read, and create, update, delete [webhook endpoints](Webhook-endpoints), and list event types. |
| `read:imports` / `write:imports` | A workspace-specific import that is not in the public reference. Integrations do not need it. |

The catalogue is also served by the API: `GET /v1/api_keys/scopes` answers `{ "object": "list", "data": [ { "scope":
"read:job_openings", "resource": "job_openings", "access": "read" }, … ] }`. Like the rest of `api_keys`, that route is
called with a signed-in administrator's session, not with an API key.

### Recommended scope sets

| Integration | Scopes |
|---|---|
| A careers website or CMS | `read:job_openings`, `write:job_openings`, `write:candidate_applications`; add `read:candidates` if the site shows the applicant what Thrivea holds. |
| An HRIS or directory sync that reads from Thrivea | `read:employees`, `read:org_units`, `read:org_unit_types`, `read:cost_centers`, `read:webhook_endpoints`, `write:webhook_endpoints`. |
| A system that writes the org structure into Thrivea | the `write:` scopes of the resources it writes, plus the matching `read:` ones. |

## How a key is minted

A workspace administrator with the permission *Access security settings* mints, lists and revokes keys. Today that is
done through the `api_keys` routes with the administrator's own Thrivea session; a page under Settings → Security is on
its way. Ask your workspace administrator or Thrivea contact for a key with the scopes above; tell them the name to give
it (the system it is for) and whether it should expire.

When a key is minted the response carries, once, the key itself:

```json
{
  "id": "…",
  "object": "api_key",
  "name": "careers website",
  "key": "tk_live_…",
  "created_at": "2026-11-08T08:00:00Z",
  "expires_at": null,
  "active": true,
  "scopes": ["read:job_openings", "write:job_openings", "write:candidate_applications"]
}
```

Lists of keys never include `key`.

## Rotating a key

Mint a new key with the same scopes, switch your configuration to it, confirm the new key works, then revoke the old one.
Two keys may be active at once, so a rotation needs no downtime.

## In the SDK

```csharp
var client = new ThriveaClient("tk_live_…");

// or, with every option
var client = new ThriveaClient(new ThriveaClientOptions
{
    ApiKey = configuration["Thrivea:ApiKey"]!,
    BaseUrl = "https://api.thrivea.com"
});
```

A single call can use a different key through `RequestOptions.ApiKey`.
