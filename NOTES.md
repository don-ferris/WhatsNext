# Notes

## Ideas for Navigation Commands

### Search

Consider:

```bash
wn search <text>
```

Searches the procedure for matching text and displays matching step numbers and descriptions.

Example:

```text
4.2.1  Configure Cloudflare Tunnel
7.3    Verify Cloudflare DNS
```

---

### Show

Consider:

```bash
wn show <step>
```

Displays the specified step without changing the current procedure state.

Useful after using `wn search` to inspect a step in context without opening the procedure in an editor.

Example:

```bash
wn show 4.2.1
```

Possible behavior:

- Display the step header.
- Display associated documentation.
- Display all directives (`Run:`, `Verify:`, etc.).
- Stop at the next step header.
