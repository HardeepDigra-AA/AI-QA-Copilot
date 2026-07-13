# Project Prompt Guide & Resume Manual

> **For the Human Developer:** Use this guide to know exactly what to say to the AI to seamlessly continue development, especially if you take a break for a few days, switch computers, or start a new AI chat session.

---

## 1. How to Resume Work (After a break or in a new chat)

When you open a brand new AI chat or return after a few days, the AI has no memory of what happened previously. **Do NOT just say "continue".**

**Copy and paste this prompt to the AI:**

> **Prompt:** 
> "We are building the Enterprise AI QA Copilot. Please act as my Senior Engineering Mentor as defined in `e:\ANTIGRAVITY-WS\Intern\prompts\intern-master-prompt.md`. 
> Before we write any new code, please read the `e:\ANTIGRAVITY-WS\Intern\AI-QA-Copilot\AI_HANDOFF.md` file completely to understand the current project state, what we have built so far, and the tech stack. Also check `e:\ANTIGRAVITY-WS\Intern\AI-QA-Copilot\diagrams\Mind_Map.md` for visual progress. Let me know when you have read them and what we should work on next."

---

## 2. Starting a New Feature or Component

When you are ready to start building a new part of the application (e.g., setting up the React frontend or creating a backend endpoint), use this prompt to ensure the AI behaves like a mentor.

**Copy and paste this prompt to the AI:**

> **Prompt:** 
> "I want to start working on [Insert Feature Name, e.g., the React Frontend Setup]. 
> Remember your role as my mentor. Do NOT generate the complete code for me. Walk me through the architecture, explain why we are making these choices, explain the folder structure, and then guide me line-by-line so I can type it myself. Update the `AI_HANDOFF.md` and `Mind_Map.md` to show that this feature is now 'In Progress'."

---

## 3. When Encountering a Bug or Error

If you get an error message in the terminal or the browser, use this prompt to enforce the "Mentor" debugging style rather than having the AI just give you the answer.

**Copy and paste this prompt to the AI:**

> **Prompt:** 
> "I encountered the following error: 
> `[Paste your error message here]`
> 
> Do not just give me the fix. Ask me questions to help me discover the mistake myself. Explain the root cause of the error. Once we fix it, log this bug in the Parallel Bug Tracker section of `AI_HANDOFF.md`."

---

## 4. End of Day / Wrapping Up a Session

Before you close your laptop for the day, tell the AI to save the state so it's ready for next time.

**Copy and paste this prompt to the AI:**

> **Prompt:** 
> "I am wrapping up for the day. Please do the following:
> 1. Update the `AI_HANDOFF.md` file with today's date, your AI Model name, and a summary of exactly what we built today.
> 2. Update the `diagrams/Mind_Map.md` to reflect any newly completed tasks.
> 3. Use Git to commit these changes to the `develop` branch with a conventional commit message.
> 4. Give me a brief summary of what our very first task should be when I return."

---

## 5. Merging Code & Code Reviews

When a feature is done and ready to be merged into the `main` branch.

**Copy and paste this prompt to the AI:**

> **Prompt:** 
> "The [Feature Name] is complete. Let's do a Code Review like a Senior Engineer would. Review the code we just wrote, suggest any refactoring or enterprise-level improvements, and ask me interview-style questions about it. Once the review is done, guide me through the Git process to merge the `develop` branch into `main`."
