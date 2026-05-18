---
title: "Internal Request Intake and Tracking (MVP)"
summary: "Centralize request submission and enable status tracking with notifications to reduce manual follow-ups."
owner: "SO / Product"
priority: "P0"
phase: "Phase 1 (MVP)"
personas:
  - "Employee Requestor"
  - "Operations/Admin"
okrs:
  objective: "Reduce request handling friction by standardizing intake and improving visibility for requestors and admins."
  key_results:
    - description: "Increase % of requests completed without manual follow-up"
      target: ">= 60% (MVP baseline to be validated)"
      timeframe: "Pilot"
    - description: "Improve transparency: % of requests with visible status to requestor"
      target: ">= 95%"
      timeframe: "Pilot"
    - description: "Reduce average time-to-triage for new requests"
      target: "TBD (capture baseline, then reduce by 20%)"
      timeframe: "Pilot"
business_value: "Reduces time lost to ad hoc tracking and follow-ups, improving operational efficiency and requestor experience."
success_metrics:
  - "% of requests completed without manual follow-up"
  - "Average request resolution time"
  - "Requestor satisfaction"
regulatory_requirements:
  - "None identified for internal MVP; confirm if data access requests require audit retention policies."
security_considerations:
  - "Role-based access control (requestor vs admin)"
  - "Least-privilege access to request data"
  - "Encryption in transit and at rest (platform default)"
dependencies:
  - "Authentication/authorization (SSO or org identity provider)"
  - "Persistent data store for requests"
estimated_effort: "2–3 sprints"
monitoring_metrics:
  - "p90 page load time"
  - "notification delivery success rate"
  - "request creation success rate"
acceptance_criteria:
  - "Requestors can submit a request through a centralized form and receive a confirmation."
  - "Requestors can view the status of their submitted requests."
  - "Admins can view and update request status and category."
  - "Status change triggers a notification to the requestor."
out_of_scope:
  - "Full workflow automation and complex approvals"
  - "Deep integrations with external ticketing systems (Phase 2)"
stakeholders:
  - "Operations lead"
  - "IT support lead"
  - "Security partner"
links:
  - "context (ingestion)/internal-request-intake-prd.md"
---

## Human-readable Summary
Deliver a lightweight MVP for internal request intake: a single place to submit requests, track status, and notify users on updates. This reduces manual follow-ups and improves transparency for both requestors and admins.

## OKRs
Objective: Reduce request handling friction by standardizing intake and improving visibility.

Key Results:
- KR1: Increase % of requests completed without manual follow-up to >= 60% (baseline to be validated)
- KR2: Ensure >= 95% of requests show a visible status to requestors
- KR3: Establish baseline time-to-triage and reduce it by 20% in pilot

## Personas Impacted
- Primary persona: Employee Requestor — faster submission and clearer status visibility
- Secondary persona: Operations/Admin — centralized queue management and reduced follow-up noise

## Validation / QA Plan
- Happy-path tests for request creation, confirmation, and status visibility
- Permission tests (requestor can only see own requests; admin can see all)
- Notification tests for status change events
- Basic performance checks for common flows (submit, list, update)

## Monitoring & Metrics
- Request creation success rate
- Notification delivery success rate
- p90 page load time for request list and request detail views

## Notes & Links
Source PRD: context (ingestion)/internal-request-intake-prd.md