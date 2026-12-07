# JSONPlaceholder API Testing

A QA portfolio project demonstrating functional REST API testing and automated response validation using Postman and JavaScript.

## Project objectives

- Validate simulated CRUD operations using GET, POST, PUT, PATCH and DELETE.
- Verify HTTP status codes, response headers, JSON fields, data types and response values.
- Demonstrate positive and negative testing and repeatable collection execution.

## Tools and environment

- Postman and Postman Collection Runner
- JavaScript (`pm.test` and `pm.expect`)
- JSONPlaceholder REST API: https://jsonplaceholder.typicode.com
- Collection format: Postman v2.1

## Test coverage and recorded results

| ID | Method | Endpoint | Scenario | HTTP status | Passed | Failed | Response time (ms) |
|---|---|---|---|---:|---:|---:|---:|
| API-001 | GET | /posts/1 | Retrieve a single post | 200 | 3 | 0 | 1321 |
| API-002 | GET | /posts/1 | Verify status code | 200 | 2 | 0 | 771 |
| API-003 | POST | /posts | Create a new post | 201 | 3 | 0 | 1168 |
| API-004 | PUT | /posts/1 | Update an existing post | 200 | 3 | 0 | 1450 |
| API-005 | DELETE | /posts/1 | Delete an existing post | 200 | 2 | 0 | 1007 |
| API-006 | GET | /posts/99999 | Retrieve a non-existing post | 404 | 2 | 0 | 939 |
| API-007 | GET | /posts | Retrieve all posts | 200 | 4 | 0 | 1005 |
| API-008 | GET | /posts/1 | Verify response content type | 200 | 3 | 0 | 539 |
| API-009 | PATCH | /posts/1 | Update a specific field | 200 | 4 | 0 | 704 |
| API-010 | GET | /posts/1 | Validate JSON response fields | 200 | 4 | 0 | 581 |
| **Total** | | | | | **30** | **0** | **9485** |

## Execution summary

Recorded run: 7 December 2026, 20:36 local time (one iteration).

- Requests: 10
- Automated tests: 30
- Passed: 30; failed: 0; skipped: 0
- Pass rate: 100%
- Execution errors: 0
- Total elapsed duration: 10.474 seconds
- Average response time: 948.5 ms

The expected 404 response in API-006 is a successful negative test. Response times are observations from a single functional run, not performance benchmarks.

## Project structure

```text
JSONPlaceholder-API-Testing/
├── 01-Test-Documentation/
│   ├── API-Test-Plan.docx
│   └── API-Test-Cases.xlsx
├── 02-Postman-Collection/
│   └── JSONPlaceholder API Testing.postman_collection.json
├── 03-Test-Results/
│   ├── JSONPlaceholder-API-Test-Run-Results.json
│   ├── Collection-Run-Results.json
│   └── API-Test-Execution-Report.docx
├── 04-Screenshots/
│   ├── 01-Collection-Run-Summary.png
│   ├── Collection-Run-Grid.png
│   └── Run-2026-12-07-* (six screenshots)
└── README.md
```

## How to run

1. Open Postman and import the JSON collection from `02-Postman-Collection`.
2. Verify that the collection variable `base_url` is set to `https://jsonplaceholder.typicode.com`.
3. Open the Collection Runner and select all ten requests.
4. Select a local functional run with one iteration, no environment, no data file and zero delay.
5. Start the run and review the assertion results. The expected outcome is 30 passing tests and zero failures, subject to API availability and unchanged test data.

## Evidence and documentation

- [Test plan](01-Test-Documentation/API-Test-Plan.docx) (retrospective)
- [Test cases and assertion results](01-Test-Documentation/API-Test-Cases.xlsx)
- [Execution report](03-Test-Results/API-Test-Execution-Report.docx)
- [Run summary screenshot](04-Screenshots/01-Collection-Run-Summary.png)
- [Grid view screenshot](04-Screenshots/Collection-Run-Grid.png)

- [Primary run JSON](03-Test-Results/Collection-Run-Results.json)
- [Primary run grid](04-Screenshots/Run-2026-12-07-2036-Grid.webp)
- [Additional verification grid](04-Screenshots/Run-2026-12-07-2122-Grid.webp)

## Limitations

JSONPlaceholder is a mock API: write operations are simulated and do not permanently change server data. Tests depend on the public API and its expected dataset, including the 100-post count and the original post 1 body. Authentication, security, load testing and database persistence validation are outside this project's scope. No failures were observed in the recorded run; this does not establish that the API is defect-free. The workspace collection was rerun successfully; independent re-import of the saved export was not confirmed. A separate 21:22 screenshot-only run also passed 30 assertions (265 ms mean, 3.983 s duration).

## Skills demonstrated

REST API testing, HTTP methods and status codes, JSON validation, positive and negative testing, JavaScript assertions, collection variables, test execution, evidence collection and QA documentation.
