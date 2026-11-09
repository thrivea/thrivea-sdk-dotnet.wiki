# Job openings

The jobs a workspace is hiring for in Thrivea Hiring. Your system reads them to show them, or creates one to stand
behind an ad it publishes itself.

| Operation | Scope |
|---|---|
| `GET /v1/job_openings`, `GET /v1/job_openings/{id}` | `read:job_openings` |
| `POST /v1/job_openings` | `write:job_openings` |

## The object

```json
{
  "object": "job_opening",
  "id": "job_01k9m3z4r7f8n9pq2s3t4v5w6x",
  "title": "Frontend Engineer",
  "status": "open",
  "workplace_type": "onsite",
  "published": true,
  "external_ref": "cms-ad-42",
  "created_at": "2026-11-03T09:12:44Z"
}
```

| Field | Type | Notes |
|---|---|---|
| `title` | string | |
| `status` | string | `open`, `closed` or `archived`. |
| `workplace_type` | string | `onsite`, `remote` or `hybrid`. |
| `published` | boolean | Whether the job is on Thrivea's own careers page. A job your system created is `false` until a recruiter publishes it; applications can be sent either way. |
| `external_ref` | string or null | Your own id for the job, set on create. |
| `created_at` | timestamp | |

The object carries no hiring team, pipeline or applicant count: those are Thrivea's screens' concern.

## List

```shell
curl "https://api.thrivea.com/v1/job_openings?status=open&limit=50" -H "Authorization: Bearer tk_live_…"
```

| Parameter | Notes |
|---|---|
| `status` | `open` (the default), `closed` or `archived`. Anything else is `400`. |
| `limit` | 1–100, default 10. |
| `starting_after` | Cursor. Jobs are listed oldest first. |

```csharp
await foreach (var job in client.JobOpenings.ListAutoPagingAsync(new JobOpeningListOptions { Status = JobOpeningStatus.Open }))
{
    Console.WriteLine($"{job.Id} {job.Title}");
}
```

## Retrieve

```csharp
var job = await client.JobOpenings.GetAsync("job_01k9m3z4r7f8n9pq2s3t4v5w6x");
```

## Create

Creates a job that is **open, not published**, on the workspace's default pipeline, with no hiring team until a recruiter
assigns one. It uses no posting slot of the workspace's plan.

```shell
curl https://api.thrivea.com/v1/job_openings \
  -H "Authorization: Bearer tk_live_…" -H "Idempotency-Key: cms-ad-42" \
  -H "Content-Type: application/json" \
  -d '{
        "title": "Frontend Engineer",
        "description": "Summary of the role. Full ad: https://www.example.com/career/frontend-engineer",
        "workplace_type": "onsite",
        "external_ref": "cms-ad-42"
      }'
```

| Field | Notes |
|---|---|
| `title` | Required. |
| `description` | Optional. A summary and a link to the full ad is enough; recruiters read it in Thrivea. |
| `workplace_type` | `onsite`, `remote` or `hybrid`. |
| `external_ref` | Your own id. **The same `external_ref` again returns the job already created**, never a second one, so a sync that runs twice is safe. |

```csharp
var job = await client.JobOpenings.CreateAsync(
    new JobOpeningCreateOptions
    {
        Title = "Frontend Engineer",
        Description = "Summary of the role. Full ad: https://www.example.com/career/frontend-engineer",
        WorkplaceType = WorkplaceType.Onsite,
        ExternalRef = "cms-ad-42"
    },
    new RequestOptions { IdempotencyKey = "cms-ad-42" });
```

The key's person must be allowed to create job openings in Thrivea (a Hiring administrator, or the right to manage job
openings); otherwise `403 permission_error`.

## Webhook events

Subscribe a [webhook endpoint](Webhook-endpoints) to hear about a job without polling:

| Event | Sent when |
|---|---|
| `job_opening.created` | A job opening is created, in Thrivea or through this API. |
| `job_opening.updated` | Its title, description, workplace type, sites or positions change. |
| `job_opening.published`, `job_opening.unpublished` | It goes on or comes off Thrivea's careers page. |
| `job_opening.closed`, `job_opening.reopened`, `job_opening.archived` | Its status changes. |

Each carries the job opening above, as it is after the change. These events are rolling out; see
[Webhook events](Webhook-events) for the catalogue, signatures and retries.

## Several ads, one job

A job opening in Thrivea is the thing people are hired for; an ad is how it is advertised. When one job is advertised
several ways (two cities, two languages, two boards), create **one** job and send every ad's applications to it with a
tag per ad, such as `#frontend-engineer-novi-sad`, so recruiters filter by ad while the pipeline stays one. See
[Guide: a careers website](Guide-careers-website).
