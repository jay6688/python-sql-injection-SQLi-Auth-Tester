# 🪄 Python SQL Injection (SQLi) Auth Tester

## 📖 Overview
This is a custom-built, multi-threaded Python script designed to test web application login portals for **SQL Injection (SQLi)** vulnerabilities. 

Instead of brute-forcing a valid password, this tool delivers mathematical logic payloads (e.g., `' OR 1=1 --`) to the backend database. If the target application does not sanitize user input, the database evaluates the injected statement as `TRUE` and bypasses the authentication mechanism entirely.

### 🧠 How It Works
* **The Delivery:** The script packages SQLi payloads into HTTP POST requests and fires them at the target form.
* **The Verification:** It ignores standard HTTP Status Codes and parses the raw HTML Document Object Model (DOM) of the response. If it detects a **Positive Success Indicator** (like a "logout" button), it confirms the vulnerability exists.
* **The Speed:** It utilizes Python's `concurrent.futures` library to deploy multiple workers simultaneously.

## ✨ Features
* **Multi-Threaded Execution:** Tests dozens of payloads in milliseconds.
* **Custom Payload Lists:** Easily import `.txt` files containing specialized SQLi injection strings.
* **Smart DOM Parsing:** Eliminates false negatives by looking for visual proof of entry rather than relying on server headers.

## 🛠️ Requirements
* Python 3.x
* `requests` library

To install the required library, run:
```bash
pip install requests
```

## 🚀 Usage
1. Clone this repository to your local machine.
2. Create a payload dictionary named `sqli.txt` containing your injection strings (one per line).
3. Open `sqli_tester.py` and modify the target variables:
   * `target_url`: The backend script processing the login.
   * `target_username`: The account you are attempting to bypass.
4. Run the script:
```bash
python sqli_tester.py
```

---

## ⚠️ Legal Disclaimer
> **FOR EDUCATIONAL AND AUTHORIZED TESTING PURPOSES ONLY.**
> 
> This tool was developed to help cybersecurity students and professionals understand database vulnerabilities and the critical importance of input sanitization. **DO NOT** use this script against any system without explicit, documented permission.
