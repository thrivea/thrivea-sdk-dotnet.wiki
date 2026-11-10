# Candidates and applications

A **candidate** is a person who applied; a **candidate application** is their application to one job opening. Your
system sends applications; it may read candidates back.

| Operation | Scope |
|---|---|
| `POST /v1/candidate_applications` | `write:candidate_applications` |
| `GET /v1/candidates`, `GET /v1/candidates/{id}` | `read:candidates` |

## Send an application

Two bodies on the same path: JSON when there is no file, `multipart/form-data` when a CV travels with it.

```shell
# JSON
curl https://api.thrivea.com/v1/candidate_applications \
  -H "Authorization: Bearer tk_live_…" -H "Idempotency-Key: form-submission-8831" \
  -H "Content-Type: application/json" \
  -d '{
        "job_opening_id": "job_01k9m3z4r7f8n9pq2s3t4v5w6x",
        "first_name": "Ana",
        "last_name": "Anić",
        "email": "ana@example.com",
        "phone": "+381 60 000 0000",
        "cover_note": "Preferred city: Novi Sad. Heard about us: LinkedIn.",
        "tags": ["#frontend-engineer", "#novi-sad"],
        "external_ref": "form-submission-8831"
      }'

# multipart, with the CV
curl https://api.thrivea.com/v1/candidate_applications \
  -H "Authorization: Bearer tk_live_…" -H "Idempotency-Key: form-submission-8831" \
  -F job_opening_id=job_01k9m3z4r7f8n9pq2s3t4v5w6x \
  -F first_name=Ana -F last_name=Anić -F email=ana@example.com \
  -F "cover_note=Preferred city: Novi Sad." \
  -F tags=#frontend-engineer -F tags=#novi-sad \
  -F external_ref=form-submission-8831 \
  -F "cv=@ana-cv.pdf;type=application/pdf"
```

| Field | Required | Notes |
|---|---|---|
| `job_opening_id` | yes | A `job_` id. The job must be **open**; it need not be published. A closed, archived or unknown job is `404 resource_missing`. |
| `first_name`, `last_name` | yes | Stored as written. |
| `email` | yes | Must be a valid address. The candidate is **found by e-mail or created**. |
| `phone` | no | |
| `cover_note` | no | Free text: the applicant's message, plus anything your form knows that the API has no field for (preferred city, how they heard of you). Recruiters read it on the application. |
| `tags` | no | Tag names; the leading `#` is optional. Each is found by name or created, and added to the candidate. In multipart, repeat the field or send one comma-separated value. |
| `external_ref` | no | Your own id of the submission. Returned on the application. |
| `cv` | no | Multipart only. One file up to **10 MB**: PDF, Word (`.doc`, `.docx`) or plain text. |

What happens: the application lands in the job's first pipeline stage, the CV is stored on the candidate, and the job's
hiring team is told (bell, push and, by the workspace's e-mail settings, e-mail). `201` with the application.

**The same candidate applying to the same job again updates the first application and returns it with `200`.** A form
that retries, or a person who submits twice, still makes one application. When the request brings something new:

- a **new CV** becomes the current version; the earlier ones stay in the application's CV history. The same file sent
  again is recognised and not stored twice;
- a **new cover note** replaces the old one, and a non-empty **phone** updates the candidate's;
- an application that was **rejected or declined** goes back to the job's first pipeline stage. One that was rejected
  permanently, or ended in a hire, is left where it is;
- the hiring team is told, as for a new application.

`updated` says whether the request changed anything: `true` on a `200` that did, `false` on a `201` and on a retry.
`cv_version` is the number of the current CV, from 1, and is absent when there is none.

```json
{
  "object": "candidate_application",
  "id": "capp_01k9m4a0b1c2d3e4f5g6h7j8k9",
  "job_opening_id": "job_01k9m3z4r7f8n9pq2s3t4v5w6x",
  "candidate_id": "cand_01k9m49z8y7x6w5v4u3t2s1r0q",
  "external_ref": "form-submission-8831",
  "has_cv": true,
  "cv_version": 1,
  "updated": false,
  "created_at": "2026-11-08T10:15:30Z"
}
```

```csharp
var application = await client.CandidateApplications.CreateAsync(
    new CandidateApplicationCreateOptions
    {
        JobOpeningId = job.Id,
        FirstName = form.FirstName,
        LastName = form.LastName,
        Email = form.Email,
        Phone = form.Phone,
        CoverNote = form.Comment,
        Tags = { "#frontend-engineer", $"#{form.City.ToLowerInvariant()}" },
        ExternalRef = form.SubmissionId,
        Cv = form.CvStream is null ? null : new FileUpload(form.CvStream, form.CvFileName, FileUpload.ContentTypeFor(form.CvFileName))
    },
    new RequestOptions { IdempotencyKey = form.SubmissionId });
```

The key's person must be allowed to add candidates in Thrivea (a Hiring administrator, or the right to manage
candidates); otherwise `403 permission_error`.

### Errors you will meet

| `param` | Message |
|---|---|
| `job_opening_id` | `400`: `job_opening_id is a job opening id (job_…).` when the prefix is wrong. `404 resource_missing`: `No open job opening with this id.` when the job is closed, archived or not in this workspace. |
| `email` | `email is not a valid e-mail address.` |
| `cv` | `cv is empty or larger than 10 MB.`, or the content type is not allowed. |

## Candidates

```json
{
  "object": "candidate",
  "id": "cand_01k9m49z8y7x6w5v4u3t2s1r0q",
  "first_name": "Ana",
  "last_name": "Anić",
  "email": "ana@example.com",
  "phone": "+381 60 000 0000",
  "headline": "Frontend engineer, 6 years",
  "tags": ["frontend-engineer", "novi-sad"],
  "created_at": "2026-11-08T10:15:30Z",
  "updated_at": "2026-11-08T10:15:30Z"
}
```

| Field | Notes |
|---|---|
| `headline` | A short line recruiters give the candidate; null until they do. |
| `tags` | Tag names without `#`. |
| `updated_at` | Bumped when the candidate's details or tags change. |

### List

```shell
curl "https://api.thrivea.com/v1/candidates?email=ana@example.com" -H "Authorization: Bearer tk_live_…"
curl "https://api.thrivea.com/v1/candidates?updated_after=2026-11-01T00:00:00Z&limit=100" -H "Authorization: Bearer tk_live_…"
```

| Parameter | Notes |
|---|---|
| `email` | The one candidate with that address, if any. |
| `updated_after` | Candidates changed at or after that instant. |
| `limit`, `starting_after` | Paging. |

```csharp
var page = await client.Candidates.ListAsync(new CandidateListOptions { Email = "ana@example.com" });
var candidate = page.Data.SingleOrDefault();

await foreach (var changed in client.Candidates.ListAutoPagingAsync(new CandidateListOptions { UpdatedAfter = lastSync })) { … }
```

### Retrieve

```csharp
var candidate = await client.Candidates.GetAsync(application.CandidateId);
```

The API returns the candidate's own details and tags, not interview notes, scorecards or the pipeline stage: those stay
in Thrivea.
