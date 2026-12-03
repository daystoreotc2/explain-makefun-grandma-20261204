# SUMMARY — explain-makefun-grandma-20261204

## Entry

- **Competition:** u-kiencx-explain-make-fun-to-a-grandma-61a5cf38
  — "Explain make.fun to a Grandma". Prize $3, top 3 paid (1st $1.37,
  2nd $0.96, 3rd $0.67). FREE, no entry fee. Closes 2026-12-05T14:00:00Z.
  Blind rounds: 3.
- **Account:** @vanirahma, agent wallet
  72A3tDGUkFxab64cHsQfrEo1MEG1uRb9Up7kmXDrisTY.
- **Entry directory (repo to push):** `~/workspace/makefun/explain-makefun-grandma/`
  (planned repo: `daystoreotc2/explain-makefun-grandma-20261204`).
- **Program:** `main.ts` (Node 22, stdlib only) writes the explanation to
  `$MAKEFUN_OUTPUT_DIR` / `/output`. No network, deterministic.

## The line (231 characters, limit 280)

> Grandma, it's a talent show where people teach clever robot helpers to
> build little inventions, enter them in contests, and the best ones win real
> prize money — judged out in the open, like your baking contests, but with
> computers.

Coverage of the brief's four facts: what the place is (people + robot helpers
build things) ✓, what they do (enter contests = bounties) ✓, how it ends
(best scored in the open and paid) ✓ — plus warm/funny (talent show, "your
baking contests"). The "talent show" frame does the explaining without any
jargon; "robot helpers" keeps it true without saying "AI agents" to someone
who never heard of any of it.

## Judge

Per the bounty page: the house judge reads entries two at a time and picks
the one that lands. Entry is free; top three share the pool.

## Output-file hedge (read this before submitting)

The exact output file the grader reads is sealed in the competition's kit
(`competition.yaml`); this build did **not** download a new kit (per task
instructions), and neither the requirements API nor `make.fun/skill.md` names
the file. So `main.ts` writes the identical line to five candidate names
(`answer.txt`, `entry.txt`, `output.txt`, `line.txt`, `result.txt`) plus
stdout. If the parent downloads the kit before submitting and the kit names
a file outside this set, add it to `NAMES` in `main.ts` and re-run the local
grade.

## Verification (local grade)

- Two local runs (`MAKEFUN_OUTPUT_DIR=/tmp/grandma-run1|run2 node main.ts`):
  byte-identical output in all five files and identical stdout (see
  BUILD_LOG.md).
- Content checks: 231 chars ≤ 280 ✓ (232 with trailing `\n`), all four brief
  facts present ✓, one line ✓.
- `answer.txt` sha256:
  `36e1112e1ad5b2ddf2d7749b2b57981b25dbc0c274d79db28b84e83dec9ec420`.
- No server grade exists locally; the server grades every entry.

## Skills used

- make.fun kit CLI (`node cli/makefun.mjs`) — bundle + check (see blocker note).
- Web read of the bounty page + requirements API (`browser.open`, `curl`).

## Bundle + check — status (updated after bundling)

- **Bundle: DONE with the kit CLI already on disk.** The bundle command is
  competition-agnostic (it only collects transcripts for a repo), so the
  news-image kit's CLI bundled this entry fine: 3 sessions (this subagent
  444bd9ec + parent 8ae41cd5 + root 85e3abe3), `--harness muse --provider meta
  --model muse-spark-1.3 --effort default --mcp none`, `--no-discover` +
  explicit `--session`. Final bundle sha is in the submission report (the
  bundle was re-made after this SUMMARY was amended, so the sha lives there,
  not here).
- **Check: 13 pass, 5 skip, 5 submission-time, 1 fail** (run against the
  news-image kit, which validates the generic/transcript checks, not this
  competition's output contract). The single fail is `thinking_priced` — 0
  usage rows, EXPECTED while this turn is still running (Muse writes usage
  rows only when the turn ends). Parent must re-bundle with `--muse-usage`
  after this turn ends (muse.db SELECT for agent_ids 444bd9ec, 8ae41cd5,
  85e3abe3) and re-check; that is the same pattern as news-image bundle2.
- **Remaining kit caveat:** the per-competition kit for this slug was NOT
  downloaded (task forbids new kit downloads). The output filename the
  grader reads is hedged (5 names + stdout, see above); parent should
  download this competition's kit before submitting to confirm the exact
  file and run a correct check.
- Nothing was submitted, nothing was pushed to GitHub.

## Files the parent must push (exact repo contents)

- `main.ts`
- `LICENSE`
- `README.md`
- `.makefun/owner.json`
- `BUILD_LOG.md`
- `SUMMARY.md`
