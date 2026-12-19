# Changelog

## 0.2.0

- SAL 0.9.0 ownership model: typed lists own result cells and column names; result accessors borrow the result and return owned strings.
- Fix #1: result text survives subsequent queries and connection closure.
- Query functions borrow the connection, SQL text and parameter lists; close consumes the connection.
- Result methods replace the legacy procedural accessors (deprecated borrowed wrappers remain).
- Pin salkit 0.2.1 and validate the package against PostgreSQL 16 with normal and sanitizer builds.
- Breaking API migration from 0.1.x: use references for read-only arguments and typed parameter lists.
