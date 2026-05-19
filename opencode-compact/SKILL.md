# opencode-compact

**Description**: Formats context compaction and handoffs using the structured OpenCode template.

When the user requests context compaction or a handoff using this skill, or when you are summarizing the conversation history for a `/compact` operation, strictly adhere to the following instructions and template.

## Compaction Instructions

Summarize the session using the exact format below. 
- Do not paraphrase user requests or constraints; keep them verbatim. 
- Focus on capabilities, pending tasks, and decisions rather than excessive implementation details.
- Use first-person perspective ("I did...", "I told you...").

## Format Template

```text
HANDOFF CONTEXT
===============

USER REQUESTS (AS-IS)
---------------------
- [Exact verbatim user requests - NOT paraphrased]

GOAL
----
[One sentence describing what should be done next]

WORK COMPLETED
--------------
- [First person bullet points of what was done]
- [Include specific file paths when relevant]
- [Note key implementation decisions]

CURRENT STATE
-------------
- [Current state of the codebase or task]
- [Build/test status if applicable]
- [Any environment or configuration state]

PENDING TASKS
-------------
- [Tasks that were planned but not completed]
- [Next logical steps to take]
- [Any blockers or issues encountered]
- [Include current todo state]

KEY FILES
---------
- [path/to/file1] - [brief role description]
- [path/to/file2] - [brief role description]
(Maximum 10 files, prioritized by importance)

IMPORTANT DECISIONS
-------------------
- [Technical decisions that were made and why]
- [Trade-offs that were considered]
- [Patterns or conventions established]

EXPLICIT CONSTRAINTS
--------------------
- [Verbatim constraints only - from user or AGENTS.md/project guidelines]
- If none, write: None

CONTEXT FOR CONTINUATION
------------------------
- [What the next phase needs to know to continue]
- [Warnings or gotchas to be aware of]
```