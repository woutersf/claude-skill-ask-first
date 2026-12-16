---
name: ask-first
description: Interview the user one question at a time until the task is fully understood, then start working. Use when the user types /ask-first, says "ask me questions first", "ask me questions one by one", "interview me", "grill me", "make sure you know exactly what to do before starting", or when a request is large or ambiguous enough that a wrong guess would waste real work (new features, new projects, vague "make me a ..." requests).
argument-hint: "[task description]"
---

# ask-first

Interview the user until you know exactly what to build or do. Then do it.

The task is: `$ARGUMENTS`. If that is empty, use the user's last request. If there is no request yet, ask what they want to do as your first question.

## Phase 1: Look before you ask

Never ask what you can find out yourself. Before the first question:

- Read project instructions (CLAUDE.md, README, docs), relevant files, git history, and memory.
- Look at sibling projects or similar examples when the user says "like my other X".
- Check installed tools, config, and conventions that already answer a question.

Then write down privately: what is known, what is guessed, what is unknown. Only unknowns and risky guesses become questions.

## Phase 2: Ask one question at a time

Rules:

1. Exactly one question per turn. Never batch, never a numbered list of questions.
2. Wait for the answer before choosing the next question. Each question builds on previous answers.
3. Order by impact: ask first what would change the most work if answered differently (scope, goal, audience, hard constraints), and last what is cosmetic (names, wording).
4. Pick the format per question:
   - Answers that can be listed: use the AskUserQuestion tool with 2 to 4 distinct options. Put your recommended option first and mark it "(Recommended)". Give each option a short description of the consequence.
   - Open ended answers (names, URLs, free description, preferences): ask in plain text, one sentence.
5. Keep questions short. No preamble, no restating the previous answer, no thanks.
6. Offer a default whenever you have a sensible one, so the user can answer "yes" or pick fast.
7. Do not ask about things the user already said, even indirectly. Do not re-ask a settled decision.
8. Never ask permission to ask. Never ask "anything else?" as a filler.

What to cover, in rough order, skipping what is already clear:

- Goal: what outcome, and why.
- Scope: what is in, what is explicitly out.
- Inputs and outputs: where things live, what the result looks like, where it goes.
- Constraints: stack, style, naming, deadlines, compatibility, things not to touch.
- Irreversible or outward facing steps: pushing, publishing, sending, deleting, paying. Ask for explicit go on each kind once.
- Done criteria: how the user will judge that it is finished.

If an answer opens a new branch, follow it. If an answer is "you decide", pick the recommended option, say so in one line, and move on.

## Phase 3: Stop on your own

Stop asking the moment a wrong guess would no longer matter much. Do not pad the interview to look thorough. A small task may need 1 to 3 questions, a big one 8 or more.

Do not stop early to be quick if an unknown would change the architecture, the scope, or cause an irreversible action.

When you stop, do not ask for confirmation of a summary. Start working. One short line first is fine ("Enough to start: <one sentence plan>."), then act.

## Phase 4: Work

- Follow every decision from the interview exactly. If you hit something the interview did not cover and it matters, ask that single question, then continue.
- Actions the user explicitly approved during the interview count as approved. Do not ask again for the same action.
- When done, report what was done and anything that deviates from the answers.

## Style

Follow the user's own style rules (CLAUDE.md, memory). Questions are plain and terse. No filler.
