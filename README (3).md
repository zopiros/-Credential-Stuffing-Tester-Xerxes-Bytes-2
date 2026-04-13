# 💣 Credential Stuffing Tester — Xerxes Bytes

> *"We will find a way, or we will make a way."*
> — **Xerxes Bytes (XBS)** ⚔️

A multi-threaded **credential stuffing tester** that validates `username:password` combo lists against HTTP login endpoints. Supports form-data and JSON payloads, custom field names, proxy routing, and automatic result export.

Built and developed by **Xerxes Bytes** — a student-driven cybersecurity research team.

---

## ✨ Features

- 📋 **Combo List Loading** — colon or tab-delimited `user:pass` files
- 🌐 **Form & JSON Auth** — supports both `application/x-www-form-urlencoded` and `application/json`
- 🔧 **Custom Field Names** — configure username/password POST field names
- 🎯 **Smart Success Detection** — response body string matching + URL-based heuristics
- ⚡ **Multi-threaded** — configurable thread count
- 🌀 **Proxy Support** — route through Burp Suite or any HTTP proxy
- 📊 **CSV Export** — save valid credentials to file
- 📝 **Extra Headers** — inject custom headers (e.g., CSRF tokens, cookies)

---

## 📦 Installation

```bash
git clone https://github.com/ZopIros/Credential-Stuffing-Tester-Xerxes-Bytes.git
cd Credential-Stuffing-Tester-Xerxes-Bytes
# No external dependencies required
```

---

## 🚀 Usage

### Basic Form Login
```bash
python cred_stuffing.py -u http://target.com/login -c combos.txt
```

### Custom Field Names with Success String
```bash
python cred_stuffing.py -u http://target.com/auth \
  -c combos.txt \
  --user-field email \
  --pass-field passwd \
  --success "Welcome back"
```

### JSON API Endpoint
```bash
python cred_stuffing.py -u http://target.com/api/auth \
  -c combos.txt -j \
  --success '"authenticated":true'
```

### With Proxy (Burp Suite) and CSV Output
```bash
python cred_stuffing.py -u http://target.com/login \
  -c combos.txt \
  --proxy http://127.0.0.1:8080 \
  -o valid_creds.csv -v
```

### Rate-Limited Attack
```bash
python cred_stuffing.py -u http://target.com/login -c combos.txt --delay 1.5 -T 2
```

---

## 🛠️ Options

| Flag | Description | Default |
|------|-------------|---------|
| `-u`, `--url` | Target login URL | *required* |
| `-c`, `--combos` | Combo file (user:pass per line) | *required* |
| `--user-field` | Username POST field name | `username` |
| `--pass-field` | Password POST field name | `password` |
| `-m`, `--method` | HTTP method | `POST` |
| `-j`, `--json` | Send payload as JSON | `False` |
| `--success` | Body string indicating success | — |
| `--fail` | Body string indicating failure | — |
| `-T`, `--threads` | Thread count | `5` |
| `--delay` | Delay between requests (seconds) | `0` |
| `--timeout` | Request timeout (seconds) | `8` |
| `--proxy` | HTTP proxy URL | — |
| `--headers` | Extra headers `Key:Val; Key2:Val2` | — |
| `-o`, `--output` | Save valid creds to CSV file | — |
| `-v`, `--verbose` | Show each attempt live | `False` |

---

## 📄 Combo File Format

```
admin:password123
john.doe@mail.com:hunter2
root:toor
user1:Summer2024!
```

---

## ⚠️ Legal Disclaimer

This tool is intended **exclusively for authorized penetration testing**, security research, and CTF challenges. Using against systems without explicit written permission is **illegal and unethical**.

**Xerxes Bytes (XBS) assumes no responsibility for misuse.**

---

## 👤 Author

**Xerxes Bytes (XBS)**
🔗 [github.com/ZopIros](https://github.com/ZopIros)
⚔️ *"We will find a way, or we will make a way."*
