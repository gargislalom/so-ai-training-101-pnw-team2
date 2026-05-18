---
title: "Submit request via centralized intake form"
parent_epic: "documentation (output)/epics/epic-internal-request-intake-tracking.md"
summary: "Allow employees to submit a new request through a standardized form."
owner: "Product/Engineering"
priority: "P0"
sprint: "Sprint 1"
story_points: "3"
personas:
  - "Employee Requestor"
dependencies:
  - "Authentication available"
acceptance_criteria:
  - "As an Employee Requestor, I can submit a request so that I can get help without emailing or messaging multiple people."
  - "Given I am authenticated, when I submit a valid request, then the system saves the request and shows a confirmation."
  - "Given I submit an invalid request, when required fields are missing, then the system shows validation errors and does not save."
tasks:
  - "Create intake form UI with required fields and category selection"
  - "Implement API endpoint to create request record"
  - "Add input validation and error handling"
  - "Add unit tests for validation and create-request flow"
links:
  - "documentation (output)/epics/epic-internal-request-intake-tracking.md"
  - "context (ingestion)/internal-request-intake-prd.md"
---

User story (required format):

As a Employee Requestor, I can submit a request so that I can get help without emailing or messaging multiple people.