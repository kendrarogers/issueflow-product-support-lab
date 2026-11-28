# IssueFlow | Linear Issue Management & Support Operations Lab

## Objective

Demonstrate hands-on proficiency with Linear by managing a simulated software defect throughout the product support lifecycle, from initial customer intake through engineering escalation and case closure.

## Project Environment

| Component | Details |
|---|---|
| Platform | Linear |
| Workspace | IssueFlow |
| Linear Issue ID | ISS-5 |
| Customer Case ID | IF-101 |
| Customer | Northstar Demo |
| Priority | High |
| Label | Bug |
| Final Status | Done |
| Completion Date | November 28, 2026 |

## Reported Software Defect

Completed issues revert to Open after refreshing the application dashboard.

The reported behavior may negatively affect workflow efficiency, reporting accuracy, and customer confidence in application data.

## Issue Lifecycle Management

### 1. Customer Intake and Defect Documentation

- Created a structured issue within Linear.
- Documented the customer-reported problem.
- Established reproduction steps.
- Defined expected and reported actual behavior.
- Documented customer impact and acceptance criteria.

### 2. Issue Triage and Prioritization

- Assigned High priority based on potential operational impact.
- Applied the Bug label.
- Established issue ownership through self-assignment.
- Transitioned the issue from Todo to In Progress.

### 3. Technical Investigation

Documented potential areas of investigation, including application state management, API request handling, backend persistence, and data synchronization.

Connected the investigation to supplemental REST API testing performed using Postman.

### 4. Engineering Escalation

Prepared a structured simulated engineering handoff containing:

- Defect description.
- Reproduction steps.
- Customer impact.
- Preliminary technical findings.
- Investigation hypotheses.
- Supporting testing evidence.
- Recommended next steps.

### 5. Supporting Technical Evidence

Attached Postman Collection Runner results directly to the Linear issue.

| Testing Metric | Result |
|---|---|
| API Requests | 5 |
| Automated Assertions | 24 |
| Passed Assertions | 24 |
| Failed Assertions | 0 |
| Execution Errors | 0 |
| Assertion Pass Rate | 100% |

### 6. Fix Verification and Regression Testing Plan

Established proposed post-remediation validation requirements:

- Confirm that Completed statuses persist after refreshing.
- Verify status persistence after navigating away and returning.
- Confirm unrelated issue fields remain unchanged.
- Repeat verification across multiple records.
- Check for newly introduced application errors.

### 7. Customer Communication

Prepared a professional simulated customer-facing status update communicating investigation progress, acknowledging customer impact, and outlining next steps without promising an unverified resolution.

### 8. Case Closure

Documented a final case summary covering completed support activities, technical testing results, and outstanding production verification requirements.

Transitioned the Linear issue to Done to represent completion of the portfolio exercise.

## Workflow

Customer Intake → Issue Creation → Triage → Investigation → Engineering Escalation → Evidence Documentation → Verification Planning → Customer Communication → Simulated Closure

## Skills Demonstrated

- Linear issue management
- SaaS product support
- Software defect documentation
- Incident triage and prioritization
- Technical troubleshooting
- Engineering escalation workflows
- Customer communication
- Regression testing planning
- Evidence-based documentation
- End-to-end support ownership

## Related Projects

- [Project 01 — Software Bug Investigation](../01-bug-investigation/)
- [Project 02 — REST API Testing & Troubleshooting](../02-api-testing/)

## Project Scope and Limitations

This project was completed using the actual Linear platform within an independent portfolio workspace.

The customer, application defect, engineering escalation, and customer communication are simulated. Supplemental API testing was performed against JSONPlaceholder.

The Done status represents completion of the portfolio exercise, not confirmation of a production software fix.

**Author:** Kendra Rogers

**Completed:** November 2026

## Visual Evidence

The screenshot below demonstrates the completed Linear issue, including defect documentation, priority, ownership, classification, and final workflow status.

![Completed Linear Issue ISS-5](./linear-completed-issue.png)
