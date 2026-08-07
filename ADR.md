# Architecture Decision Records (ADR)

This document records the significant architectural decisions made during the design and development of WhatsNext.
The purpose of this document is to capture not only **what** decisions were made, but also **why** they were made. Unless a significant implementation issue or unforeseen technical constraint is discovered, decisions recorded here are considered **locked** and should not be revisited during implementation.
Architectural decisions are grouped by topic to make the document easier to navigate as the project evolves.

## ADR-100: Project Philosophy

**Status:** Accepted

**Date:** 2026-08-06

### Decision

WhatsNext shall be a lightweight procedural workflow engine designed to guide a human through a proven sequence of **command-line** steps. Its primary purpose is to eliminate the constant context switching between a terminal/SSH session and procedure documentation while leaving execution of commands under the user's control.

### Rationale

Many homelab procedures require repeatedly switching between a setup guide and a terminal or SSH window. This interrupts workflow, increases cognitive load, and makes it easy to lose one's place.

WhatsNext presents one step at a time, displaying instructions, commands, verification steps, and supporting documentation directly in the terminal. The user simply copies, pastes, and executes the displayed command before requesting the next step.

WhatsNext is intentionally **not** an automation framework. It assists the user in performing a procedure rather than performing the procedure for them.

### Consequences

- Procedures remain readable as documentation.
- Procedures remain version-controlled and resumable.
- Users execute commands sequentially without constantly switching between documentation and the terminal.
- Users remain aware of every command before executing it.
- The engine remains lightweight, predictable, and easy to understand.
- WhatsNext is not intended to compete with Ansible, Terraform, Puppet, Chef, or similar automation frameworks.

### Alternatives Considered

- Fully automated execution of procedures.
- General-purpose workflow automation.
- External state files for tracking progress.

These approaches were rejected because they increase complexity and move the project away from its primary goal: reducing context switching while keeping the user in control.


---


## ADR-101: Language Simplicity

**Status:** Accepted

**Date:** 2026-08-06

### Decision

The `.wn` language shall remain intentionally small and simple.

Whenever practical, existing language constructs shall be reused rather than introducing new syntax. New constructs shall be added only when they provide clear, significant value that cannot reasonably be achieved using existing grammar.

The engine shall favor explicit syntax over implicit behavior and shall avoid heuristic or "fuzzy" interpretation of procedure files.

### Rationale

A small, explicit language is easier to:

- Learn
- Read
- Write
- Parse
- Validate
- Document
- Maintain
- Extend

Every new language construct increases the complexity of the parser, validator, documentation, examples, and authoring experience. Limiting the number of constructs helps preserve the lightweight nature of WhatsNext.

### Consequences

- Existing constructs shall be preferred over new ones.
- The parser shall be deterministic rather than heuristic.
- Unknown directives and malformed syntax shall produce validation errors.
- Language features shall be evaluated on the basis of simplicity as well as functionality.
- Convenience shall not outweigh clarity.

### Alternatives Considered

Creating a more expressive language with numerous specialized directives and syntactic shortcuts.

This approach was rejected because it increases language complexity without proportionally improving the procedure authoring experience.


---


## ADR-150: Automatic Validation

**Status:** Accepted

**Date:** 2026-08-06

### Decision

The WhatsNext engine shall automatically validate a procedure before executing any command that reads or processes a `.wn` file.

Validation is stateless and shall not modify the procedure.

### Rationale

Automatic validation guarantees that malformed procedures are detected before execution. Since parsing a `.wn` file is inexpensive, validating on every invocation eliminates the need to track validation state or rely on users to remember to validate after editing.

### Consequences

- No validation markers are stored in the procedure.
- No validation timestamps are required.
- Users cannot accidentally execute an invalid procedure.
- The `wn validate` command remains available for procedure authors and automated verification.