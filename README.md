# Advent of Code 2025 in Rust

Solving all 12 days in parallel took a median of **0.805 ms** on an Apple M3 Max.
A full run of the release binary averaged **3.5 ms**, including startup, printing the
answers, and saving them to disk.

I started this project to learn Rust. These were my first Rust solutions, written with help
from Claude Code and Codex. The runner covers both parts of Days 1–11 and the single puzzle
on Day 12. [2025 puzzle calendar](https://adventofcode.com/2025) · [Rust solutions](src/)

## Quick start

With Rust and Cargo installed, clone the repository and run all 12 days with the bundled inputs.
[Install Rust](https://rustup.rs/)

```sh
git clone https://github.com/josusanmartin/advent-25.git
cd advent-25
cargo run --release -- all
```

The runner prints answers to stdout and timings to stderr. An all-days run also writes
the answers in day order to `output/answers.txt`.

```sh
cargo run --release -- 8                         # Both parts of Day 8
cargo run --release -- 8 2                       # Day 8, part 2 only
cargo run --release -- all seq                   # Run one day at a time
ADVENT_HIDE_TIMING=1 cargo run --release -- all  # Hide solver timings
cargo test --release
```

To use your own input, replace the matching file (for example, `inputs/08.txt`) and rerun
the Cargo command. All 12 solvers use inputs embedded at compile time. [Input files](inputs/)

## Where the speedup came from

The optimization pass used Codex GPT 5.6 Sol at Max effort. On the same M3 Max, the parallel
solver time fell by **57.9%**. Both revisions ran in seven independent benchmark processes,
each measuring 100 iterations per mode. The table reports the median of the seven run medians.

| Execution across days | Before | After | Time reduction |
| --- | ---: | ---: | ---: |
| Parallel (default) | 1.91 ms | 0.805 ms | 57.9% |
| Sequential (`all seq`) | 5.10 ms | 2.34 ms | 54.1% |

The seven optimized parallel medians ranged from 0.796 to 0.996 ms. The release tests passed
and the bundled inputs produced the same answers. [Benchmark logs](work/raw_logs/) · [Verification record](work/candidates/cand_0023.result.json)

With `all seq`, the runner starts one day at a time. Day 8 and Day 10 can still use Rayon
within a day.

- Day 8 needs the 1,000 closest pairs of junction boxes for part 1 and the final connection
  for part 2. It selects the closest pairs while a separate task builds a minimum spanning
  tree to find that final connection. [Day 8 solver](src/day08.rs)
- Day 10 solves machines in parallel. For the joltage puzzle, it uses the counters' bounds
  to narrow the range of button-press counts it has to try. [Day 10 solver](src/day10.rs)

## Reproduce the measurements

For solver time, run the in-process benchmark. It uses the embedded inputs, measures each
day during the sequential pass, and reports elapsed time for the whole set in both modes.
To repeat the headline measurement, run this command seven times and take the median of the
seven values in the **Parallel** row, **Median** column under **WALL-CLOCK TIMES**. [Benchmark source](src/bin/benchmark.rs)

```sh
cargo run --release --bin benchmark
```

For end-to-end time, build the CLI and time the executable with Hyperfine. Each sample includes
process startup, Rayon initialization, printing, and writing `output/answers.txt`. The recorded
means were 3.5 ± 0.3 ms in parallel and 5.2 ± 0.2 ms with `all seq` (mean ± standard deviation).
Local timings vary with hardware and system load. [Hyperfine](https://github.com/sharkdp/hyperfine)

```sh
cargo build --release --bin advent-25
hyperfine --warmup 10 --runs 100 -N \
  './target/release/advent-25 all' \
  './target/release/advent-25 all seq'
```

### Detailed solver timings

The two snapshots below used different machines. The comparison above uses the M3 Max
for both revisions. Within each benchmark process, the last per-day row sums the statistics
for individual days. The wall-clock table uses the elapsed time of each full 12-day run.

<details>
<summary>Optimized snapshot · Apple M3 Max</summary>

Each cell is the median of that statistic across seven 100-iteration benchmark processes.

| Day | Mean | Median | Min | Max |
| --- | ---: | ---: | ---: | ---: |
| 1 | 19 µs | 18 µs | 16 µs | 114 µs |
| 2 | 11 µs | 9 µs | 7 µs | 73 µs |
| 3 | 128 µs | 124 µs | 106 µs | 294 µs |
| 4 | 291 µs | 278 µs | 228 µs | 540 µs |
| 5 | 33 µs | 31 µs | 29 µs | 85 µs |
| 6 | 94 µs | 90 µs | 74 µs | 172 µs |
| 7 | 40 µs | 38 µs | 33 µs | 90 µs |
| 8 | 763 µs | 727 µs | 689 µs | 1.48 ms |
| 9 | 576 µs | 527 µs | 492 µs | 1.13 ms |
| 10 | 307 µs | 292 µs | 220 µs | 573 µs |
| 11 | 68 µs | 63 µs | 57 µs | 117 µs |
| 12 | 124 µs | 119 µs | 109 µs | 252 µs |
| **Sum of per-day statistics** | **2.46 ms** | **2.33 ms** | **2.07 ms** | **5.13 ms** |

Wall-clock time across all 12 days

| Mode | Mean | Median | Min | Max |
| --- | ---: | ---: | ---: | ---: |
| **Parallel** | 811 µs | 805 µs | 742 µs | 1.08 ms |
| **Sequential** | 2.46 ms | 2.34 ms | 2.18 ms | 4.25 ms |

</details>

<details>
<summary>Original snapshot · Apple M3 Pro</summary>

One 100-iteration benchmark process.

| Day | Mean | Median | Min | Max |
| --- | ---: | ---: | ---: | ---: |
| 1 | 35 µs | 33 µs | 32 µs | 80 µs |
| 2 | 12 µs | 12 µs | 9 µs | 47 µs |
| 3 | 126 µs | 124 µs | 108 µs | 200 µs |
| 4 | 300 µs | 289 µs | 253 µs | 561 µs |
| 5 | 31 µs | 30 µs | 27 µs | 62 µs |
| 6 | 85 µs | 82 µs | 68 µs | 200 µs |
| 7 | 38 µs | 37 µs | 33 µs | 86 µs |
| 8 | 1.74 ms | 1.68 ms | 1.60 ms | 4.14 ms |
| 9 | 905 µs | 941 µs | 588 µs | 2.16 ms |
| 10 | 1.48 ms | 1.44 ms | 1.34 ms | 2.71 ms |
| 11 | 184 µs | 177 µs | 157 µs | 381 µs |
| 12 | 238 µs | 228 µs | 191 µs | 593 µs |
| **Sum of per-day statistics** | **5.17 ms** | **5.07 ms** | **4.41 ms** | **11.22 ms** |

Wall-clock time across all 12 days

| Mode | Mean | Median | Min | Max |
| --- | ---: | ---: | ---: | ---: |
| **Parallel** | 1.87 ms | 1.86 ms | 1.72 ms | 2.18 ms |
| **Sequential** | 5.18 ms | 5.04 ms | 4.64 ms | 9.37 ms |

</details>

## Profile Day 2

To collect more samples, repeat the Day 2 solver in one process. The profiler writes
`day2_flame.svg` (flame graph) and `day2_top.txt` (inclusive and leaf sample counts)
in the working directory.

```sh
PPROF=1 PPROF_LOOPS=1000 cargo run --release -- 2
```
