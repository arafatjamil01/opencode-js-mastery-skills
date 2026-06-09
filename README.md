# opencode-js-mastery-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Agentic development skills for [opencode](https://opencode.ai), converted from [JavaScript-Mastery-Pro/skills](https://github.com/JavaScript-Mastery-Pro/skills).

These skills work with opencode's skill system — place them in `.opencode/skills/` in your project or `~/.config/opencode/skills/` globally.

## Skills

| Skill | Description |
|-------|-------------|
| `/architect` | Think through what you are about to build like a senior engineer before writing any code |
| `/remember` | Save/restore session context so nothing is lost between sessions |
| `/review` | Verify what was built matches the plan, respects the system, and is production ready |
| `/recover` | Diagnose failure type (targeted fix, hard reset, or rethink) before responding |
| `/imprint` | Extract UI patterns from components and save to `ui-registry.md` for consistency |

## Install

### Project-level (recommended)

```bash
# Clone into your project's .opencode/skills directory
git clone https://github.com/arafatjamil01/opencode-js-mastery-skills.git /tmp/opencode-js-mastery-skills
cp -r /tmp/opencode-js-mastery-skills/skills/* your-project/.opencode/skills/
```

### Global (available to all projects)

```bash
git clone https://github.com/arafatjamil01/opencode-js-mastery-skills.git /tmp/opencode-js-mastery-skills
cp -r /tmp/opencode-js-mastery-skills/skills/* ~/.config/opencode/skills/
```

After installing, restart opencode to load the new skills.

## The Engineering Loop

```
/architect  →  Build  →  /review  →  Ship
                 ↓
/imprint  (after every UI component)
/remember  (end and start of every session)
/recover   (when something breaks)
```

## Credits

Skills originally created by [JavaScript Mastery](https://www.youtube.com/@javascriptmastery). Converted to opencode format.

## License

[MIT](LICENSE)
