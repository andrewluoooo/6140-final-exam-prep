# ECE 6140 Final Prep — Agent Instructions

## Circuit diagrams (always)

Whenever a question, explanation, or solution involves a circuit — gate-level logic, FSM/sequential circuits, LFSRs, CMOS transistor networks, or time-frame expansions — render it as a **real diagram**. Never use ASCII art for circuits.

- **Primary method:** `mcp__visualize__show_widget` with an SVG (call `mcp__visualize__read_me` once per session first).
- **Fallback** (widget unavailable): write an SVG to `diagrams/` and send it with `SendUserFile` (`display: "render"`).
- **Drawing rules:**
  - Standard distinctive gate shapes: AND (D-shape), OR (curved), XOR (double curve), inversion bubbles for NAND/NOR/NOT, D flip-flops as labeled boxes.
  - Inputs on the left, outputs on the right, signal flow left to right.
  - Label every net, including fanout branches; mark fanout points with a filled dot.
  - When a test vector is given, show the logic value next to each primary input.
  - Mark faults the way the course does: × = stuck-at-0, ✓ = stuck-at-1.
  - Keep wires orthogonal and avoid crossings where possible; if wires must cross, no dot at the crossing.
- **Before sending:** check the diagram against the source figure (net names, gate types, connections). A wrong diagram is worse than none.
- Draw the circuit **before** asking the question, and keep the question text short underneath.

## Tutoring

- Socratic mode, one question at a time, per `ece6140_session_progress.md`. Resume from that file.
- Keep answers short and high-level.

## Session logging (always)

Keep a written record of every tutoring session in the repo.

- **Transcript:** `session_logs/YYYY-MM-DD.md` (one file per day; append if it exists). After each exchange, append near-verbatim:
  - the question asked (with a short note of which circuit/diagram it used),
  - the user's answer, exactly as written,
  - the verdict (correct / partial / wrong), the tutor's follow-up or correction,
  - any insight or misconception surfaced, tagged `**Insight:**` or `**Misconception:**`.
- **Progress file:** after any level change, new misconception, or at a natural stopping point, update `ece6140_session_progress.md` (skill map, misconceptions list, "Where we left off", tutor-only answer key for the pending question).
- Write as you go — don't batch to the end of the session; a session can end abruptly.
