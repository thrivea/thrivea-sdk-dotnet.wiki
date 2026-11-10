# Guide: a careers website

Your website or CMS publishes the job ads; Thrivea Hiring tracks the applicants behind them. This guide is the whole
flow, from the key to the first application, with the decisions that keep it simple.

## What you need

- An API key with `read:job_openings`, `write:job_openings` and `write:candidate_applications`
  ([Authentication and API keys](Authentication-and-API-keys)). Nothing more: the site cannot read the employee directory
  even if the key leaks. Add `read:webhook_endpoints` and `write:webhook_endpoints` only if the site will keep itself in
  sync through webhooks (step 5).
- The `Thrivea.Sdk` package, or any HTTP client.
- A place to store, per ad, the Thrivea job id it belongs to.

## The model: one job, several ads

A **job opening** in Thrivea is the position people are hired for and the pipeline the applicants move through. An
**ad** is how your site advertises it: there may be two for one job (two cities, two languages, a repost). Keep one job
per position and tell the ads apart with a **tag per ad** on the application, such as `#frontend-engineer-novi-sad`.
Recruiters filter by tag; the pipeline stays one.

## 1. When an ad is written: find or create the job

Your editor either picks an existing Thrivea job or the CMS creates one. `external_ref` is your ad's or position's own
id, and makes the create idempotent: the same `external_ref` again returns the job already created.

```csharp
async Task<JobOpening> FindOrCreateAsync(IThriveaClient client, string externalRef, string title, string workplaceType)
{
    await foreach (var job in client.JobOpenings.ListAutoPagingAsync(new JobOpeningListOptions { Status = JobOpeningStatus.Open }))
    {
        if (job.ExternalRef == externalRef) return job;
    }

    return await client.JobOpenings.CreateAsync(
        new JobOpeningCreateOptions
        {
            Title = title,
            WorkplaceType = workplaceType,
            ExternalRef = externalRef,
            Description = $"Summary of the role. Full ad: https://www.example.com/career/{externalRef}"
        },
        new RequestOptions { IdempotencyKey = $"job-{externalRef}" });
}
```

Store `job.Id` on the ad. A job created this way is open and not published on Thrivea's own careers page, uses no posting
slot, and has no hiring team until a recruiter assigns one in Thrivea; applications can be sent at once.

If your editors would rather pick from Thrivea's jobs, show them `GET /v1/job_openings?status=open` and store the chosen
id.

## 2. When the form is submitted: send the application

Send it with the ad's tag, the applicant's message as `cover_note`, your submission id as `external_ref` and as the
`Idempotency-Key`, and the CV if there is one.

```csharp
var application = await client.CandidateApplications.CreateAsync(
    new CandidateApplicationCreateOptions
    {
        JobOpeningId = ad.ThriveaJobId,
        FirstName = form.FirstName,
        LastName = form.LastName,
        Email = form.Email,
        Phone = form.Phone,
        CoverNote = $"{form.Message}\n\nPreferred city: {form.City}. Heard about us: {form.Source}.",
        Tags = { ad.Tag, $"#{form.City.ToLowerInvariant()}" },
        ExternalRef = form.SubmissionId,
        Cv = form.Cv is null ? null : new FileUpload(form.Cv.OpenReadStream(), form.Cv.FileName, FileUpload.ContentTypeFor(form.Cv.FileName))
    },
    new RequestOptions { IdempotencyKey = form.SubmissionId });
```

What Thrivea does with it: finds the candidate by e-mail or creates them, finds or creates the tags and adds them to the
candidate, stores the CV, puts the application in the job's first stage and tells the hiring team. The same candidate
applying to the same job again updates the first application, so a double click or a retried request makes one, and a
person who comes back years later with a new CV lands on the application the team already has: the new CV becomes the
current version and a rejected application goes back to the first stage. `updated` on the response says whether
anything changed.

Fields your form has that the API does not: put them in `cover_note` as labelled lines. Recruiters read it on the
application.

## 3. Handling the answer

| Outcome | What to do |
|---|---|
| `201` or `200` | Thank the applicant. Keep `application.Id` with the submission if you want to reconcile later. |
| `400 invalid_request_error` | A field is wrong; `param` names it. Show the form error (`email`, `cv`). |
| `404 resource_missing` with `param: job_opening_id` | The ad points at a job that is closed, archived or gone. Alert your editors; tell the applicant the position is no longer open. |
| `403 permission_error` | The key lacks a scope, or the workspace's plan lacks Hiring. A configuration problem, not the applicant's. |
| `429` | Back off for `Retry-After` seconds and retry with the same `Idempotency-Key`. |
| `5xx` or no answer | Retry with the same `Idempotency-Key`; it cannot double-create. Queue the submission if the retry fails too, and tell the applicant it was received. |

Never drop a submission because Thrivea did not answer: keep it and retry; the idempotency key makes the retry safe.

## 4. Listing the jobs on the site

If the site shows Thrivea's open jobs rather than the CMS's own ads: `GET /v1/job_openings?status=open`, cache the
result for a few minutes, and link each to your own form with the job id. The object has `title`, `workplace_type`
and `published`; the full ad text lives on your side.

## 5. Keeping the site in sync: webhooks

A recruiter closes or unpublishes a job in Thrivea; your ad should come down too. Rather than polling, subscribe an
endpoint to the job opening events once, and keep the secret it returns:

```csharp
var endpoint = await client.WebhookEndpoints.CreateAsync(new WebhookEndpointCreateOptions
{
    Url = "https://www.example.com/thrivea/webhook",
    Description = "Careers site",
    EventTypes =
    {
        WebhookEventTypes.JobOpeningClosed,
        WebhookEventTypes.JobOpeningReopened,
        WebhookEventTypes.JobOpeningArchived,
        WebhookEventTypes.JobOpeningUpdated
    }
});
Store(endpoint.Secret); // shown this once
```

Then, for each delivery, verify it, answer `200` at once, and act on the job it carries:

```csharp
var webhookEvent = WebhookEvent.ParseAndVerify(body, signatureHeader, timestampHeader, secret);
var job = webhookEvent.GetData<JobOpening>()!;

var ad = await ads.FindByThriveaJobIdAsync(job.Id);
if (ad is null) return Results.Ok(); // a job no ad of ours points at

if (job.Status == JobOpeningStatus.Open) await ads.ShowAsync(ad, job.Title);
else await ads.HideAsync(ad);          // closed or archived: no more applications
return Results.Ok();
```

Act on `job.Status` rather than on the event type: events about one job can arrive out of order, and the status says
what the job is now. The same event can arrive twice; showing or hiding an ad twice is harmless. Signatures, retries and
every event: [Webhook events](Webhook-events). The job opening events are rolling out; a subscription is accepted once
`GET /v1/webhook_endpoints/event_types` lists them.

## 6. Going live

1. Get a key for a test workspace, run the flow end to end, and look at the application in Thrivea Hiring.
2. Get the production key with the three scopes (five with webhooks). It acts for the workspace, not for the person who
   minted it, so it keeps working when that person leaves.
3. Put the key in your secret store; log `Request-Id` with every call.
4. Agree with the recruiters on the tag names per ad, so they can set up their filters.

The SDK repository has a runnable sample of this flow: `samples/Thrivea.Sdk.Samples.Careers`.
