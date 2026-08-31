# WhatsNext Language Specification

**Version:** 0.1-draft  
**Status:** Design Workshop — Runtime Language Frozen Through Section 6

---

## 1. Overview

WhatsNext (`wn`) is a plain-text, stateful runbook language designed primarily for homelab and self-hosting procedures.

A `.wn` file serves simultaneously as:

1. Human-readable documentation
2. A machine-interpretable procedure
3. A persistent record of procedure progress
4. A place for user annotations and runtime state

A `.wn` file is ordinary UTF-8 text and must remain useful when opened with conventional text tools such as:

- `cat`
- `less`
- `nano`
- `vim`
- `emacs`
- VS Code
- other plain-text editors

The whole point of WhatsNext is to allow users to execute a sequence of command-line commands without needing to toggle back and forth between a terminal/SSH window and a second window where the complete procedure is displayed.

WhatsNext does **not** execute ordinary procedure commands. It presents instructions to the user, who executes commands independently.

WhatsNext is therefore a **runbook interpreter**, not an installer or command-execution engine.

---

# 2. Fundamental Design Principles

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

# 3. Lexical Rules and Reserved Namespaces

## 3.1 Reserved first characters

The following characters are reserved when they appear as the **first character of a logical line**:

```text
#
@
$
[
{
!
<
>
^
```

A line beginning with any other character is ordinary procedure text unless it is part of a multiline construct already in progress.

Blank lines are ordinary displayed text.

---

## 3.2 Reserved namespace principle

Reserved namespaces are interpreted according to their prescribed syntax.

For example:

```text
@domain
```

is not ordinary text.

It belongs to the `@` namespace and must either be a valid `@` construct or produce a validation error.

Likewise:

```text
[something
```

belongs to the `[` namespace and cannot silently become ordinary prose.

The same principle applies to all reserved namespace characters.

---

## 3.3 Current reserved namespaces

| Prefix | Meaning |
|---|---|
| `##` | Author comment |
| `#~` | User annotation |
| `@@` | Ordinary user variable |
| `@!` | Sensitive user variable |
| `@%` | Derived/assigned variable |
| `$$` | Ordinary variable reference |
| `$!` | Sensitive variable reference |
| `[[` | Milestone |
| `[]` | Pending action |
| `[x]` | Completed/acknowledged action |
| `^^` | Multiple-choice prompt |
| `^` | Choice or yes/no choice |
| `>>` | Unconditional jump |
| `{{` | Procedure header |
| `!!` | Important user-facing text |
| `<<if ...>>` | Conditional branch |
| `<<...>>` | Runtime metadata/state |

The complete semantics of each construct are defined in later sections.

---

# 4. Comments and User Annotations

## 4.1 Author comments

Author comments begin with:

```text
##
```

Example:

```text
## This explains something to the procedure author.
```

Author comments are ignored by the procedure engine.

They remain visible when the `.wn` file is opened directly.

Therefore, comments may also provide useful context to users who inspect the underlying procedure.

---

## 4.2 User annotations

User annotations begin with:

```text
#~
```

A user annotation is a single physical line.

The canonical persisted form is:

```text
#~ 2026-08-24 13:32 [2.1.4] - Docker reported that port 8080 was already in use. I changed the mapping to 8081.
```

### Semantics

- `#~` identifies a user annotation.
- The timestamp is generated by WhatsNext.
- The step identifier records the action at the cursor when the annotation was created.
- The annotation text is everything following the annotation's timestamp and step information.
- Annotations are persistent.
- Annotations are not procedure actions.
- Annotations do not affect procedure flow.
- Annotations are intended primarily for the user, but may also provide valuable feedback to the procedure author.
- Authors normally do not create annotations manually.
- `wn note` is the normal mechanism for creating annotations.
- `wn shownotes` displays annotations without requiring the user to open the `.wn` file.

---

## 4.3 `wn note`

The user can add an annotation in either of two ways:

```text
wn note [annotation text]
```

or:

```text
wn note
```

If annotation text follows `wn note`, WhatsNext uses that text as the annotation.

If the user runs `wn note` with no annotation text, WhatsNext prompts the user to enter the annotation text. The first Enter terminates the annotation.

In either case, the resulting annotation is written to the `.wn` file using the self-describing `#~` annotation format and is associated with the current step.

WhatsNext then writes the annotation to the `.wn` file and displays a confirmation similar to:

```text
Annotation added for step 2.1.4:
Docker reported that port 8080 was already in use. I changed the mapping to 8081.
```

The user is not required to learn a special multiline note syntax.

---

## 4.4 Automatic annotation display

Whenever WhatsNext presents an action at the current cursor position, it checks for user annotations associated with that step.

If annotations exist, WhatsNext displays them before presenting the action.

For example:

```text
Annotation found for step 2.1.4:

[2026-08-24 13:32]
Docker reported that port 8080 was already in use. I changed the mapping to 8081.

2.1.4. Run: docker compose ps
```

This applies regardless of how the cursor arrived at the step, including normal linear progression or a branch destination.

---

# 5. Procedure Header and Important Text

## 5.1 Procedure header

The `{{...}}` namespace defines procedure header text.

A header is intended to communicate important information before the user begins a procedure.

Typical header information includes:

- What the procedure installs or configures
- Prerequisites
- Supported operating systems
- Supported architectures
- Assumptions
- Required software
- Milestone overview
- Approximate number of steps
- Estimated completion time
- Author information
- Version information
- Support information
- Warnings or limitations

The header is displayed when a procedure is initially invoked by filename and when the user requests:

```text
wn info
```

The header syntax permits flexible multiline formatting.

---

## 5.2 Important user-facing text

Important text begins with:

```text
!!
```

Example:

```text
!! IMPORTANT: Do not proceed until all three containers show "Up".
```

The `!!` prefix is machine syntax and is not displayed as part of the rendered text.

WhatsNext renders important text prominently.

Multiple consecutive `!!` lines form a logical important-text block.

Example:

```text
!! IMPORTANT!
!!
!! Do not proceed until all three containers show "Up".
!!
!! If something looks different, stop here and investigate.
```

The author is not required to provide a closing delimiter.

The important-text block ends when the sequence of `!!` lines ends.

---

# 6. Variables and Substitution

WhatsNext provides three variable declaration forms and two variable reference forms.

## 6.1 Ordinary user variables

An ordinary user variable is declared with:

```text
@@name|prompt|default
```

Example:

```text
@@domain|What domain will you use for Nextcloud?|example.com
```

The first field after `@@name` is the prompt displayed to the user.

The optional third field is the default value.

A blank default is permitted:

```text
@@username|What is your username?|
```

When the variable is collected, its value is persisted within the `.wn` file for subsequent runs.

---

## 6.2 Sensitive user variables

A sensitive user variable is declared with:

```text
@!name|prompt|default
```

Example:

```text
@!password|What is the administrator password?|
```

A sensitive variable has the same basic prompting semantics as an ordinary variable, but its value is explicitly designated **sensitive**.

The sensitive designation is a semantic promise, not merely a visual convention.

WhatsNext must treat sensitive values differently from ordinary values wherever runtime behavior requires differentiated handling.

In particular, sensitive values must not be casually exposed through user-facing status, diagnostics, generated-value summaries, or other informational output.

The exact persistence and runtime protections for sensitive values are part of the runtime specification.

---

## 6.3 Derived/assigned variables

A derived variable is declared with:

```text
@%name=value
```

The value may contain literal text and references to other variables.

Example:

```text
@@gh_username|What is your GitHub username?|
@@gh_repo_name|What is the repository name?|whatsnext

@%gh_repo_url=https://github.com/$$gh_username/$$gh_repo_name
```

A derived variable does not prompt the user.

It is calculated or assigned from its expression.

Derived variables are evaluated after all user variables have been collected.

User-variable declarations that occur after derived-variable declarations are therefore errors.

---

## 6.4 Variable references

Ordinary variables are referenced using:

```text
$$name
```

Sensitive variables are referenced using:

```text
$!name
```

Examples:

```text
$$domain
$!password
$$gh_repo_url
```

A derived variable is referenced using the ordinary variable-reference form:

```text
$$gh_repo_url
```

The distinction between `@%` and `$$` is intentional:

- `@%` identifies a derived/assigned variable declaration.
- `$$` identifies a reference to its resulting value.

A derived variable is simply a variable whose value includes or is derived from references to other variables. No additional special category of expression language is implied.

---

## 6.5 Variable naming

Variable names must be unambiguous and must conform to the WhatsNext variable-name grammar.

Variable names must not collide with reserved syntax.

The exact character-level variable-name grammar will be specified as part of the formal lexical grammar.

---

## 6.6 Variable dependencies

Derived variables may reference variables defined elsewhere in the procedure.

For example:

```text
@@domain|What domain will you use?|example.com
@@subdomain|What subdomain will you use?|cloud
@%fqdn=$$subdomain.$$domain
```

The resulting value of `fqdn` is:

```text
cloud.example.com
```

Circular dependencies are invalid.

For example:

```text
@%a=$$b
@%b=$$a
```

must produce a validation error.

---

## 6.7 Variable persistence

User-provided variable values are persisted within the `.wn` file.

On subsequent runs, persisted values are used automatically rather than prompting the user again.

`wn reset` provides explicit options for clearing persisted variable values.

Derived variables do not require independent persistence semantics; they can be recalculated from their source values.

---

## 6.8 Generated prompt values

While responding to a WhatsNext variable prompt, the user may invoke certain built-in value generators without leaving the WhatsNext session.

### `genpass [length]`

Generate a random password.

If `length` is omitted, the default length is 16 characters.

Generated passwords contain at least one:

- uppercase letter
- lowercase letter
- digit
- special character

The generated password is displayed to the user.

The user may press Enter to accept it or clear it and invoke `genpass` again to generate a different value.

### `genport`

Generate a random four-digit port number not currently detected as locally in use.

The availability check considers both TCP and UDP ports.

The generated port is displayed to the user.

The user may press Enter to accept it or clear it and invoke `genport` again to generate a different value.

### Generated-value acceptance

Generated values are presented to the user for acceptance or replacement.

Only an accepted generated value becomes the variable's assigned value.

WhatsNext may track accepted generated values for presentation at procedure completion.

Ordinary generated values, such as accepted port numbers, may be persisted as ordinary variable values.

Sensitive generated values must not be redisplayed or persisted without explicit user consent.

At procedure completion, WhatsNext should ask whether sensitive generated values should be stored before offering to display them for documentation purposes.

---

# 7. Milestones

A milestone is declared using:

```text
[[ milestone text ]]
```

Example:

```text
[[ CONFIRM DEPENDENCIES AND PREREQUISITES ]]
```

Milestones group procedure actions into logical phases.

Milestone numbering is derived from their order within the procedure.

User-facing displays should identify both the current milestone number and total number of milestones where practical.

For example:

```text
Milestone 2 of 5
CONFIGURATION
```

Authors should generally use descriptive milestone names.

Milestone 1 may be reserved for WhatsNext's dependency-checking process where required by the Dependencies Engine specification.

---

# 8. Actions and Procedure Flow

## 8.1 Pending actions

A pending action begins with:

```text
[]
```

followed by a step identifier and the action text.

Example:

```text
[] 3.2 Run: docker compose up -d
```

The `[]` prefix is machine syntax and is **not displayed** to the user.

The step identifier **is displayed**.

The user sees:

```text
3.2. Run: docker compose up -d
```

---

## 8.2 Completed/acknowledged actions

A completed action begins with:

```text
[x]
```

Example:

```text
[x] 3.2 Run: docker compose up -d
```

`[x]` means that WhatsNext has advanced past the action.

It does **not** mean that WhatsNext knows the command succeeded.

WhatsNext does not execute ordinary procedure commands and therefore cannot independently verify their success.

The user is responsible for carrying out the action and deciding whether it is appropriate to advance.

---

## 8.3 The implicit cursor

WhatsNext does not require an explicit cursor marker.

The cursor is always:

> **The first action whose state is `[]`.**

For example:

```text
[x] 1.1 ...
[x] 1.2 ...
[x] 1.3 ...
[] 1.4 ...
[] 1.5 ...
```

The cursor is at:

```text
1.4
```

This keeps procedure state entirely visible in the ordinary text file.

---

## 8.4 `wn`

With no additional arguments:

```text
wn
```

means:

> **Acknowledge the current action and advance the procedure according to the next applicable procedure-flow construct.**

For a linear procedure:

```text
[x] 3.1 ...
[] 3.2 ...
```

running `wn` results in:

```text
[x] 3.1 ...
[x] 3.2 ...
```

with the next incomplete action becoming the new cursor.

The next applicable action is normally the next pending action, unless procedure branching or jumping determines another destination.

---

## 8.5 Action-associated prose

All ordinary text following an action belongs to that action until the next action is encountered.

Example:

```text
[] 1.2.3 Run: docker compose up -d

This starts the Nextcloud containers.
Wait for the command to return successfully.

You should see three containers.

    - Container A
    - Container B
    - Container C

[] 1.2.4 Run: docker compose ps
```

Everything between `1.2.3` and `1.2.4` is explanatory material associated with action `1.2.3`.

Line breaks, indentation, blank lines, bullets, and other ordinary formatting are preserved.

The `[]` / `[x]` prefix is machine syntax; the step identifier and action/prose are user-facing.

---

## 8.6 `Run:` and ordinary procedure commands

Procedure commands that are intended to be analyzed by the Dependencies Engine must be introduced with:

```text
Run:
```

Example:

```text
[] 4.3 Run: docker compose up -d
```

`Run:` is not itself a command.

It identifies the following text as a command the user is expected to execute independently.

WhatsNext does not execute the command as part of ordinary procedure progression.

The Dependencies Engine may parse commands introduced by `Run:` for host-side command dependencies according to the Dependencies Engine specification.

Other human-readable action text remains ordinary prose.

For example:

```text
[] 4.4 Open: https://example.com
[] 4.5 Visit: http://localhost:8080
[] 4.6 Enter: administrator
[] 4.7 Verify that the service is responding
```

---

# 9. Step Identifiers

A step identifier consists of one or more non-negative integers separated by single periods, with no trailing period.

The step identifier must end with a number.

Examples:

```text
1
2
2.1
2.2
2.3
3
3.1
3.1.1
3.1.2
3.2
4
```

Each numeric component must be a non-negative integer.

Therefore:

```text
1.
1..2
.1
3.2.
```

are invalid step identifiers.

Step identifiers must occur in sequential order according to the procedure's numbering structure.

Syntactic validity and sequential consistency are separate validation concerns.

For example:

```text
1.1
1.2
1.4
```

may be syntactically valid identifiers but represent an inconsistent sequence because `1.3` is absent.

The exact rules for sequence validation belong to the validation specification.

---

# 10. Multiple-Choice Branching

WhatsNext supports branching through multiple-choice prompts.

## 10.1 Choice prompt

A multiple-choice prompt begins with:

```text
^^
```

Example:

```text
^^ Which installation method are you using?
```

The prompt is followed by one or more choice lines.

---

## 10.2 Choice syntax

A choice is written:

```text
^selector|choice text|destination
```

Example:

```text
^^ Which installation method are you using?

^1|Docker|3.2.5
^2|Podman|4.1.2
^3|Native installation|5.3
```

The `^` prefix is machine syntax and is not displayed.

The `|` characters separate:

1. Selector
2. Choice text
3. Destination step

WhatsNext automatically renders the selector followed by `)` and a space.

The author does **not** write the `)`.

The user therefore sees:

```text
Which installation method are you using?

1) Docker
2) Podman
3) Native installation
```

---

## 10.3 Alphabetic selectors

Alphabetic selectors are permitted.

Example:

```text
^^ Which installation method are you using?

^A|Docker|3.2.5
^B|Podman|4.1.2
^C|Native installation|5.3
```

renders as:

```text
A) Docker
B) Podman
C) Native installation
```

Alphabetic selector matching is case-insensitive.

WhatsNext displays the selector using the capitalization supplied by the author.

For example:

```text
^a|Docker|3.2.5
^b|Podman|4.1.2
```

may be displayed as:

```text
a) Docker
b) Podman
```

while accepting either uppercase or lowercase user input.

---

## 10.4 Duplicate selectors

Selectors must be unique within a choice group.

This is invalid:

```text
^^ Choose a platform.

^A|Linux|3.1
^A|FreeBSD|4.1
```

because the selector `A` is duplicated.

Alphabetic selector uniqueness is case-insensitive.

For example:

```text
^A|Linux|3.1
^a|FreeBSD|4.1
```

is also invalid.

Duplicate selectors are a validation error.

---

## 10.5 Choice destinations

The destination field identifies the action step to which WhatsNext should jump if the choice is selected.

Example:

```text
^1|Use Docker|3.2.5
^2|Use Podman|4.1.2
```

A destination may be any valid action step.

It is not required to be:

- the next action
- a later action
- in the same milestone
- numerically greater than the current step

Backward jumps are therefore syntactically permitted.

Whether a particular backward jump should produce a validation warning is a separate semantic or quality decision.

---

## 10.6 Branching and skipped actions

When a choice causes WhatsNext to jump to a later action, any intervening incomplete actions that are skipped by the branch are automatically marked completed.

For example:

```text
[] 3.1 ...
[] 3.2 ...
[] 3.3 ...
[] 3.4 ...
[] 4.1 ...
```

If the user branches directly to `4.1`, the resulting state is:

```text
[x] 3.1 ...
[x] 3.2 ...
[x] 3.3 ...
[x] 3.4 ...
[] 4.1 ...
```

This means WhatsNext has advanced past those actions because the selected branch made them inapplicable.

`[x]` continues to mean that WhatsNext has advanced past an action; it does not imply that WhatsNext verified successful execution.

---

## 10.7 Yes/no prompts

Three special selectors are reserved:

```text
Yn
yN
yn
```

These represent yes/no prompts.

A yes/no prompt is written:

```text
^Yn|prompt text|destination if yes|destination if no
```

The same four-field structure applies to all three forms.

### `Yn`

```text
^Yn|Is Docker already installed?|4.2|5.1
```

renders:

```text
Is Docker already installed? [Yes/no]
```

`Yes` is the default.

Pressing Enter selects Yes.

The Yes destination is selected when the user answers Yes.

The No destination is selected when the user answers No.

---

### `yN`

```text
^yN|Use the existing configuration?|5.1|6.1
```

renders:

```text
Use the existing configuration? [yes/No]
```

`No` is the default.

Pressing Enter selects No.

---

### `yn`

```text
^yn|Continue anyway?|6.1|7.1
```

renders:

```text
Continue anyway? [yes/no]
```

There is no default.

The user must explicitly select Yes or No.

Yes/no input is case-insensitive.

For example, all of the following represent Yes:

```text
Y
y
YES
Yes
yes
```

and all of the following represent No:

```text
N
n
NO
No
no
```

---

# 11. Unconditional Jumps

An unconditional jump uses:

```text
>>destination
```

For example:

```text
>>3.4.1
```

means:

> Continue procedure execution at action `3.4.1`.

The destination must be a valid action step identifier.

An unconditional jump may appear after an action and its associated prose to direct procedure flow to another action.

For example:

```text
[] 3.4.0 Run: docker compose up -d

This starts the core stack.

>>5.1
```

After the user acknowledges action `3.4.0`, WhatsNext processes the jump and continues at action `5.1`.

If the jump moves forward, actions skipped by the jump are automatically marked `[x]`.

If the destination is earlier in the procedure, the destination is made the current cursor according to the applicable runtime-state rules.

Unconditional jumps provide explicit author-controlled flow without requiring every branch to be expressed as a multiple-choice selection.

---

# 12. Conditional Branching

Conditional branching uses the `<<if ...>>` construct.

The general form is:

```text
<<if condition>>true destination|false destination
```

For example:

```text
<<if $$install_adguard=true>>3.1.2|4.0
```

means:

> If `$$install_adguard` equals `true`, continue at action `3.1.2`; otherwise, continue at action `4.0`.

The `|` separates the true and false destinations.

The `<<if ...>>` construct therefore provides both conditional and `else` behavior without requiring a separate `else` construct.

A conditional branch has the form:

```text
<<if condition>>destination-if-true|destination-if-false
```

Both destinations must be valid action steps.

The exact expression grammar supported within `condition` will be defined by the formal grammar and validation specification.

For the current v0.1 design, equality comparisons between variable values are explicitly supported.

Example:

```text
<<if $$install_adguard=true>>5.1|6.1
```

A conditional branch may appear after an action and its associated prose.

For example:

```text
[] 4.5 Confirm the selected installation components.

<<if $$install_adguard=true>>5.1|6.1
```

After the user acknowledges the action, WhatsNext evaluates the condition and jumps to the applicable destination.

As with other branches, forward-skipped actions are marked `[x]` because WhatsNext has advanced past them.

---

## 12.1 Conditional branching example

A procedure may use a variable to control optional sections:

```text
@@install_adguard|Install AdGuard Home?|yes

[] 4.1 Install the core stack.

Run: docker compose up -d

<<if $$install_adguard=yes>>5.1|6.1

[[ OPTIONAL ADGUARD HOME ]]

[] 5.1 Install AdGuard Home.

Run: docker compose up -d adguard

>>6.1

[[ CONTINUE CONFIGURATION ]]

[] 6.1 Continue with the common configuration.
```

If the user selected `yes`, WhatsNext proceeds to `5.1`, then the unconditional jump moves the procedure to `6.1`.

If the user selected any value other than the condition's expected `yes` value, WhatsNext proceeds directly to `6.1`.

This permits an author to create optional sections without requiring a separate general-purpose `if/else if/else` language structure.

---

# 13. Ordinary Procedure Text

A line is ordinary procedure text when its first character does not belong to a reserved namespace and it is not otherwise part of a structured construct.

Examples:

```text
This is ordinary explanatory text.

Run the following command in another terminal.

NOTE: This may take several minutes.

Visit https://example.com for additional information.
```

Ordinary text is displayed to the user.

Blank lines are also preserved and displayed.

Because reserved namespaces are defined by their first character, an author who needs to display text beginning with a reserved character must use the WhatsNext escape mechanism.

The escape grammar is defined separately.

---

# 14. Runtime State and Metadata

The `<<...>>` namespace is reserved for WhatsNext-maintained runtime state and metadata, except for explicitly defined language constructs such as:

```text
<<if ...>>
```

Examples of information that may eventually be represented in the runtime-state namespace include:

- timestamps
- persisted runtime information
- execution/progression history
- variable persistence metadata
- skipped-step information
- procedure metadata
- procedure-scoped runtime settings

No arbitrary `<<...>>` runtime markers are valid merely because the namespace is reserved.

Authors must not assume that arbitrary runtime markers are legal.

The runtime-marker grammar and semantics will be defined in a subsequent specification phase.

---

# 15. Reset Semantics

The `wn reset` command resets procedure runtime state.

The user is offered three levels:

```text
Reset this procedure?

A) Reset completed steps
B) Reset completed steps and variables
C) Reset completed steps, variables, and user annotations

Select A, B, or C [A]:
```

## A — Reset completed steps

- All `[x]` actions become `[]`.
- Persisted user-variable values are retained.
- User annotations are retained.

Because the cursor is defined as the first incomplete action, resetting the actions automatically establishes the cursor at the first action.

---

## B — Reset completed steps and variables

- All `[x]` actions become `[]`.
- Persisted user-variable values are removed.
- User annotations are retained.

The next procedure run will therefore prompt for required user variables again.

Derived variables are recalculated from their source variables and do not require independent reset semantics.

---

## C — Reset completed steps, variables, and annotations

- All `[x]` actions become `[]`.
- Persisted user-variable values are removed.
- All user annotations are removed.

Because this permanently removes user-generated history, selecting C requires an explicit secondary confirmation.

For example:

```text
WARNING: This will permanently remove 12 user annotations.
Continue? [y/N]
```

Only an explicit affirmative response proceeds.

---

# 16. Validation Principles

Validation is distinct from executing or testing ordinary procedure commands.

WhatsNext must not attempt to determine whether an arbitrary shell command actually works.

For example:

```text
[] 4.3 Run: docker compose up -d
```

may be syntactically and structurally valid even if the command itself is incorrect.

Validation may identify suspicious or potentially dangerous commands as quality concerns, but it does not execute them.

The Dependencies Engine may independently inspect host-side command availability and may perform separately approved dependency-installation operations. That behavior is distinct from executing ordinary procedure actions.

Validation operates at two language-quality levels.

## 16.1 Normal validation

```text
wn validate procedure.wn
```

Determines whether the procedure is a legal and structurally coherent WhatsNext procedure.

Examples include:

- malformed constructs
- invalid variable names
- duplicate variables
- undefined variables
- invalid step identifiers
- inconsistent step numbering
- invalid milestones
- malformed important-text blocks
- malformed choice groups
- invalid choice destinations
- invalid jump destinations
- invalid conditional-branch destinations
- duplicate choice selectors
- malformed yes/no prompts
- circular derived-variable dependencies
- invalid runtime markers
- impossible or inconsistent procedure state

---

## 16.2 Strict validation / lint

```text
wn validate --strict procedure.wn
```

Identifies quality concerns that do not necessarily make a procedure invalid.

Examples include:

- missing author information
- missing version information
- missing support information
- missing assumptions
- weak milestone structure
- suspicious commands
- potentially destructive commands without adequate warning
- insufficient verification instructions
- suspiciously terse actions
- questionable branching structures
- other authoring-quality concerns

A lint finding is not necessarily a language error.

---

# 17. Authoring Tools and Language Independence

`wn new` and `wn author` are tools for creating valid `.wn` files.

They do not define a separate authoring language.

The same WhatsNext language is used whether a procedure is:

- written manually
- generated by `wn new`
- created interactively with `wn author`
- generated by an AI assistant
- edited in a text editor

The intended architecture is:

```text
                  WhatsNext Language
                         |
          +--------------+--------------+
          |              |              |
       wn new        wn author      wn validate
          |              |              |
          +--------------+--------------+
                         |
                       .wn
                         |
                         v
                        wn
```

---

# 18. AI-Assisted Authoring

WhatsNext procedures are expected to be frequently created initially by AI assistants and subsequently tested, corrected, and refined by human authors.

The language therefore prioritizes:

- unambiguous syntax
- predictable parsing
- explicit semantics
- machine-readable structure
- human readability
- easy validation
- minimal special cases

The canonical `template.wn` should demonstrate every supported construct and include clear author-facing explanations.

The template should be designed to be understandable both by human authors and by AI assistants generating `.wn` procedures.

A well-designed template should make the intended WhatsNext idioms obvious enough that an AI can reliably produce valid procedures with minimal human correction.

---

# 19. Current Reserved-Prefix Summary

| Prefix | Construct | Runtime/User-visible? |
|---|---|---|
| `##` | Author comment | No |
| `#~` | User annotation | Via `wn`, `wn shownotes`, or direct file inspection |
| `@@` | Ordinary user variable | Prompt/value |
| `@!` | Sensitive user variable | Prompt/value, with sensitive handling |
| `@%` | Derived/assigned variable | Value |
| `$$` | Ordinary variable reference | Substituted value |
| `$!` | Sensitive variable reference | Substituted sensitive value |
| `{{` | Procedure header | Yes |
| `!!` | Important text | Yes, prominently |
| `[[` | Milestone | Yes |
| `[]` | Pending action | Prefix hidden; step/action displayed |
| `[x]` | Acknowledged action | Prefix hidden; step/action displayed |
| `^^` | Multiple-choice prompt | Prefix hidden |
| `^` | Choice | Prefix hidden; selector rendered as `selector)` |
| `^Yn` | Yes/no prompt, Yes default | Prompt displayed as `[Yes/no]` |
| `^yN` | Yes/no prompt, No default | Prompt displayed as `[yes/No]` |
| `^yn` | Yes/no prompt, no default | Prompt displayed as `[yes/no]` |
| `>>` | Unconditional jump | Not directly user-facing |
| `<<if ...>>` | Conditional branch | Not directly user-facing |
| `<<` | Runtime metadata/state namespace | Runtime-defined |

---

# 20. Procedure-Flow Summary

WhatsNext procedure flow may be controlled by:

1. Normal sequential action progression
2. Multiple-choice branching
3. Yes/no branching
4. Unconditional jumps
5. Conditional branches

The primary flow constructs are:

```text
^^ Prompt text
^A|Choice text|destination
^B|Choice text|destination
```

```text
^Yn|Prompt text|yes destination|no destination
```

```text
^yN|Prompt text|yes destination|no destination
```

```text
^yn|Prompt text|yes destination|no destination
```

```text
>>destination
```

and:

```text
<<if condition>>true destination|false destination
```

For example:

```text
^^ Which installation should be performed?

^A|Install the core stack|4.1
^B|Install the core stack plus AdGuard Home|5.1
^C|Install the core stack plus SearXNG|6.1
^D|Install the complete stack|7.1
```

The author writes only the selector itself.

WhatsNext displays:

```text
Which installation should be performed?

A) Install the core stack
B) Install the core stack plus AdGuard Home
C) Install the core stack plus SearXNG
D) Install the complete stack
```

Optional procedure sections may then use conditional and unconditional jumps to prevent unwanted sections from being executed.

For example:

```text
<<if $$install_adguard=true>>5.1|6.1
```

and:

```text
>>6.1
```

This provides explicit, readable procedure flow without requiring a larger general-purpose programming language.

---

# 21. Design Status

The following areas are considered **design-complete for the current v0.1 runtime-language phase**:

- Reserved namespaces
- Comments
- User annotations
- Procedure headers
- Important text
- Ordinary variables
- Sensitive variables
- Derived variables
- Variable substitution
- Variable persistence concept
- Generated prompt values
- `genpass`
- `genport`
- Milestones
- Actions
- Action-associated prose
- Required `Run:` command convention
- Implicit cursor
- Action acknowledgement semantics
- Step identifiers
- Multiple-choice branching
- Numeric and alphabetic selectors
- Case-insensitive alphabetic selector input
- Duplicate-selector validation
- Yes/no prompts
- Branch destinations
- Unconditional jumps
- Conditional branching with implicit else destinations
- Skipped-action behavior
- Reset levels
- Basic validation philosophy

The following areas remain intentionally deferred to the next specification phase:

- Formal escape grammar
- Complete character-level grammar
- Complete conditional-expression grammar
- Additional conditional operators
- Any future boolean or bitwise expression semantics
- Runtime `<<...>>` markers beyond explicitly defined constructs
- Exact persisted runtime-state representation
- Complete validation/error catalog
- Strict/lint rule catalog
- `wn status`
- `wn list`
- `wn back`
- `wn repeat`
- `wn info`
- `wn shownotes`
- `wn new`
- `wn author`
- Canonical `template.wn`
- AI authoring guidance