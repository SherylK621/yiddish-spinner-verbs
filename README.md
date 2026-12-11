# Yiddish spinner verbs

40 Yiddish-flavored spinner verbs for Claude Code, for the words that show while Claude is working. Kvetching, Schlepping the data, Wearing a farbissene punim, and more.

## How to use

Claude Code reads a `spinnerVerbs` setting from `~/.claude/settings.json` (added in v2.1.23).

1. Open `~/.claude/settings.json`.
2. Merge the `spinnerVerbs` block from [`spinner-verbs.json`](spinner-verbs.json) into it. If the file already has other settings, add the block alongside them rather than overwriting the file.
3. Changes apply on the next turn, with no restart.

The file uses `"mode": "replace"`, so you see only these verbs. Change it to `"append"` to mix them in with the defaults.

## Notes

- This is documented for the Claude Code terminal. Other surfaces may ignore the setting.
- Spellings follow common English transliterations of Yiddish, and there are several valid ones.
