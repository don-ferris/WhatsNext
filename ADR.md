# Architecture Decision Records (ADR)

This document records the significant architectural decisions made during the design and development of WhatsNext.
The purpose of this document is to capture not only **what** decisions were made, but also **why** they were made. Unless a significant implementation issue or unforeseen technical constraint is discovered, decisions recorded here are considered **locked** and should not be revisited during implementation.
Architectural decisions are grouped by topic to make the document easier to navigate as the project evolves.

---

## ADR Ranges

100–109
Project Philosophy

110–119
File Format & Grammar

120–129
Variables

130–139
Procedure Structure

140–149
Parser

150–159
Engine Behavior

160–169
Navigation

170–179
Validation

180–189
User Interface

190–199
Debugging / Diagnostics

---

## ADR-100: Project Philosophy

**Status:** Accepted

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


## ADR-102: Language Design Principles

**Status:** Accepted

### Decision

The `.wn` language shall be designed according to the following principles:

1. **Simple** – The language shall contain the fewest constructs necessary to express procedural workflows.

2. **Explicit** – Language constructs shall be explicit rather than inferred. The engine shall never guess the author's intent.

3. **Deterministic** – A valid `.wn` procedure shall always be parsed and interpreted the same way.

4. **Human-readable** – Procedures shall be easy to read and understand without requiring knowledge of the engine's implementation.

5. **Git-friendly** – The language shall naturally support version control by producing meaningful, human-readable changes.

6. **Self-documenting** – A `.wn` procedure should serve as both its own documentation and its record of execution, minimizing the need for duplicate artifacts.

### Rationale

These principles establish the foundation upon which the `.wn` language is designed.

Every proposed language feature shall be evaluated against these principles before being accepted into the language. Features that increase complexity without providing significant value should be simplified, deferred to the roadmap, or rejected.

The goal is not to create the most expressive language possible, but rather the simplest language capable of expressing reliable, repeatable command-line procedures.

### Consequences

- New language constructs shall be introduced only when existing constructs cannot reasonably express the desired behavior.
- The parser shall favor explicit syntax over inferred meaning.
- The engine shall behave predictably and consistently.
- Procedures shall remain readable by humans first and machines second.
- Version control shall be considered when designing every language construct.
- Simplicity shall take precedence over convenience whenever practical.

### Alternatives Considered

Creating a richer language with numerous specialized directives and syntactic shortcuts.

This approach was rejected because it increases complexity for both procedure authors and the engine while providing comparatively little benefit.


---


## ADR-103: Canonical Language Specimen

**Status:** Accepted

### Decision

The repository shall contain a single canonical `.wn` procedure named `examples/LanguageSpecimen.wn`.

This specimen shall demonstrate every language construct supported by the current version of the `.wn` language.

Whenever a language-related ADR is accepted or amended, `LanguageSpecimen.wn` shall be reviewed and updated as necessary to remain consistent with the language specification.

### Rationale

The language specification defines the grammar.

The language specimen demonstrates the grammar.

Maintaining a single canonical specimen provides:

- A reference implementation for procedure authors.
- A regression test for parser development.
- A practical example of recommended style.
- A convenient way to verify that new language features integrate cleanly with existing ones.

### Consequences

- There is exactly one canonical language specimen.
- The specimen evolves alongside the language.
- Documentation and examples should reference the specimen rather than duplicating it.

### Alternatives Considered

Maintaining multiple independent example procedures.

This approach was rejected because examples tend to diverge over time, making it difficult to determine which reflects the current language specification.


---


## ADR-110: File Organization

**Status:** Accepted

### Decision

A `.wn` file shall be organized into the following sections, in order:

1. Metadata
2. Variables (optional)
3. Procedure Body
4. Completion Marker
5. Optional Congratulations Section

Each section has a distinct purpose and shall appear only in the location defined by the language grammar.

### Rationale

A consistent file organization makes procedures easier to read, write, validate, and parse.

By defining a single canonical layout, both procedure authors and the WhatsNext engine always know where information belongs. This minimizes ambiguity and simplifies validation.

The engine shall validate the organization of a procedure before allowing it to be processed.

### Consequences

- Every `.wn` procedure has a predictable layout.
- Metadata always appears first.
- Variable definitions always appear immediately after the metadata section.
- The procedure body contains the workflow presented to the user.
- The Completion Marker is always the final procedure step.
- If present, the Congratulations Section always follows the Completion Marker.
- Files that violate this organization shall fail validation.

### Alternatives Considered

Allowing sections to appear in arbitrary order.

This approach was rejected because it complicates parsing, increases the likelihood of authoring mistakes, and reduces readability.

### Reference

See `examples/LanguageSpecimen.wn` for the canonical example of a `.wn` procedure demonstrating the language defined by these ADRs.

`LanguageSpecimen.wn` evolves alongside the language specification and shall be kept consistent with all accepted language-related ADRs.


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