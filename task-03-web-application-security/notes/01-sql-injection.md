# SQL Injection — DVWA

## Low security

Payload (User ID field):
```
1' OR '1'='1
```
Returns every row in the `users` table instead of one (S02).

UNION-based extraction of credentials:
```
1' UNION SELECT user, password FROM users -- -
```
Dumps all 5 usernames and their MD5 password hashes (S03):

| User | Hash | Cracked value |
|---|---|---|
| admin | 5f4dcc3b5aa765d61d8327deb882cf99 | password |
| gordonb | e99a18c428cb38d5f260853678922e03 | abc123 |
| 1337 | 8d3533d75ae2c3966d7e0d4fcc69216b | charley |
| pablo | 0d107d09f5bbe40cade3de5c71e9e9b7 | letmein |
| smithy | 5f4dcc3b5aa765d61d8327deb882cf99 | password |

**Root cause:** user input concatenated directly into a raw SQL query with no sanitization or parameter binding.

## High security

DVWA moves the input off the URL and into a session value, set via a popup ("Session Input"). Submitting the same UNION payload there (S04, S05) **still dumps all 5 hashes** — identical to Low. High security here only obscures the entry point; it does not fix the underlying query construction.

## Impossible security

Same payload (`1' OR '1'='1`) returns **nothing** (S06) — no error, no data. DVWA's Impossible level uses PDO with bound parameters:
```php
$data = $db->prepare('SELECT first_name, last_name FROM users WHERE user_id = (:id) LIMIT 1;');
$data->bindParam(':id', $id, PDO::PARAM_INT);
```
The parameter is also cast to an integer, so the quote-based payload is treated as literal data, not SQL syntax.

## Mitigation

- Use parameterized queries / prepared statements everywhere (as in Impossible level).
- Apply least-privilege database accounts (the web app user should not have DBA rights).
- Never rely on "difficulty level" UI tricks (like moving input to a session) as a substitute for query-level fixes.

## Screenshots

S02, S03, S04, S05, S06
