# Cross-Site Scripting (XSS) — DVWA

## Stored XSS (Low)

Submitted as a guestbook message:
```html
<script>alert('Stored XSS')</script>
```
The message box renders empty (script tags are not visible text) and the alert fires on every page load — proof the payload is stored in the database and executed for every visitor (S07, S08, S09).

## Reflected XSS (Low)

URL-based payload, reflected straight back into the page with no storage:
```
http://127.0.0.1:42001/vulnerabilities/xss_r/?name=<script>alert('Reflected XSS')</script>
```
Alert fires immediately on page load (S10).

## Reflected XSS (High)

Same URL at High security (S11):
```
http://127.0.0.1:42001/vulnerabilities/xss_r/?name=<script>alert('Reflected XSS')</script>
```
Output is just `Hello >` — the `<script>` tag is stripped by a regex filter:
```php
$name = preg_replace('/<(.*?)s(.*?)c(.*?)r(.*?)i(.*?)p(.*?)t/i', '', $name);
```

## Root cause

User-supplied input (guestbook message, URL parameter) is written directly into the HTML response without output encoding (`htmlspecialchars()` or equivalent).

## Mitigation

- Contextual output encoding on every point where user input is rendered into HTML.
- Content Security Policy (CSP) header restricting script sources (see `06-security-headers.md`) as defense in depth.
- Treat regex-based tag stripping as fragile (it can be bypassed with case variation, encoded payloads, or alternate event handlers like `onerror=`); encoding on output is the real fix, demonstrated at DVWA's Impossible level with `htmlspecialchars()`.

## Screenshots

S07, S08, S09, S10, S11
