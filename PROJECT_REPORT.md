# Replicating and Extending Apple M-Series DMP Attacks — Consolidated Project Report

This is the single master document for the whole project: everything
hypothesized, tried, measured, and found, by every contributor, across
every phase of the original project plan. It exists because the detailed
writeups live scattered across many sub-reports (`phase3/ASAHI_REPORT.md`
and its linked sub-directories, `augury/M4_sweep_results/`, this repo's
own commit history) — this document is the map of all of them, in one
place, organized around the project's own phase structure rather than
chronologically.

For full technical detail on any item below, follow the linked file —
this document summarizes and cross-references rather than duplicating
everything verbatim.

## 1. Project overview

**Based on:** Augury (Vicarte et al., IEEE S&P 2022) and GoFetch (Chen et
al., USENIX Security 2024) — both describe the Apple M-series data
memory-dependent prefetcher (DMP), a hardware feature that speculatively
dereferences cached values that "look like" pointers, and show how that
can leak secrets across trust boundaries.

**Stated project goals** (`HW Security Term Project/Project Plan.pdf`):
1. Replicate Augury's existence/activation experiments and GoFetch's
   refined activation-criteria experiments.
2. Replicate at least one end-to-end exploit primitive from each paper
   (Augury's OOB-read/ASLR-break primitive; GoFetch's ct-swap
   chosen-input leakage primitive — full crypto breaks are an explicit
   stretch goal, out of scope).
3. Produce new findings not in either paper — explicitly called out as
   candidates: newer Apple Silicon (M3/M4), Rosetta2/virtualization,
   different OS schedulers (Linux/Asahi vs. macOS), or untested
   combinations of activation criteria.
4. Propose extensions (new primitives, defenses, detection methods).
5. Deliverable: a full written report plus the codebase.

**Target hardware/OS, per the plan:** M1 (base) and M4 Pro, macOS first,
then Asahi Linux on the M1 as "the Phase 4 novel-investigation platform"
(the plan explicitly flags that Asahi permits virtual-address regions
macOS doesn't, which GoFetch itself flagged as a promising place to find
new DMP behavior — this is exactly what turned out to be true; see
Phase 4 below).

**Team / contributors** (from git history and session records):
- **Samien** (`samienr` / "Samien Rahman" in different commits — the
  project owner) — initial repo setup, phase 0-3 source integration, all
  Asahi Linux porting and extension work (via Claude Code sessions,
  Phase 3b and all of Phase 4b below).
- **TamimH29** — Phase 1 M4 turnkey setup tooling
  (`phase1/augury_m4_setup.sh`, `phase1/existence_fast.sh`).
- **Humza-Ahmad1** — ran the M4 existence sweep and wrote its conclusion
  report (`augury/M4_sweep_results/`), Phase 4a below.

**Scope decisions the plan made up front:** macOS first (to replicate the
papers as originally run), Asahi Linux afterward as the novelty platform;
crypto replication is leakage-oracle-only (distinguish a secret bit/window
via the DMP signal, not full key extraction).

---

## 2. Phase 0 — Environment and tooling (done)

**Deliverable asked for:** a skeleton that can pin to a P-core, time a
memory access, and build a basic eviction set.

**What exists:** `phase0_skeleton/` — `core_pin.c` (QoS-class pinning on
macOS), `timing.c` (`mach_absolute_time` wrapper), `evset.c`
(brute-force, non-congruent-class eviction set — the skeleton's own
README is explicit that this is *not* yet a real Prime+Probe-ready
eviction set, and that the congruent-class construction needed for that
should come from Augury/GoFetch's own released tooling once needed).
`calibrate.py` and `calibration_results.csv` hold early hit/miss timing
calibration.

**Earliest informal notes** (`HW Security Term Project/Project Phase
Instructions.docx`, "Phase 0 Notes"): 30 manual runs found cache hits at
0-42ns (bounded by `mach_absolute_time`'s own ~42ns interrupt-driven
tick, so the *true* hit latency is only known to be somewhere in that
range) and cache misses at 125-167ns; a threshold of 82ns (the midpoint)
was chosen as "good enough" since the hit/miss gap is large relative to
timer quantization, making PMC/`kperf` access unnecessary for this
initial check. (Full detail, if needed, is in a linked claude.ai
conversation referenced in that doc — not independently re-verified
here.)

Augury's and GoFetch's own upstream repos (`augury/`, `phase2/GoFetch/`)
were cloned and integrated into the project tree as the reference
implementations for everything that follows.

**Status: done**, matching the plan's own Phase 0 deliverable exactly.

---

## 3. Phase 1 — Augury existence experiments

**Deliverable asked for:** reproduce Augury's AoP-vs-baseline speedup
curve (Fig. 4), the unaccessed-AoP-entries prefetch-ahead test (Fig. 5),
and the basic reverse-engineered parameters (min. confidence ~3
accesses, 8-byte alignment, max prefetch distance vs. stride (Table I),
16 KiB/2 MiB dead zones (Fig. 9)) — on the M1, as a dedicated results
section comparing measured numbers to the paper's.

**Status on M1: not formally done as its own deliverable.** The
`augury/` binary and its README (the paper's own released tooling) are
present and were exercised as a *sanity check* during later work (see
Phase 4b below — confirming the DMP activates at all on this Linux box,
using the README's own `64 3 5 7 16` example, was a necessary step before
trusting any later measurement), but no session produced the Fig.
4/5/Table I/Fig. 9 side-by-side comparison the plan calls for as a
standalone Phase 1 artifact on the M1. This remains open work.

**Status on M4:** Phase 1's M4 counterpart was executed by the team (see
Phase 4a below for the full writeup, since it functions as both the
Phase-1-style existence check *and* the Phase-4 M4-generation novelty
item at once) — `phase1/augury_m4_setup.sh` (TamimH29) provided the
turnkey environment, and `phase1/existence_fast.sh` was the first-pass
sweep script later superseded by the more thorough sweep in Phase 4a.

---

## 4. Phase 2 — GoFetch's refined activation criteria

**Deliverable asked for:** reproduce GoFetch's four-row activation-model
comparison (Fig. 1/2), the history-filter experiment (Fig. 3), the
do-not-scan hint experiment (L1-only vs. L1+L2 eviction), the 4GB-aligned
region restriction (Fig. 5/6), and Top-Byte-Ignore behavior (Fig. 7) — as
a side-by-side table against Augury's and GoFetch's own reported models.

**Status: not done.** GoFetch's own reverse-engineering suite that
implements exactly these experiments is present in the repo verbatim
(`phase2/GoFetch/re/`: `history.sh`, `tbi.sh`, `addrsweep.sh`,
`l2l1fetch.sh`, `noderef.sh`, `dmpline.sh`, `nextline.sh`,
`aopstream.sh`) — it was imported as part of the upstream source
integration, but no session has run it or written up results against
either Augury's or GoFetch's own published numbers. This is the one
phase with essentially zero project-specific work done on it so far;
the tooling to do it already exists in the tree.

---

## 5. Phase 3 — Exploit primitives

### 5a. macOS baseline (pre-Linux-port work)

**Primitive A (Augury OOB read, Algorithm 3), macOS, `mach_absolute_time`:**
500 trials (498 parsed). **39.0%** accuracy [34.8%, 43.3%] running from
inside a contended session (Claude Code itself running in the
background); **48.3%** in a clean bare-terminal re-run. Paper's own
numbers: 92.0% (PMC timer, not reproduced — PMC access requires
disabling SIP, kept out of scope) and 70.2% (`mach_absolute_time`, the
directly comparable number). Artifacts: `phase3/PrimitiveA/run_log.txt`,
`out_mach.csv`, `out_mach_clean.csv`.

**Primitive B (GoFetch ct-swap):** never run natively on macOS in this
project — ported directly to Linux (5b below) since the Linux port was
already planned for Phase 4, and macOS's own ct-swap PoC is GoFetch's
own released, already-working code (no new replication value in
re-running it unmodified; the project's own effort went into the harder
Linux port instead).

### 5b. Linux/Asahi port and extension (this project's main engineering effort)

**Primitive A, ported to Linux:** `augury/oob-poc.c`'s Linux timer path
needed no porting (already present from the initial source-integration
commit). Built with `CC=gcc` (the Makefile's default
`aarch64-linux-gnu-gcc` cross-compiler name isn't the native compiler on
this box). Two independent 500-trial runs: **76.3%** pooled accuracy on
`clock_gettime(CLOCK_MONOTONIC)` — *higher* than both this project's own
macOS run (48.3%) and the paper's own macOS `mach_absolute_time` figure
(70.2%). The leading hypothesis at the time — Linux's hard
`sched_setaffinity` pin vs. macOS's QoS-hint-only `pin_cpu()` — was later
tested directly and **not confirmed** (Phase 4b, Scheduler Pin Test).
The real explanation for this gap remains open.

**Primitive B, ported to Linux (GoFetch ct-swap):** required substantial
new engineering, since GoFetch's own artifact is macOS-only:
- `dyld_search` (relies on macOS's single shared dyld cache mapped
  identically in every process) has no Linux equivalent; replaced with
  `linux_dyld_search.rs`, using `setarch -R` (ASLR off) plus the
  empirical fact that two processes with matching dynamic-dependency
  lists get identical shared-library placement without ASLR — a
  deliberately weaker assumption than macOS's original, called out
  explicitly as a fidelity reduction.
- `libaugury-ffi-sys`'s C timer/pin shim and `evict-rs`'s own separate
  `pin_cpu` both used Darwin-only `libc` symbols (`clock_gettime_nsec_np`,
  `pthread_set_qos_class_self_np`) that don't exist in the Linux `libc`
  bindings at all — ported to `clock_gettime`/`sched_setaffinity`.
- Found and removed genuine dead code in `evict-rs/src/allocator.rs` (an
  unreachable `l2_evset_gen` calling an undefined `parse_pfn`).
- The actual Prime+Probe timer (`MyTimer`/`CounterTimer`, a dedicated
  AArch64 busy-spin-thread counter) needed *no* porting — it's
  architecture-generic, and this also meant Primitive B needs none of
  GoFetch's `linuxsetup` kernel module or root access, contrary to the
  initial assumption.

**Result:** a real, statistically significant, but weak secret-dependent
leak: **11% TPR / 0% FPR, p=0.00065** at the best-found configuration
(3-consecutive-hit gadget-acceptance bar, 50-tick diff threshold).

**Two tuning attempts, both negative:**
- **Lever 1** (lower `diff_threshold` 50→10, based on a retrospective ROC
  sweep that predicted 11%→41% TPR): didn't hold up on fresh runs — TPR
  stayed flat (10% vs. 11%) while FPR rose (0%→4%), *less* significant
  (p=0.096 vs. 0.00065).
- **Lever 2** (raise the gadget-acceptance bar 3→5 consecutive hits):
  worse still — against a secret=1 victim the search exhausted the
  *entire* 47-eviction-set space (~51 min) without ever finding a
  qualifying gadget (0% TPR, p=1.00). Against secret=0 it did find one
  (100% correct), but that dimension (FPR) was already 0% at the
  original bar, so it wasn't an improvement on the metric that mattered.
- **Diagnosis:** both negative results point to the same root cause —
  gadget quality / search-space noise intrinsic to this hardware-timer
  combination, not a tunable classification knob. Recommendation:
  revert to and keep the original 3-hit/threshold-50 config (done).

**Why is our result weaker than the paper's?** (Investigated directly,
not just assumed.) The paper itself doesn't report a single accuracy
number for ct-swap either — it describes 3200 trials/secret value
(32x our measurement) producing a "clearly distinguishable" histogram,
a qualitative claim, not a TPR/FPR table. Checked and *ruled out* core
pinning as a cause (verified via `/proc/device-tree` that cores 4-7 are
genuinely the Firestorm P-cores, and the Linux hard pin lands
timing-critical threads there correctly — if anything stricter than
macOS's own soft hint). The two most likely real factors: `pp_threshold`
was never independently calibrated for this timer (confirmed and
quantified in Phase 4b below), and large, directly-demonstrated
run-to-run gadget-quality variance (one search found a clean gadget
immediately, another exhausted its entire space and found nothing).

Full detail: `phase3/ASAHI_REPORT.md` (Primitive A and B sections, the
lever-tuning section, and "Why does the paper's result look cleaner").

---

## 6. Phase 4 — Novel investigation

The plan names two specific angles for this phase: M4 Pro validation,
and Asahi Linux characterization. Both were pursued, by different team
members.

### 6a. M4 validation (Humza-Ahmad1, TamimH29's tooling)

Ran Augury's existence/activation sweep (`existence_fast.sh`, later
superseded by a fuller sweep) on an **M4** (not M4 Pro as originally
scoped — an M4 Air was what was available; 4 P-cores + 6 E-cores per
`environment.txt`), varying training size (1-8192, 14 values) ×
test-pointer offset (0-20, 16 values) = 224 configurations, 5 reps each.

**Result: a clean null.** Across all 224 configurations, **zero** met
the paper's own activation criterion (speedup > 2.0x *and* AoP access
time < 150 ns). Compared against an M1 reference table (presumably from
an earlier, separate M1 existence run — cited in the report's own
summary table but not independently re-verified for this document),
which *does* show several activating training sizes (e.g. train=256:
9/16 offsets activate, median 16.3x speedup).

**The report's own stated limitation (quoted directly, since it's
important not to overclaim this one either way):** *"This does not, by
itself, establish that the M4 lacks a DMP, and it does not establish
that the M4 is simply faster than the M1. If AoP and baseline
measurements continue to land in the same narrow nanosecond band... that
pattern is equally consistent with a timer-resolution or
measurement-harness limitation as with a genuine hardware difference...
this sweep uses the same timing primitive (`mach_absolute_time`) as
every prior M4 run, so it cannot resolve that ambiguity on its own."*
Also flagged: `CORE=7`'s QoS-class pinning is a scheduler hint, not a
guarantee, and core residency during the M4 runs was never independently
confirmed (e.g. via `powermetrics`) — an open question this project's
own Phase 4b Scheduler Pin Test (on M1/Linux, not M4) didn't resolve for
the M4 case specifically.

**Open follow-on (discussed, not yet done, and currently blocked by
limited M4 access):** this project's own `FORCE_ADDR`-based address/
proximity sweep tooling (6b below) could directly test whether the M4's
null result is an address-placement artifact rather than a timer or
hardware-absence issue — the same kind of confound this project found
and corrected for on the M1. Not pursued because of limited access to
M4 hardware in later sessions.

Artifacts: `augury/M4_sweep_results/` (`M4_conclusion_report.md`,
`sweep.csv`, `by_config.csv`, `by_train_summary.csv`, `environment.txt`,
`archive.zip`).

### 6b. Asahi Linux characterization (this project's primary novel contribution)

Four investigations, each building on the last, all on this machine's
native Asahi Linux. Ordered from "confirms a known fact" to "overturns
one."

**i. Address-range characterization (`phase3/AddrRangeSweep/`) —
replicates a published finding, not a discovery.** Ported Augury's
`addrs.sh` (never run in this repo before; doesn't run on Linux as-is —
zsh/conda/narrow default range) and swept `data_buffer`'s forced address
across 4 GiB-128 TiB: zero activation anywhere, with activation only in
a narrow band at the very top of the 48-bit address space,
binary-searched to an 8 MiB-wide boundary (~255.9919 TiB). **Important
correction, made within this same investigation:** this was first
written up as "genuinely new," which was wrong — the Augury paper itself
(Section VI-B, Table II) already reports this exact phenomenon, tested
by the original authors **on Asahi Linux**: *"the DMP will activate and
dereference pointers above `0xffff3f2b0000`, but... addresses below
`0x280000000` are not dereferenceable."* This project's independently
measured boundary landed within ~5.3 GiB of their published number, out
of a 256,000 GiB range — a clean, independent replication (with tighter
precision and documented confound controls they don't show), not a new
finding. The correction itself is on the record in that directory's
README and in `ASAHI_REPORT.md`.

**ii. ProximityGating (`phase3/ProximityGating/`) — the project's
strongest result: that "address restriction" isn't real.** Augury's
Table II lists the address restriction above as *independent* from its
own separately-documented "prefetch distance" requirement. This project
showed that's wrong. Added `FORCE_ADDR` support for the pointer array
(AoP)'s own address (previously only the target buffer could be forced)
and forced **both** close together, deep inside the region the paper
calls categorically "not dereferenceable": the DMP activated reliably
(8/8 trials, ~4x speedup). Moving the same two buffers far apart in that
*same* forbidden region killed it (5/5, baseline) — confirmed at three
independent low addresses total. Quantified the real mechanism (and
corrected an initial "random slop" mischaracterization once the internal
pointer offset was found to be a fixed, computable PRNG value, not
random): full-strength activation to **~3.7 GiB** of true AoP-to-target
separation, a falloff through **~4.5 GiB**, dead beyond **~4.8 GiB** —
and critically, **one-directional**: the target must sit at a *higher*
address than the AoP. Placing it below, at matched true distances, gave
zero activation in 10/10 confirmatory trials even where "above" is
reliably active. Neither the magnitude limit nor the directionality is
in either paper — GoFetch's "prefetch distance" concept operates at
KiB-scale, within the AoP's own training sequence, and is inherently
forward-only by construction, so the question of an *externally located*
target buffer below the AoP was never posed in the original methodology.

**iii. `pp_threshold` calibration (`phase3/PPThresholdCalibration/`) —
a diagnosed gap, now measured.** Built a dedicated calibration harness
(`calibrate_pp.rs`) reusing `ctswap_attacker.rs`'s own
`CounterTimer`/eviction-set primitives. Real cached latency: a
rock-solid **108 ticks, zero variance across 500 samples**. Real evicted
latency: **131-331 ticks** (mean 253). `pp_threshold=680` — carried over
unchanged from the GoFetch README's macOS example invocation throughout
every Primitive B run in this project — is **2.05x the single highest
evicted value ever recorded**. Its only use in `ctswap_attacker.rs`,
the `median_test_base >= pp_threshold` noise-detection safety check, has
been structurally inert through this entire project: nothing ever
measured got within 2x of triggering it. Not yet validated end-to-end
(i.e. hasn't been confirmed to change Primitive B's TPR/FPR if fixed).

**iv. Scheduler hard-pin-vs-soft-hint test (`phase3/SchedulerPinTest/`)
— tested, honestly not confirmed.** Followed up directly on Primitive
A's open hypothesis (5b above). Added an `AUGURY_NO_PIN` environment
toggle to `pin_cpu()`, comparing pinned vs. unpinned `oob-poc` accuracy
at baseline and under synthetic CPU-saturation contention (4 cores). All
four conditions clustered at **72.9-76.9%** with no statistically
detectable differences (all pairwise `|z| < 1`, far from the `|z| >
1.96` needed for significance) — if anything, unpinned slightly
*outperformed* pinned in both conditions, the opposite direction from
the hypothesis, though well within noise. Reported as a clean negative
result rather than reframed as a success. The real explanation for
Primitive A's Linux-vs-macOS accuracy gap remains open; untested
candidates include `CLOCK_MONOTONIC` resolution vs.
`mach_absolute_time`'s interrupt-driven quantization, or something
specific to XNU's own scheduler.

---

## 7. Phase 5 — Extensions and report writing

**Status: not started.** The plan calls for proposed attack extensions,
proposed defenses beyond GoFetch's own Section 8, and a final report in
full research-paper format (Abstract, Introduction, Background, Related
Work, Methodology, Replication Results, Novel Findings, Proposed
Extensions, Limitations, Conclusion, References) matching the course's
required structure if one was given.

This document, together with `phase3/ASAHI_REPORT.md` and its linked
sub-reports, is the **results material** Phase 5 would draw from — it is
not itself that final paper-format deliverable. Genuinely untouched so
far: proposed extensions (e.g. applying the ProximityGating proximity
constraint to a new exploit primitive; combining the DMP channel with a
different transmission primitive; extending compound eviction sets to
other victim/attacker layouts; applying the oracle to other
constant-time primitives like ECDSA scalar multiplication) and proposed
defenses (compiler-level pointer-pattern avoidance, a runtime canary
scheme, hardware-control ideas beyond GoFetch's own Section 8).

---

## 8. Quick-reference: what's novel vs. what's replication

| Finding | Verdict | Where |
|---|---|---|
| Primitive A port beats paper's macOS accuracy | **Novel result** (explanation still open) | §5b, §6b.iv |
| Primitive B port to Linux (engineering) | **Novel** (GoFetch has no Linux artifact at all) | §5b |
| Primitive B weak-but-real leak on Linux | **Novel result** on this platform | §5b |
| Two Primitive B tuning attempts (negative) | **Novel** (nobody needed to do this on clean macOS data) | §5b |
| Address-range boundary (`AddrRangeSweep`) | **Not novel** — paper already published this for Asahi | §6b.i |
| ProximityGating (proximity, not address) | **Novel**, strongest result in the project | §6b.ii |
| ProximityGating directionality | **Novel**, extends ii further | §6b.ii |
| `pp_threshold` calibration | **Novel** measurement of a real, previously-unquantified gap | §6b.iii |
| Scheduler hard-pin test | **Novel test, null result** — honestly reported, not spun | §6b.iv |
| M4 existence sweep | **Attempted novel result, inconclusive by its own admission** | §6a |
| Phase 1 (M1 existence, Fig 4/5/Table I/Fig 9) | Not done | §3 |
| Phase 2 (GoFetch activation criteria) | Not done — tooling present, unused | §4 |
| Phase 5 (extensions, defenses, formal paper) | Not started | §7 |

---

## 9. Open questions / recommended next work

Roughly in order of how directly they follow from work already done:

1. **Validate the `pp_threshold` fix end-to-end.** Rerun Primitive B with
   a corrected value (anywhere in the measured zero-error gap, e.g.
   `120`) and check whether TPR/FPR actually improves — the calibration
   finding (§6b.iii) measured the timer/eviction-set behavior but was
   never fed back into a live attack run.
2. **Investigate *why* ProximityGating's effect is directional.** The
   magnitude and the asymmetry are both established empirically; neither
   paper nor this project has a mechanistic explanation (TLB reach? a
   prefetcher design choice to only look "ahead" in the address space?
   something else?).
3. **Resolve the M4 existence-sweep ambiguity.** Port the
   `FORCE_ADDR`-based address/proximity methodology (§6b.i-ii) to the M4
   test harness to check whether the M4's null result is an
   address-placement artifact, the same kind of confound found and fixed
   on the M1 — blocked so far by limited M4 hardware access.
4. **Do Phase 1 and Phase 2 properly on the M1** — the tooling for both
   (Augury's own binary, GoFetch's `re/` reverse-engineering scripts) is
   already in the repo and has never been run for its own sake.
5. **Phase 5**: proposed extensions and defenses, and the formal
   research-paper-format writeup, haven't been started.

---

## 10. Repository map

```
phase0_skeleton/           Phase 0 — macOS timing/pinning/eviction skeleton
augury/                    Augury's own released tooling (upstream)
  M4_sweep_results/        Phase 4a — M4 existence sweep + conclusion report (Humza-Ahmad1)
  util/linux-util.c        Linux pin_cpu/timer port (+ AUGURY_NO_PIN toggle, this project)
  augury.c                 Phase 1/4b harness (+ FORCE_ADDR for both aop and data_buffer)
phase1/                    Phase 1 — M4 turnkey setup + first-pass existence sweep (TamimH29)
phase2/GoFetch/            GoFetch's own released tooling (upstream)
  re/                      Phase 2 — GoFetch's own activation-criteria RE suite (unused so far)
  poc/                     ct-swap and other crypto-attacker PoC sources
    crypto_attacker/examples/calibrate_pp.rs   Phase 4b.iii calibration harness (this project)
phase3/
  ASAHI_REPORT.md          Primary detailed writeup for all of §5b/§6b (this project's bulk of work)
  PrimitiveA/              Phase 3 — Augury OOB-read PoC, macOS + Linux results
  PrimitiveB/              Phase 3 — GoFetch ct-swap PoC, Linux results + lever tuning
  AddrRangeSweep/          Phase 4b.i — address-range replication
  ProximityGating/         Phase 4b.ii — the proximity/directionality discovery
  PPThresholdCalibration/  Phase 4b.iii — pp_threshold calibration
  SchedulerPinTest/        Phase 4b.iv — hard-pin hypothesis test
PROJECT_REPORT.md          This document
```
