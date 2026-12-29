# agent-skills

Five skills from my own setup for building software with coding agents. Each one is a folder with a `SKILL.md`; copy it into `.claude/skills/` in your repo.

| Skill | What it does |
|---|---|
| [owner-request](skills/owner-request/SKILL.md) | Takes a request from message to proven result. It records the ask as a GitHub issue with "done when" lines, and the script refuses to close the issue while a line has no evidence. |
| [correct](skills/correct/SKILL.md) | Turns a mistake agents keep repeating into a check that fails, and proves the check on the mistake that caused it. Adapted from pstack, see [NOTICE](NOTICE). |
| [market-gaps](skills/market-gaps/SKILL.md) | Decides whether a market is worth building for. Collects public complaints and paid work, then scores them against marks set in advance. |
| [prototype](skills/prototype/SKILL.md) | Makes a new screen clickable from the app's real components, on made-up data, before anything is wired. |
| [peer-survey](skills/peer-survey/SKILL.md) | Looks at how 3 to 5 products solved the same problem before inventing an answer. |

Two of them come with a script and tests:

```sh
(cd skills/owner-request/scripts && python3 -m unittest test_requests)
(cd skills/market-gaps/scripts && python3 -m unittest test_market)
```

`owner-request` needs the `gh` CLI, signed in.
