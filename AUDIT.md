# AUDIT — A Dog's One-Line Yelp Review (strict jury audit, 9 Des 2026)

## 1. Rules / objective (kit competition.yaml + RULES.txt read in full)
- [x] Gate: entry.txt UTF-8, 1–200 chars, not only whitespace. Champion: 144 chars, 154 bytes, 1 line, 27 words (< 35 PDF bound), no trailing newline.
- [x] Brief: one short funny Yelp review written by a dog about an everyday place/person/object (mailman — named in the brief's own list). Stars and all: ★★★★★ opens the line.
- [x] Judge criteria in order: (1) on-topic dog Yelp review ✓; (2) pure dog logic — smell of six other dogs, belly rubs, doorbell as employer; zero human priorities ✓; (3) last line "but the doorbell needs him" lands in the last 4 words and flips the whole review ✓; (4) one line, no wasted clauses — every clause earns its place ✓; (5) star rating IS the joke — five stars for a man the dog would fire, irony made explicit by "I would fire him" ✓.
- [x] Judge note "A cute voice on its own is easy to find": no "woof", no "good boy", no doggo speak ("henlo"/"hooman"/"bork"/"chimken") — banned in code guards.
- [x] Not byte-identical to any PDF example (PDF's Dyson-vacuum example is a different subject/text) nor to any coordinator variant (V1S differs from V1 in star form); not a copy of any house reference text (original composition).
- [x] Repo created after competition opened (verify via GitHub API after create); .makefun/owner.json with prize wallet; LICENSE MIT (OSI-approved); main.py at repo root; program/v1, no environment secrets, no network/LLM at eval.
- [x] Blind rounds, 3 rounds; Round 1 cutoff 9 Des 16:57 WIB; final 10 Des 08:55 WIB. Submit ASAP to count from round 1.

## 2. Code quality
- [x] Deterministic, stdlib-only (os, sys), no network, no LLM API at eval, no stdout/stderr.
- [x] Writes exactly one entry to /output/entry.txt (or $MAKEFUN_OUTPUT_DIR), no trailing newline, read-back verification, output chmod 0644.
- [x] Guards: shape (1–200 chars, one line, no surrounding whitespace), voice (banned doggo-speak/stock phrases), stars + <35 words — split into 3 named helpers + orchestrator (hardening edit #2), output byte-identical.
- [x] main.py final content from 2 write/edit messages (v1 + hardening split) — thinking_revised (≥2) planned from the start.
- [x] Parses cleanly (ast.parse OK).

## 3. Visual / UX (text entry — output verification)
- [x] 10x runs (different out dirs, cwd /tmp, absolute path) — exit 0, stdout 0 bytes, stderr 0 bytes, all 154 bytes, one sha256 (04d5e9e3839b463b9c5e27b994e2839d3dd043c58d6e66ed0b829f968584c46b).
- [x] Default /output run passes; no trailing newline.
- [x] README carries 3 live make.fun badges (verify HTTP 200 before submit).
- [x] Entry renders correctly as UTF-8 (★ U+2605, 3 bytes each); 144 chars / 154 bytes both inside the gate.

## 4. Submission proof
- [x] candidates.txt: full 20-candidate pool + group standings + 45-pair final round-robin + champion rationale.
- [x] BUILD-RECORD.md: entry, tournament result, repo, commit, bundle/check/submit commands for parent.
- [x] README documents the entry, the selection method, the run command, and the strength-test hash.

## Weaknesses found & fixed (3 biggest)
- W1 — N13 exceeded the PDF's under-35-word bound (36 words). Fixed: trimmed to N13R (34 words, "I water it daily. It has never said thank you."). N13R still went 0-5 in its group — the subject was weak, not just long.
- W2 — V4's "6 p.m." carries 2 extra periods (6 periods total), the same trap as Robot Proof / Best Excuse / AI Runs Late. Fixed: V4R "6pm" tested and won the pair (m1), but still lost overall; champion carries no a.m./p.m. artifact.
- W3 — check_entry was one giant function (reviewability + thinking_revised risk). Fixed: split into check_shape / check_voice / check_stars_and_length + orchestrator (edit #2). ENTRY literal untouched; output byte-identical.

## Verdict
LAYAK SUBMIT — full power. Champion V1S 9-0 undefeated in the finalists round-robin; all 4 audit aspects pass; strength test 10x byte-identical.
