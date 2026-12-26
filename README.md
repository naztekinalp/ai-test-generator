# AI Test Generator

Turn requirements and user stories into structured, high-quality test cases using AI.

## What it does
- Accepts a feature description or user story
- Generates positive, negative, edge, and security test cases
- Outputs in Gherkin + Markdown table format
- Includes risk tagging

## How to use
1. Copy a prompt from `/prompts`
2. Paste into Claude, ChatGPT, or any LLM
3. Or run the simple Node.js CLI (coming soon)

## Example
See `examples/login-feature.md` for a full input → output sample.

## Roadmap
- [ ] CLI tool (`npx ai-test-gen`)
- [ ] Integration with Jira / Linear
- [ ] Cypress / Playwright code generation
- [ ] Risk scoring engine

---
*Designed for QA Leads and teams who want faster, more consistent test design.*
