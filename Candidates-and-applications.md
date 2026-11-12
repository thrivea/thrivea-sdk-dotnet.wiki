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

### Applying again

There is **one application per candidate and job**. The candidate is the e-mail: the same address is the same person,
whatever name they type. So a request for a candidate and job that already have an application does not make a second
one; it updates the first and answers **`200`** with it. That covers both a form that retries and a person who comes back:
Ana applied in March, was turned down, and applies again in November with a new CV.

What a repeated request changes:

| It brings | What happens |
|---|---|
| A **new CV** | It becomes the current version and `cv_version` goes up by one. Earlier CVs stay in the application's history, so recruiters see both. A file identical to the current CV is recognised by its content and not stored again, so a retry adds no version. |
| A **new cover note** | It replaces the old one. |
| A **phone** number | It replaces the candidate's number. An empty one keeps it. |
| **Tags** | They are added to the candidate, as on a first application. Tags are never removed. |
| A different **name** | Ignored: the candidate keeps the name Thrivea holds. Recruiters correct names in Thrivea. |
| A different **`external_ref`** | Ignored: the application keeps the one sent first. Keep your own mapping if you need both. |

What happens to the application:

| The application is | It becomes | Who is told |
|---|---|---|
| Open, in any stage | It stays in its stage. | The hiring team, if the CV or cover note is new. |
| Rejected, or the candidate declined the offer | It goes back to the job's **first stage**. | The hiring team, as for a new application. |
| Rejected permanently, or ended in a hire | It stays where it is. The new CV and cover note are kept. | Nobody. |

A request that brings nothing new, such as a retry, changes nothing and tells nobody.

`updated` says whether the request changed the application: `true` on a `200` that brought a new CV, a new cover note or
reopened it; `false` on a `201`, on a retry, and on a request whose only news is a phone number, which goes onto the
candidate. `cv_version` is the number of the current CV, from 1, and is absent when there is none.

The same candidate applying to **another job** is a new application (`201`) for the same candidate: one person, one
candidate, one application per job.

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

The key needs the `write:candidate_applications` scope; without it the answer is `403 permission_error`. A key minted
before integration keys acts as its creator (its `acts_as` is `creator`) and also needs that person to be allowed to add
candidates in Thrivea (a Hiring administrator, or the right to manage candidates).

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
