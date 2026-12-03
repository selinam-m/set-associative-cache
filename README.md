# N-Way Set-Associative Cache

A parameterizable N-way set-associative cache in Verilog, write-back/write-allocate with true LRU
replacement, co-verified against an independent C++ reference model.

Target: Vivado simulation · 32-bit address/data, 16-byte lines, geometry set by parameter

## Overview

The cache sits between a single-request CPU port and a line-granular memory port. It is
parameterizable in address width, data width, words per line, number of sets and number of ways, so
the same RTL covers direct-mapped through fully-associative geometries by changing `NUM_WAYS` and
`NUM_SETS`.

| Parameter | Default | Meaning |
|---|---|---|
| `ADDR_WIDTH` | 32 | CPU address width |
| `DATA_WIDTH` | 32 | CPU word width |
| `LINE_WORDS` | 4 | words per line (16 B line) |
| `NUM_SETS` | 64 | sets |
| `NUM_WAYS` | 4 | ways per set |

Write policy is **write-back / write-allocate**: a store that misses pulls the line in, and dirty
lines are flushed to memory only when they are evicted. The repo's first commit was
write-through/no-allocate; the conversion is in `c8aa552`.

## Architecture

### Controller

A four-state FSM:

| State | Role |
|---|---|
`IDLE` | assert `cpu_req_ready`, latch an incoming request |
`COMPARE` | compare tags across all ways, serve a hit, classify a miss |
`WRITEBACK` | flush a dirty victim line to memory before refilling |
`ALLOCATE` | fetch the requested line from memory |

`COMPARE` is re-entered after a refill, so the hit path and the post-refill path share one piece of
logic rather than duplicating the data mux.

### Tag comparison

All ways of the indexed set are compared in parallel in a combinational loop, producing `hit` and
`hit_way`. Nothing is sequenced per-way, so associativity costs width rather than cycles.

### Replacement — true LRU

Each way holds a per-set age counter in `age_array`. On every touch (a hit, or a refill) the touched
way's age resets to 0 and every way strictly younger than it ages by one. The victim is the way with
age `NUM_WAYS-1`, with invalid ways preferred when the set is not yet full.

This is **true LRU**, not an approximation: the age vector is a full ordering of the set, so the
victim is exactly the least recently used line. The cost is `NUM_WAYS * NUM_SETS * log2(NUM_WAYS)`
bits of state and an `O(NUM_WAYS)` compare-and-increment each access.

### Latency

| Access | Cycles |
|---|---|
Hit | resolved in the `COMPARE` cycle; 2 cycles back-to-back, since the controller returns to `IDLE` to latch the next request |
Clean miss | ~14 (1 `COMPARE` + ~12 memory + 1 `COMPARE` refill) |
Miss evicting a dirty line | ~26 (adds a full `WRITEBACK` memory transaction) |

There is no pipelining and no hit-under-miss: the CPU port is single-outstanding by construction
(`cpu_req_ready` is only high in `IDLE`). That is the main thing I would change next.

## Verification

Three independent layers, because each one catches a class of bug the others miss.

### 1. Self-checking directed + random testbench — `sim/tb_cache.v`

Every read is checked against a **golden memory model** (`ref_mem`) maintained in the testbench, so
a wrong value is caught at the access that returns it rather than whenever the counters happen to
disagree. Directed phases cover conflict sets, dirty eviction and LRU ordering; then 2,000 random
ops over a 1 KB working set (mostly hits) and 2,000 over the full 64 KB range (mostly misses).

### 2. Protocol audits — the `audit` task

Counting events is not the same as the events having happened. The audit cross-checks the cache's
own reported counters against what the testbench and the memory actually did:

| Invariant |
|---|
`load_hits + load_misses` == loads the TB issued |
`store_hits + store_misses` == stores the TB issued |
line reads observed on the memory port == total misses reported |
line writes observed on the memory port == writebacks reported |

This is what caught a silent data-corruption bug: the counters were self-consistent while the data
path was not, and only the golden-memory comparison plus the bus-level audit localised it.

### 3. Reference-model co-verification — `model/` + `sim/tb_cache_trace.v`

`model/` is an independent C++ cache model. It generates an access trace, computes the expected
statistics for that trace, and emits both (`trace.hex`, `expected.hex`). The testbench replays the
trace through the RTL and compares **all seven event counters**:

| Counter | Source |
|---|---|
load hits, load misses, store hits, store misses, writebacks | RTL counter outputs |
memory line reads, memory line writes | observed on the memory port by the testbench |

Result: **2,000 accesses replayed, data and all 7 counters match the model, 0 mismatches.**

Reproducing the model regenerates the committed `expected.hex` exactly:

```
expected counters: LH=223 LM=777 SH=250 SM=750 WB=703 rd=1527 wr=703
```

## Design-Space Exploration

The C++ model is fast enough to sweep configurations over whole traces, which the RTL simulation is
not. Five traces: random over a 1 KB working set, random over 64 KB, a sequential stream, and a
32×32 matrix multiply in naive and 8×8 blocked form.

### 32×32 matrix multiply, naive (131,072 accesses)

| Config | Size | Load hit | All hit | Mem rd | Mem wr |
|---|---|---|---|---|---|
direct-mapped | 1 KB | 54.03% | 65.52% | 45,188 | 7,875 |
2-way | 2 KB | 64.03% | 73.02% | 35,360 | 756 |
direct-mapped | 4 KB | 88.53% | 91.40% | 11,273 | 5,208 |
2-way | 4 KB | **95.05%** | 96.29% | 4,868 | 502 |
4-way | 4 KB | 93.12% | 94.84% | 6,760 | 248 |
8-way | 4 KB | 88.08% | 91.06% | 11,720 | 248 |
4-way write-through | 4 KB | 93.12% | 94.84% | 6,760 | **32,768** |

Three things worth separating out, because they are easy to conflate:

**Capacity dominates associativity on this trace.** Going from 1 KB direct-mapped to 4 KB 4-way
takes the load hit rate from 54.03% to 93.12%, but most of that is the 4× capacity: at a matched
4 KB, direct-mapped already reaches 88.53%, so associativity is worth 88.53% → 93.12%. Quoting the
54 → 93 figure without saying which variable moved overstates what associativity bought.

**More ways is not monotonically better.** At a fixed 4 KB, 2-way (95.05%) beats both 4-way (93.12%)
and 8-way (88.08%). Adding ways at fixed capacity costs sets, and this access pattern cares more
about index spread than about conflict depth.

**Write-back is the large effect.** Same geometry, same hit rate, memory writes go from 32,768 to
248 — a **132× reduction** in write traffic, because the naive matmul rewrites `C[i][j]` across the
whole `k` loop and write-back absorbs every one of those into the resident line.

Blocking the matmul 8×8 raises the 4 KB 4-way load hit rate further, 93.12% → 98.19%, which is the
software-side version of the same locality argument.

## Build and Run

### C++ model and trace generation

```
cd model
make            # builds cachesim
make run        # writes trace.hex and expected.hex, prints the sweeps
```

### RTL simulation

Add `rtl/cache_nway.v`, `sim/simple_mem.v` and a testbench to a Vivado project, or run under any
Verilog simulator. `tb_cache_trace.v` takes the model output paths as plusargs and defaults to
repo-relative paths, so run it from `sim/`:

```
+TRACE=../model/trace.hex +EXPECTED=../model/expected.hex
```

## Repo Layout

```
set-associative-cache/
├── rtl/
│   └── cache_nway.v          N-way set-associative cache
├── sim/
│   ├── simple_mem.v          line-granular memory model, parameterizable latency
│   ├── tb_cache.v            directed + random, golden memory, protocol audits
│   └── tb_cache_trace.v      replays the C++ model trace, checks all 7 counters
├── model/
│   ├── cache_model.h/.cpp    independent C++ reference model
│   ├── main.cpp              trace generators and design-space sweeps
│   └── Makefile
└── README.md
```

## Limitations

- Single-outstanding CPU port, no pipelining, no hit-under-miss.
- Blocking writeback: a dirty miss serialises the flush and the refill instead of using a write
  buffer.
- `simple_mem` is a fixed-latency model, not a DRAM model with bank conflicts or row-buffer state,
  so the cycle counts above are relative rather than absolute.
- No functional coverage instrumentation; the random testing is directed-plus-random without
  coverage closure.
- Not taken through synthesis or timing closure — the LRU age-update loop across all ways is the
  obvious critical path and is untested against a real clock constraint.
