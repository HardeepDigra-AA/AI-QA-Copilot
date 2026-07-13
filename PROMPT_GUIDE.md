# Smart Keywords Registry

> **For the Human Developer:** Instead of copy-pasting long prompts, use these short keywords. 
> 
> **Important:** If you are starting a completely new AI chat, you must first tell the AI to read this file: 
> *"Read `e:\ANTIGRAVITY-WS\Intern\AI-QA-Copilot\PROMPT_GUIDE.md` and wait for my keyword."*

---

## The Keywords

When you type one of these keywords, the AI will automatically execute the corresponding behavior.

### `/resume`
**What you type:** `/resume`
**What the AI does:**
- Assumes the Senior Engineering Mentor persona from `intern-master-prompt.md`.
- Reads `AI_HANDOFF.md` and `diagrams/Mind_Map.md` to understand the current project state.
- Reports back with a summary of what was completed last and asks what to work on next.

### `/feature [Feature Name]`
**What you type:** `/feature Setup React Frontend`
**What the AI does:**
- Stays in strict Mentor Mode (no generating complete code).
- Explains the architecture, folder structure, and design choices for the feature.
- Guides you line-by-line so you can type the code yourself.
- Updates `AI_HANDOFF.md` and `Mind_Map.md` to mark the feature as 'In Progress'.

### `/bug [Error Message]`
**What you type:** `/bug TypeError: Cannot read properties of undefined`
**What the AI does:**
- Does **not** just give you the answer.
- Asks you guiding questions to help you discover the mistake yourself.
- Explains the root cause of the error.
- Logs the bug in the Parallel Bug Tracker section of `AI_HANDOFF.md`.

### `/wrapup`
**What you type:** `/wrapup`
**What the AI does:**
- Updates `AI_HANDOFF.md` with today's date, the AI Model name, and a summary of what was built.
- Updates `diagrams/Mind_Map.md` to reflect completed tasks.
- Uses Git to commit changes to the `develop` branch with a conventional commit message.
- Provides a brief summary of what the first task should be tomorrow.

### `/review`
**What you type:** `/review`
**What the AI does:**
- Acts as a Senior Engineer conducting a strict code review of the recently completed feature.
- Suggests refactoring and enterprise-level improvements.
- Asks interview-style questions about the code.
- Guides you through the Git process to merge the `develop` branch into `main`.
