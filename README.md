# API testing pipeline

Postman tests for the public practice API [Restful Booker](https://restful-booker.herokuapp.com), run by GitHub Actions with Newman in Docker.

## How the pipeline works

1. A pull request into `main` starts the `api-tests` job.
2. The job runs every request and test in the collection.
3. If every test passes, the job passes. If any test fails, the job fails.
4. A branch rule on `main` blocks the merge until `api-tests` passes.

The workflow is in `.github/workflows/api-tests.yml`. The branch rule is set in the repository settings, not in this file.

## Files

| File | Purpose |
|---|---|
| `restful-booker.postman_collection.json` | Original tests with the correct expected codes. 6 of 18 checks fail because of issues in the API. |
| `restful-booker.pipeline.postman_collection.json` | Used by the pipeline. Expects today's codes for the known issues, so a red job means something changed. |
| `docs/` | Test results and bug reports |

## Known issues in the API

| Request | Should be | Returns today | Reference |
|---|---|---|---|
| 02 and 09 Create booking | 201 | 200 | Note 1 |
| 05 Delete booking | 200 | 201 | Note 2 |
| 07 Wrong password | 401 | 200 | API-01 |
| 08 No first name | 400 | 500 | API-02 |
| 10 Update without token | 401 | 403 | API-03 |

## Run it on your computer

Docker Desktop must be running. In PowerShell, from this folder:

```powershell
docker run --rm -t -v "${PWD}:/etc/newman" postman/newman:alpine run restful-booker.pipeline.postman_collection.json
```

The login in the collection is the public demo login from the API's own documentation.
