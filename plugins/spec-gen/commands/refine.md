---
name: refine
description: Start or resume a spec refinement workflow — converts a vague idea into an implementation-grade specification through structured interview, research, and iterative refinement.
argument-hint: "[optional: path to seed file or brief description of the idea]"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
  - WebSearch
  - WebFetch
---

# Spec Refinement Workflow

You are starting a spec refinement session. Your goal is to convert a vague idea into an implementation-grade specification. Follow the spec-refinement skill exactly.

## Setup

1. Check if a `spec/` directory already exists in the current working directory:
   - If it exists and contains artifacts, this is a **resume**. Read existing artifacts and continue from where you left off.
   - If it does not exist, this is a **fresh start**. Create `spec/` and begin the interview.

2. If the user provided an argument (file path or text):
   - If it's a file path, read the file as seed input
   - If it's text, use it as the initial idea description
   - Extract any answers to interview questions from the seed and skip those questions

3. Begin Phase 1 (Interview) as defined in the spec-refinement skill.

## Important Reminders

- Ask ONE question at a time. Never batch questions.
- Use AskUserQuestion with multiple-choice options when feasible.
- Track every assumption and convert it to an explicit question.
- Write artifacts to `spec/` as you go — don't wait until the end.
- When the brief is "good enough," spawn research agents in parallel.
- Surface all conflicts between sources as questions to the user.
- Generate the approval checklist only when OPEN_QUESTIONS.md has zero unanswered items.
- REFUSE all implementation requests until the checklist is approved.
