---
applyTo: "**"
---

# Update Bruno Collection

Auto-detect new API endpoints and update Bruno testing collection. Auto-creates structure as needed.

## Context
- Use after implementing new REST endpoints
- Scans controllers, git changes, conversation history, and OpenAPI spec
- Auto-creates `bruno/` directory and module folders
- Generates `.bru` files with schemas, headers, examples, tests

## Requirements
- Complete endpoint implementations (controller + service + repository if needed)
- Proper TypeScript typing for request/response
- REST conventions followed
- Authentication requirements specified

## Implementation Steps

1. **Detect** - Scan `service/src/controllers/` for TSOA decorators (`@Get`, `@Post`, `@Patch`, etc.), check `service/generated.swagger.json`, review conversation memory
2. **Extract** - Get HTTP method, route, request/response schemas, params, auth requirements from `@Security` decorators
3. **Structure** - Create `bruno/` if missing, add `bruno.json`, `environments/` (dev/staging/prod), module folders by resource name
4. **Generate** - Create `bruno/{module}/{method}-{name}.bru` files with method, URL, headers, body examples from TS types, tests
5. **Configure** - Set `{{baseUrl}}` and `{{authToken}}` in environment files

## Quality Checks
- [ ] All new endpoints included
- [ ] Schemas match TS types
- [ ] Auth configured
- [ ] Module folders organized by resource
- [ ] Structure preserved when updating

## Related
- `.cursor/rules/derived/lambdaHandlerPatterns.mdc`
- `service/generated.swagger.json`

## Structure (Auto-created)

```
bruno/
├── bruno.json                    # Metadata
├── environments/
│   ├── dev.bru
│   ├── staging.bru
│   └── prod.bru
├── loans/                        # Module per resource
│   ├── get-loan.bru
│   ├── update-loan.bru
│   └── ...
└── health/
    └── health-check.bru
```

## .bru File Format

```bru
meta {
  name: Update Loan
  type: http
}

patch {
  url: {{baseUrl}}/loans/:loanId
  body: json
  auth: bearer
}

params:path {
  loanId: 12345
}

body:json {
  {
    "queueDays": 5,
    "serviceFeePercent": 1.5
  }
}

auth:bearer {
  token: {{authToken}}
}

tests {
  test("Status is 200", function() {
    expect(res.status).to.equal(200);
  });
}
```

## Examples

**After implementing endpoint:**
```
/update-bruno-collection
→ Scans controllers, creates bruno/loans/update-loan.bru with schema
```

**First-time setup:**
```
/update-bruno-collection
→ Creates bruno/ structure, environments, all .bru files from existing controllers
```

**Bulk update:**
```
/update-bruno-collection
→ Reviews conversation, detects multiple new endpoints, creates all .bru files
```

## Environment Files

```bru
vars {
  baseUrl: https://api.example.com
  authToken: token-here
}
```

## Execution

1. Check/create `bruno/` structure
2. Scan controllers and conversation for new endpoints
3. Show detected endpoints for confirmation
4. Generate `.bru` files in module folders
5. Update environments
6. Summary of changes

