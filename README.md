# Keep your context clean

One prompt that moves Claude Code's file reading onto Haiku, in its own context
window, so the files never enter your main conversation.

Measured on a 107,000-token test codebase, same question and same correct
answer both times:

| | Without | With |
|---|---|---|
| Opus cache-write tokens | 204,100 | 22,700 |
| Session cost | $2.34 | $0.31 |

Static single page, no build step.
