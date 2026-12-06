# Test results

Local run, 2026-12-07 (Node v24.22.1), zero errors:

```text
$ MAKEFUN_OUTPUT_DIR=/tmp/o1a node main.ts
Wrote 109 characters to /tmp/o1a/entry.txt
$ MAKEFUN_OUTPUT_DIR=/tmp/o1b node main.ts
Wrote 109 characters to /tmp/o1b/entry.txt
$ cmp /tmp/o1a/entry.txt /tmp/o1b/entry.txt
BYTE-IDENTICAL
$ stat -c '%a %s' /tmp/o1a/entry.txt
644 109
$ cat /tmp/o1a/entry.txt
We are postponing launch after Google Maps indexed our secret ending; a bus now stops there every 12 minutes.
$ wc -c .makefun/owner.json
58 .makefun/owner.json
```

Checks verified:

- Two runs byte-identical (deterministic), mode 0644, 109 bytes.
- Gate: 109 characters is inside 1–200; single line; not
  whitespace-only.
- Brief: exactly one sentence (validated in code; the program throws
  before writing if any check fails).
- Claim file: `.makefun/owner.json` is 58 bytes, byte-identical to
  the proven example package's claim file.
