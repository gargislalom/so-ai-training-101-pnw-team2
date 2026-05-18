---
title: "View status of submitted requests"
parent_epic: "documentation (output)/epics/epic-internal-request-intake-tracking.md"
summary: "Let requestors see the status of their submitted requests."
owner: "Product/Engineering"
priority: "P0"
sprint: "Sprint 1"
story_points: "3"
personas:
  - "Employee Requestor"
dependencies:
  - "Requests are persisted"
acceptance_criteria:
  - "As an Employee Requestor, I can view my request status so that I understand progress without manual follow-up."
  - "Given I am authenticated, when I view my requests, then I see a list of my submitted requests with current status."
  - "Given I am authenticated, when I open a request, then I see request details including category and last updated timestamp."
tasks:
  - "Implement request list UI filtered to current user"
  - "Implement request detail UI"
  - "Implement API endpoint to fetch requests by requestor"
  - "Add tests for authorization and filtering"
links:
  - "documentation (output)/epics/epic-internal-request-intake-tracking.md"
  - "context (ingestion)/internal-request-intake-prd.md"
---

User story (required format):

As a Employee Requestor, I can view my request status so that I understand progress without manual follow-up.