# Research entry

- **Title:** The improvement loop, tested: two rounds on one proposal, two rejections
- **Date:** 2026-12-03
- **Topic / tags:** multi-agent coordination, improvement loop, LOOP-001, vetting
- **Question:** Does a suggest-then-vet loop between agents catch real problems before anything gets built, and is it worth the effort?
- **Method:** One test, run Dec 3, 2026, in about 11 minutes of wall time. Roy pasted packets between agents; Muse coordinated and verified each return. Round 1: Gemini 4 Carbon suggested a run-log for m3_ask.py; ChatGPT (GPT-6.2 Astra) vetted it. Round 2: Gemini revised it (REV1) to fill the gaps; ChatGPT re-vetted it. Roy decided after each round. Roles, packets, and returns are filed in `~/workspace/planning-2026-12-02/`.
- **Results:** Round 1 verdict: REJECT AS SUBMITTED — 5 gaps (unverified need, underspecified schema/location/retention, raw-text risk, write-failure safety, ordering). Round 2 verdict: REJECT — REV1 partly filled need, specificity, and write-failure safety, and filled ordering, but raw question/answer text retention was NOT filled (material privacy risk), plus 4 new edge cases (synchronous write can stall, rotation-name collisions, underspecified disk pruning, unguarded stderr write). Iteration 7 passed 40/40 the same morning (second pass ever), so the ordering concern ended mid-test. No files were built or changed on any machine; the loop cost Roy only pasting. Sources: `loop-test-chatgpt-vet-return.md`, `loop-test-gemini-revise-return.md`, `loop-test-chatgpt-revet-return.md`, `iteration-7-retest-results-2026-12-02.txt` (md5 4bd21c1db2fe9cda46bf6b20b4feb82e).
- **What it means:** The loop worked as a check: it caught real problems twice and stopped a not-ready build twice, cheaply. The suggestion failed; the loop did not.
- **What it doesn't prove:** It doesn't prove the loop would work on other kinds of proposals, or that it stays cheap at larger scale. One test, one proposal, one morning.
- **Data / sources:** All packets and returns in `~/workspace/planning-2026-12-02/` (`loop-test-packet-*.md`, `loop-test-*-return.md`, `loop-test-chatgpt-revise-draft.md`); assignment register row LOOP-001.
- **Package / code link:** None. Ties to the local coordinator (generic agent 001, m3_ask.py) and the ZeroClaw harness plan.
- **Status:** logged
- **Next:** Demonstration run — Grok vets the surviving metadata-only draft (LOOP-001-DEMO, packet `loop-demo-packet-grok-vet.md`); Roy decides approve/reject.
