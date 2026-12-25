# Suanming: the error fortune teller

English | [简体中文](README.zh-CN.md)

[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-D97757)](#install)
![Language: Chinese](https://img.shields.io/badge/language-Chinese-red)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Turn an error message into a fortune slip: **the poem is a joke, the diagnosis is not**.

*Suànmìng* (算命) means "fortune telling". This is a Claude Code skill whose instructions and output are in Chinese.

```
/suanming TypeError: Cannot read properties of undefined (reading 'map')
```

The output looks roughly like this (translated here):

```
🔮 [Fair fortune] The hills are empty, no one in sight; .map calls out into the night

Cause:      users is undefined until the API responds
Location:   src/UserList.tsx:24
Why:        on first render the state has no value yet, but .map is already called
Fix:        (the specific code change)
Verify:     (a command or action that proves the fix works)
Avoid:      just adding ?. and moving on; if the API fails, the page is silently blank
Confidence: high, the file was read
```

## Fortune levels

The level depends on how serious the error is. It is never random.

| Slip | Meaning | When |
|---|---|---|
| 上上签 | Best | A typo-level mistake, fixed in one line |
| 中吉 | Fair | Null values, wrong types, wrong arguments |
| 平签 | Neutral | Environment, version or configuration problems |
| 下签 | Bad | Concurrency, memory or logic design problems |
| 下下签 | Worst | Possible data loss, leaked secrets or a production incident. No jokes: it starts with how to limit the damage |

## Install

You need [Claude Code](https://claude.com/claude-code).

Windows (PowerShell):

```powershell
git clone https://github.com/CodingWithKim/suanming.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force suanming\skill\suanming "$HOME\.claude\skills\"
```

macOS / Linux:

```bash
git clone https://github.com/CodingWithKim/suanming.git
mkdir -p ~/.claude/skills
cp -R suanming/skill/suanming ~/.claude/skills/
```

Then start a new conversation, type `/suanming` and paste your error. With nothing after it, the skill looks at the most recent error in the conversation.

## Ground rules

- It reads the code before drawing conclusions. If it could not read the code, its confidence is medium at most.
- It does not change files until you agree.
- If the error contains a password or token, it does not repeat it, and it reminds you to replace it.

These are instructions to Claude, not limits enforced by a program. It is still best to remove secrets before pasting an error.

## Test results

Tested on 2026-12-25 with made-up data. Each example ran once, in a fresh read-only session that was not told the answer.

| Example | Slip | Correct cause | After applying its fix |
|---|---|---|---|
| Missing import (Python) | 上上签 (best) | ✅ | Fixed |
| Property read on a missing value (Node.js) | 中吉 (fair) | ✅ | Fixed |
| Dependency version mismatch (chalk 5 with `require`) | 平签 (neutral) | ✅ | Fixed |
| Race condition that oversells stock | 下签 (bad) | ✅ | Fixed |
| Migration script that destroys data | 下下签 (worst) | ✅ | Fix not applied |
| No error given | None | Asked for the error instead of inventing one | Not applicable |

The tests also confirmed that the worst slip contained no jokes and began with damage control, that a fake token in the error never appeared in the output and came with a reminder to replace it, and that no files were changed during diagnosis.

The examples are small, and the dependency one used a simplified stand-in for chalk. Errors in real projects are more complex. If a reading is wrong, please [open an issue](https://github.com/CodingWithKim/suanming/issues/new), and remove any secrets first.

## License

[MIT](LICENSE)
