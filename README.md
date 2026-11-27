# 🛡️ OmniAudit AI
**Automated Code Security, Bug Detection & Big-O Complexity Inspector**

**Developed by [Krish Nayyar](https://github.com/krishnayyar999-sudo)** | [LinkedIn](https://www.linkedin.com/in/krish-nayyar-071240420)

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://omniaudit-ai.streamlit.app)
[![YouTube Demo](https://img.shields.io/badge/Video%20Walkthrough-YouTube-red?logo=youtube)](https://youtu.be/clq4xCT2Wpk)
[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Google Gemini API](https://img.shields.io/badge/AI-Google%20Gemini%20API-8E75B2?logo=google-gemini&logoColor=white)](https://ai.google.dev/)

OmniAudit AI is a real-time static analysis and developer assistant built with **Streamlit** and the **Google Gemini API**. Paste **C++** or **Python** source code to detect security flaws and memory bugs, compute exact asymptotic Time and Space complexity, and generate clean, refactored implementations.

---

## 🚀 Live Application & Video Walkthrough
- **Live Web App:** [Launch OmniAudit AI](https://omniaudit-ai.streamlit.app)
- **Video Walkthrough:** [Watch Demo on YouTube](https://youtu.be/clq4xCT2Wpk)

[![OmniAudit AI Video Walkthrough](https://img.youtube.com/vi/clq4xCT2Wpk/maxresdefault.jpg)](https://youtu.be/clq4xCT2Wpk)

---

## ✨ Key Capabilities

| Feature | Description |
|---|---|
| **Security & Bug Audit** | Detects buffer overflows, memory leaks, dangling/unbounded pointers, uninitialized variables, and subtle logical edge cases. |
| **Big-O Complexity Engine** | Evaluates worst-case and average-case **Time** and **Space** complexity with clear, line-by-line reasoning. |
| **Automated Code Refactoring** | Rewrites vulnerable or inefficient functions into safer, idiomatic, production-ready C++ or Python code. |
| **Timestamped Report Export** | Compiles the complete audit findings and refactored code into a downloadable `.txt` report for code reviews. |

---

## 🔍 Sample Audit Walkthrough (C++)

### Vulnerable Input
```cpp
void copyInput(char* userInput) {
    char buffer[16];
    strcpy(buffer, userInput); // Unbounded string copy
}
```

### OmniAudit AI Output
* **Security Verdict:** `CRITICAL — Stack Buffer Overflow (CWE-120)`
* **Complexity:** `Time: O(N)` | `Space: O(1)`
* **Recommended Fix:** Replace raw `char[]` and `strcpy` with `std::string` to eliminate arbitrary memory overwrite risks.

```cpp
#include <string>

void copyInput(const std::string& userInput) {
    std::string buffer = userInput; // Safe, dynamically bounded string copy
}
```

---

## 🛠️ Tech Stack
- **Frontend & Deployment:** Streamlit / Streamlit Community Cloud
- **AI & Code Reasoning:** Google Gemini API (`google-genai`)
- **Supported Languages:** C++, Python

---

## ⚙️ Local Installation & Setup

1. **Clone this repository:**
   ```bash
   git clone [https://github.com/krishnayyar999-sudo/OmniAudit-AI.git](https://github.com/krishnayyar999-sudo/OmniAudit-AI.git)
   cd OmniAudit-AI
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure your Gemini API Key** inside `.streamlit/secrets.toml`:
   ```toml
   GEMINI_API_KEY = "your_api_key_here"
   ```

4. **Run the application:**
   ```bash
   streamlit run app.py
   ```

---

## 👤 Author
**Krish Nayyar**  
B.Tech in Computer Science & Engineering — Guru Nanak Dev University, Amritsar  
- **GitHub:** [github.com/krishnayyar999-sudo](https://github.com/krishnayyar999-sudo)  
- **LinkedIn:** [linkedin.com/in/krish-nayyar-071240420](https://www.linkedin.com/in/krish-nayyar-071240420)

