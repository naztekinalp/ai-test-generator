# AI Test Generator

> From requirements to structured, risk-aware test cases.

![AI](https://img.shields.io/badge/powered%20by-AI-purple)
![License](https://img.shields.io/badge/license-MIT-blue)

A practical approach to turning user stories and acceptance criteria into high-quality test cases — with priority, risk, and automation guidance included.

---

## What it produces

- Positive, negative, and edge scenarios
- Clean Gherkin
- Priority and risk tables
- Security and boundary considerations
- Automation recommendations

## How to use

1. Copy a prompt from `/prompts`
2. Paste into Claude, ChatGPT, or any LLM
3. Add your requirements
4. Get structured output ready for review or automation

## Example

**Input:** Login with account lockout after 5 failed attempts.

**Output includes:**
- Full Gherkin (happy path, lockout, recovery, empty fields, brute-force)
- Priority / risk table
- Automation notes
- Missing edge cases called out

See `/examples` for complete samples.

## Who it's for

- QA Engineers who want faster, higher-quality test design
- Developers practicing shift-left
- Teams that want more consistent test case quality

## Roadmap

- CLI interface
- Direct Jira / Linear integration
- Playwright / Cypress code generation
- Quality scoring of generated cases

---

**Naz Tekinalp**  
Practical AI for quality engineering.
