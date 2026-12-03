# lanesim-hostlink: a clock-crossing host link for the LaneSim tile

**Status: stage 0 (spec). No RTL yet.** This file is the plan the code will be built from.

## Why this exists

A [LaneSim](https://github.com/advaitSurajVedant/lanesim-uvm) tile runs 64 tests of a design at
once. Every simulated clock cycle, a host writes the design's inputs into the tile, starts a run,
and reads the outputs back.

On the 4-bit accumulator example this exchange costs 24 clocks out of 66 per simulated cycle
(36%, from the LaneSim README). The host also has to sit on the tile's clock, which a real host
(Ethernet, USB, a soft CPU) does not.

The host link fixes both:

- The host and the tile run on **separate clocks**.
- The host **queues commands** for one or more simulated cycles and collects results later, so
  the tile never waits for the host between operations.

## Block diagram

```mermaid
flowchart LR
  subgraph hostclk["host clock domain"]
    H["host<br/>(testbench now, AXI-Stream later)"]
  end
  subgraph link["lanesim-hostlink"]
    CF["command FIFO<br/>async, Gray-code pointers"]
    RF["result FIFO<br/>async, Gray-code pointers"]
    EX["command executor<br/>drives the tile's host port"]
  end
  subgraph tileclk["tile clock domain"]
    T["LaneSim tile<br/>row_we / row_re / start / done"]
  end
  H -- "cmd valid/ready" --> CF --> EX --> T
  T --> EX --> RF -- "rsp valid/ready" --> H
```

## Modules

| Module | Clock domain | Job |
|---|---|---|
| `sync_2ff` | destination | Two flip-flops that carry one Gray-coded pointer into the other domain |
| `async_fifo` | both | Dual-clock FIFO: valid/ready on each side, Gray-code pointers, full and empty flags |
| `cmd_executor` | tile | Pops a command, drives the tile's host port, pushes the result |
| `hostlink` | both | Top level: command FIFO + executor + result FIFO |

## Interfaces

Both host-side ports use valid/ready: a word moves on a clock edge where `valid` and `ready` are
both 1. This is the AXI-Stream rule, so a later project can wrap the port without changing it.

| Port | Direction (host side) | Width | Meaning |
|---|---|---:|---|
| `cmd_valid`, `cmd_ready` | out, in | 1 | Command handshake |
| `cmd_data` | out | 77 bits | `{op[1:0], row[10:0], data[63:0]}` |
| `rsp_valid`, `rsp_ready` | in, out | 1 | Result handshake |
| `rsp_data` | in | 66 bits | `{kind[1:0], data[63:0]}` |

Commands (proposal):

| `op` | Name | Tile action | Result sent back |
|---|---|---|---|
| 0 | `WRITE` | Write `data` to row `row` | none |
| 1 | `RUN` | Pulse `start`, wait for `done` | one word: error flag and cycle count |
| 2 | `READ` | Read row `row` | one word: the 64-bit row |

Loading the program stays on the tile's own port for now: it happens once per design and its
words are 75 bits wide.

## Verification plan

The testbench is UVM, laid out like `lanesim-uvm`: `agent/`, `env/`, `seq/`, `tests/`, one class
per file.

```mermaid
flowchart LR
  seq["sequences"] --> ca["cmd agent<br/>(host clock)"]
  ca --> dut["hostlink"]
  dut --> ra["rsp agent<br/>(host clock)"]
  dut <--> tm["tile model<br/>(tile clock)"]
  ca --> sb["scoreboard"]
  ra --> sb
  tm --> sb
```

| Feature | Test | Coverage point | Checked by |
|---|---|---|---|
| No word lost, duplicated or reordered | random traffic, both FIFOs | fill level: empty, 1, half, full-1, full | scoreboard queue compare |
| Works at any clock ratio | sweep host:tile from 1:4 to 4:1, plus unrelated phases | clock ratio bins | scoreboard |
| Backpressure | host stalls `rsp_ready`; tile busy for long runs | full reached on each FIFO; stall lengths | assertions: no write when full, no read when empty |
| Gray-code pointers | all tests | n/a | assertion: synchronized pointer changes at most 1 bit per step |
| Reset | reset one side, then the other, mid-traffic | reset while non-empty | scoreboard flush, assertions |
| Commands | each `op`, back to back, mixed | op x previous op | tile model compare |
| Planted bugs | binary pointers instead of Gray; full flag off by one | n/a | tests must fail |

## What will be measured

| Number | How |
|---|---|
| Latency, command accepted to result valid | monitor timestamps, per clock ratio |
| Throughput, words per host clock | counted over a long run |
| Clocks per simulated cycle with the link, against 24 without | accumulator workload from `lanesim-uvm` |
| FPGA resources | Yosys `synth_xilinx` |

## Layout

```
rtl/     sync_2ff, async_fifo, cmd_executor, hostlink
uvm/     agent/ env/ seq/ tests/ sva/ tb_top.sv
bench/   regression, clock-ratio sweep, synthesis
docs/    design notes
```

## Stages

| Stage | Output | State |
|---|---|---|
| 0 | This spec | in review |
| 1 | RTL first pass + smoke test | |
| 2 | UVM skeleton, one passing test | |
| 3 | Tile model + scoreboard | |
| 4 | Tests and assertions from the plan | |
| 5 | Coverage closure, planted bugs caught | |
| 6 | Measurements written into this README | |
| 7 | Review pass, tag v1.0 | |

## Decisions

| Decision | Choice | Why |
|---|---|---|
| Handshake | valid/ready on both host-side ports | Same rule as AXI-Stream; backpressure is built in |
| Word format | Framed commands (`WRITE`, `RUN`, `READ`) | The host can queue a whole simulated cycle |
| Clock crossing | Gray-code pointers through two flip-flops | One bit changes per step, so a pointer sampled mid-change is still a valid value |
| FIFO depth | 16 words, a parameter | Tests reach full and empty quickly; the benchmark sweeps 16 to 256 |
| `RUN` | One simulated cycle per command | Smallest state machine; revisit in stage 7 if the numbers call for it |
| Tile side in the testbench | A small model in stages 1 to 5, the real v1 tile in stage 6 | The link is verified on its own first |
