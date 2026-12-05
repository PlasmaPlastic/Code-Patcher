# Code Patcher

**A safer, faster, and cleaner workflow for Vibe Coding.**

## 💡 Why Code Patcher?

When doing **Vibe Coding** with AI, modifying a tiny feature, fixing a bug, or debugging an error in a large file (5,000+ lines) often leads to frustrating problems:
- **Broken Existing Code:** Asking an AI to rewrite the entire file frequently breaks working features or accidentally deletes code.
- **Slow & Wasteful Workflow:** Copying, generating, and pasting thousands of lines just to change a few lines wastes time and tokens.

**Code Patcher solves this.** Instead of regenerating your entire codebase, you simply copy the built-in prompt rules to your AI, share your existing code (along with any error messages), and receive lightweight **JSON patch instructions**. Code Patcher applies only the exact changes needed—keeping the rest of your code 100% untouched.

## ✨ Key Features

- **Safe & Targeted Updates:** Modifies only the specified lines (`replace`, `delete`, `insert_before`, `insert_after`) so working code never gets accidentally broken.
- **Built-in AI Prompt Modal (`📋 Copy AI JSON Prompt Rules`):** One-click popup containing strict rules that instruct your AI to output valid JSON patches instead of full files.
- **Context-Aware Matching (`before` / `after`):** Verifies surrounding lines to guarantee a 100% unique match, preventing unintended edits to duplicate snippets.
- **Single-File & Zero Dependencies:** Runs directly in any browser—no installation, servers, or build tools required.
- **Auto-Sanitization:** Automatically strips Markdown ` ```json ` wrappers and normalizes line endings (`\r\n` → `\n`) to prevent mismatch errors.
- **Iterative Debugging Loop:** Move updated code directly back into the input editor (`Move Result to Existing Code`) to fix bugs or add features step by step.

## 🚀 Workflow (How to Use)

1. Open `index.html` in your web browser.
2. Click **`📋 Copy AI JSON Prompt Rules`** in the top-right corner and copy the prompt.
3. Paste the prompt into your AI chat along with your **existing code** and **what you want to change (or any error messages)**.
4. Paste your original code into **1. Existing Code** and the AI's JSON response into **2. JSON Instructions**.
5. Click **`▶ RUN`** to safely apply the patch, then copy or download the updated code.

## 📋 JSON Instruction Schema

```json
{
  "operations": [
    {
      "action": "replace",
      "before": "optional preceding context\n",
      "old_code": "exact target code to match",
      "after": "\noptional following context",
      "new_code": "replacement or inserted code"
    }
  ]
}

