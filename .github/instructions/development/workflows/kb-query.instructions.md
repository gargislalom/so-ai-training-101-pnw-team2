---
applyTo: "**"
---

**Purpose**
Query the knowledge base for <TEAM_NAME> architectural information to inform implementation decisions.

**Guardrails**
- Always notify the user that you're querying the knowledge base
- Provide a one-sentence summary of findings
- Ask if the user wants results saved to a file
- Use retrieved information to inform recommendations

**Steps**
1. Determine the query context:
   - If input looks like a file path (contains `.md`, `.txt`, or path separators), read the file first
   - If specific query provided in command arguments or conversation, check length
   - If working on a feature/service, infer query from context (e.g., "Investor Service architecture")
   - If insufficient context, ask user: "What architectural information would you like to retrieve?" and wait for response

2. Handle excessive context (>10,000 characters or file paths):
   - If file path detected, read the file contents
   - If content >10,000 chars, automatically extract key concepts and create focused summary
   - Inform user: "I've extracted these key concepts from the context: [list]. Generated query: [query]"

3. Construct the query:
   - Maximum: 20,000 characters (API hard limit)
   - Optimal: 500-1,000 characters for focused results
   - Threshold: Auto-summarize if >10,000 characters
   - Use natural language phrases without commas
   - Combine concepts with "and" or spaces
   - Examples:
     - "Investor Service architecture core service patterns domain events"
     - "adapter pattern and third-party integrations"
     - "domain event architecture and patterns"

4. Execute the AWS CLI command:
   ```bash
   aws bedrock-agent-runtime retrieve \
     --knowledge-base-id JOVETQBNBE \
     --retrieval-query text="[YOUR QUERY HERE]" \
     --retrieval-configuration 'vectorSearchConfiguration={numberOfResults=5}' \
     --output json | jq -r '.retrievalResults[] | "\n=== Source: \(.location.s3Location.uri // .location.webLocation.url // "Unknown") ===\n\(.content.text)\n"'
   ```

4. Display results with notification:
   ```
   🔍 Retrieving relevant architectural information from the <TEAM_NAME> knowledge base...
   
   [Summary]: [One sentence summary of what was found]
   
   [Display the retrieved content]
   ```

5. Apply the information:
   - Use retrieved content to inform your recommendations
   - Reference specific architectural patterns found
   - Cite sources when making suggestions

6. Ask the user:
   ```
   Would you like me to save these results to a file? If so, please provide the file path or I can suggest one based on the query.
   ```

**Reference**
- Knowledge Base ID: `JOVETQBNBE`
- API Documentation: [AWS Bedrock KnowledgeBaseQuery](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent-runtime_KnowledgeBaseQuery.html)
- Query format: Natural language, no commas, space-separated concepts
- Default results: 5 documents (adjustable)
- Source: s3://<PRODUCT_SLUG>-architecture-docs/

