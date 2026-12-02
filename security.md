# Security

Security rules for this repository. Marked blocks are maintained by Harness remediation. Text outside those blocks is left as written.


<!-- harness-remediation:sec-sql-bind -->
### sec-sql-bind — Bind SQL parameters

Request values in this repo's SQL handlers are passed as bound parameters to db.Exec, never concatenated or formatted into the query string. Identifiers and aliases must be static.
<!-- /harness-remediation -->
