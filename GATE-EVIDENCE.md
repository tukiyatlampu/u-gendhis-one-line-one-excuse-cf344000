# Gate evidence

Panel judge: gpt-6.1-sol via SolAPI, Mode MAX (reasoning xhigh,
max_tokens 65536, temperature 0.1, stream), acting as the harshest
make.fun pairwise judge, 2026-12-07.

- Draft pass: 6 candidates. Strongest: Google Maps bus, FedEx sacred
  seals, IRS corpse coins, Historic England tutorial cottage.
- Tournament: top 4 (Google Maps bus / FedEx seals / QA ladder /
  IRS coins) judged pairwise on the kit's five criteria.
- Winner: Google Maps bus line. **Score 90/100** (honest plateau
  below the 95 target).
- Judge's weakness note: "Excellent transit punchline; the studio
  voice stays generic instead of visibly unraveling."
- Judge's sharpening adopted: semicolon instead of ", and" (109
  characters, down from 112).

Final entry (109/200 characters):

> We are postponing launch after Google Maps indexed our secret ending; a bus now stops there every 12 minutes.

Kit checklist:

- [x] `/output/entry.txt` UTF-8, 1–200 characters, not whitespace-only
- [x] One funny sentence excusing a game-studio delay
- [x] Entrypoint `main.ts` at repo root, no dependencies
- [x] OSI `LICENSE` (MIT) at repo root
- [x] `.makefun/owner.json` claim file, 58 bytes
- [x] README with the three live make.fun badges
- [x] Deterministic, atomic, world-readable (0644) output — see
      `TEST_RESULTS.md`
