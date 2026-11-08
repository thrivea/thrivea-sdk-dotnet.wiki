# Changelog

What the public API and the SDK added, newest first. The API only adds within `/v1`; nothing here removes or renames.

## API

### 2026-11-08
- `/v1/org_units`: `managers_criteria` and `employees_criteria` in the `/v1` shape, `includes` / `excludes` of rules
  `{ "type": "by_employee_ids", "employee_ids": ["emp_…"] }` with snake_case types and prefixed ids, readable and writable
  on create and update; `manager_ids` / `employee_ids` are applied (each one `by_employee_ids` rule); `PATCH` merges with
  the stored unit and honours `status`. The two criteria fields previously read back in an undocumented internal form
  (`{"type":"ByEmployeeIds","employeeIds":["<guid>"]}`), which this replaces.
- `GET /v1/api_keys/scopes`: the scope catalogue as `{ scope, resource, access }`, for the page that mints keys.

### 2026-11-07
- `GET /v1/candidates` and `GET /v1/candidates/{id}`, with `email` and `updated_after` filters; scope `read:candidates`.
- `Idempotency-Key` on every `POST` and `PATCH`: the first `2xx` is replayed for 24 hours with `Idempotent-Replayed: true`.
- `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` and `RateLimit-Policy` on every response; 600 per minute per key.
- `Request-Id` on every response and `request_id` in every error; a `401` now has the standard error body.
- The public OpenAPI document, the contract the SDK is tested against.

### 2026-11-05 and 2026-11-06
- `GET`/`POST /v1/job_openings` and `GET /v1/job_openings/{id}`; `external_ref` makes a create idempotent.
- `POST /v1/candidate_applications`, JSON or multipart with a CV; the same candidate and job twice returns the first application.
- `GET`/`POST /v1/cost_centers`, `GET`/`PATCH /v1/cost_centers/{id}`, with `updated_after`.
- Scopes on API keys: `read:<resource>` and `write:<resource>`, named on `POST /v1/api_keys`; keys minted before
  this date were granted the nine scopes that existed then.
- Every `/v1` resource answers `403 permission_error` for a workspace whose plan lacks the module.

### Earlier
- `employees`, `org_units`, `org_unit_types`, `webhook_endpoints` with the `employee.*`, `org_unit.*` and
  `org_unit_type.*` events; prefixed identifiers; the list envelope and cursor paging; the error object.

## SDK

### 0.1.0 (2026-11-07)
- First release on NuGet as `Thrivea.Sdk`: one service per resource, typed exceptions, retries with backoff, cursor
  paging with auto-paging, `TypeId`, `FileUpload` for CVs, `WebhookSignature` and `WebhookEvent`.
- The vendored OpenAPI document and `OpenApiConformanceTests`; a nightly drift check against the development host.
