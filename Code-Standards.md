# Code Standards - SQL Contribution Guide

This document outlines the code standards for contributing SQL code to this project. All collaborators must follow these rules to ensure consistency, clarity, and quality across the codebase. These standards apply to stored procedures, database scripts, schema definitions, seed data, and any other SQL-related contribution.

---

## Commit Guidelines

Every commit must be:

- Atomic (addressing a single logical change).
- Descriptive (clearly stating what was changed and why).
- Linked to an issue (if applicable).

### Commit Message Format

Use the following format:

```
[TYPE] #[ISSUE_ID] - Short summary

Longer description (optional), including context, reasoning, and any implications.
```

#### Accepted Types:
- `feat` – New stored procedure or functionality
- `fix` – Bug fix or logic correction in existing procedure
- `refactor` – Structural or optimization changes that do not alter behavior
- `docs` – Changes to SQL documentation or README
- `test` – Addition or correction of SQL test cases
- `chore` – Other non-functional changes

#### Example:
```
[feat] #42 - Add SP_CREATE_SALE stored procedure

Implements a new procedure to register sales, including detail validation and transaction wrapping.
```

---

## Pull Request (PR) Guidelines

All pull requests must:

- Target the `develop` branch.
- Be linked to an open issue or feature request.
- Contain a clear description of the changes.
- Include inline comments if complex SQL logic is introduced.
- Contain or be accompanied by a corresponding `.md` documentation file (if the PR includes stored procedures).
- Pass validation from at least one reviewer before being merged.

### PR Title Format

```
[TYPE] #[ISSUE_ID] - Description
```

#### Example:
```
[fix] #57 - Correct calculation in SP_GET_TOTAL_SALES
```

### PR Body Requirements

- Brief summary of what the PR changes.
- List of files/scripts included.
- Mention of any breaking changes or database migrations.
- Confirmation that all code follows standards and is tested (where applicable).

---

## SQL Coding Standards

- Use uppercase for SQL keywords (`SELECT`, `INSERT`, `BEGIN`, etc.).
- Use comments (`--`) to explain non-obvious logic or validations.
- Wrap operations in `BEGIN TRANSACTION ... COMMIT/ROLLBACK`.
- Use `TRY...CATCH` blocks for stored procedures with proper error output via parameters.
- Use `GETUTCDATE()` for timestamps (not `GETDATE()`).
- Always include `SET NOCOUNT ON` at the beginning of procedures.

---

## Example Stored Procedure Template

```sql
CREATE OR ALTER PROCEDURE SP_CREATE_EXAMPLE
    @ID_USER INT,
    @ERROR_ID INT OUTPUT,
    @ERROR_DESCRIPTION VARCHAR(MAX) OUTPUT
AS
BEGIN
    SET NOCOUNT ON;

    BEGIN TRY
        BEGIN TRANSACTION;

        -- Logic here

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        ROLLBACK TRANSACTION;
        SET @ERROR_ID = ERROR_NUMBER();
        SET @ERROR_DESCRIPTION = ERROR_MESSAGE();
    END CATCH
END
```

---

## What Will Be Rejected

- PRs targeting the `main` branch.
- Commits without proper messages or issue linkage.
- Stored procedures without error handling or transaction safety.
- Contributions lacking proper formatting, documentation, or code review.

---

For any questions about these standards, please contact the project maintainer or refer to the examples in the repository.
