# IssueFlow | Software Bug Investigation Lab

## Objective

Demonstrate a structured approach to investigating a reported SaaS application defect, assessing customer impact, documenting technical findings, and preparing an engineering escalation.

## Case Details

| Field | Details |
|---|---|
| Case ID | IF-101 |
| Customer | Northstar Demo |
| Application | IssueFlow |
| Issue Type | Software Defect |
| Priority | High |
| Affected Feature | Issue Status Management |

## Problem Statement

The customer reports that issues marked as Completed revert to Open after refreshing the application dashboard.

This behavior creates inconsistencies in issue tracking and may affect workflow efficiency, reporting accuracy, and customer confidence.

## Reproduction Steps

1. Open the IssueFlow dashboard.
2. Select an existing issue with an Open status.
3. Change the issue status to Completed.
4. Refresh the dashboard.
5. Observe the displayed issue status.

## Expected Behavior

The issue retains its Completed status after refreshing the dashboard.

## Reported Actual Behavior

The issue reverts to Open after refreshing the dashboard.

## Technical Investigation

Potential areas of investigation include:

- Frontend state management.
- Backend record persistence.
- API request and response handling.
- Database update operations.
- Dashboard refresh and data synchronization.
- Client-side caching.

These represent investigation hypotheses rather than confirmed root causes.

## Customer Impact

- Inaccurate issue status reporting.
- Potential duplication of completed work.
- Reduced confidence in application data.
- Disruption to operational workflows.
- Additional manual verification requirements.

## Troubleshooting Approach

1. Document the reported behavior and reproduction steps.
2. Compare expected and actual application behavior.
3. Identify potentially affected application components.
4. Conduct supplemental API testing.
5. Document technical findings and supporting evidence.
6. Prepare an engineering escalation.
7. Establish acceptance criteria and a regression testing plan.

## Resolution Acceptance Criteria

- Completed issues retain their status after a dashboard refresh.
- Updated statuses persist after navigating away and returning.
- Unrelated issue fields remain unchanged.
- Status updates behave consistently across multiple records.
- No additional application errors are introduced.

## Skills Demonstrated

- Application troubleshooting
- Software defect analysis
- Bug reproduction methodology
- Technical documentation
- Customer impact assessment
- Root cause investigation methodology
- Regression testing planning
- Engineering escalation preparation

## Related Projects

- Project 02: REST API Testing & Troubleshooting
- Project 03: Linear Issue Management

## Project Scope

This independent portfolio lab uses a fictional customer and application scenario. The investigation demonstrates a structured product support methodology. No production defect, confirmed root cause, or deployed software fix is claimed.

**Author:** Kendra Rogers

**Completed:** November 2026
