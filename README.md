# Magma — Cave's native I/O runtime (first slice)

Magma is Cave's planned async I/O runtime Quarry, written in native Cave. This
first slice (ADR 0080) answers the smallest question that justifies it:

> Can **one worker** wait on **many connections** at once, so a client that stalls
> mid-request does not hold up one that is ready?

Granite serves with *process* workers — one connection at a time per worker, so a
slow client occupies a whole worker until its deadline. Magma instead keeps every
connection non-blocking and waits on all of them through a single readiness
instance (`std::net` epoll, ADR 0080): a connection that goes quiet never becomes
ready and is dropped when *its own* deadline passes, while ready connections are
served immediately.

## What's here

- `src/magma.cave` — the event loop. `serve_until(lfd, budget_ms, target, epfd,
  max_ms)` multiplexes connections accepted on a listening descriptor `lfd`: each
  has `budget_ms` to deliver a complete request header block (CRLF CRLF); a
  complete request gets a fixed minimal response and is closed (**served**), a
  connection that misses its deadline is closed (**expired**). Returns a `Summary`
  (served / expired / peer-closed; `released` = all three) once `served + expired`
  reaches `target`, or after the `max_ms` safety cap.
- `app/` — a fixture server (`magma-demo <portfile> [budget_ms] [target]
  [max_ms]`): binds loopback on an ephemeral port, writes it to `<portfile>`, runs
  the loop, and prints one summary line:
  `magma served=1 expired=1 peer_closed=0 released=2 errors=0`.
- `bench/` — a comparison server (`magma-bench <mode> <portfile> <target>
  [budget_ms] [resp_extra] [sndbuf]`) serving one fixed plaintext route either with
  the Magma loop (`mode=magma`) or a Granite-style single worker (`mode=worker`:
  one connection at a time, blocking). Drive both with Cave's
  [`bench/magma_compare.py`](https://github.com/cave-language/cave/blob/main/bench/magma_compare.py) to
  compare throughput, p50/p95 latency, and peak RSS (ADR 0081). The optional second
  argument selects a parent for a private temporary directory per comparison run;
  port files and owned server processes are cleaned up on failure or interruption.
  Concurrent runs can safely use the same parent directory. Every requested fast
  and slow client must receive `HTTP/1.0 200 OK` with a single expected
  `Content-Length` and the exact body `magma\n` followed by `resp_extra` dots
  (zero for FAST, 256000 for STALL). Headers and response size are bounded, as is the response read time;
  truncated, malformed, or unexpected responses fail the workload. Otherwise the run exits nonzero with one line on stderr naming the profile
  (`FAST`/`STALL`), mode, client kind and first failure, and prints no metrics row
  for that workload or any later one. Rows already printed describe workloads that
  completed; a nonzero exit means the comparison as a whole is incomplete.

The loop carries explicit per-connection state for partial reads **and** partial
writes (ADR 0081): a request is accumulated across `recv` chunks (a CRLF-CRLF state
machine), and a response is drained across `send` calls tracked by a byte offset,
switching the connection to wait for write-readiness (`EPOLLOUT`) when a slow
reader cannot take more. So neither a client that stalls mid-request nor one that
reads its response slowly can hold up a ready connection.

This slice is deliberately minimal: **plaintext, one worker, a fixed response.**

## Build and try it

Run these from the root of a [Cave](https://github.com/cave-language/cave)
checkout, which carries this package at `packages/magma`:

```sh
cargo build --release                                            # the cave compiler
./target/release/cave build quarry/quarry.cave -o quarry-bin     # the quarry tool
./quarry-bin build --compiler ./target/release/cave \
    --manifest packages/magma/app/quarry.manifest                # builds app/quarry-out

packages/magma/app/quarry-out /tmp/magma.port 800 2 &            # one worker, 800ms budget
# Then: one client sends half a request and stalls; another sends a complete
# request and is served immediately. The stalled one is closed at its deadline.
```

The end-to-end behaviour is pinned by the Cave test
[`magma_one_worker_serves_ready_client_while_another_stalls`](https://github.com/cave-language/cave/blob/main/crates/cave-cli/tests/e2e.rs):
the ready client is served in well under the stalled client's deadline, the stalled
connection is expired and closed, and both sockets are released.

## Measured (ADR 0081)

With **no** stalls the blocking single worker is marginally faster (~12k vs ~11k
req/s). Under **slow clients** (4 slow readers), the single worker serializes —
fast-request p95 ~9.7 s, throughput ~21 req/s — while Magma is unaffected (~7.2k
req/s, p95 ~3.3 ms), at similar peak RSS. Magma helps exactly where an async model
should: keeping a server responsive when some connections are slow.

## Deferred

A per-request handler (needed before the in-Granite opt-in flag), keep-alive and
request bodies, TLS, multiple workers and thread sharing. See
[ADR 0080](https://github.com/cave-language/cave/blob/main/docs/adr/0080-magma-readiness-event-loop.md) and
[ADR 0081](https://github.com/cave-language/cave/blob/main/docs/adr/0081-magma-partial-writes-and-comparison.md).
