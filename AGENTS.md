# Repository guidance

## Keep intact

Keep `PHPMySQLi.php` compatible with the README examples, particularly parameterized queries and existing return behavior. Never validate using a shared database or committing working credentials.

## Verify changes

Run `php -l PHPMySQLi.php`. For query behavior changes use a disposable local database and verify a successful bound query plus its expected error path.

## Finish the task

State the intended result, scope and acceptance check before changing behavior. Use the smallest diff that satisfies the check. If one approach is blocked, try an in-scope alternative and report exactly what remains unverified. Use long runs only with a measurable finish line and a time limit.
