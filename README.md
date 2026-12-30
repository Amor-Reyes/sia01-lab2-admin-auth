# SIA01 Lab 2 - Guard the admin door (University admin authentication)

A small PHP 8 + MySQL admin portal with signup, login, logout, forgot password and a
one-time password reset. Built from the Lab 2 handout (Appendix A reference implementation).
Synthetic data only: use addresses ending in `@university.example`.

## Requirements
- PHP 8.1+ with `pdo_mysql` (app) and `pdo_sqlite` (tests)
- MySQL 8 or MariaDB

## Run the app
```bash
php -v
php -m | grep -i pdo_mysql
mysql -u root -p -e "CREATE DATABASE sia01_admin CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
php -S 127.0.0.1:8080
```
Open http://127.0.0.1:8080/. Tables are created from `schema.sql` on the first request.

Connection settings default to host `127.0.0.1`, port `3306`, database `sia01_admin`, user `root`,
empty password. Override with environment variables `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS`
(PowerShell: `$env:DB_PASS="yourpass"; php -S 127.0.0.1:8080`). Never commit real credentials.

To reset the demo: `DROP DATABASE sia01_admin;` then create it again.

## Run the automated tests
```bash
php tests/run.php
```
Expected: 16 `PASS` lines and `All 16 tests passed.` (exit code 0). Tests use an in-memory SQLite
database built from `tests/schema.sqlite.sql`, so MySQL does not need to be running.

## File map
| File | Purpose |
|---|---|
| schema.sql | MySQL tables `admins`, `password_resets`, `audit_log` with unique and foreign-key constraints |
| tests/schema.sqlite.sql | SQLite version of the schema for the unit tests (not printed in the handout; written to match `schema.sql`) |
| db.php | Opens MySQL with PDO, enables exception mode, applies the schema |
| helpers.php | Session, CSRF, escaping, flash messages, audit, password and email validation |
| auth.php | Service functions: create admin, verify credentials, issue reset token, consume reset token |
| layout.php | Shared page header/footer (logout form carries a CSRF field) |
| bootstrap.php | Common includes and security headers for every page |
| signup.php / login.php / logout.php | Account creation, login (session ID regenerated), logout (POST + CSRF) |
| forgot.php / reset.php | One-time reset link (only the SHA-256 hash is stored; 30-minute expiry; transaction on use) |
| admin.php | Dashboard; requires a session; shows recent audit events |
| index.php | Redirects to dashboard or login |
| tests/run.php | 16 dependency-free unit tests |

## Security controls
- `password_hash()` / `password_verify()`; plain passwords never stored or logged
- PDO prepared statements everywhere (no string-built SQL with user input)
- CSRF token on every POST form, compared with `hash_equals()`; missing/wrong token gives HTTP 419
- `session_regenerate_id(true)` on login; session and cookie cleared on logout; HttpOnly + SameSite=Lax cookie
- Same generic message for unknown email and wrong password
- Reset token: `random_bytes(32)`, stored as SHA-256 hash, `expires_at` + `used_at`, consumed inside a transaction
- Output escaped with `htmlspecialchars` via `h()`; security headers (nosniff, X-Frame-Options DENY, Referrer-Policy)

## Teaching-mode note
There is no mail server. `forgot.php` shows the local reset link on the page so the flow can be tested.
In production the link must only be emailed and never displayed or logged.
