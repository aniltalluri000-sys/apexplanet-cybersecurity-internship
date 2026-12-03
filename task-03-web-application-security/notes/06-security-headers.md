# Web Security Headers

## Before

Scanned a public reference site (`example.com`, since DVWA at `127.0.0.1:42001` is not internet-reachable for the external scanner) using https://securityheaders.com:

**Grade: F** — missing `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` (S19).

## Fix applied to DVWA itself

DVWA on Kali is served by a dedicated Nginx instance (`dvwa.service`), configured at:
```
/etc/dvwa/vhost/dvwa-nginx.conf
```

Added inside the `server { }` block:
```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy "default-src 'self'" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

Applied with:
```bash
sudo nginx -t
sudo systemctl start dvwa
```

## After

```bash
curl -I http://127.0.0.1:42001/
```
Confirmed all 5 headers now present in the response (S20):
```
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: default-src 'self'
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

## Why each header matters

| Header | Protects against |
|---|---|
| X-Frame-Options | Clickjacking (page being framed by a malicious site) |
| X-Content-Type-Options | MIME-sniffing attacks |
| Referrer-Policy | Leaking full URLs (including query strings/tokens) to third parties via the Referer header |
| Content-Security-Policy | XSS and data-injection by restricting allowed script/content sources |
| Permissions-Policy | Unauthorized use of browser features (camera, microphone, geolocation) by embedded content |

## Screenshots

S19 (before), S20 (after, via curl)
