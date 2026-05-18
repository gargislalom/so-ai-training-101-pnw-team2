---
applyTo: "**/*.ts,**/*.tsx"
---

## Testing

- Do not add test assertions for the presence or contents of log statements, since log messages are implementation details that may change frequently.
- Feel free to remove existing test assertions that are specifically checking for log statements if they are related to the code you are modifying.

## Logging

- Never log investor names or asset manager names, since even in test environments this is considered PII
- Add `info` logs where appropriate, since `trace` and `debug` logs are turned off by default.
- Use `debug` and `trace` logs where they make sense as well so we can selectively turn them on when troubleshooting issues.
- APIs should begin with an `info` log instead of a `trace` log, to improve troubleshooting

## Database

- We are using a modified DynamoDB single-table design, so we often have multiple kinds of records coexisting in a single table.
- Be mindful of access patterns and ensure queries use appropriate partition and sort keys.

## Dependencies

- Don't add additional dependencies without asking first.
- If you think a new dependency may be appropriate, please justify why it is beneficial or necessary and include:
  - The specific problem it solves
  - Information about the dependency's support and maintenance status (last update, issue response time)
  - Popularity metrics (npm weekly downloads, GitHub stars)
  - Governance and security considerations
  - Alternative approaches or libraries we might use instead
- We wish to avoid adding unsupported or poorly-maintained dependencies.
