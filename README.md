# Claude Token Counter

A lightweight, browser-based tool to estimate token counts for Claude models — no API key, no installation, no backend.


## What it does

Paste any prompt, system instruction, or code snippet and instantly see:

- **Total tokens** estimated for your input
- **System vs prompt** token breakdown
- **Input cost** estimate based on the selected model's pricing
- **Context window usage** shown as a progress bar
- Quick stats — character count, words, lines, chars/token ratio


## Input types

Switch between **Text**, **Code**, and **Markdown** tabs — each uses a different tokenization heuristic tuned to that content type.


## Notes

- Estimates are based on Anthropic's BPE tokenization heuristics and are typically within ~5% of the real API count
- For exact counts, use the [Anthropic Token Counting API](https://docs.anthropic.com/en/docs/build-with-claude/token-counting)
- Cost shown is for input tokens only — output cost depends on response length

