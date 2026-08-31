# Fundamental Design Principles

### WN-001 — Plain text

A `.wn` procedure is an ordinary UTF-8 text file.

No database, JSON/YAML document, companion state file, or proprietary file format is required.

---

### WN-002 — Reserved prefixes have exact meanings

WhatsNext identifies language constructs by their prescribed prefixes.

There is no heuristic interpretation.

If a line begins with a reserved namespace but does not conform to the syntax defined for that namespace, it is an error.

For example:

```text
@domain|What domain?
```

is not ordinary text if the variable declaration syntax requires `@@domain...`.

---

### WN-003 — Unknown constructs are errors

An author must not be able to accidentally create a construct that WhatsNext silently ignores because of a typo.

A line beginning with a reserved namespace character belongs to that namespace and must either conform to a valid construct or produce a validation error.

---

### WN-004 — Human-readable state

Runtime state is stored within the `.wn` file itself.

No mandatory `.state` companion file exists.

WhatsNext reserves the `<<...>>` namespace for runtime metadata and state, except for explicitly defined runtime-flow constructs such as `<<if ...>>`.

---

### WN-005 — WhatsNext does not execute ordinary procedure commands

WhatsNext presents commands and instructions.

The user executes them.

For example:

```text
[] 3.2 Run: docker compose up -d
```

causes WhatsNext to present:

```text
3.2. Run: docker compose up -d
```

The command is not executed by WhatsNext.

WhatsNext may perform its own dependency detection and dependency-installation operations before the procedure begins, but those operations are not ordinary procedure actions and do not cause WhatsNext to execute the author's `Run:` commands.

---

### WN-006 — The language is forward-extensible

WhatsNext reserves namespaces rather than individual currently-known constructs wherever practical.

This permits future language features without making previously-valid ordinary text ambiguous.

---