# Burp Suite — Intercept, Modify, Fuzz

## Intercepting and modifying a login request

1. Burp Suite's embedded browser was used to avoid manual proxy/CA-cert setup.
2. With **Proxy > Intercept** on, the DVWA login form (`admin` / `password`) was submitted.
3. The raw POST request was paused in Burp, showing the body parameters `username`, `password`, `Login`, `user_token` (S17).
4. The `password` value was edited in-flight to `WRONGPASS` before forwarding.
5. The browser then showed **"Login failed"** (S17b) — proof the attacker-controlled, modified request (not the original browser-submitted one) reached the server.

This demonstrates that a proxy sitting between client and server can read and change any request content the browser sends, regardless of client-side validation.

## Fuzzing with Intruder

1. The login POST request was sent to **Intruder** via right-click > Send to Intruder.
2. In **Positions**, all of Burp's automatic markers were cleared and only the `password` parameter's value was marked as the payload position (`password=§password§`).
3. In **Payloads**, a short wordlist was supplied:
   ```
   password
   admin123
   letmein
   123456
   qwerty
   ```
4. **Start attack** ran all 5 requests (plus 2 baseline requests) (S18-setup, S18).

**Observation:** every response returned HTTP 302 with an identical response length (677 bytes), regardless of payload. This indicates DVWA applies **no rate-limiting, CAPTCHA, or account lockout** to repeated login attempts — a brute-force weakness independently demonstrated by DVWA's dedicated "Brute Force" module. In a real assessment, differing response lengths/codes between correct and incorrect credentials would be the signal used to automate credential discovery.

## Mitigation

- Account lockout or exponential backoff after repeated failed logins.
- CAPTCHA after a threshold of failures.
- Rate-limiting login attempts per IP/account.
- Multi-factor authentication to limit the value of a leaked/guessed password.

## Screenshots

S17, S17b, S18-setup, S18
