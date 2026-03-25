# Cross-File Checks

When a change touches multiple files or calls into existing modules, verify:

- imported symbol exists
- import path is correct
- function or method exists
- call signature is compatible
- returned value is used correctly
- surrounding types or schemas still match

## Common Failure Patterns

- renamed export still called by old name
- parameter order mismatch
- async result used as sync value
- config key changed in one file but not another
- tests mock an API that the real code no longer uses

## Review Rule

Do not assume cross-file correctness from naming alone.

Open the source and check.
