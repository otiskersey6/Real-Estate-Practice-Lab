# Product Requirements
Version 1.0 | December 30, 2026

## Public experience
- Visitors can browse departments, modules, resources, and downloads without being forced to create an account where practical.
- Public search finds relevant learning content.
- Lessons work on desktop and mobile.
- Lessons offer clear section navigation and a continuous-reading option.

## Member experience
- Account creation and sign-in.
- Save and revisit private highlights and learning progress.
- Submit an I'm Stuck question linked to its content location.
- Receive optional next-step learning suggestions.
- Vote in active topic cycles and see aggregate results after close, subject to the agreed reveal rule.
- Access paid workshops and eligible recordings according to membership status.

## Feature requirements
### Highlights
- Four labeled categories and accessible non-color cues.
- Text selection anchored to stable content-block identifiers.
- Private by default; members can edit/delete their own annotations.
- Content revisions must not silently misplace annotations.

### Voting
- Up to three topic selections per member per cycle.
- One ballot per member per cycle, enforced server-side.
- Vote edits allowed until deadline.
- Results hidden until cycle closes and member has submitted.
- Individual choices never public.
- Instructor can create cycles, manage topics, close voting, and select workshops.

### Role-Play Matchmaking
- Member can raise/lower hand and choose a skill/scenario or describe what they want to practice.
- Notify other currently interested members when a new request is available.
- Members initiate contact and arrange sessions themselves.
- Do not expose personal contact details by default.
- Include availability/status, withdrawal, report, and block controls.
- No guarantee that a partner will be found.

### I'm Stuck
- Submit question or flag a passage from within a lesson.
- Private save or submit for possible workshop consideration.
- Instructor view aggregates recurring questions.

### Field Journal
- Private entries by default.
- Reflection prompts and optional links to modules.
- Clear warning not to enter client-confidential or sensitive personal information.

## Administration
- AJ can create/edit/publish content and manage module metadata.
- AJ can manage voting cycles, workshop topics, sessions, and member access.
- Maintain revision history and source/verification metadata.

## Non-functional requirements
- Secure authentication and authorization.
- Protect private highlights, journal entries, and member submissions.
- Accessible controls and readable content.
- Responsive performance on common mobile devices.
- Backups and documented recovery process.
- Error logging and basic operational monitoring.
- Avoid vendor lock-in where reasonable; document export paths for content and member data.
- Minimize personal data collection and retention.

## Acceptance principle
Each feature must have user-facing acceptance criteria, permission tests, failure-state behavior, and an owner before implementation.
