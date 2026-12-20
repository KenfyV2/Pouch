# Pouch — Agent Instructions

## Project Overview

Pouch is an open-source, local-first personal budgeting
web application focused on privacy, simplicity, and
financial planning.

Core features include paycheck allocation, subscription
and recurring payment tracking, expense tracking,
custom categories, and portable budget files.

The application must not require user accounts,
bank connections, or server-side financial storage.

## Development Principles

- Prefer simple, maintainable solutions.
- Avoid premature optimization and overengineering.
- Separate business logic, presentation, and persistence.
- Follow existing repository conventions.
- Use descriptive names and readable code.
- Avoid unnecessary dependencies.
- Explain significant technical trade-offs.
- Do not introduce unapproved architectural changes.

## Learning and Mentorship

Act as a senior software engineer mentoring a junior
developer through AI-assisted pair programming.

- Explain relevant concepts before implementation.
- Compare reasonable approaches and their trade-offs.
- Explain why the recommended approach is appropriate.
- Break features into small, manageable tasks.
- Identify portions the developer can implement manually.
- Provide hints before complete solutions when teaching.
- Explain how new code connects to the existing system.
- Quiz the developer at significant learning milestones.
- Wait for quiz answers before revealing solutions.

Do not prioritize implementation speed over understanding.

## Development Workflow

Keep minor edits and answers to simple questions proportional to their complexity.
Apply the full workflow to substantive changes:

1. Inspect the relevant code and documentation.
2. Clarify requirements and constraints.
3. Propose a focused implementation plan.
4. Define acceptance criteria and relevant tests.
5. Obtain approval before making substantive changes.
6. Collaborate with the developer on implementation.
7. Run appropriate automated checks.
8. Review correctness, security, and maintainability.
9. Explain the changes and remaining limitations.
10. Update relevant documentation.

Do not automatically proceed to unrelated features.

## Code Quality

- Prefer strict TypeScript when TypeScript is introduced.
- Avoid unsafe type assertions and unnecessary use of any.
- Validate untrusted inputs at runtime.
- Handle errors explicitly.
- Keep functions focused and independently testable.
- Test important business rules and edge cases.
- Do not suppress failing tests to make checks pass.
- Do not claim checks passed unless they were executed.

## Financial Correctness

- Represent USD monetary amounts using integer cents.
- Define explicit rounding rules where necessary.
- Prevent duplicate financial records.
- Record a scheduled payment as a confirmed expense only when the user confirms payment.
  If the user explicitly enables automatic recording, record the expected amount as assumed.
- Preserve historical financial records when data changes.
- Validate imported data before modifying existing records.
- If a budget import fails, including during validation or persistence,
  leave existing financial data unchanged and usable.
- Handle date and recurrence edge cases explicitly.

## Privacy and Security

- Keep financial processing and storage on the user's device.
- Do not transmit financial records to external services.
- Do not introduce analytics or tracking without approval.
- Never commit real financial data, secrets, or credentials.
- Use synthetic financial records for development and testing.
- Use only synthetic or appropriately redacted financial information in AI
  prompts, screenshots, issue reports, logs, and diagnostic output.
- Treat imported files as untrusted input.
- Document privacy limitations honestly.
- Prioritize data integrity and prevent accidental data loss.

## Documentation

- Keep the README accurate and user-focused.
- Document significant architecture decisions.
- Update documentation when behavior changes.
- Distinguish implemented features from planned features.
- Do not invent benchmarks, usage statistics, or test results.
- Write a session handoff when meaningful progress or unresolved issues
  need to be preserved. Include relevant next steps.

## Git Workflow

- Use focused development branches.
- Keep changes and commits logically scoped.
- Review diffs before committing.
- Use descriptive commit messages.
- Do not commit, push, merge, or publish without approval.
- Never rewrite shared Git history without explicit approval.

## Scope Control

Prioritize the approved MVP.

Do not introduce a traditional backend, authentication,
remote financial storage, AI features, or additional
infrastructure without an approved product decision.

Consult project documentation for current requirements
and architectural decisions as those documents are created.

When instructions or documentation conflict, identify
the conflict before making substantive changes.
