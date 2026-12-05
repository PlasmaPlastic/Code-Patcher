# Code Patcher

https://plasmaplastic.github.io/Code-Patcher/

## Why Code Patcher?

When working with AI on large codebases, even a small change can become a hassle. Fixing a bug or adding a simple feature sometimes means getting an entire file rewritten, especially when working with files containing thousands of lines.

This can lead to several problems:

- **Unwanted Changes:** Existing features may break or disappear when the AI rewrites code that didn't need changing.
- **Wasted Time:** Generating and copying thousands of lines just to make a small edit is inefficient.

Code Patcher takes a different approach. Instead of asking AI to rewrite the whole file, you provide your existing code and explain what needs to change. The AI returns JSON instructions describing only the necessary edits. Code Patcher applies those changes while leaving the rest of the code untouched.

## Key Features

- **Targeted Code Editing:** Supports `replace`, `delete`, `insert_before`, and `insert_after` to modify only the required sections.
- **Built-in AI Prompt:** The Copy AI JSON Prompt Rules button provides instructions that help AI return structured JSON patches instead of rewriting the entire file.
- **Context Matching:** Uses `before` and `after` snippets to verify the target location and avoid modifying the wrong occurrence of duplicated code.
- **No Installation Required:** Runs directly in your browser using a standalone `index.html` file. No server, build tools, or external dependencies required.
- **Automatic Input Cleanup:** Removes Markdown JSON code fences and normalizes line endings (`\r\n` to `\n`) before applying patches.
- **Iterative Editing:** Use Move Result to Existing Code to continue editing the updated code without starting over.

## How to Use

1. Open `index.html` in your browser.
2. Click Copy AI JSON Prompt Rules in the top-right corner.
3. Paste the copied prompt into your AI chat along with your existing code and describe the changes you want to make. Include any error messages if you're debugging.
4. Paste your original code into 1. Existing Code.
5. Paste the AI's JSON response into 2. JSON Instructions.
6. Click RUN to apply the changes.
7. Copy or download the updated code.

## JSON Instruction Schema

Each operation specifies an action, the code to locate, and the changes to apply.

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
```

## Supported Actions

| Action | Description |
|---|---|
| `replace` | Replaces the matched code |
| `delete` | Removes the matched code |
| `insert_before` | Inserts code before the matched section |
| `insert_after` | Inserts code after the matched section |
