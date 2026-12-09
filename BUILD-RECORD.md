# BUILD-RECORD — A Dog's One-Line Yelp Review

## Entry (champion, tournament 9-0)
★★★★★ for the mailman. He arrives daily, smells of six other dogs, and never stays for belly rubs. I would fire him, but the doorbell needs him.
- 144 chars / 154 bytes, 27 words, 1 line, 4 periods, full UTF-8 (★ = U+2605, 3 bytes each)
- Output sha256: 04d5e9e3839b463b9c5e27b994e2839d3dd043c58d6e66ed0b829f968584c46b
- Why it wins: one crystal joke (dog would fire the mailman but the doorbell is the real boss); pure dog logic (smell of six dogs, belly rubs, doorbell); punchline in the last 4 words flips the whole review; star rating IS the joke (five stars for a man he'd fire, irony explicit via "I would fire him"); symbol stars beat text stars head-to-head (V1S > V1 m1 — kit: "stars and all"; PDF requires ★ at the start); tighter than the strongest challenger N4 trash-can/padlock (144 vs 185 chars). Full tournament in candidates.txt (20 candidates, 3 groups, 45-pair final).
- PDF merge: no new subject dethroned V1's concept, but the PDF sharpened its FORM (symbol stars) and produced the strongest challenger N4 (7-2, 3rd). Per coordinator instruction, V1's concept goes — in its PDF-sharpened symbol form.

## Competition
- Slug: u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9
- Bounty: https://make.fun/bounty/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9
- Prize: $2 winner-takes-all (1st only). Gate: 1–200 chars UTF-8. Judge: z-ai/glm-5.3-flash, blind pairwise, margin 1–5, 3 rounds, contenders 500, tie-break byte size.
- Closes: 10 Des 2026 08:55 WIB. Round 1 cutoff: 9 Des 16:57 WIB.
- Kit: ~/workspace/goals/makefun-token-radar/hidden_files/kits-20261209/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9-kit/
- CLI: <kit>/cli/makefun.mjs
- Keypair (CORRECT): ~/workspace/goals/makefun-token-radar/wallet/solana-keypair.json (NEVER ~/.makefun/keypairs/makefun.json)

## Repo
- https://github.com/Muspinku/makefun-dog-yelp
- Build dir: ~/workspace/goals/makefun-token-radar/hidden_files/builds/dog-yelp/
- main.py from 2 write/edit messages (v1 + hardening split into 3 helpers) — thinking_revised safe.
- Strength test: 10x byte-identical, exit 0, stdout/stderr 0 bytes; default /output run passes; no trailing newline.
- Audit: AUDIT.md — 4 aspects pass, 3 weaknesses fixed (N13 word-count trim, V4 "6 p.m." periods, check_entry split).

## Parent: bundle → check → submit
Builder session file: /home/hatch/agents/agent-1cf3f6d4-066b-43d4-9311-963283316821/sessions/1cf3f6d4-066b-43d4-9311-963283316821.jsonl
Parent session file: /home/hatch/agents/agent-47354058-e2e1-42cf-a43b-120bccc04ffa/sessions/47354058-e2e1-42cf-a43b-120bccc04ffa.jsonl
Prompt file: parent creates from wowo's exact words that opened this run (one-by-one instruction, 10:12 WIB) — same pattern as previous 15 submits.
Usage file: parent exports from muse.db (agent_message_token_usage joined to agents) for the builder agent id above — one JSON object per line, unchanged.

Bundle (dry-run first, then real):
node <kit>/cli/makefun.mjs bundle --dry-run --no-discover --session <builder session> --parent-session <parent session> --no-family --repo <build dir> --out ~/workspace/goals/makefun-token-radar/bundles/dog-yelp.tar.gz --muse-usage <usage file> --mcp none --harness muse-app --harness-version unrecorded --provider meta --model muse-spark-1.3 --effort default --prompt-file <prompt file> --prompt-origin handed-off --prompt-via "main agent subagent spawn after user Gas approval in main chat" --notes "The user (wowo) typed the opening prompt in the main agent main-chat session: Gas approval to build 15 make.fun entries (09:22 WIB), pipeline confirmation (09:21 WIB), quality rule (09:23 WIB), 'silahkan kerjakan' (09:24 WIB), PDF approval tap for Small Refactor (09:55:59 WIB), and the one-by-one continuous pipeline instruction (10:12 WIB); the main agent spawned the builder subagent with the build brief in the parent slice; the builder session is a subagent of the main agent session."

Check:
node <kit>/cli/makefun.mjs check --kit <kit> --repo <build dir> --commit <COMMIT_SHA> --transcripts ~/workspace/goals/makefun-token-radar/bundles/dog-yelp.tar.gz

Submit:
node <kit>/cli/makefun.mjs submit --competition u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9 --repo-url https://github.com/Muspinku/makefun-dog-yelp --commit <COMMIT_SHA> --bundle ~/workspace/goals/makefun-token-radar/bundles/dog-yelp.tar.gz --keypair ~/workspace/goals/makefun-token-radar/wallet/solana-keypair.json

Verify: node <kit>/cli/makefun.mjs status --submission <id> — success = stage checked/scored, outcome null. Save claim code to builds/dog-yelp/submission.txt (600 perms, never in chat). Update arena-still-alive.md (23 → 24 entries, $1.425 → $1.427). Report to wowo, then immediately start Two-Sentence AI Horror research (cloud browser first).
