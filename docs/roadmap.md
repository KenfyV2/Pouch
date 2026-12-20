# Pouch development roadmap

The [MVP requirements](requirements.md) are the source of truth for product behavior, scope, and acceptance examples. Allow roughly 25–30 learning and development sessions across the project. Revisit that estimate as decisions and testing clarify the work.

| Phase | Status | Milestone |
| --- | --- | --- |
| 1. Project foundation | Complete | Established the Git repository, README, license, and ignore rules. Documented the agent workflow, approved MVP requirements, acceptance examples, and roadmap. |
| 2. Technology selection and system architecture | Next | Compare stack options and agree on how domain logic, presentation, and local persistence fit together. Document the approved choices and trade-offs. |
| 3. Core financial domain logic | Planned | Implement and test income, allocations, transactions, categories, and contributions using integer cents and agreed rounding rules. |
| 4. Recurrence engine and Review Center | Planned | Generate due and missed occurrences locally. Support review, corrections, and opt-in assumed recording while preserving history and preventing duplicates. |
| 5. Local data persistence and import/export | Planned | Support optional local saving and versioned budget files. Verify a round trip and recovery of the original budget after a failed import. |
| 6. User interface, dashboard, and calendar | Planned | Connect budgeting and review workflows to accessible desktop and mobile views. Distinguish expected, assumed, and confirmed activity in summaries and history. |
| 7. Testing, security, and refinement | Planned | Run the acceptance scenarios end to end with synthetic budgets. Check accessibility, data integrity, and that financial records stay on the device. |
| 8. Documentation, deployment, and public release | Planned | Finish usage, privacy, and backup guidance. Verify public access to the repository and deployed application. |

## Open decisions

- **Architecture.** TypeScript and a local-first, client-side web app are approved. Frameworks, libraries, persistence tools, and module boundaries remain open.
- **Financial calculations.** Agree on rounding, remainder distribution, and monthly and annual estimates for recurring costs.
- **Schedules and review.** Define when an occurrence becomes due, how twice-monthly and leap-day schedules handle missing dates, and how edits or cancellation affect pending items. Decide whether confirmation preferences apply per budget or per schedule.
- **Historical records.** Define what happens to an occurrence when its confirmed transaction is explicitly deleted or unlinked.
- **Persistence and portability.** Decide how disabling saving affects existing data, whether imports replace or merge budgets, and which file versions can be restored.

## Current session handoff

The foundation documents are in place. Application implementation has yet to begin. We deferred pstack and other third-party or custom AI skills. Use [AGENTS.md](../AGENTS.md), the project documentation, and focused prompts. Revisit skills when a concrete need arises.

Start the next session with phase 2. Compare a small set of technology options against the local-only data requirement, failed-import guarantee, and ease of testing financial rules. Bring a recommended architecture and its trade-offs to the developer for approval before scaffolding. Update the phase status, open decisions, and this handoff as work progresses.
