# Pouch MVP requirements

Pouch is a free, open-source, privacy-first budgeting web application for individuals who want to plan their finances without giving a third-party service their financial records. It helps users understand spending, manage recurring commitments, allocate paychecks, and track savings and investment contributions.

> Set up your financial routine once. Review what changed. Understand where your money goes.

This document defines approved MVP behavior. The acceptance examples describe how to verify that behavior during development.

## Income, allocations, and recurring commitments

| ID | Requirement |
| --- | --- |
| INC-01 | Users can record one-time income and manage multiple income sources. For recurring income, they can set an expected take-home amount and payday dates on a weekly, biweekly, twice-monthly, or monthly schedule. |
| INC-02 | Users can adjust an actual paycheck when it differs from the expected amount. Editing one occurrence affects only that paycheck. Users can also update a recurring rule for current and future occurrences while preserving confirmed history. |
| ALC-01 | Users can allocate income to custom categories using fixed amounts or percentages and can create and reuse allocation templates. Allocations can cover bills, subscriptions, savings, investments, and personal spending. |
| ALC-02 | Reserve fixed allocations first and apply percentages to the remaining income. Percentage-only templates use the entire paycheck. Reject invalid or overallocated plans. Allocations recalculate when the paycheck amount changes. Users can see allocated and unallocated amounts and identify when the plan exceeds available income. A planned allocation alone never establishes that a payment or contribution occurred. |
| PAY-01 | Users can create, view, edit, and cancel recurring bills and subscriptions, specifying a name, amount, category, frequency, and billing dates. Supported frequencies include weekly, biweekly, monthly, quarterly, and yearly. Users can see upcoming payments and estimated monthly and annual costs. |
| PAY-02 | Users can edit an individual payment occurrence or apply a change to current and future occurrences. Price changes preserve confirmed payment history. Editing or skipping one payment leaves the schedule active. Cancelling the schedule stops future occurrences. |
| REC-01 | Pouch calculates expected occurrences locally, including those missed during an extended absence, without server-side background jobs. Monthly billing retains the original billing day. When that day is absent, use the month's last valid day and resume the original day when available. Calculations must handle short months, leap years, and other date boundaries, preserve historical records as rules change, and prevent duplicate occurrences and transactions. |

## Review Center, transactions, and contributions

| ID | Requirement |
| --- | --- |
| REV-01 | The Review Center brings due and missed paychecks, bills, and subscriptions into one place. Users can correct expected amounts before confirmation, confirm one occurrence or a batch, skip activity that did not happen, or leave an uncertain occurrence pending. Users can undo payment confirmation to return the occurrence to pending review. Skipped occurrences stay skipped when schedules are recalculated. |
| REV-02 | Confirmation preferences support individual confirmation, batch confirmation (the default), and explicitly enabled automatic recording. Batch confirmation requires a user action. With automatic recording enabled, Pouch records the expected amount and labels it **assumed**. On opening, Pouch catches up on eligible missed occurrences exactly once. Preference changes apply prospectively by default. Previously pending manual-review occurrences stay pending unless the user acts on them. Outside the normal pending queue, users can inspect, correct, confirm, or skip assumed records without double-counting. Only user-confirmed activity is **confirmed**. |
| TXN-01 | Users can create, view, update, and delete dated income and expense records, manage custom categories, search and filter transactions, and track allocations and spending by category. |
| TXN-02 | Users can distinguish scheduled, pending, confirmed, assumed, and skipped activity. Linking a transaction to an occurrence, correcting it, or confirming it must count the financial activity only once. |
| CON-01 | Users can allocate paycheck amounts toward savings and investments and separately record actual contributions to each. They can view monthly, yearly, and all-time contribution totals. Plans remain distinguishable from completed contributions. Savings and investment contributions are excluded from ordinary consumption expenses. |

## Calendar, dashboard, and history

| ID | Requirement |
| --- | --- |
| CAL-01 | The financial calendar supports month navigation and date selection to inspect expected income, bills, subscriptions, and other dated activity. It identifies upcoming, pending, confirmed, and assumed activity and lets users find missed records in previous months. Calendar entries derive from financial records and recurring schedules. |
| SUM-01 | The dashboard and financial history show income received, expenses recorded, upcoming obligations, allocated and remaining income, spending by category, savings and investment contributions, and pending activity. Recorded payment totals include confirmed and assumed payments, with the amounts for each status clearly distinguished. Pending payments appear in forecasts and are excluded from recorded totals. Monthly, yearly, and all-time summaries clearly distinguish expected, assumed, and confirmed figures. |

## Local data, privacy, and delivery

| ID | Requirement |
| --- | --- |
| DATA-01 | Financial data stays on the user's device. Pouch supports automatic local saving and lets users disable persistent local saving. It explains browser storage limitations and the user's responsibility for backups. |
| DATA-02 | Users can export their complete budget in a versioned format and import previously exported budgets. Pouch validates untrusted imports before changing existing records. Any failure, including a failure during persistence, must leave the existing budget unchanged and usable. Users may manually place exports in their own cloud storage, including Google Drive. Direct provider integration is unnecessary. |
| PRIV-01 | Pouch requires no account registration, software installation, or bank connection. It stores no financial data on a server and transmits no financial records to external services. Privacy and security documentation must accurately describe these boundaries. Development, testing, and demonstrations use synthetic financial data. |
| QUAL-01 | The interface must be responsive on desktop and mobile, accessible, and understandable. USD calculations use integer cents and explicit rounding rules wherever needed. Modular, maintainable code and appropriate automated tests must protect data integrity and historical consistency. |
| REL-01 | The project must have a public GitHub repository and a publicly accessible deployed application. Financial processing and storage remain local when using the public application. |

## Acceptance examples

Use synthetic budgets for these checks.

| Requirements | Scenario and observable result |
| --- | --- |
| INC-02, ALC-01–02 | For a $1,000 paycheck with a single 25% allocation, the plan shows $250 allocated and $750 unallocated. Correcting that paycheck to $900 yields $225 and $675. The next expected paycheck keeps its original amount. A separate plan allocating $950 against $900 displays the $50 excess and is rejected. Neither plan creates an expense. |
| ALC-01–02 | On a $1,000 paycheck, reserve $200 for bills and allocate 25% of the remaining $800 to savings. The plan shows $400 allocated and $600 unallocated. Increasing the fixed amount to $1,100 makes the plan invalid and it is rejected. |
| REC-01, CAL-01 | A monthly bill starting January 31, 2025 appears on February 28 and March 31. Starting January 31, 2024 produces February 29 and March 31. |
| PAY-02, REV-01, SUM-01 | In a budget with one $12 monthly bill, edit this month's payment to $10 and confirm it. Undo confirmation. The $10 returns to pending review and the forecast, and recorded spending returns to zero. Skip it and reopen the app. It stays skipped, with no expense or new review item. Next month's $12 payment remains scheduled. |
| PAY-02, REC-01, CAL-01 | Confirm a $12 monthly bill, change its future price to $15, then cancel the schedule before a later billing date. The confirmed month still shows $12. No occurrence is due after cancellation takes effect. Reopening the same calendar month produces no duplicates. |
| REC-01, REV-01–02 | With default preferences, return after two missed paydays. Both are available for review. Reopen the app, correct one amount, and confirm both as a batch. Exactly two confirmed income records result, using the amounts reviewed. An occurrence left pending remains available to review, and a skipped bill adds no expense. |
| REV-02, TXN-02, SUM-01 | Start with a $12 confirmed payment and a $15 pending bill. Enable automatic recording, then return after a new eligible $20 bill falls due. Open the app twice. Recorded payments total $32 ($12 confirmed and $20 assumed). The $15 stays pending in the forecast. Only the $15 bill appears in pending review. |
| REV-02, TXN-02, SUM-01 | In that budget, correct the assumed $20 to $18. The list, calendar, and summary reflect a single corrected payment. The recorded total is $30. Confirming it gives $30 confirmed and $0 assumed. Alternatively, skipping the assumed payment removes its $18 from the total, leaving only the original $12 confirmed. Reopening preserves either result without duplicates. |
| CON-01, SUM-01 | Plan $100 for savings and $50 for investment, then record actual contributions of $80 and $40. For a budget with no other activity, monthly, yearly, and all-time contribution totals show $80 and $40 respectively. Ordinary consumption spending is zero. |
| DATA-01–02 | Export a budget containing schedules, templates, categories, and financial history, then import it into an empty budget. The restored budget reproduces those records and their financial totals. With persistent saving disabled, entering new financial data writes none of it to persistent browser storage. |
| DATA-02 | Starting from a saved budget, try an invalid file. Separately, try a valid import with a simulated failure during saving. After each failure, the original records and totals remain available, including after reopening the app, and the user can continue editing the original budget. |
| PRIV-01, REL-01 | From a fresh browser session, open the public app without registration or installation. Enter a uniquely identifiable synthetic transaction, review it, and export it. Inspect outgoing requests throughout these actions. No financial record or field from the transaction leaves the device through the app. |

## Scope boundaries

The MVP excludes bank synchronization, CSV bank statement imports, automatic cloud synchronization, multiple financial account management, advanced accounting, encrypted backup files, and receipt scanning. It also excludes dedicated savings goals, live investment portfolio tracking (balances, returns, or stock prices), AI financial recommendations, push notifications, Google Calendar integration, and advanced calendar editing.

Dark mode, offline PWA support, and Docker self-hosting are optional enhancements after the core MVP works.

## Development constraints and open decisions

The approved direction is a TypeScript, local-first, client-side web application. This is a learning project that prioritizes simplicity, correctness, maintainability, privacy, incremental delivery, human understanding, and professional documentation. The estimate of 25–30 learning and development sessions is flexible. Frameworks, libraries, persistence tools, and implementation details remain open.

The following decisions need worked examples or agreement before their respective features are implemented.

| Area | Decision to resolve |
| --- | --- |
| Allocation arithmetic and estimates | Define allocation rounding and remainder distribution, and how recurring frequencies translate to monthly and annual cost estimates. |
| Schedule boundaries | Define the date boundary for a due occurrence, how twice-monthly paydays handle an absent day, and how yearly schedules handle February 29. Define how schedule-wide edits and cancellation affect already-pending occurrences. |
| Review preferences | Decide whether a confirmation preference covers the whole budget or can vary by schedule. |
| Historical edits | Users can correct and delete records, while schedule changes must preserve confirmed history. Define the effect of explicitly deleting or unlinking a confirmed transaction on its occurrence so a later review cannot silently recreate it. |
| Persistence and portability | Define what happens to previously saved data when persistence is disabled, whether a successful import replaces or merges a budget, and which file versions can be restored. Each choice must preserve the failed-import guarantee. |
