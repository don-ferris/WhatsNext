# WhatsNext

*A lightweight procedural workflow engine for the command line.*

WhatsNext turns installation guides into **resumable, version-controlled, step-by-step CLI procedures**.

Rather than constantly switching between a setup guide and a terminal or SSH session, WhatsNext displays exactly what comes next:

- Variable prompts
- Instructions
- Commands to copy/paste and execute
- Verification steps
- Helpful notes

The procedure itself records your progress, making it easy to stop, commit your work to Git, and resume days, weeks, or even months later - exactly where you left off.

### One Command

```bash
wn
```
(wn is simply a convenient alias for whatsnext.)

That’s it.

WhatsNext figures out where you are in the current procedure, marks the previous step complete, and displays the next one.

No scrolling.

No searching.

Just…

“What’s next?”

---

## Why WhatsNext?

Homelab installation guides are often:

- Markdown documents
- Blog posts
- Wiki pages
- YouTube videos
- Shell scripts
- Notes copied into text files

All require constant context switching between documentation and a terminal/SSH window.

WhatsNext removes that friction.

Instead of reading a document from top to bottom, you simply execute:

```bash
wn 
```

and WhatsNext displays the next step - ready for you to copy, paste, run, and when you're ready for the following step:

```bash
wn
```

again.

No scrolling.

No alt+tab or swiping.

No searching.

No wondering where you left off.

---

## Features

- Lightweight single-file Python implementation
- Human-readable `.wn` procedure files
- Progress stored directly inside the procedure
- Procedure file doubles as both documentation and execution state
- Git-friendly workflow
- Variable prompting and substitution
- Verification steps
- Resumable procedures
- Built-in validation
- Helpful navigation commands
- Designed for homelabbers — but useful anywhere repeatable procedures are needed

---

## Philosophy

WhatsNext is **not** an automation framework.

It does not attempt to replace Ansible, Terraform, Chef, Puppet, or similar tools.

Instead, WhatsNext is a **procedural workflow engine**.

It guides the user through a proven sequence of steps while leaving execution under the user's control.

---

## Repository Contents

| File | Purpose |
|------|---------|
| Architecture.md | Overall architecture and design |
| ADR.md | Architectural Decision Record |
| Roadmap.md | Planned and possible future features |
| NOTES.md | Development notes and ideas |
| TODO.md | Tasks remaining before v1.0 |
| ProcedureAuthorGuide.md | Writing `.wn` procedures |
| whatsnext.doc | User documentation |
| examples/ | Example procedures |

---

## Current Status

🚧 **Pre-release**

WhatsNext is currently in active development.

The project is presently in **Phase 1 – Architectural Design**.

No production release is available yet.

---

## License

MIT

---

## Author

Copyright © 2026 Don Ferris