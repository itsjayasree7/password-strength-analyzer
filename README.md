# 🔐 Password Strength Analyzer

A browser-based tool that evaluates the strength of user-entered passwords in real time — with scoring, criteria checks, entropy calculation, and strong password suggestions.

---

## ✨ Features

- **Live strength scoring** (0–100) with animated visual ring
- **4-segment strength bar** — Very Weak / Weak / Good / Strong
- **8 criteria checks:**
  - Minimum 8 characters
  - Uppercase & lowercase letters
  - Numbers and special characters
  - Character uniqueness
  - 12+ character length bonus
  - Common password detection
- **Entropy calculation** in bits (cryptographic strength indicator)
- **Smart improvement suggestions** based on what's missing
- **Strong password generator** — random, memorable, and passphrase styles
- **Password history** — tracks last 5 analyzed passwords (masked)
- **Show/hide password toggle**

---

## 🚀 How to Run

No installation needed! Just open the file in any browser:

```bash
# Clone the repo
git clone https://github.com/itsjayasree7/password-strength-analyzer.git

# Open the file
open password-strength-analyzer.html
```

Or simply **download** `password-strength-analyzer.html` and double-click it.

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Structure |
| CSS3 | Styling & animations |
| JavaScript (Vanilla) | Password logic & scoring |

---

## 📚 What I Learned

- Password security concepts (length, complexity, uniqueness)
- Entropy calculation: `bits = log₂(charsetSize) × length`
- Basic cryptography principles
- DOM manipulation and real-time UI updates

---

## 📁 Project Structure

```
password-strength-analyzer/
├── password-strength-analyzer.html   # Main application file
├── README.md                          # Project documentation
├── LICENSE                            # MIT License
└── .gitignore                         # Git ignore rules
```

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

*Built as part of a cybersecurity internship task.*
