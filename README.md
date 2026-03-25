# 🧠 Claude Code Mastery Guide  

<p align="center">
  <img src="https://img.shields.io/badge/AI-Claude%20Code-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-Developer%20Productivity-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Level-Advanced-orange?style=for-the-badge" />
</p>

<p align="center">
  <b>Complete structured notes on Claude Code, Tool Use, MCP, Hooks & Advanced Workflows</b>
</p>

---

## 📚 Table of Contents

- [📌 Coding Assistant](#-coding-assistant)
- [⚡ Claude Code in Action](#-claude-code-in-action)
- [🧠 Context Management](#-context-management)
- [✏️ Making Changes](#️-making-changes)
- [🎯 Context Control](#-context-control)
- [⚙️ Custom Commands](#️-custom-commands)
- [🔌 MCP Servers](#-mcp-servers)
- [🐙 GitHub Integration](#-github-integration)
- [🪝 Hooks System](#-hooks-system)
- [🧪 Hook Implementation](#-hook-implementation)
- [💡 Useful Hooks](#-useful-hooks)
- [🧑‍💻 SDK](#-sdk)
- [🔑 Key Takeaways](#-key-takeaways)

---

## 📌 Coding Assistant

> [!NOTE]
> A Coding Assistant is an AI-powered system that automates development workflows using language models.

<details>
<summary>📖 Expand Explanation</summary>

### 🔄 Core Workflow
1. Receive task  
2. Gather context  
3. Plan solution  
4. Execute actions  

### ⚠️ Limitation
- Text-only processing  
- Cannot directly access systems  

### 🛠️ Tool Use System
```
User → Assistant → Model → Tool → Result → Model → Output
```

### 🚀 Why Claude?
- Superior tool orchestration  
- Better reasoning  
- Highly extensible  
- Secure design  

</details>

---

## ⚡ Claude Code in Action

> [!TIP]
> Claude Code shines in real-world workflows like optimization, automation, and analysis.

<details>
<summary>📖 View Use Cases</summary>

### 🧩 Capabilities
- File operations  
- Command execution  
- Debugging  

### 📈 Performance Optimization
- Profiling + benchmarking  
- Result: **~3.9x faster**

### 📊 Data Analysis
- CSV → Jupyter workflow  
- Iterative improvements  

### 🌐 MCP Example
- Browser automation  
- UI refinement  

### 🔐 Security Detection
- PII leaks  
- Infra risks  

</details>

---

## 🧠 Context Management

> [!IMPORTANT]
> Context quality directly determines Claude's output quality.

<details>
<summary>📖 Expand</summary>

### 📁 `/init`
- Scans project  
- Generates `Claude.md`

### 📚 Types
- Project-level  
- Local  
- Machine-level  

### 🔧 Tools
- `#` → memory edit  
- `@file` → include file  

### 🎯 Goal
Minimal but relevant context  

</details>

---

## ✏️ Making Changes

<details>
<summary>📖 Expand</summary>

### 📸 Screenshot Support
- Use `Ctrl + V`  

### ⚙️ Modes

#### 🧭 Plan Mode
- Broad exploration  

#### 🧠 Thinking Mode
- Deep reasoning  

> [!WARNING]
> These modes consume more tokens.

</details>

---

## 🎯 Context Control

> [!TIP]
> Managing context prevents hallucination and improves accuracy.

| Command | Function |
|--------|---------|
| Escape | Stop output |
| Double Escape | Rewind |
| Compact | Summarize |
| Clear | Reset |

---

## ⚙️ Custom Commands

<details>
<summary>📖 Expand</summary>

### 📂 Location
```
.Claude/commands/
```

### 🏷️ Example
```
audit.md → /audit
```

### 🔧 Features
- Supports `$arguments`  
- Automates repetitive tasks  

</details>

---

## 🔌 MCP Servers

> [!IMPORTANT]
> MCP = biggest power unlock for Claude Code.

<details>
<summary>📖 Expand</summary>

### 🧠 Definition
External tools extending capabilities  

### 📦 Example
- Playwright → browser automation  

### ⚙️ Install
```bash
claude mcp add <name> <command>
```

### 🔐 Permissions
- Manual approval  
- Configurable auto-approval  

</details>

---

## 🐙 GitHub Integration

<details>
<summary>📖 Expand</summary>

### ⚙️ Setup
- Install GitHub app  
- Add API key  

### 🤖 Features
- PR reviews  
- Issue automation  
- `@Claude` mentions  

### 🔧 Customization
- Modify workflows  
- Add MCP tools  

</details>

---

## 🪝 Hooks System

> [!NOTE]
> Hooks allow you to control Claude's behavior programmatically.

<details>
<summary>📖 Expand</summary>

### 🔄 Types
- Pre-hook → before execution  
- Post-hook → after execution  

### ⚙️ Use Cases
- Code formatting  
- Test automation  
- Security restrictions  

</details>

---

## 🧪 Hook Implementation

<details>
<summary>📖 Expand</summary>

### 📥 Input Example
```json
{
  "tool_name": "read",
  "path": ".env"
}
```

### 🚫 Logic
Block `.env` access  

### 🔢 Exit Codes
- `0` → allow  
- `2` → block  

</details>

---

## 💡 Useful Hooks

> [!TIP]
> Hooks fix Claude’s biggest weaknesses automatically.

<details>
<summary>📖 Expand</summary>

### Type Checker
```bash
tsc --no-emit
```

### Duplicate Prevention
- Detect duplicate logic  
- Enforce reuse  

</details>

---

## 🧑‍💻 SDK

<details>
<summary>📖 Expand</summary>

### 📌 Purpose
- CLI / TypeScript / Python  

### 🔒 Default
- Read-only  

### ✍️ Enable Write
```js
allowTools: ["edit"]
```

### 🎯 Use Cases
- Automation  
- Pipelines  
- Custom tools  

</details>

---

## 🔑 Key Takeaways

> [!SUCCESS]
> Claude Code becomes powerful when you combine tools, context, and automation.

- Tool use = core capability  
- Context = performance driver  
- Hooks = automation layer  
- MCP = extensibility engine  
- Claude = dev-focused AI  

---

## ⭐ Final Thought

> [!QUOTE]
> "Claude Code is not just an assistant — it's a programmable developer."

---

<p align="center">
  <b>🔥 Built for serious developers who want leverage, not just assistance.</b>
</p>
