# ECE 6140 Final — Tutoring Session Progress

**To resume:** start a new Claude session, attach this file (and the exam PDF `final_exam_6140.pdf` if you have it), and say:

> Resume my Socratic tutoring session from this file. Pick up exactly at "Where we left off."

---

## Session setup

- **Mode:** Socratic tutoring. Ask one question at a time, don't hand out answers, and narrow the question when I'm wrong. Explain directly only after 2–3 misses, then re-test from a new angle.
- **Material:** ECE 6140 (Digital Systems Testing) Fall 2011 final exam, 6 problems.
- **Target:** every subskill at 4/5, then pass a final mixed assessment.
- **Preferences:** draw the circuit before each problem (I always ask). Keep answers short and high-level.
- **User commands:** "show progress", "harder" / "easier", "just tell me", "save state".

## Skill map (levels 0–5)

```
Topic: ECE 6140 Final                      overall: ████████░░ 80%
-----------------------------------------------------------------
1 Deductive fault sim     [████████░░]  4/5  independent
2 Redundant faults        [████████░░]  4/5  independent
3 Fault collapsing        [████████░░]  4/5  independent
4 Bridging faults         [████████░░]  4/5  independent
5 LFSR signatures         [████████░░]  4/5  independent
6 Sequential test gen     [████████░░]  4/5  independent
-----------------------------------------------------------------
```

Levels: 0 unaware · 1 heard of it · 2 can follow · 3 can do with help · 4 independent · 5 can teach / handle edge cases.

## Exam problems — status and answers

| # | Topic | Status | Final answer |
|---|---|---|---|
| 1 | Deductive fault sim, acfe = 1101 | Solved | La={a0}, Lb={b0,c0}, Lc={c0}, Ld={c0,d0}, Le={e0}, Lf={f1}, Li={a0,b0,c0}, Lg=Lh={c0,d0}, Lj={a0,b0,d0}. Detected: a0, b0, d0 (c0 masked at the XOR) |
| 2 | Redundant faults | Solved | i = a + c. Redundant: b/0, b/1, d/0, f/1 |
| 3 | Fault collapsing | Solved | 20 → 12 after equivalence (one 9-fault chained class {a0,e0,h1,f1,c1,g0,d0,i1,j1}) → 8 after dominance (a1, b0, b1, c0, d1, e1, f0 + 1 representative) |
| 4 | AND bridge a–d | Solved | Only test: abcd = 0001 |
| 5 | LFSR, P = x³+x+1 | Solved | (a) R(x) = 0, Q = x³+1. (b) 3 FFs, XORs at the FF0 and FF1 inputs, feedback from FF2. (c) Any G + k(x)·P(x), e.g. x⁶+x⁴+x³ or x⁶+x²+1 |
| 6 | FSM, D(A) s-a-0 | Solved | Minimal sequence I = 1, X, X (length 3); Z differs after clock 3 |

Caveat noted: some texts define P*(x) as the reciprocal polynomial (x³+x²+1). Check the course convention for Problem 5.

## Review checks passed without hints

- XOR fault list (symmetric difference): Lx={p0,q1,r0}, Ly={q1,s0} → {p0,r0,s0}
- 3-input NAND collapsing: keep x/1, y/1, w/1, z/1 (z/0 dropped by dominance)
- Z = OR(x,y) with an AND bridge → tests 10, 01
- Redundancy in Z = a₁ + a₂·b → redundant a₂/0, b/0, b/1, g/0; test a=0, b=1 catches a₂/1 and g/1
- LFSR: (x⁵+x²+1) ÷ (x³+x+1) → R = x, with work shown and checked by multiplying back
- FSM: A⁺=I, B⁺=A⊕B, Z=B, D(B) s-a-0 → 1, X; Z differs after clock 2

## Misconceptions seen (re-test these without warning)

1. **Dominance direction:** twice tried to drop the input fault instead of the dominating output fault. Fixed, and passed on review.
2. **Several controlling inputs:** first said union; correct is intersection.
3. **XOR fault list:** first said union; correct is symmetric difference. Passed on review.
4. **Equivalence ≠ whole line:** assumed every fault on d and f was redundant because d/0 and f/1 were.
5. **Mod-2 arithmetic slips:** added like integers ("+2") and misaligned XOR columns. Shaky under fatigue.
6. **Gate misreads:** treated NOR like XOR once, and 0 ⊕ I as "not I".
7. **Bridge "no effect" condition:** took several tries to land on "no effect iff p = q".
8. **LFSR FF count:** first reasoned from the number of terms instead of the degree.
9. **Wording:** "subtract controlling from non-controlling" (the math was right; the phrasing was reversed).

## Update 2026-12-10 (supersedes the section below)

- Assessment paused. Gap analysis done; see `session_logs/2026-12-10.md`.
- New subskills (unrated): 7 Parallel fault sim, 8 Concurrent fault sim, 9 Self-init sequences, 10 Path-delay tests, 11 OR bridge / distinguishing, plus LFSR extras, checkpoint faults, stuck-open, PODEM.
- **7 Parallel fault sim: 3/5** — finished HW3 Prob 1 (no faults detected). Marked passed at the user's request; re-test on an unseen circuit (Final 2021 P1). Issues: thought S marked where the fault goes (that's I), misread OR as XOR and NOR as NAND (misconception #6 recurring), skipped the masking reasoning.
- Cheat sheet is now a lean, rules-only page (no examples). Claude Doc version not updated.
- **8 Concurrent fault sim: 3/5.** Taught from scratch on a 2-gate circuit; all three rules stated with prompting. Test 1 P5 done (no faults detected) with nudges; user moved on.
- **PODEM / D-alg: 3/5.** Did P-2 (g=NAND(a,b), h=NOT(c), z=AND(g,h), g s-a-0 → test 0X0) mostly on own. Low exam priority.
- **9 Self-init sequences: 2/5.** Has the core idea (force flip-flops known), but used the next-state value of B inside the same clock (timing error). Answer given: Test 3 P3 → I = 0,0,1. Re-test later.
- **11 OR bridges: 3/5.** Case split correct unprompted; rest given (test 1110). Now on **12 LFSR extras** (Test 3 P2). L1 pending: read P*(x). Key: P* = 1+x+x^4+x^6, P = 1+x^2+x^5+x^6; signature for G = 1+x+x^3+x^6+x^8+x^9+x^10 is R = x^4+x^2+x → FF1..6 = 0,1,1,0,1,0.

<details><summary>Tutor-only key for B1</summary>
Case a=0,d=1: a → 1 (acts a s-a-1), but d=1 forces g=0 → F=0 both ways, so no test. Case a=1,d=0: d → 1 (acts d s-a-1) → g=0; need good g=1 → e=0 → b=c=1. Good F=1, faulty F=0. Only test abcd = 1110.
</details>

<details><summary>Tutor-only key for S1</summary>
With all FFs = X, Z is X until the state is known, and X never counts as detection. First apply inputs that force the FFs to known values in both the good and faulty machines (controlling values into the next-state logic), then excite and propagate. Test 3 P3: I = 0,0,1 for Z s-a-0.
</details>

<details><summary>Tutor-only key for f s-a-1</summary>
Objective f=0 → backtrace b=1 (f still X) → objective f=0 → c=1 → f=D̄, e=ā, g=d̄, D-frontier {h}. Objective e=0 → a=1; objective g=0 → d=1 → h=D̄. Test abcd=1111.
</details>

<details><summary>Tutor-only key for C6 (Test 1 P5)</summary>
Good: A=0,B=0,C=1,D=F=G=1,E=0; H=1, I=1, J=0, K=0, L=0. H list: C0 (0,1→0), C1 (1,1→1), F1 (1,1→1), D0 (1,0→0). I list: G1 (1,0→1), E0 (1,0→1), E1 (1,1→0), D0 (0,0→1). J: A0 (0,0→0), B0 (0,0→0), A1 (1,0→1). K: C0 (0,1→0), D0 (0,1→0), E1 (1,0→0). L: A1 (1,0→0). No faults detected.
</details>

## Where we left off (before 2026-12-10)

The final mixed assessment had **just started**. Question F1 was asked but not yet answered:

> **F1.** Input p fans out into branches p₁ and p₂. The gates are r = NAND(p₁, q) and s = XOR(r, p₂). The vector is p = 1, q = 1, and the fault set covers stuck-at faults on p, p₁, p₂ and q only. Give every fault list through to Ls, and say which faults are detected.

**Still to do:**

- Answer F1, then at least one more question per subskill (2–6) plus one integrative problem, one at a time with no hints.
- Pass → show the final map and summarize the weakest areas. Fail → back to the teaching loop on that subskill.
- Optional: push to 5/5 with edge cases, e.g. OR bridges, bridges with feedback, reconvergent fanout in deductive simulation, the reciprocal-polynomial convention, checkpoint-based collapsing.

<details>
<summary>Tutor-only answer key for F1 (don't peek)</summary>

Good values: p₁ = p₂ = 1, r = 0, s = 1. Lp = {p0}, Lp₁ = {p0, p₁0}, Lp₂ = {p0, p₂0}, Lq = {q0}. Lr = Lp₁ ∪ Lq = {p0, p₁0, q0} (both NAND inputs non-controlling). Ls = Lr ⊕ Lp₂ = {p₁0, q0, p₂0}. Detected: p₁/0, q/0, p₂/0; p/0 is masked by reconvergence at the XOR.

</details>

## Files made this session

- **Claude Doc:** "ECE 6140 Final Cheat Sheet" — https://claude.ai/artifact/WMRMEGZQ9SxLX7mh32vuZ1
- **ece6140_cheatsheet.zip:** LaTeX source + compiled PDF (fits on one landscape page, 3 columns at 8 pt)
