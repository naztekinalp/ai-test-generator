# AI Test Generator

> From requirements to structured test cases in seconds.

![AI](https://img.shields.io/badge/powered%20by-AI-purple)

A practical tool that turns user stories, feature descriptions, and acceptance criteria into high-quality, risk-aware test cases.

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

**Input:** Login feature with lockout after 5 failures  
**Output:** Full Gherkin scenarios + risk-tagged table + automation notes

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
