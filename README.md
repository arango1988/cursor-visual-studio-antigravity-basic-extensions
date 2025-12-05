# Cursor / VS Code – Essential Extensions Guide

A curated list of essential extensions to boost productivity when working with **Python**, **JavaScript**, and general development workflows in **Cursor** or **Visual Studio Code**.

## 📌 Purpose  
This repository serves as a quick reference to keep at hand when setting up a new environment or reinstalling Cursor/VS Code.

---

## 🐍 Python – Essential Extensions

### **Core Extensions**
- **Python** – Official Microsoft extension providing syntax highlighting and basic tools.  
- **Pylance** – High-performance language server with fast, accurate type checking.  
- **Python Debugger** – A modern debugger with breakpoints, variable inspection, and step-through execution.  

### **Code Quality / Formatting**
- **Black Formatter** – Enforces consistent, standard formatting automatically.  
- **Ruff** *(optional)* – Blazing-fast linter and formatter alternative.  

### **Framework-Specific**
- **Django** – Provides template syntax highlighting, snippet support, and Django-centric tools.  
- **Jinja** – Useful for Flask or template-based systems.  

---

## ⚡ JavaScript / TypeScript – Essential Extensions

### **Core Productivity**
- **ESLint** – Enforces code quality and JS/TS best practices.  
- **Prettier** – Automatic code formatting for JS/TS, JSON, Markdown, YAML, etc.  
- **JavaScript Debugger** – Built-in debug tools for browser and Node.js apps.  

### **Framework-Specific (Optional)**
- **React Tools**  
- **Next.js Tools**  
- **Svelte** or **Vue Language Features (Volar)** depending on your stack.  

---

## 🧩 General Developer Utilities

### **Code Navigation & UX**
- **Path Intellisense** – Autocompletes filenames quickly.  
- **Error Lens** – Highlights errors inline for easier debugging.  
- **GitLens** – Advanced Git history, blame, and insights.  

### **Formatting / Productivity**
- **EditorConfig** – Keeps formatting consistent across collaborators.  
- **dotenv** – Syntax highlighting for `.env` files.  
- **REST Client** – Test APIs directly inside the editor.

---

## 🖱️ Cursor / VS Code Antigravity Extensions (Basic)

This project includes recommendations for extensions—nicknamed "antigravity"—that help keep your workflow light, fast, and frictionless.

- Faster navigation  
- Better highlighting  
- Smarter autocompletion  
- Less configuration overhead  

---

## 📦 How to Install All Extensions Quickly

### **Cursor / VS Code Command Palette**
Press **CTRL/CMD + Shift + P** → *Install Extensions*

Or create a `.vscode/extensions.json` file:

```json
{
  "recommendations": [
    "ms-python.python",
    "ms-python.vscode-pylance",
    "ms-python.debugpy",
    "ms-python.black-formatter",
    "batisteo.vscode-django",
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "streetsidesoftware.code-spell-checker",
    "eamodio.gitlens",
    "christian-kohler.path-intellisense",
    "mikestead.dotenv"
  ]
}
```

---

## 📖 License  
MIT — free to use, modify, and share.
