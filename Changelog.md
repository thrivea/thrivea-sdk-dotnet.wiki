# Changelog

What the public API and the SDK added, newest first. The API only adds within `/v1`; nothing here removes or renames.

## API

### 2026-11-10
- A candidate applying again to the same job updates the first application: a new CV becomes the current version, a new
  cover note or phone replaces the old one, and a rejected or declined application goes back to the first stage, with
  the hiring team told. The application gains `updated` and `cv_version`.
- Webhook events for job openings: `job_opening.created`, `.updated`, `.published`, `.unpublished`, `.closed`,
  `.reopened` and `.archived`. The `data` is the job opening as the API returns it.

### 2026-11-08
- `GET /v1/api_keys/scopes`: the scope catalogue as `{ scope, resource, access }`, for the page that mints keys.
- Org units: `manager_ids` and `employee_ids` on the resource, read-only, from each person's work history. `managers_criteria` / `employees_criteria` are in the `/v1` shape (snake_case rule types, prefixed ids) and stay as the rule behind the lists. Membership fields sent on create or update are refused with `400` naming the field, instead of being silently ignored.
- `PATCH /v1/org_units/{id}` merges with the stored unit (a field not sent keeps its value) and honours `status` (`1`–`3`) when the unit has no active dates; deleting stays `DELETE`.
- The hiring team is told of every new application by bell and push; the e-mail follows the workspace's Settings → Emails choice (the row *Hiring: new applications*). An import tells nobody.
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

### 0.4.0 (2026-11-10)
- `CandidateApplication.Updated` and `CandidateApplication.CvVersion`: whether a second application to the same job
  changed the first, and which CV is now current.

### 0.3.0 (2026-11-10)
- `WebhookEventTypes.JobOpeningCreated` … `JobOpeningArchived`; `GetData<JobOpening>()` reads their data.

### 0.2.0 (2026-11-08)
- `OrgUnit.ManagerIds` and `OrgUnit.EmployeeIds`, read-only, from work history; `EmployeeCreatedData`.
- `PeopleCriterion` has typed fields and the API's snake_case rule types. The membership fields of the org unit create
  and update options are deprecated: the API refuses them with `400`.

### 0.1.0 (2026-11-07)
- First release on NuGet as `Thrivea.Sdk`: one service per resource, typed exceptions, retries with backoff, cursor
  paging with auto-paging, `TypeId`, `FileUpload` for CVs, `WebhookSignature` and `WebhookEvent`.
- The vendored OpenAPI document and `OpenApiConformanceTests`; a nightly drift check against the development host.
