# Authentication and API keys

Every request to `/v1` carries an API key as a bearer token:

```
Authorization: Bearer tk_live_…
```

A missing, wrong, expired or revoked key answers `401` with `authentication_error`. A key that is valid but lacks the
scope the operation needs answers `403` with `permission_error`; the message says which ([Errors](Errors)).

## What a key is

- **It belongs to one workspace.** The workspace is encoded in the key; a key can never reach another workspace's data.
- **It acts as an integration of the workspace, not as a person.** Its scopes alone decide what it may read and write.
  It keeps working when the administrator who minted it leaves or changes role, and what it creates is not recorded as
  theirs. The key's `acts_as` says `integration`.
- **It cannot read employees.** An integration acts for no one, so it would see everyone; `read:employees` is not offered
  for it, and `/v1/employees` answers `403` with `permission_error`. For the same reason it cannot subscribe a webhook
  endpoint to the `employee.*` events, which carry a person's id and e-mail: that is `403` too. A directory or HRIS sync
  is a separate conversation with Thrivea.
- **Older keys act as their creator.** A key minted before integration keys (its `acts_as` is `creator`) applies the
  permissions of the person who minted it, and its scopes cap them. To make it an integration, mint a new key and revoke
  the old one.
- **It may expire.** An optional expiry date; after it the key answers `401`.
- **It can be revoked** at any time; the next call answers `401`.
- **The secret is shown once**, when the key is minted; no list or read returns it again. The `tk_live_` prefix is there
  for secret scanners: a leaked key in a repository is found by tooling.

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
| A careers website or CMS | `read:job_openings`, `write:job_openings`, `write:candidate_applications`; add `read:webhook_endpoints` and `write:webhook_endpoints` to take ads down when a job closes, and `read:candidates` if the site shows the applicant what Thrivea holds. |
| An HRIS or directory sync that reads from Thrivea | Ask Thrivea: an integration key cannot hold `read:employees`. For org structure alone: `read:org_units`, `read:org_unit_types`, `read:cost_centers`, `read:webhook_endpoints`, `write:webhook_endpoints`. |
| A system that writes the org structure into Thrivea | the `write:` scopes of the resources it writes, plus the matching `read:` ones. |

## How a key is minted

A workspace administrator with the permission *Access security settings* mints, lists and revokes keys in Thrivea under
**Settings → Data protection → API keys**. Ask your workspace administrator or Thrivea contact for a key with the scopes
above; tell them the name to give it (the system it is for) and
whether it should expire.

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
  "scopes": ["read:job_openings", "write:job_openings", "write:candidate_applications"],
  "acts_as": "integration"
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
