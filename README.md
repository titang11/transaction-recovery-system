# TxnAssist — Transaction Recovery Demo

A browser-based prototype of a transaction assistance and recovery layer intended to be embedded in an existing bank app.

## Run the demo

Open `index.html` in a browser, or publish the repository with GitHub Pages.

1. Choose **Customer — Naledi K.** to explore the customer flow.
2. Select **Investigate missing token** to test the pending electricity transaction.
3. Use **Create support case** when automated recovery cannot confirm the token.
4. Log out and choose **Support agent** or **Administrator** to view and resolve cases.

## Demonstration boundaries

- All users, transactions, provider responses and tokens are fictional.
- The prototype does not connect to a bank, payment rail, utility vending provider or real customer account.
- It does not initiate payments or generate replacement electricity tokens.
- A pending transaction is not paid again; the original reference is monitored.
- Demo cases and audit events are stored in this browser's local storage. They are not shared between devices or browsers.
- This is a concept demonstration, not production banking software.

## Test scenarios

- **Token found:** simulated vending ledger returns an existing token for a successful original transaction.
- **Pending:** the original transaction remains pending; no duplicate payment is initiated.
- **Token not found / failed:** automated recovery offers escalation to a support case.
- **Support workflow:** staff can view cases and mark a case resolved.

## Next development stage

Replace simulated bank and vending-provider adapters with sandbox integrations, introduce authenticated roles and server-side case storage, and add verified audit logging before any real-world pilot.
