# Contributing

## Workflow

1. Create a branch from `master`, for example `feat/retention-policy` or
   `fix/serial-reconnect`.
2. Make the change and add or update tests in `tests/` (`test_<module>.c`).
3. Run `make clean && make && make test`.
4. Update the documentation if behaviour, options or dependencies changed.
5. Open a pull request into `master`. Merge when CI passes and it is reviewed.

## Commit messages

`type(scope): short description`, for example
`fix(main-args): improve '-n' argument verification`.
Common types: `feat`, `fix`, `test`, `docs`, `chore`.

## Code

- C (`gnu11`). The build uses `-Wall -Wextra -Werror`.
- Public declarations go in `include/`, implementations in `src/`.
- Signal handlers only set `volatile sig_atomic_t` variables.
- Only the writer thread uses the database after startup.
- `db/schema.sql` and the SQL in `src/db.c` are separate copies: change both.
- Do not commit build outputs (`build/`, `build_test/`, `data-logger`).
