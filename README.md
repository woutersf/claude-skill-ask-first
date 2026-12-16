# ask-first

Claude asks you questions one at a time until it knows exactly what to do, then starts working.

No more typing "ask me questions one by one until you know what to do" in every new session.

## Install

Part of [woutersf-marketplace](https://github.com/woutersf/woutersf-marketplace), a collection of Claude Code plugins.

```shell
/plugin marketplace add woutersf/woutersf-marketplace
```

```shell
/plugin install ask-first@woutersf-marketplace
```

## Use

```shell
/ask-first build a skill that syncs my bookmarks
```

It also triggers on phrases like "ask me questions first", "interview me", or "grill me", and when a request is large or vague enough that a wrong guess would waste work.

## How it works

1. **Look first.** Reads CLAUDE.md, the repo, memory and similar projects. Never asks what it can find itself.
2. **One question per turn.** Highest impact first. Option picker with a recommended default for listable answers, plain text for open ones.
3. **Stops on its own.** When a wrong guess no longer matters, it says one line and starts. No summary to confirm.
4. **Works.** Follows your answers exactly. Actions you approved during the interview are not asked again.

## Author

Made by [Frederik Wouters](https://frederikwouters.be/).
