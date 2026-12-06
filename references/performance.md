# Performance

Every project is performance-aware from its first commit. Speed is a requirement like any other: it is specified,
measured, gated in CI and reported with each change, so a regression is caught by the change that caused it rather
than found months later.

## A pinned reference

Each measured operation is compared against a **reference**: the fastest established implementation users would
otherwise choose (the incumbent library, the previous release, another runtime). Pin it to an exact published
version, used as published, never rebuilt with your own flags.

Know whether the reference is one people actually use. A ratio against an obscure or misconfigured baseline means
nothing; check before trusting it, and say which reference a number is against.

## Workloads, defined once

Define the inputs once (sizes that show the per-call cost and the per-item cost, such as 4 KB and 512 KB) and have
every user of them, unit benches, the runtime bench and size tests, load that one definition. Workloads copied into
each bench drift apart and stop measuring the same thing.

## Two loops, both with baselines

1. **Units, instruction counts.** Bench the code's own functions under an instruction counter (callgrind via
   gungraun/iai-callgrind for Rust, `valgrind --tool=callgrind` for anything native). Counts are deterministic to
   about 0.1%, so a 1% change is real. Build inputs in an uncounted setup. Add a floor that isolates the wrapped
   dependency, so the gap between floor and unit is your own overhead, which is usually where the work is.
2. **The shipped artifact in its real host.** Time and profile the built artifact in the runtime users run, against
   the reference, and break the cost down per function.

For both: save a baseline before the change, compare after, and list the functions that moved.

```sh
<bench> --save-baseline=before   # before touching code
# make the change
<bench> --baseline=before        # compare
```

## Decide on instructions, gate on ratios

- Decide on instruction counts. They do not depend on the machine or on what else is running; wall-clock time on a
  laptop or Docker Desktop varies by several percent between runs.
- Gate wall-clock ratios (yours over the reference's) in CI on a fixed runner type, in rotated, CPU-pinned trials:
  **warn** over a small margin (for example 1.1x: more than 10% slower) and **fail** over a large one (for example
  1.5x). A warning passes but the change must say why. Read a ratio against the runner it came from.
- Fail also on a different result from the reference, or on an error.
- Never loosen a gate to get a change through; fix the regression or record the measured trade-off.

## Judging a change

- Report before and after for every unit and touched operation, and name the functions that moved. A function whose
  count jumps while the total does not was only un-inlined.
- An increase needs a reason: a new check, a correctness fix, a measured trade. Otherwise the change is not done.
- Look for per-item overhead first: conversions through generic bridges, allocation per element, repeated lookups
  (see [Architecture](architecture.md#hot-paths)).
- For a UI, the equivalents are bundle size budgets and Core Web Vitals (LCP, INP, CLS) measured on a pinned device
  profile, with the same before/after reporting.
