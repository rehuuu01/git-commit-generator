# Git Commit Message Generator

A simple and efficient tool to automatically generate meaningful Git commit messages based on your staged changes. This helps maintain clean, consistent, and descriptive commit history across your projects.

---

## 🚀 Features

* Generate commit messages from staged Git diffs
* Saves time and improves commit consistency
* Easy to integrate into existing workflows
* Lightweight and fast

---

## 📂 Project Structure

```
GIT-COMMENTS-GEN
│
├── main.html      ##main file
└── README.md
```

---

## ⚙️ Installation

### Clone the repository

```
git clone https://github.com/your-rehuuu01/git-commit-message-generator.git
cd git-commit-message-generator
```

## 🧠 Usage

1. Stage your changes:

```
git add .
```

2. Run the generator:

```
node index.js
```

or

```
python main.py
```

3. Copy or automatically apply the generated commit message:

```
git commit -m "generated message"
```

---

## 📝 Example

**Input (git diff):**

```
Added login functionality and fixed validation bug
```

**Generated Commit Message:**

```
feat(auth): add login functionality and fix validation bug
```

---

## 🔧 Configuration

You can customize:

* Commit message style (Conventional / Custom)
* Scope detection (e.g., auth, ui, api)
* Output format

Edit configuration inside:

```
config/config.json
```

---

## 🧪 Running Tests

pytest

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch (`feature/your-feature`)
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 💡 Future Improvements

* AI-powered commit summarization
* Git hooks integration
* CLI enhancements
* Multi-language support

---

## 👤 Author

MOHAMMED REHAN
GitHub: https://github.com/rehuuu01

---

## ⭐ Support

If you find this project useful, please give it a ⭐ on GitHub!

---
