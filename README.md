# Document Q&A with Permissions (Prototype)
Ask questions over a PDF and a CSV using Gemini.
Answers show their source (page or row), and each role only
retrieves from the files it is allowed to see.

## Test results
4/4 manual tests passed: two sourced answers, one blocked
cross-role question, one user with no access.

## Limitations
Tiny sample files, hard-coded roles (no login), no large-file support.
