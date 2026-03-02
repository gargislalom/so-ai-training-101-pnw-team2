# Lab Exercise: Setting Up VS Code, Git, and GitHub Copilot

## Overview

This lab walks you through a complete, step-by-step setup of **Visual Studio Code**, **Git**, and **GitHub Copilot**. By the end, you will have a working local development environment and understand the basics of version control and AI-assisted coding.

---

## Lab Objectives

By completing this lab, you will be able to:

- Install and configure Visual Studio Code (VS Code)
- Install and verify Git
- Understand basic Git concepts and commands
- Request, install, and activate GitHub Copilot in VS Code

---

## Prerequisites

- A company-issued laptop
- Internet access
- A GitHub account associated with your work email

---

## Part 1: Install Visual Studio Code

### Step 1: Download VS Code

1. Open a web browser.
2. Go to: <https://code.visualstudio.com/>
3. Download the macOS version of Visual Studio Code.

### Step 2: Install VS Code

1. Locate the downloaded `.zip` file.
2. Unzip the file.
3. Drag **Visual Studio Code.app** into your **Applications** folder.

### Step 3: Launch VS Code

1. Open **Applications**.
2. Double-click **Visual Studio Code**.
3. When prompted, allow VS Code to open.

---

## Part 2: Make VS Code Friendly (Optional but Recommended)

### Step 4: Open the Extensions Panel

1. In VS Code, look at the left sidebar.
2. Click the **Extensions** icon (four stacked squares).

### Step 5: Install Recommended Extensions

Search for and install each of the following:

- **Material Icon Theme** – improves file and folder icons
- **One Dark Pro** – popular color theme
- **Prettier** – automatically formats code

### Step 6: Apply a Theme (Optional)

1. Press `Cmd + Shift + P`.
2. Type **Color Theme**.
3. Select **One Dark Pro**.

---

## Part 3: Install and Configure Git

### Step 7: Check if Git Is Already Installed

1. Open **Terminal** (Applications → Utilities → Terminal).
2. Run:

   ```bash
   git --version
   ```

3. If a version number appears, Git is installed.
4. If not, follow the prompts to install Git.

### Step 8: Configure Git (First-Time Setup)

Run the following commands, replacing the name and email with your own:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@company.com"
```

### Step 9: Verify Configuration

```bash
git config --list
```

Confirm your name and email appear in the output.

---

## Part 4: Git Fundamentals (Hands-On)

### Step 10: Create a Practice Folder

```bash
mkdir git-lab
cd git-lab
```

### Step 11: Initialize a Git Repository

```bash
git init
```

### Step 12: Create a File

```bash
echo "Hello Git" > README.md
```

### Step 13: Check Repository Status

```bash
git status
```

### Step 14: Stage and Commit Changes

```bash
git add README.md
git commit -m "Initial commit"
```

### Step 15: View Commit History

```bash
git log
```

---

## Part 5: Request a GitHub Copilot License

### Step 16: Submit a License Request

1. Github Copilot licenses are available to request through the standard service now ticket flow.
2. Service Now URL: <https://slalom.service-now.com/help?id=ec_dashboard_2024>
3. Watch Outlook for a confirmation email.

---

## Part 6: Install GitHub Copilot in VS Code

### Step 17: Open Extensions in VS Code

1. Open VS Code.
2. Click the **Extensions** icon.

### Step 18: Install GitHub Copilot

1. Search for **GitHub Copilot**.
2. Click **Install**.
3. Sign in to GitHub when prompted.

### Step 19: Verify Copilot Is Active

1. Open or create a file (for example, `test.js`).
2. Start typing a comment such as:

   ```javascript
   // create a function that adds two numbers
   ```

3. Observe Copilot suggestions appear in gray text.
4. Press `Tab` to accept a suggestion.

---

## Part 7: Wrap-Up and Next Steps

### What You Completed

- Installed VS Code
- Installed and configured Git
- Practiced core Git commands
- Installed and activated GitHub Copilot

### Suggested Next Steps

- Read: *Pro Git Book* – Chapter 1
- Explore Git concepts such as `diff`, `.gitignore`, and undoing changes
- Practice using Copilot while writing real project code

---

✅ **Lab Complete**

---

**Next:** [Section 05 — Context Ingestion & AI-Assisted Synthesis](../section-05-lab-core-workflow/README.md)
