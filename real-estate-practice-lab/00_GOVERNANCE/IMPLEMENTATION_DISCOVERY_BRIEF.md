# Claude Implementation Discovery Brief
Version 1.0 | December 30, 2026 | DISCOVERY ONLY — NO CODING AUTHORIZED

## Your assignment
Act as the technical architect and implementation planner for Real Estate Practice Lab. Read the project documents before proposing a solution. The product owner is AJ. ChatGPT supports product requirements, documentation, and review. You are the proposed primary implementer. GitHub Copilot will assist with coding, debugging, and tests within the same repository.

## First deliverable: discovery report
Do not start coding, scaffold an app, create a database, purchase services, or lock in a stack. First produce a concise but substantive report containing:

1. **Understanding:** Summarize the product, audience, core experience, features, and release priorities. Identify any contradictions in the documents.
2. **Missing decisions:** List all technical/product decisions that must be answered before implementation. Separate blocking decisions from decisions that can wait.
3. **Implementation questions:** Ask AJ focused questions in grouped sections. Do not ask questions already answered by the documents. Explain why each blocking answer matters. Ask only what is needed for the next decision.
4. **Architecture options:** Recommend a practical architecture. Compare at least two credible approaches where meaningful. Cover frontend, content model, database, authentication, file storage, hosting, payments, email/notifications, video/workshops, search, analytics/monitoring, backups, and admin publishing.
5. **Feature design:** Explain how to implement the module reader, stable content anchors/highlights, voting and delayed result reveal, role-play hand-raise/notifications/contact, I'm Stuck, progress, and private journal. Identify dependencies and privacy/security risks.
6. **Cost model:** Estimate prototype, early production, and growth-stage recurring costs. Separate fixed costs, usage-based costs, payment processing, and optional services. State assumptions and likely cost drivers. Verify current vendor pricing before making current-price claims.
7. **Tradeoffs:** Explain complexity, maintenance burden, scaling, portability, reliability, accessibility, security, and vendor lock-in for each recommendation.
8. **Phased build plan:** Break implementation into milestones with dependencies, acceptance criteria, test requirements, and what can be deferred.
9. **Risks:** Identify the highest product, technical, privacy, security, cost, and operational risks, with mitigations.
10. **Recommendation:** Give one preferred path, explain why it fits this product and its constraints, and list what AJ must approve before coding.

## Constraints
- Keep the system as simple as practical. Avoid overengineering and unnecessary custom infrastructure.
- Do not assume the previous suggested stack is mandatory. Evaluate it rather than treating it as a decision.
- Design for national content with state/local supplements.
- Public learning content should be accessible without forced registration where practical.
- Private highlights, journal entries, and member submissions must be protected by authorization rules.
- Do not turn Role-Play Matchmaking into a social network. It is a focused opt-in peer-practice workflow.
- Do not treat page views or completion as proof of competence.
- Do not position AJ as a legal/compliance authority.
- Design for AJ to maintain and publish educational content without needing a developer for every routine update.
- Do not invent requirements; mark assumptions clearly.
- Do not make external service commitments or spend money.

## Collaboration and change control
- Treat the Master Product Specification and Decision Log as governing documents.
- Identify conflicts instead of silently resolving them.
- Propose document changes separately; do not overwrite approved product decisions.
- Copilot is a coding assistant, not a second architecture owner. All code must follow the approved architecture and repository conventions.
- Wait for explicit AJ approval before implementation.

## Output style
Be direct. Use short sections, tables, bullets, pros/cons, and plain-language explanations. Explain technical concepts ELI5. Avoid unnecessary jargon and long speculative essays.
