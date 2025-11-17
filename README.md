## 🐍 Python Security Code Analyzer (SCA + Static)

A robust, client-side web tool designed to help developers identify and remediate security vulnerabilities in Python code and its dependencies. It combines static analysis (checking for Common Weakness Enumerations or **CWEs**) with real-time Software Composition Analysis (**SCA**) via the Gemini API to find known **CVEs** in imported packages.

---

## ✨ Features

* **Static Code Analysis (SCA):** Detects insecure patterns like Command Injection (`os.system`), Code Injection (`eval`), Insecure Deserialization (`pickle`), and Hardcoded Secrets directly in pasted Python code.
* **Real-time CVE Lookup:** Scans imported packages from the code or a separate `requirements.txt` file and queries an external database (via Gemini API + Google Search) for known Common Vulnerabilities and Exposures (CVEs) based on package name and version.
* **Vulnerability Highlighting:** Clearly highlights vulnerable lines directly in the code editor.
* **AI-Powered Secure Fix Generation:** Automatically generates a completely refactored, safer version of the vulnerable code to eliminate detected CWEs, using secure coding practices (e.g., replacing `os.system` with `subprocess.run` using a list).

---

## 🛠️ Technology Stack

This project is entirely client-side, making it easy to deploy and use without a dedicated backend server.

* **Frontend:** HTML5, CSS3, JavaScript
* **Styling:** [Tailwind CSS](https://tailwindcss.com/) (via CDN)
* **Security Brain:** [**Gemini API (gemini-2.5-flash)**](https://ai.google.dev/docs)
    * Used for **SCA/CWE Remediation** (Code Refactoring).
    * Used for **CVE Lookup** (Real-time search against security databases).

---

## 🚀 Setup and Usage

### Prerequisites

1.  **Gemini API Key:** You need a Gemini API key. You can get one from Google AI Studio.
2.  **API Key Placement:** Edit the `index.html` file and replace the placeholder value for `apiKey` in the `<script>` tag.

    ```javascript
    // --- API CONFIGURATION ---
    const apiKey = "YOUR_GEMINI_API_KEY_HERE"; // <-- REPLACE THIS
    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
    ```

### Running the Analyzer

1.  Save the provided HTML content as `index.html`.
2.  Open `index.html` in any modern web browser.
3.  **To Scan Code:** Paste your Python script into the text area and click **"Analyze Code."**
    * Vulnerable lines will be highlighted, and a list of CWE findings will appear.
4.  **To Fix Code:** If vulnerabilities are found, click the **"Generate Secure Fix"** button to get the AI-refactored, safest version of your script.
5.  **To Scan Requirements:** Use the **"Requirements File (SCA) Analysis"** section to upload a `requirements.txt` file for version-specific CVE checks.

---

## 📊 Output and Interpretation

The analyzer generates three distinct types of output after running a scan:

### 1. Static Code Weakness (CWE) Findings

* **Vulnerability Card:** A dedicated card is generated for each type of CWE detected in your code (e.g., Command Injection, Hardcoded Credential).
* **Severity Rating:** Each finding is classified by severity (**Critical**, **High**, **Medium**, **Low**) for quick prioritization.
* **Mitigation:** Provides concrete, secure coding practices to fix the issue.
* **Code Snippets Found:** Lists the exact line numbers and the vulnerable code snippet, which are also highlighted in the code display area.

<img width="1920" height="1080" alt="Screenshot (28)" src="https://github.com/user-attachments/assets/30e7ce87-c1e4-4a7b-8d36-459ee6d4f4c7" />

<img width="1920" height="1080" alt="Screenshot (29)" src="https://github.com/user-attachments/assets/694c91ee-3e52-4947-9745-dc9442895bad" />


### 2. Code Import CVE Lookup (SCA)

* This section performs a live search for known **CVEs** associated with the Python packages you are importing.
* **Format:** The output is a summarized markdown list, focusing only on packages with known high-severity vulnerabilities.
* **CVE Details:** Lists the **CVE ID**, a brief description, the affected version range, and the recommended secure version (if available via the search). Packages without known high-severity issues are typically marked as "appears secure."

<img width="1920" height="1080" alt="Screenshot (30)" src="https://github.com/user-attachments/assets/7a2ec4b6-357c-4505-93be-3573f404fe1e" />

<img width="1920" height="1080" alt="Screenshot (32)" src="https://github.com/user-attachments/assets/88500ed1-9134-4a3c-a59b-66f6ee78cd95" />



### 3. Safest Code Version Generated (Secure Fix)

* If the **"Generate Secure Fix"** button is clicked, the output is a **single, clean Python code block** containing the refactored script.
* This code incorporates the best-practice mitigations suggested in the CWE findings (e.g., replacing `eval()` with a safer alternative, changing insecure function calls to their safe `subprocess` equivalents, and using `os.getenv()` for secrets).

<img width="1920" height="1080" alt="Screenshot (31)" src="https://github.com/user-attachments/assets/606d03cf-d4cc-445d-b992-32af21fab9e9" />


---

## ⚠️ Static Analysis Patterns Covered (CWE Examples)

The analyzer proactively searches for the following common security weaknesses:

| CWE ID | Vulnerability | Insecure Function/Pattern | Secure Mitigation |
| :--- | :--- | :--- | :--- |
| **CWE-78** | Command Injection | `os.system()`, `subprocess.run(shell=True)` | Use `subprocess.run()` with a list of arguments (`shell=False`). |
| **CWE-94** | Code Injection | `eval()`, `exec()` | Use safer alternatives like `ast.literal_eval` or dedicated expression parsers. |
| **CWE-502** | Insecure Deserialization | `pickle.load()`, `yaml.load()` (without SafeLoader) | Use `json` or explicitly use `yaml.safe_load()`. |
| **CWE-798** | Hardcoded Credentials | `API_KEY = "..."`, `PASSWORD = "..."` | Store secrets in **environment variables** using `os.getenv()`. |
| **CWE-611** | XXE/XML Attack | `import xml.etree.ElementTree` | Use **`defusedxml.ElementTree`**. |
| **CWE-295** | Insecure SSL/TLS | `requests.get(..., verify=False)` | Rely on the default, secure `verify=True` behavior. |
