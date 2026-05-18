---
applyTo: "**"
---

**Additional Fields**: Add custom fields to bugs in Jira to enable them to successfully save.
```
  additional_fields:
    customfield_10310: {"value": "None"}
    customfield_10343: {"value": "Dev/QE Team Identified"}
```

### Optional Standard Fields

**Labels**: Add relevant tags
```
labels: ["documents", "frontend", "toast-notifications"]
```

**Priority**: Defaults to "3 - Medium" unless specified
```
priority: {"name": "2 - High"}
```

## Issue Type Specific Defaults

### Bug
- Feature Flag: `{"value": "None"}`
- Req Source: `{"value": "Dev/QE Team Identified"}`

### Story
- Feature Flag: `{"value": "None"}` (unless part of feature flagged work)
- Req Source: `{"value": "Intake Process"}`

### Epic
- Feature Flag: `{"value": "None"}` (unless entire epic is feature flagged)
- Req Source: `{"value": "Intake Process"}`

## Error Handling

If creation fails with custom field errors:
1. Verify custom field IDs match (they may differ per Jira instance)
2. Ensure value format is `{"value": "StringValue"}` not just `"StringValue"`
3. Check that Req Source value matches available options in Jira

