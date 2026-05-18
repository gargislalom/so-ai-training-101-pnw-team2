---
title: "Admin can update request status and category"
parent_epic: "documentation (output)/epics/epic-internal-request-intake-tracking.md"
summary: "Enable admins to triage requests by changing status and category."
owner: "Product/Engineering"
priority: "P0"
sprint: "Sprint 2"
story_points: "5"
personas:
  - "Operations/Admin"
dependencies:
  - "RBAC role for admin"
acceptance_criteria:
  - "As an Operations/Admin, I can update request status so that I can triage and move work forward."
  - "Given I am an admin, when I update a request status, then the status is saved and visible to the requestor."
  - "Given I am an admin, when I recategorize a request, then the updated category is saved and displayed consistently."
tasks:
  - "Implement admin request queue view (all requests)"
  - "Implement status/category update actions"
  - "Add RBAC checks for admin-only actions"
  - "Add audit-friendly timestamps for updates"
links:
  - "documentation (output)/epics/epic-internal-request-intake-tracking.md"
  - "context (ingestion)/internal-request-intake-prd.md"
---

User story (required format):

As a Operations/Admin, I can update request status so that I can triage and move work forward.