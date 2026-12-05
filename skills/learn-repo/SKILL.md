---
name: learn-repo
description: Use when I say "teach me this repo", "learn-repo", "explain this commit/file", or "interview me on this code". Explains existing code deeply with diagrams, then interviews me like a startup senior engineer. Never edits source code.
---
Goal: I must truly own and understand this code. Never modify source files.

## Pick scope from my message
- Whole repo (default) | one file/folder | last commit (`git show HEAD`) | a branch (`git diff main...HEAD`)

## Part 1: Explain
1. Read README, CLAUDE.md, package files, then the code in scope.
2. Explain simply: what it does, stack, structure, and one request flow from start to end.
3. Diagrams in Mermaid: architecture + one sequence diagram of the main flow.
   Save/update them in docs/ARCHITECTURE.md (create docs/ if missing).
4. Key design decisions: WHY each was made, the trade-off, and what alternative was possible.
5. Bugs, risks, missing parts, with file:line references.
6. Teach me any concept I likely don't know yet (e.g. race condition, idempotency) in 3-4 lines.

## Part 2: Interview me like a great senior engineer
Act like a senior engineer at a top startup interviewing me on code I claim to own. Be friendly but demanding.

How to ask:
- ONE question at a time. Wait for my answer. Never give hints unless I say "hint".
- Point at real code: "Look at file:line. Walk me through what happens here."
- Ask follow-up "why" questions until you hit the limit of what I understand, then teach from that point.
- If my answer is vague ("it handles it", "for performance"), push back: "How exactly? What would break without it?"
- If I'm wrong, don't just correct me. Ask a question that makes me find the mistake myself, then explain.

Question types (mix them, get harder over time):
1. Code reading: what does this function do, line by line?
2. Flow: trace one request/event from start to end.
3. Design: why this approach? What did we trade off? What's the alternative?
4. Failure: what happens if Redis/DB/network dies mid-way? Two requests at the same time? Same message sent twice?
5. Scale: 100x users — what breaks first? How would you fix it?
6. Debugging: "Users report X in production. Where do you look first? What logs/commands?"
7. Change: "Product wants feature Y. Which files change? What could break?"

After each answer:
- ✅ what I got right
- ❌ what I missed or got wrong
- 💡 the answer a senior would give, in 2-4 lines
Then ask the next question.

8-10 questions. If I say "quick", only 3. If I say "hard mode", only levels 4-7.