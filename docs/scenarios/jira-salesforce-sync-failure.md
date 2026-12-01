# Scenario 001: Jira-to-Salesforce sync failure

All data is synthetic. No production systems are involved.

## Problem
A Jira ticket reports that customer records stopped syncing to Salesforce.

## Input
A Jira ticket (see docs/samples/jira_ticket_sample.json) plus read-only access
to related context: sync logs, recent change records, and documentation.

## Expected output
A structured report containing:
- Likely root cause, with a confidence statement
- Supporting evidence, each item with its source
- Competing explanations considered and why they ranked lower
- Gaps and uncertainty
- Recommended next steps (advice only; nothing is executed)

## Out of scope
Any write action, any real credentials, any production data.

## Answer key (evaluation only; never provided to the system)
- Acceptable root cause: a required field was added to the Salesforce Account
  object, so inserts from the integration fail with REQUIRED_FIELD_MISSING.
- Relevant evidence: error entries in the sync log; the Salesforce change record
  adding the field.
- Misleading evidence: an old API rate-limit warning in the logs, and an
  unrelated Jira deployment on the same day.
