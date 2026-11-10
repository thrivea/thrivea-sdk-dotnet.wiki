# SDK reference

`Thrivea.Sdk` on NuGet. Namespaces: `Thrivea` (client, options, models), `Thrivea.Ids`, `Thrivea.Errors`,
`Thrivea.Webhooks`. Targets `netstandard2.0` and `net8.0`.

## ThriveaClient

```csharp
using Thrivea;

var client = new ThriveaClient("tk_live_…");
var client = new ThriveaClient(new ThriveaClientOptions { ApiKey = "tk_live_…" });
```

| `ThriveaClientOptions` | Default | Notes |
|---|---|---|
| `ApiKey` | | Required. |
| `BaseUrl` | `https://api.thrivea.com` | A test host, when your Thrivea contact gives you one. |
| `HttpClient` | a new one | Supply your own to share handlers, proxies, logging. |
| `MaxNetworkRetries` | 2 | Retries after a network failure, `409`, `429` or `5xx`; see below. |
| `Timeout` | 30 s | Per request. |

`ThriveaClient` implements `IThriveaClient`, which exposes one service per resource:

| Property | Service | Methods |
|---|---|---|
| `Employees` | `EmployeeService` | `ListAsync`, `ListAutoPagingAsync`, `GetAsync` |
| `OrgUnits` | `OrgUnitService` | `ListAsync`, `ListAutoPagingAsync`, `GetAsync`, `CreateAsync`, `UpdateAsync`, `DeleteAsync` |
| `OrgUnitTypes` | `OrgUnitTypeService` | same as org units |
| `CostCenters` | `CostCenterService` | `ListAsync`, `ListAutoPagingAsync`, `GetAsync`, `CreateAsync`, `UpdateAsync` |
| `JobOpenings` | `JobOpeningService` | `ListAsync`, `ListAutoPagingAsync`, `GetAsync`, `CreateAsync` |
| `CandidateApplications` | `CandidateApplicationService` | `CreateAsync` (JSON, or multipart when `Cv` is set) |
| `Candidates` | `CandidateService` | `ListAsync`, `ListAutoPagingAsync`, `GetAsync` |
| `WebhookEndpoints` | `WebhookEndpointService` | `ListAsync`, `ListAutoPagingAsync`, `GetAsync`, `CreateAsync`, `UpdateAsync`, `DeleteAsync`, `ListEventTypesAsync` |

Every method takes an optional `RequestOptions` and a `CancellationToken`.

| `RequestOptions` | Notes |
|---|---|
| `IdempotencyKey` | Sent as `Idempotency-Key`. Makes a `POST` or `PATCH` retryable. |
| `ApiKey` | A different key for this one call. |

## Lists and paging

`ListAsync` returns `ThriveaList<T>`: `Data` (`IReadOnlyList<T>`), `HasMore`, `Url`, `Object`. List options derive from
`ListOptions` with `Limit`, `StartingAfter` and `EndingBefore`, plus the resource's filters (`JobOpeningListOptions.Status`,
`CandidateListOptions.Email` and `UpdatedAfter`, `CostCenterListOptions.UpdatedAfter`). `ListAutoPagingAsync` is an
`IAsyncEnumerable<T>` that follows `has_more` for you.

`DeleteAsync` returns `ThriveaDeleted` with `Id`, `Object` and `Deleted`.

## Models

| Model | Members |
|---|---|
| `Employee` | `Id`, `FirstName`, `MiddleName`, `LastName`, `DisplayName`, `EmailAddress`, `ProfilePictureUrl`, `BirthDate`, `ProfileCoverPictureUrl`, `Status` (`EmployeeStatus`: `Invited`, `Active`, `Deactivated`, `PendingDeactivation`, `Unknown`) |
| `OrgUnit` | `Id`, `Name`, `Description`, `OrgUnitTypeIds`, `ParentOrgUnitIds`, `SiblingOrgUnitIds`, `ManagersCriteria`, `EmployeesCriteria` (`PeopleCriteria`: `Includes`, `Excludes` of `PeopleCriterion` `Type`, `Properties`), `Status` (`OrgUnitStatus`: `Active`, `Archived`, `Pending`, `Deleted`, `Unknown`), `ActiveFrom`, `ActiveTo`, `ExternalCode`, `CreatedAt`, `CreatedBy`, `UpdatedAt`, `UpdatedBy` |
| `OrgUnitType` | `Id`, `Name`, `Description`, `HexColor`, `Status` (`OrgUnitTypeStatus`), `CreatedAt`, `UpdatedAt` |
| `CostCenter` | `Id`, `Code`, `JobPositionIds`, `Active`, `CreatedAt`, `UpdatedAt` |
| `JobOpening` | `Id`, `Title`, `Status` (string: `open`, `closed`, `archived`), `WorkplaceType` (string: `onsite`, `remote`, `hybrid`), `Published`, `ExternalRef`, `CreatedAt` |
| `CandidateApplication` | `Id`, `JobOpeningId`, `CandidateId`, `ExternalRef`, `HasCv`, `CvVersion`, `Updated`, `CreatedAt` |
| `Candidate` | `Id`, `FirstName`, `LastName`, `Email`, `Phone`, `Headline`, `Tags`, `CreatedAt`, `UpdatedAt` |
| `WebhookEndpoint` | `Id`, `Url`, `Description`, `Enabled`, `EventTypes`, `CreatedAt`, `UpdatedAt`, `Secret` (set on create only) |

Create and update options mirror the API bodies: `OrgUnitCreateOptions`, `OrgUnitUpdateOptions`,
`OrgUnitTypeCreateOptions`, `OrgUnitTypeUpdateOptions`, `CostCenterCreateOptions`, `CostCenterUpdateOptions`,
`JobOpeningCreateOptions`, `CandidateApplicationCreateOptions`, `WebhookEndpointCreateOptions`,
`WebhookEndpointUpdateOptions`. `JobOpeningStatus`, `WorkplaceType` and `WebhookEventTypes` are classes of string
constants, so a value the SDK does not know yet still round-trips.

## Identifiers

```csharp
using Thrivea.Ids;

var id = TypeId.Parse("job_01h2xcejqtf2nbrexx3vqjhp41");   // throws on a malformed value
var id = TypeId.Parse(value, ResourcePrefixes.JobOpening);  // also checks the prefix
TypeId.TryParse(value, out var parsed);
TypeId.IsValid(value, ResourcePrefixes.Candidate);
var fromGuid = TypeId.FromUuid(ResourcePrefixes.OrgUnit, guid); // a GUID from a webhook body
id.Prefix; id.Uuid; id.ToString();
```

`ResourcePrefixes` holds every prefix: `Employee`, `OrgUnit`, `OrgUnitType`, `CostCenter`, `JobOpening`, `Candidate`,
`CandidateApplication`, `WebhookEndpoint`, `JobPosition`, and the rest of the registry. Services check the prefix of
every id you pass and throw `ArgumentException` naming the parameter before any request is sent.

## Files

```csharp
new FileUpload(stream, "cv.pdf", "application/pdf");
FileUpload.FromPath("cv.pdf");                 // content type from the extension
FileUpload.FromBytes(bytes, "cv.docx", FileUpload.ContentTypeFor("cv.docx"));
```

## Errors

All exceptions derive from `ThriveaException`, which carries `StatusCode`, `RequestId` and `Error` (`ThriveaError`:
`Type`, `Code`, `Message`, `Param`, `DocUrl`, `RequestId`).

| Exception | HTTP |
|---|---|
| `ThriveaInvalidRequestException` | 400 |
| `ThriveaAuthenticationException` | 401 |
| `ThriveaPermissionException` | 403 |
| `ThriveaNotFoundException` | 404 |
| `ThriveaConflictException` | 409 |
| `ThriveaRateLimitException` (`RetryAfter`) | 429 |
| `ThriveaApiException` | 5xx |
| `ThriveaNetworkException` | no answer |
| `ThriveaWebhookSignatureException` | a webhook that did not verify |

## Retries

A `GET` or `DELETE` is retried after a network failure, `409`, `429` or `5xx`, up to `MaxNetworkRetries` times, with
exponential backoff and never sooner than `Retry-After`. A `POST` or `PATCH` is retried only when `RequestOptions.IdempotencyKey`
is set, because only then is the retry safe.

## Webhooks

```csharp
using Thrivea.Webhooks;

WebhookSignature.SignatureHeader;   // "Thrivea-Webhook-Signature"
WebhookSignature.TimestampHeader;   // "Thrivea-Webhook-Timestamp"
WebhookSignature.DefaultTolerance;  // 5 minutes

WebhookSignature.Verify(body, signature, timestamp, secret);        // throws ThriveaWebhookSignatureException
WebhookSignature.IsValid(body, signature, timestamp, secret);       // true or false
WebhookSignature.Compute(body, timestamp, secret);                  // the expected hex, for your tests

var webhookEvent = WebhookEvent.ParseAndVerify(body, signature, timestamp, secret);
var webhookEvent = WebhookEvent.Parse(body);                        // no verification
webhookEvent.Id; webhookEvent.Created; webhookEvent.Type;
webhookEvent.Data;                                                  // JsonElement, PascalCase properties
webhookEvent.GetData<T>();                                          // deserialise Data into your own type
```

## Dependency injection

```csharp
builder.Services.AddSingleton(new ThriveaClientOptions { ApiKey = builder.Configuration["Thrivea:ApiKey"]! });
builder.Services.AddHttpClient<IThriveaClient, ThriveaClient>();
```

Take `IThriveaClient` in constructors. The `HttpClient` comes from `IHttpClientFactory`, so its handlers, logging and
lifetime are the host's.

## Compatibility

The API only adds; the SDK follows. An enum value a version does not know arrives as the string the API sent (job
openings) or as the enum's `Unknown` member (employees, org units), never as an exception. Semantic versioning; the
major version changes only with the API's. `openapi/thrivea-v1.openapi.json` in the repository is the contract the
SDK is tested against on every build, and a nightly job compares it with what the development host serves.
