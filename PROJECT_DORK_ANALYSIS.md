# ProjectDork Analysis

**Date**: 2026-07-01  
**Source**: https://anmolksachan.github.io/ProjectDork/

---

## 📚 About ProjectDork

**ProjectDork** is a comprehensive dork search toolkit designed for bug bounty hunters and security researchers. It provides pre-configured search queries (dorks) for finding sensitive information, vulnerabilities, and security issues across multiple search engines.

---

## 🔍 Available Search Engines

### 1. Google Dorks
Pre-configured searches for common sensitive files and vulnerabilities:

**Sensitive Files:**
- `filename:manifest.xml` - Android/Java app manifests
- `filename:config.php` - PHP configuration files
- `filename:travis.yml` - CI/CD configuration
- `filename:config.inc.php` - PHP config
- `filename:.ovpn` - VPN configurations
- `filename:vim_settings.xml` - Vim configurations
- `filename:prod.secret.exs` - Elixir production secrets
- `filename:.cscfg` - .NET config files
- `filename:.rdp` - RDP configuration
- `filename:database` - Database files
- `filename:prod.exs` - Elixir production config
- `filename:configuration.php` - Configuration files
- `filename:.mdf` - SQL database files
- `filename:.sh_history` - Bash history
- `filename: sdf` - SDF configuration
- `filename:prod.secret.exs` - Production secrets
- `filename:shadow` - Shadow files
- `filename:.npmrc` - Node.js config
- `filename:.env` - Environment variables
- `filename:sqlite` - SQLite databases
- `filename:.psafe3` - Password manager
- `filename:.pspass` - Password file
- `filename:secret token.rb` - Ruby secrets
- `filename:WebServers.xml` - Web server config
- `filename: bash history` - Bash history
- `filename:idea14.key` - IntelliJ key
- `filename:hub` - GitHub hub
- `filename:carrierwave.rb` - Ruby on Rails config
- `filename:sftp-config.json` - SFTP config
- `filename:database.yml` - Database config
- `filename:.bash_profile` - Bash profile
- `filename:sftp.json` - SFTP config
- `filename: keychain` - Keychain
- `filename:.exports` - Export config
- `filename:credentials` - Credentials
- `filename:passwd` - Password files
- `filename:id rsa` - RSA keys
- `filename:config.yaml` - YAML config
- `filename:LocalSettings.php` - WordPress config
- `filename:settings.py` - Python settings
- `filename:id dsa` - DSA keys
- `filename:credentials.xmi` - Credentials
- `filename:secrets.yml` - Secrets config

**Google Advanced Dorks:**
- Storage account searches (Azure blob storage)
- Connection string searches
- API key searches

### 2. GitHub Dorks
Focus on finding API keys, tokens, and passwords:

- `api_key`
- `authorization_bearer:`
- `auth`
- `authentication`
- `client secret`
- `api_token:`
- `client id`
- `OTR`
- `password`
- `HOMEBREW_GITHUB_API_TOKEN`
- `user_password`
- `SF USERNAME`
- `user pass`
- `HEROKU API KEY`
- `passcode`
- `JEKYLL_ GITHUB_TOKEN`
- `client secret secret`
- `shodan_api_key`
- `api.forecast.io`
- `password hash`
- `user auth`

### 3. Shodan Dorks
Network and service discovery:

**HTTP Headers:**
- `http.title:"Dashboard"` / `"Login"` / `"Admin"` / `"Index of /"`
- `http.title:"Dashboard"` / `"Login"` / `"Admin"` / `"Index of /"`

**Web Server Detection:**
- `apache` - Apache web server
- `nginx` - Nginx web server
- `iis` - Internet Information Services

**Database Detection:**
- `mysql` - MySQL
- `postgresql` - PostgreSQL
- `oracle` - Oracle database
- `mongodb` - MongoDB
- `couchdb` - CouchDB

**Services:**
- `ftp` - FTP
- `ssh` - SSH
- `telnet` - Telnet
- `snmp` - SNMP
- `rdp` - RDP
- `vnc` - VNC
- `xmpp` - XMPP
- `mqtt` - MQTT

**SSL/TLS Information:**
- `http.favicon.hash`
- `http.title`
- `http.html`
- `http.component`
- `http.headers.server`
- `http.headers.www-authenticate`
- `http.status`
- `http.html_hash`
- `ssl.cert.subject.common_name`
- `ssl.cert.fingerprint`
- `ssl.cert.issuer.common_name`
- `ssl.cert.serial_number`
- `ssl.cert.subject.country_name`
- `ssl.cert.subject.organization_name`
- `ssl.cert.validity`
- `ssl.chain_count`
- `ssl.cipher.bits`
- `ssl.cipher.name`
- `ssl.cipher.version`
- `ssl.get.version`
- `ssl.has.rc4`
- `ssl.heartbleed.status`
- `ssl.protocol`
- `ssl.version`

---

## 🔧 Usage Examples

### Google Dorks
```bash
# Search for sensitive files in a domain
filename:config.php site:example.com

# Search for API keys
api_key site:example.com

# Combined search
filename:config.php intext:"secret" site:example.com
```

### GitHub Dorks
```bash
# Search for API keys in repositories
api_key repo:kavkom

# Search for hardcoded passwords
password site:kavkom.com

# Search for secrets in code
secret site:kavkom.com
```

### Shodan Dorks
```bash
# Find servers with specific headers
http.title:"Admin" host:kavkom.com

# Find databases
mysql host:kavkom.com

# Find web servers
nginx host:kavkom.com
```

---

## 📊 Integration with Kavkom.com

### Google Dorks for kavkom.com
```bash
# Sensitive files
filename:config.php "kavkom"
filename:config.yaml "kavkom"
filename:.env "kavkom"
filename:credentials "kavkom"
filename:database "kavkom"

# API keys
api_key "kavkom"
api_token "kavkom"
heroku "kavkom"

# Authentication
auth "kavkom"
login "kavkom"
admin "kavkom"

# Source code exposure
filename:*.java "kavkom"
filename:*.kt "kavkom"
filename:*.js "kavkom"
filename:*.py "kavkom"
```

### GitHub Dorks for kavkom.com
```bash
# Search for kavkom repositories
repo:kavkom

# Search for API keys
api_key repo:kavkom

# Search for secrets
secret repo:kavkom

# Search for API tokens
api_token repo:kavkom

# Search for credentials
credentials repo:kavkom

# Search for password hashes
password hash repo:kavkom
```

---

## 🎯 Recommended Dorks for kavkom.com

### 1. Sensitive Configuration Files
```bash
filename:config.php "kavkom"
filename:config.yaml "kavkom"
filename:config.json "kavkom"
filename:.env "kavkom"
filename:.env.local "kavkom"
filename:secrets.yml "kavkom"
filename:credentials "kavkom"
filename:database.yml "kavkom"
```

### 2. API Keys and Tokens
```bash
api_key "kavkom"
api_token "kavkom"
heroku "kavkom"
firebase "kavkom"
auth "kavkom"
token "kavkom"
secret "kavkom"
```

### 3. Vulnerable Technologies
```bash
"WordPress" "kavkom"
"Contact Form 7" "kavkom"
"Elementor" "kavkom"
"Joomla" "kavkom"
"Drupal" "kavkom"
"Jenkins" "kavkom"
"GitLab" "kavkom"
"Docker" "kavkom"
"k8s" "kavkom"
```

### 4. Internal Tools and Admin Panels
```bash
admin "kavkom"
login "kavkom"
dashboard "kavkom"
panel "kavkom"
api "kavkom"
webhook "kavkom"
```

---

## 🔐 Security Recommendations

1. **Never commit secrets to GitHub** - Use environment variables or secret management
2. **Use `.gitignore`** - Ensure sensitive files are ignored
3. **Rotate API keys** - Regularly rotate exposed credentials
4. **Implement proper access control** - Limit API access
5. **Use HTTPS** - Never send sensitive data over HTTP
6. **Sanitize inputs** - Prevent injection attacks
7. **Use parameterized queries** - Prevent SQL injection
8. **Validate all inputs** - Prevent XSS and injection attacks

---

## 📋 Action Items

1. Run Google Dorks on kavkom.com subdomains
2. Search GitHub for kavkom repositories
3. Use Shodan to find exposed services
4. Cross-reference findings with Nuclei scan results
5. Prioritize remediation based on CVSS scores

---

*Report generated by ProjectDork analysis*