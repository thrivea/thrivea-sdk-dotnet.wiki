# Thrivea Public API and .NET SDK

Welcome. This wiki is the developer documentation for the Thrivea public REST API (`/v1`) and for
[`Thrivea.Sdk`](https://www.nuget.org/packages/Thrivea.Sdk), the official .NET client. It covers what the
[README](https://github.com/thrivea/thrivea-sdk-dotnet#readme) only summarises: every resource and field, every webhook
event with a sample body, how to verify a signature, how errors, paging, idempotency and rate limits work, and two
end-to-end guides.

| Start here | |
|---|---|
| [Getting started](Getting-started) | Install the SDK, get a key, make the first calls (curl and C#). |
| [Authentication and API keys](Authentication-and-API-keys) | Bearer keys, the 15 scopes, who may mint a key, expiry and revocation. |
| [Conventions](Conventions) | Identifiers, list envelope and cursors, filtering, incremental sync, idempotency, rate limits, versioning. |
| [Errors](Errors) | The error object, every `type`, what to branch on, `Request-Id`. |

| Resources | |
|---|---|
| [Employees](Employees) | Read the people in the workspace. |
| [Org units and org unit types](Org-units-and-org-unit-types) | Read and write the organisation structure. |
| [Cost centers](Cost-centers) | Read and write cost centers, with incremental sync. |
| [Job openings](Job-openings) | List the jobs a workspace is hiring for, or create one for your own ad. |
| [Candidates and applications](Candidates-and-applications) | Send an application, with a CV, and read the candidate behind it. |
| [Webhook endpoints](Webhook-endpoints) | Register where Thrivea should post events. |

| Webhooks | |
|---|---|
| [Webhook events](Webhook-events) | The event catalogue, a sample body per event, delivery and retries, signature verification in C#, Node.js and Python. |

| Guides | |
|---|---|
| [Guide: a careers website](Guide-careers-website) | Your site or CMS publishes the ad, Thrivea Hiring tracks the applicants. |
| [Guide: syncing the organisation](Guide-organisation-sync) | Keep another system's people and org structure in step with Thrivea. |

| Reference | |
|---|---|
| [SDK reference](SDK-reference) | `ThriveaClient`, options, services, exceptions, `TypeId`, `FileUpload`, `WebhookSignature`, dependency injection. |
| [OpenAPI document](https://github.com/thrivea/thrivea-sdk-dotnet/blob/main/openapi/thrivea-v1.openapi.json) | The machine-readable contract the SDK is tested against. |
| [Changelog](Changelog) | What the API and the SDK added, by date. |

## In one paragraph

The base URL is `https://api.thrivea.com`. Every request carries `Authorization: Bearer tk_live_…`, an API key a
workspace administrator minted with the scopes your integration needs. Resources are JSON with `snake_case` fields and
prefixed identifiers (`job_01h2xcejqtf2nbrexx3vqjhp41`). Lists come in pages with a cursor. Writes take an
`Idempotency-Key`. Errors are one object with a stable `type`. Webhooks post signed JSON to an `https` URL you register,
and retry for about two days. The API only adds, never removes: a client written today keeps working.

## Support

Open an issue in this repository for the SDK. For the API, your workspace's Thrivea contact or support@thrivea.com; quote
the `Request-Id` header of a failing call, it is the id our logs carry.
