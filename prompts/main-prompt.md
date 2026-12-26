# Main Test Generation Prompt

You are a senior QA engineer and test architect.

Generate comprehensive test cases for the following feature.

**Feature:** {{FEATURE}}
**Description:** {{DESCRIPTION}}
**Acceptance Criteria:**
{{ACCEPTANCE_CRITERIA}}

Output format:
1. Summary of risks
2. Gherkin scenarios (happy path + negative + edge)
3. Markdown table (ID | Scenario | Steps | Expected | Priority | Risk)
4. Suggested automation tags
