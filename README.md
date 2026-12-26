# AI Test Generator

> From requirements to structured test cases in seconds.

![AI](https://img.shields.io/badge/powered%20by-AI-purple)
![License](https://img.shields.io/badge/license-MIT-blue)

A practical tool that turns user stories, feature descriptions, and acceptance criteria into high-quality, risk-aware test cases.

---

## Screenshots

![Test Output](screenshots/test-output.svg)

---

## What it generates

- Positive, negative, and edge scenarios
- Gherkin (Given/When/Then)
- Markdown tables with priority & risk
- Security and boundary considerations
- Automation suggestions

## How to use

1. Copy a prompt from `/prompts`
2. Paste it into Claude, ChatGPT, or any LLM
3. Get structured, ready-to-use test cases

Or use the examples in `/examples` as a starting point.

## Example Input → Output

**Input:**
> Login feature with account lockout after 5 failed attempts. Users must be notified and locked for 15 minutes.

**Output:**
- Full Gherkin scenarios (happy path, lockout, recovery, empty fields, SQL injection attempt)
- Priority & risk table
- Automation recommendations (Playwright example)
- Missing edge cases highlighted

### Sample Table Output

| Scenario              | Priority | Risk   | Automation |
|-----------------------|----------|--------|------------|
| Successful login      | High     | Medium | Yes        |
| Lockout after 5 fails | Critical | High   | Yes        |
| Empty password        | Medium   | Low    | Yes        |
| Concurrent sessions   | Medium   | Medium | Partial    |

## Roadmap

- [ ] CLI (`npx ai-test-gen`)
- [ ] Jira / Linear ticket integration
- [ ] Direct Cypress / Playwright code generation
- [ ] Team prompt customization
- [ ] Quality scoring of generated cases

## Who it's for

- QA Engineers who want faster test design
- Developers practicing shift-left
- Teams standardizing their test case quality

---

**Created by Naz Tekinalp** — Practical AI for quality engineering.
