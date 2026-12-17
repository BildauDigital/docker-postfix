# AGENTS.md

These instructions apply to all changes in this repository.

## Pull requests

- Every PR description must contain exactly one auto-comment block from the moment the PR is opened. The text between the two marker lines is the short comment for the people who test the change: write it in plain language, without file names or code. Keep both marker lines exactly as shown, each on its own line, keep the three labels, and write the block as plain text, not inside a code fence:

  ```text
  === AUTO COMMENT ===
  Implemented: [what changed, one bullet per item]
  How to test: [production or staging, the steps and the expected result]
  Still open: [anything not ready yet, or "None"]
  === /AUTO COMMENT ===
  ```

  Example:

  ```text
  === AUTO COMMENT ===
  Implemented: Customer delivery estimates now skip weeks 52, 53 and 1.
  How to test: In production, open an order whose estimate crosses the holiday period. The customer estimate should skip those weeks, and you should still be able to block weeks for that order.
  Still open: None.
  === /AUTO COMMENT ===
  ```
