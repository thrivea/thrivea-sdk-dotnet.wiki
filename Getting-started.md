# Getting started

## 1. Get an API key

A key is minted by an administrator of the Thrivea workspace you integrate with, who holds the permission *Access
security settings*. They choose the key's **scopes** (what it may read and write, see
[Authentication and API keys](Authentication-and-API-keys)) and an optional expiry, and hand you the key once. Ask for
the smallest set of scopes that does the job: a careers website needs `read:job_openings`, `write:job_openings` and
`write:candidate_applications`, nothing more.

A key looks like `tk_live_…`. Treat it as a password: keep it in a secret store, never in source control or a browser.

## 2. Install the SDK (optional)

```shell
dotnet add package Thrivea.Sdk
```

The package targets `netstandard2.0` and `net8.0`, so it runs on .NET Framework 4.6.2+, .NET 6, 8 and 10, ASP.NET Core
and any CMS on .NET. You can also call the API with any HTTP client; every page here shows both.

## 3. The first call

List the open job openings.

```shell
curl https://api.thrivea.com/v1/job_openings \
  -H "Authorization: Bearer tk_live_…"
```

```json
{
  "object": "list",
  "url": "/v1/job_openings",
  "has_more": false,
  "data": [
    {
      "object": "job_opening",
      "id": "job_01k9m3z4r7f8n9pq2s3t4v5w6x",
      "title": "Frontend Engineer",
      "status": "open",
      "workplace_type": "onsite",
      "published": true,
      "external_ref": null,
      "created_at": "2026-11-03T09:12:44Z"
    }
  ]
}
```

```csharp
using Thrivea;

var client = new ThriveaClient("tk_live_…");

await foreach (var job in client.JobOpenings.ListAutoPagingAsync())
{
    Console.WriteLine($"{job.Id} {job.Title} ({job.Status})");
}
```

## 4. The first write

Send an application for one of those jobs. The candidate is found by e-mail or created, the application lands in the
job's first pipeline stage, and the hiring team is told.

```shell
curl https://api.thrivea.com/v1/candidate_applications \
  -H "Authorization: Bearer tk_live_…" \
  -H "Idempotency-Key: form-submission-8831" \
  -H "Content-Type: application/json" \
  -d '{
        "job_opening_id": "job_01k9m3z4r7f8n9pq2s3t4v5w6x",
        "first_name": "Ana",
        "last_name": "Anić",
        "email": "ana@example.com",
        "phone": "+381 60 000 0000",
        "cover_note": "Preferred city: Novi Sad.",
        "tags": ["#frontend-engineer", "#novi-sad"],
        "external_ref": "form-submission-8831"
      }'
```

```csharp
var application = await client.CandidateApplications.CreateAsync(
    new CandidateApplicationCreateOptions
    {
        JobOpeningId = "job_01k9m3z4r7f8n9pq2s3t4v5w6x",
        FirstName = "Ana",
        LastName = "Anić",
        Email = "ana@example.com",
        Phone = "+381 60 000 0000",
        CoverNote = "Preferred city: Novi Sad.",
        Tags = { "#frontend-engineer", "#novi-sad" },
        ExternalRef = "form-submission-8831",
        Cv = FileUpload.FromPath("ana-cv.pdf")
    },
    new RequestOptions { IdempotencyKey = "form-submission-8831" });

Console.WriteLine($"{application.Id} for candidate {application.CandidateId}");
```

## 5. Where to go next

- The shape every resource shares, paging and idempotency: [Conventions](Conventions).
- What a failing call looks like and what to branch on: [Errors](Errors).
- Being told when something changes in Thrivea: [Webhook events](Webhook-events).
- The whole careers-site flow, including finding or creating the job behind an ad:
  [Guide: a careers website](Guide-careers-website).

## A test workspace

Call the production API with a key from a workspace set up for testing. Your Thrivea contact can give you one, and can
point the SDK at a different host through `ThriveaClientOptions.BaseUrl` when that is arranged.
