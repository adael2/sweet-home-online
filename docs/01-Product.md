# Sweet Home Online

## Vision

An app designed for roommates to easily track shared expenses, split costs fairly, and request payments without complicated calculations or awkward conversations.

## Problem

Household expenses are paid by different people at different times. Figuring out who owes what and collecting payments takes time and can lead to forgotten payments and misunderstandings.

## Users

| Role | Description |
| :--- | :---: |
| Manager | Add roommates, log expenses, send payment requests, and confirm payments |
| Roomates | Receive a clear breakdown and know how much to pay, who to pay, and by when |

## Scope

In the first release, only the admin uses the app and logs all expenses, while everyone else receives notifications. User management—allowing everyone to log expenses—will come later.

| ID | Feature | Priority |
| :--- | :---: | :---: |
| F1 | Create the household and add roommates | Must-have |
| F2 | Log expenses: groceries, water, electricity, internet, gas, fuel, and other | Must-have |
| F3 | Choose who splits each expense | Must-have |
| F4 | Calculate balances per person | Must-have |
| F5 | Generate the payment request message and open it in WhatsApp via a wa.me link | Must-have |
| F6 | Mark payments as confirmed | Must-have |
| F7 | Send the breakdown via email | Nice-to-have |
| F8 | View monthly history | Nice-to-have |

**Out of scope:** photo or receipt scanning and automated WhatsApp messaging (Release 2); holding funds and automated payments (later releases); user management (coming later).

## Business Rules
1. Each expense includes an amount, a date, a payer, and at least one participant.
2. Expenses are split equally among participants. Percentage-based splits will be added later.
3. The sum of all shares must equal the total; any leftover cents are absorbed by the payer.
4. Once an expense has been billed, it cannot be deleted; it must be corrected through a logged adjustment.
Monthly Cutoff: On the 1st of each month, the expense breakdown for the previous month is sent out, showing how much each person owes and to whom. For example, on January 1, 2027, the breakdown for December 2026 is sent. Using the wa.me link, the app drafts the messages and the admin sends them.

## Privacy and Security
* Collect only name and phone number or email.
* Display a simple privacy notice and request permission to send messages.
* Use HTTPS, hashed passwords, and isolate data by household.

## First Release Success
Proposed goals to be tested at home over two months:
* All shared expenses are logged in the app.
* The monthly cutoff is generated and sent in under 10 minutes.
* There are zero calculation errors in the balances.
* Roommates understand their breakdown without asking for explanations.

## Risks

| Risk | Mitigation |
| :--- | :---: |
| Scope creep before completion	| All new items go into the backlog, not Release 1 |
| Low roommate adoption | Zero-install experience (no app installation required) |
| One person covers all roles | Timebox one hat at a time |
