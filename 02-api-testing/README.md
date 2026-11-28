# IssueFlow | REST API Testing & Troubleshooting Lab

## Objective

Demonstrate hands-on REST API testing, HTTP request and response analysis, JSON payload troubleshooting, and automated validation using Postman.

## Testing Environment

| Component | Details |
|---|---|
| Related Case | IF-101 |
| Testing Tool | Postman |
| API | JSONPlaceholder |
| Base URL | https://jsonplaceholder.typicode.com |
| Data Format | JSON |
| Test Scripting | JavaScript |
| Testing Date | November 28, 2026 |

## Test Execution Summary

| Test ID | Method | Endpoint | Expected Status | Result |
|---|---|---|---|---|
| API-001 | GET | /posts/1 | 200 OK | PASS |
| API-002 | GET | /posts/9999 | 404 Not Found | PASS |
| API-003 | POST | /posts | 201 Created | PASS |
| API-004 | PATCH | /posts/1 | 200 OK | PASS |
| API-005 | DELETE | /posts/1 | 200 OK | PASS |

## Automated Testing Results

| Metric | Result |
|---|---|
| Total Requests | 5 |
| Automated Assertions | 24 |
| Passed Assertions | 24 |
| Failed Assertions | 0 |
| Skipped Assertions | 0 |
| Execution Errors | 0 |
| Assertion Pass Rate | 100% |

## Automated Assertion Coverage

- HTTP response status validation.
- JSON response validation.
- Response field and data integrity checks.
- Successful resource retrieval.
- Invalid resource handling.
- Resource creation validation.
- Partial resource update validation.
- Resource deletion response validation.

## Troubleshooting Case: Invalid JSON Payload

During execution of API-003, the initial POST request returned a 500 Internal Server Error.

### Investigation

The response contained a JSON syntax error indicating an unexpected character at line 2, column 2.

### Identified Cause

An additional opening curly brace resulted in an improperly formatted JSON request body.

### Corrective Action

- Reviewed the request payload.
- Identified and removed the extra opening curly brace.
- Verified the JSON structure.
- Resubmitted the POST request.

### Verified Outcome

The corrected request returned 201 Created, confirming successful processing of the corrected payload.

## Collection Runner Results

Two automated collection runs were successfully completed.

| Metric | Run 1 | Run 2 |
|---|---|---|
| Requests | 5 | 5 |
| Passed Assertions | 24 | 24 |
| Failed Assertions | 0 | 0 |
| Average Response Time | 304 ms | 295 ms |
| Assertion Pass Rate | 100% | 100% |

## Reproducing the Tests

1. Download the exported Postman collection from the repository root.
2. Open Postman.
3. Select Import.
4. Import the collection JSON file.
5. Open the imported collection.
6. Select Run Collection.
7. Execute all five requests.
8. Review the automated assertion results.

## Skills Demonstrated

- REST API testing
- HTTP methods and status codes
- JSON troubleshooting
- Request and response analysis
- Automated JavaScript assertions
- Positive and negative testing
- Error investigation
- Technical documentation
- Test execution and validation

## Related Projects

- [Project 01 — Software Bug Investigation](../01-bug-investigation/)
- Project 03 — Linear Issue Management

## Project Scope and Limitations

JSONPlaceholder is a public simulated REST API. Resource creation, modification, and deletion operations are simulated and do not permanently modify backend records.

These tests demonstrate API testing and troubleshooting competencies. They do not establish the root cause or resolution of the fictional IssueFlow application defect.

**Author:** Kendra Rogers

**Completed:** November 2026

## Visual Evidence

The screenshot below demonstrates successful automated API testing using Postman Collection Runner, with 24 passed assertions, zero failures, and zero execution errors.

![Postman Collection Runner Results](./postman-test-results.png)
