# Project Roles and Collaboration Rules
Version 1.0 | December 30, 2026

## Decision authority
- **AJ:** Founder, instructor, subject-matter authority, and final product decision-maker. Approves scope, product behavior, architecture, and releases.
- **ChatGPT:** Product strategy, requirements, curriculum architecture, research, documentation, coordination, and QA review.
- **Claude:** Primary software implementer and technical discovery lead. Reviews requirements, identifies gaps, recommends architecture, documents tradeoffs, and implements only approved work.
- **GitHub Copilot:** Coding assistant for implementation support, code review, debugging, and tests inside the approved repository.

## Source of truth
- One GitHub repository is the authoritative source for project documents and code once created.
- The ChatGPT Library project folder is the planning/document archive and working source until the GitHub repository is established and synchronized.
- The latest approved Master Product Specification and decision log govern conflicts.

## Collaboration rules
- No assistant independently changes product direction or architecture.
- No parallel competing versions of core files.
- Important decisions go into `DECISION_LOG.md`.
- Changes use Git branches/pull requests or an equivalent review process.
- Claude proposes; AJ approves; implementation follows.
- Copilot follows the same architecture, standards, and review rules as Claude.
- Separate educational/content approval from technical QA.
- Never put credentials, secrets, or private member data into prompts or repository documents.

## Claude's initial boundary
Claude's first assignment is discovery only: analyze the project documents, list missing technical decisions, ask implementation questions, compare architectures, estimate operating costs, and explain tradeoffs. Do not create application code, initialize a stack, or make irreversible service choices until AJ approves the discovery report.
