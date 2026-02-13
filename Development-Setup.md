# Development Setup

## 1. Prerequisites
Before you begin, ensure you have the necessary tools installed for your operating system.

### Windows
1.  **Install Git:** [Download Git for Windows](https://git-scm.com/download/win).
    * *Note during install:* Select "Use Git from the Windows Command Prompt" if asked.
2.  **Install Node.js:** [Download Node.js (LTS Version)](https://nodejs.org/).
3.  **Restart Terminal:** Close and reopen PowerShell or VS Code after installing.

### macOS
1.  **Install Homebrew** (if you haven't already):
    Open Terminal and run:
    `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
2.  **Install Tools:**
    Run the following command in Terminal:
    `brew install node git`

---

## 2. Installation
Once your tools are ready, follow these steps to set up the project locally.

### Step 1: Clone the Repository
Open your terminal (PowerShell on Windows, Terminal on Mac) and run:
```bash
git clone [https://github.com/hvpham-yorku/group1-competitor-intelligence.git](https://github.com/hvpham-yorku/group1-competitor-intelligence.git)
cd group1-competitor-intelligence
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Run The App
Paste this into the terminal:
```bash
npm run dev
```
Then paste this into your local browser: [http://localhost:3000](http://localhost:3000)
 