# Security

Security rules for this repository. Marked blocks are maintained by Harness remediation. Text outside those blocks is left as written.


<!-- harness-remediation:sec-sql-bind -->
### sec-sql-bind — Bind SQL parameters

Request input in this repo's SQL handlers is passed as Exec/Query arguments with ? placeholders, never formatted into the SQL string with fmt.Sprintf.
<!-- /harness-remediation -->
