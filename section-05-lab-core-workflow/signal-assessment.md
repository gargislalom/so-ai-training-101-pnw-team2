# Step 1 Worksheet: Signal Assessment

Before working with the agent, review each raw material file and assess its value as context for a TPM planning a software initiative for Mary's Place.

**Signal Rating definitions:**

- **high-signal** — Directly useful for understanding what to build, why, or for whom. Should be processed into structured context.
- **maybe** — Partially useful; may have relevant details buried in noise. Could be summarized or mined selectively.
- **noise** — Redundant, out of scope, or too raw to use meaningfully without significant processing.

---

## Assessment

### `raw-materials/01 Marys Place Organization.md`
- **Signal Rating:** High Signal <!-- high-signal | maybe | noise -->
- **Rationale:** Provides org mission, goals, and context for who the solution serves. Essential for understanding the "why" and "who" of the initiative.
- **Action:** Distill into overview.md

### `raw-materials/02 Marys Place Current Challenges.md`
- **Signal Rating:** High Signal <!-- high-signal | maybe | noise -->
- **Rationale:** Details specific pain points and challenges faced by the organization, which are critical for understanding the "what" and "how" of the initiative.
- **Action:** Distill into challenges.md

### `raw-materials/03 Intro Call with Marys Place.txt`
- **Signal Rating:** maybe <!-- high-signal | maybe | noise -->
- **Rationale:** Contains insights from initial conversations with stakeholders, but may lack depth or specificity and requires selective extraction from a long transcript.
- **Action:** Extract tech-related opportunities into tech-opportunities.md

---

## Reflection Questions

After completing the table, consider the following before moving to Step 2:

1. Which file do you expect will require the most effort to process, and why? `raw-materials/03 Intro Call with Marys Place.txt` The intro call transcript will require the most effort because it is long and conversational, with relevant insights embedded in discussion rather than clearly structured sections. It will require careful review to extract and synthesize the most pertinent information for the initiative.
2. Are there any topics you'd want to know more about that none of these files seem to cover? Yes—there is limited information about user roles and personas, current technology systems, data flows, and how success will be measured for a new solution.
3. How would you describe the "primary user" of the software being discussed — and how confident are you in that description based on what you've read? The primary users appear to be intake staff and case managers supporting families experiencing homelessness; however, this understanding is based on inference, and confidence is moderate due to the lack of explicit user definitions in the materials.

> **Note:** There are no wrong answers here. The goal is to build the habit of *evaluating* your sources before asking an AI to synthesize them.

---

**Next:** Return to [README.md](../README.md) and continue with **Step 2: Context Ingestion**.
