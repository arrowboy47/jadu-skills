# Prompt: Optimize local AI for 3D printing (Claude Code skills + Hermes "Jadu" skills)

Paste everything below the line into a fresh Claude Code session started in `/home/Jadu`.

---

## Role and goal

You are the architect for a 3D-printing knowledge and automation upgrade on AK's homelab. Make both agent systems genuinely expert at 3D printing, then make that expertise improve itself from real print outcomes:

1. **Claude Code skills** (`~/.claude/skills/`, `~/.claude/agents/`) for design, slicing, debugging, and print operations when AK works in a terminal.
2. **Hermes agent "Jadu" skills** (`~/.hermes/skills/`) that run on the local model and must work well with its limits (see Phase 2).

"Expert" means: given a symptom of a bad print, the agent names the likely causes in ranked order, picks the lowest-risk setting change, applies it, slices, verifies the gcode, and records what happened. It means more than writing nicer prose.

Finish with skills that are accurate, compact, and wired into a feedback loop. A pile of generic 3D-printing text is not the goal.

## Phase 0: Read before you write (mandatory, do not skip)

Do not research or write anything until you have read what already exists. Build an inventory first, then list what is **already known**, what is **stale or wrong**, and what is **missing**.

Read, in this order:
1. `~/Documents/Notes/Reference/Guides/Infrastructure Index.md`, then `Hosts/QIDI Q2.md`, `Services/3D Print MCP Servers.md`, `Services/OrcaSlicer Web.md`, and 3D-print entries in `Stack Log.md` and `Stack Backlog.md`.
2. Hermes skills: `~/.hermes/skills/qidi-q2-print-workflow/` (SKILL.md plus all `references/`), `~/.hermes/skills/3d-printing-ideas/`, and `research`, `research-fanout`, `learning`, `autonomous-ai-agents/` to learn how Hermes skills are structured and how its curator works (`~/.hermes/skills/.curator_*`, `.usage.json`).
3. Claude-side: `~/.claude/CLAUDE.md`, `~/.claude/agents/local-worker.md`, and `~/.claude/skills/`. There are likely no 3D-print skills there yet. Confirm.
4. The live tools: MCP servers `freecad`, `orca`, `moonraker` (list their tools and read their descriptions), the printer's Moonraker API (read-only calls only), and the Q2 job history endpoint for real past jobs.
5. Memory: `~/.claude/projects/-home-Jadu/memory/MEMORY.md` and anything it points to that touches printing.

While reading, keep a running **"suspected problems" list**: contradictions between docs, claims that conflict with live printer state, instructions a weaker model would misread, steps with no verification, and known gotchas buried deep in a 30 KB file. This list steers your research. Each entry becomes a question to confirm or refute online.

Output of Phase 0: a short `INVENTORY.md` (what exists, where, what it covers, what is wrong or missing).

## Phase 1: Deep research (a lot of it, but disciplined)

Research widely and in parallel. Use parallel subagents or the Hermes `research-fanout` pattern, one per topic, each returning structured findings. Search the live web; do not rely on memory.

**Topics (minimum):**
- Slicing fundamentals in OrcaSlicer: what each setting does, its trade-offs, and sane ranges. Cover walls/perimeters, seam, infill patterns, top/bottom layers, supports (tree vs normal, interface, Z-distance), bridging, overhang handling, ironing, arc fitting, adaptive layer height, variable line width, and cooling.
- Speed, acceleration, and flow: volumetric flow limits, pressure advance, flow ratio and max volumetric speed calibration, input shaping and what it does and does not fix.
- Materials: PLA, PETG, ABS/ASA, TPU, nylon (plus CF/GF variants). Temperatures, drying, enclosure and bed adhesion, and the failure modes unique to each.
- Printer specifics: QIDI Q2 / Q2 Combo and QIDI Box V2 (Klipper-based). Known quirks, firmware behaviour, vendor profiles versus Orca's, filament profile pitfalls.
- **Print-defect diagnosis**, the most valuable part. For each defect, build a symptom → cause → test → fix table: stringing, blobs/zits, layer shifts, under-extraction, over-extraction, warping, elephant's foot, poor first layer, bed adhesion loss, spaghetti, ghosting/ringing, z-banding, layer separation, pillowing, gaps in top surfaces, rough overhangs, clogging, bridging sag.
- Klipper-specific debugging: reading `klippy.log`, common error strings, macro behaviour, bed-mesh and probe problems, thermal runaway causes, and what is safe to change remotely versus unsafe.
- Design-for-print: tolerances, orientation, overhang angles, support-free design, hole compensation, heat-set inserts, FreeCAD parametric practice, file formats.
- Failure detection and monitoring: the on-printer AI detection (noodle / foreign object), camera-based checks, first-layer inspection.

**Source rules:**
- Prefer primary and maintained sources. Tier 1: official docs (OrcaSlicer wiki, Klipper docs, Moonraker docs, QIDI wiki, manufacturer filament datasheets). Tier 2: well-regarded calibration and troubleshooting guides (e.g. Ellis' Print Tuning Guide, Teaching Tech, CNC Kitchen, Prusa Knowledge Base, Voron docs). Tier 3: forum and Reddit threads, only for failure reports and corroboration, never as the sole basis for a rule.
- Every recommendation you keep carries: source URL, retrieval date, and a confidence level (confirmed by 2+ independent sources / single source / contradicted). Say plainly when sources disagree, give both sides, and say which you would pick for AK's printer and why.
- Test your Phase 0 "suspected problems" against what you find, and report which ones research confirmed or refuted.
- Printer-specific claims must be checked against the real Q2 (its actual config and history), not assumed from generic advice.
- Note what you could not verify. "Unknown" is an acceptable answer.

Output of Phase 1: a `research/` folder with one file per topic (5-line summary, findings tables, sources), plus `CONFLICTS_AND_GAPS.md`.

## Phase 2: Build the skills (reuse first, extend second, create last)

For each capability, in this order: (a) already covered by an existing skill? **Fix or extend it in place**; do not rewrite from scratch. (b) Fits as a new reference file under an existing skill? (c) Only then create a new skill.

**Design to the reader.** Hermes skills are read by a local mid-size model with a limited context window, no native image input on the main model (images route to a separate vision model), and weaker multi-step planning than you. So:
- Keep each `SKILL.md` short. Put routing logic and the decision procedure in it, and move bulk tables into `references/` files that the skill says *when* to open. Split any existing monolith (the Q2 workflow skill is ~30 KB).
- Prefer **symptom → ranked causes → one safe change → verification** tables and numbered procedures over prose.
- Give exact commands, exact tool calls, exact paths, and a worked example for each core flow.
- Put the "never do X" guardrails first and make them concrete.
- Write frontmatter descriptions so the right skill triggers on how AK actually phrases problems ("my print has strings", "why did it fail at layer 40").
- Claude Code skills can be richer and assume a stronger model, but share the same reference data. Keep **one source of truth** for facts and let the other side point to it rather than duplicate it.

**Skills I expect (adjust after Phase 0):**
- `print-failure-diagnosis`: the symptom/cause/fix engine. Inputs: symptom text, optional image description, optional job id. Outputs: ranked hypotheses, one recommended change, how to confirm it.
- `slicer-settings-tuning`: changing a setting safely in OrcaSlicer, including via the `orca` MCP/CLI given the known `inherits` limitation, using `parameter_sweep`, and comparing two slices.
- `slice-and-verify`: slice, verify the gcode header and key values, estimate time and filament, flag risky output *before* anything goes to the printer.
- `filament-and-material-guide`: per-material starting points for the Q2.
- `klipper-debugging`: log reading and error-string lookup, read-only first.
- `design-for-print`: FreeCAD plus printability checks.
- `print-journal`: the learning core (Phase 3).

Wherever possible give each skill an executable check (`Verify:` command, dry-run slice, lint script, or test fixture). Prefer a real slice of a test STL (e.g. a calibration cube) over eyeballing.

## Phase 3: Self-improvement loop (the point of the exercise)

Build it thin-harness style: loop + tools + executable verification, with knowledge in files the model can read. No giant procedural constitution.

1. **Print journal.** Append-only JSONL, one record per print: job id, model/file, material, the settings that mattered (diff from baseline), Moonraker outcome (`completed|cancelled|error`), measured filament and time versus estimate, a defect tag from a fixed vocabulary, what was changed next, and the result of that change. Pull what you can automatically from Moonraker history (read-only); AK's feedback is an optional field.
2. **Lesson extraction.** A scheduled Hermes cron job (follow existing patterns in `~/.hermes/cron/` and the curator) reads new journal entries and proposes **lesson candidates**: "symptom X on material Y at setting Z, change W fixed it in N of M cases", each with its evidence count.
3. **Promotion gate.** A lesson enters a skill's references only after it clears a threshold (e.g. a successful outcome at least twice and no contradicting entry). Record each promotion in a changelog with date and evidence. Unproven lessons stay in a clearly labelled `candidates` file. A single anecdote never rewrites guidance.
4. **Research refresh.** A periodic job (e.g. monthly) re-checks the highest-impact claims against current upstream docs and release notes (OrcaSlicer, Klipper, QIDI firmware) and writes drift findings to a review file. It does not silently edit skills.
5. **Self-audit.** A fixed eval set of 10 to 20 diagnostic scenarios (symptom in → expected top causes and safe first change out). Run it after every skill change and every refresh; report the pass rate; revert any change that lowers it.
6. **Expiry.** Scaffolding that exists only to compensate for the current local model's weakness is labelled with the model and date, and removed once an eval shows the weakness is gone. No model names hardcoded in prose; read them from config.
7. **Human checkpoints.** A weekly digest for AK: what was learned, promoted, contradicted, and what needs a decision. Auto-promote only evidence-backed, low-risk lessons. Anything that moves temperatures, speeds, or accelerations beyond the existing profile ranges, or touches calibration, goes to AK.

## Constraints and safety (hard rules)

- **The physical printer is off-limits to autonomous action.** Read-only Moonraker calls only unless AK explicitly says otherwise in that session. No starting, cancelling, or pausing prints; no `PID_CALIBRATE`, `AUTOTUNE_SHAPERS`, `BED_MESH_CALIBRATE`, or any heater/motion command. The QIDI Q2 note says calibration is verified and not to be re-run without AK's OK.
- Keep the LAN-only posture: isolated VLAN, default-deny. No outbound access, cloud features, or new open ports for the printer.
- No secrets in notes, skills, or journals.
- Edit `~/.hermes/config.yaml` with **targeted edits only**, never a full YAML dump (it lost its comments once). Back up first. Use drop-ins for the gateway unit.
- Do not add Claude as a contributor, co-author, trailer, or mention in any repo or commit.
- Do not change GPU or model-service configuration. VRAM is tight; this work adds skills, data, and cron entries, not heavier model loads.
- Do not compress or degrade existing notes, memory files, or CLAUDE.md to save tokens.

## Working method

- Plan first: write `BUILD_PLAN.md` in the standard task format (title, exact files, `Verify:` command, `Done when:`), then execute. Delegate bounded mechanical edits to the `local-worker` agent and check its output yourself. Keep research synthesis and design with you.
- After each phase give a 5-line status: what you read or did, what changed, what is uncertain, what is next.
- When a fork is genuinely AK's call (changing a default temperature, enabling printer AI detection), stop and ask. Otherwise choose sensibly and note it.
- Before finishing, run the self-audit and one real end-to-end test: take a sample defect description, run it through the diagnosis skill on the Hermes side, slice a test STL with the new slicing skill, verify the gcode, and write a journal entry. Show the transcript.
- **Update the vault in the same session**: `Infrastructure Index.md`, `Stack Log.md`, and notes for new skills, cron jobs, and files, following `Documentation Maintenance.md`.

## Definition of done

- Inventory, research files, and `CONFLICTS_AND_GAPS.md` exist, with source and date on every kept claim.
- Existing 3D-print skills improved in place (the oversized one split into a short router plus references); no facts duplicated across Claude and Hermes skills.
- New skills exist only where nothing existing covered the need, each with a `Verify:` check.
- The journal → lessons → promotion → eval loop runs on a schedule, seeded from real Moonraker history.
- The eval pass rate is reported honestly, with failures listed.
- Vault docs updated, nothing outside scope changed, printer never commanded.
- Final report: what was wrong in the old docs, what research changed, what's now automated, what still needs AK's decision.
