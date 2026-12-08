# Tsuki / Hono baseline

Run from the repository root after `pnpm install`:

```sh
pnpm bench --output results/baseline.json
```

`--output` is relative to `benchmarks/`. Without it, the benchmark only prints its results.
For a quick correctness check:

```sh
pnpm bench --rounds 1 --duration 0.2 --warmup 0.1 --concurrency 2
```

The defaults are six rounds, 32 keep-alive connections, one second of warmup per route,
and three seconds of measurement per route. They can all be overridden:

```sh
pnpm bench --rounds 6 --duration 5 --warmup 2 --concurrency 32
```

## What is measured

Both implementations use the same Hono version and `@hono/node-server` adapter,
listening on `127.0.0.1`. Each server runs in a separate child process from the load
generator. Tsuki and Hono run one at a time; their order and route order alternate
between rounds. Startup and compilation are outside the measurement.

| Route        | Hono                                       | Tsuki                                      |
| ------------ | ------------------------------------------ | ------------------------------------------ |
| `GET /json`  | `context.json()` with a small object       | Controller returns the identical object    |
| `POST /json` | `context.req.json()` then `context.json()` | `@Body()` then return the identical object |

The POST body is 1,077 bytes, including a 1,024-character string. Tsuki uses its
default request context, DI, argument handling, response conversion, and enhancer
pipeline. Neither implementation adds application guards, pipes, interceptors,
database calls, or a validation schema. Framework startup logs are suppressed.
The decorators are applied through their public functions so that the benchmark
does not require an additional decorator compiler. Tsuki's source is compiled to
JavaScript by the repository's existing `tsdown` build tool before running.

Every HTTP response must have status 200, a JSON content type, and the exact
expected body. Any incorrect response, timeout, or nonzero server shutdown aborts
the benchmark. Requests use one outstanding request per connection, with no
HTTP pipelining. Latency covers client request start through complete response
body receipt. Throughput includes the time needed for in-flight requests to finish.

The summary takes the median of the per-round throughput and latency percentiles;
its p95 is the median of each round's p95, rather than a pooled percentile.

```text
Throughput drop (%) = (1 - Tsuki requests/s / Hono requests/s) × 100
```

The JSON output records every round, configuration, CPU, OS, Node, and resolved
library versions. These are local HTTP baselines: the load generator, adapter,
network stack, and body consumption are included, and they can limit throughput.
They do not isolate the cost of the framework or predict an application with
database work, authentication, TLS, Redis, or Zod validation.

## Recorded result

The measurements and environment for the security-fixed worktree are in
[`results/baseline.json`](results/baseline.json), recorded on 2026-10-14 (UTC+8)
before the package version bump. Environment: Apple M4 Max, arm64, 16 CPU cores,
Node 24.18.0, Darwin 27.0.0, Hono 4.13.13, and `@hono/node-server` 1.19.17.
Configuration: six rounds, 32 connections, one-second warmup, three-second sample.

| Route     | Hono requests/s | Tsuki requests/s | Throughput drop | Hono p50 / p95 | Tsuki p50 / p95 |
| --------- | --------------: | ---------------: | --------------: | -------------: | --------------: |
| GET JSON  |          59,181 |           47,922 |       **19.0%** | 0.52 / 0.88 ms |  0.62 / 1.15 ms |
| POST JSON |          42,062 |           28,869 |       **31.4%** | 0.69 / 1.35 ms |  1.03 / 1.60 ms |

Median p50 latency increased by 21.0% for GET and 49.0% for POST. Round three
slowed substantially for both implementations; the cause was not profiled.
It is retained in the raw results, and the table uses the six-round medians.
All responses and server shutdowns passed the assertions.

## Optimization rerun

The request pipeline now caches route decorator metadata, skips empty enhancer
paths, and avoids creating a default response before generating JSON. Request
context retains AsyncLocalStorage isolation with fewer Promise wrappers. Global
enhancer additions remain live, and decorator enhancers respect DI lifetimes.

On 2026-10-14, the unmodified `v0.0.6` benchmark server was built and frozen before
the optimization. That server and the optimized server were measured consecutively
with the same runner, runtime, dependencies, and six-round configuration above.
Each set includes its own Hono control. Builds, tests, and profiling were idle
during measurement. Both measurements preceded the package version bump.

| Route     | Before Tsuki req/s | After Tsuki req/s | Tsuki throughput gain | Before gap to Hono | After gap to Hono | After Hono req/s |
| --------- | -----------------: | ----------------: | --------------------: | -----------------: | ----------------: | ---------------: |
| GET JSON  |             45,424 |            56,332 |             **24.0%** |              21.2% |          **1.6%** |           57,231 |
| POST JSON |             27,463 |            36,946 |             **34.5%** |              31.8% |          **7.1%** |           39,782 |

After optimization, Hono/Tsuki p50 latency was 0.53/0.52 ms for GET and
0.71/0.78 ms for POST; p95 was 0.92/1.00 ms and 1.42/1.50 ms respectively.
The first round of the before run had a substantial slowdown in both servers;
all rounds are retained and the table uses medians. The cause was not profiled.
These whole-HTTP results retain the client and local-machine limits described
above; a 1.6% gap does not measure isolated framework CPU cost.

Raw measurements: [before-optimization.json](results/before-optimization.json)
and [optimized.json](results/optimized.json). Every response and server shutdown
passed the assertions in both runs. For another run of the current code:

```sh
pnpm bench --output results/optimized.json
```

## Response fix and adapter upgrade

The response compatibility fix and dependency upgrades were measured on
2026-10-14 with the same six-round configuration. Both implementations now use
`@hono/node-server` 2.1.5 and Hono 4.13.13. Builds, tests, and profiling were idle
during the measurement. The raw environment reports Tsuki 0.0.7 because this run
preceded the 0.0.8 version bump.

| Route     | Hono req/s | Tsuki req/s | Throughput drop | Hono p50 / p95 | Tsuki p50 / p95 |
| --------- | ---------: | ----------: | --------------: | -------------: | --------------: |
| GET JSON  |     56,987 |      57,174 |           -0.3% | 0.53 / 0.94 ms |  0.52 / 0.99 ms |
| POST JSON |     51,205 |      51,446 |           -0.5% | 0.57 / 1.10 ms |  0.56 / 1.06 ms |

Treat these small differences as local measurement noise. These results compare
the current Tsuki and Hono HTTP paths; the adapter changed since the previous
recording, so changes between recordings cannot be attributed solely to Tsuki.
The client, network stack, and machine load remain part of the measurement.

Raw measurements: [response-fix.json](results/response-fix.json). All response and
server shutdown assertions passed. Reproduce with:

```sh
pnpm bench --output results/response-fix.json
```

## Hono 5

Hono 4.13.24 and Hono 5.0.0 were measured consecutively on 2026-12-08 (UTC+8) with
the same runner and six-round configuration, before the package version bump.
Only the `hono` version differs between the two runs; both use `@hono/node-server`
2.1.11. Environment: Apple M4 Max, arm64, 16 CPU cores, Node 26.12.1, Darwin 27.2.0.
Builds, tests, and profiling were idle during measurement.

| Hono    | Route     | Hono req/s | Tsuki req/s | Throughput drop | Hono p50 / p95 | Tsuki p50 / p95 |
| ------- | --------- | ---------: | ----------: | --------------: | -------------: | --------------: |
| 4.13.24 | GET JSON  |     59,029 |      58,806 |            0.4% | 0.51 / 0.83 ms |  0.51 / 0.94 ms |
| 4.13.24 | POST JSON |     55,185 |      55,466 |           -0.5% | 0.53 / 1.03 ms |  0.52 / 1.00 ms |
| 5.0.0   | GET JSON  |     58,640 |      58,849 |           -0.4% | 0.52 / 0.84 ms |  0.51 / 0.95 ms |
| 5.0.0   | POST JSON |     55,374 |      55,327 |            0.1% | 0.53 / 1.03 ms |  0.52 / 1.00 ms |

Between the two Hono versions, throughput changed by less than 1% on both routes
for both implementations; treat this as local measurement noise. Whole-HTTP runs
include the adapter and client, so they do not isolate Hono 5's internal changes.

Raw measurements: [hono-4.13.24.json](results/hono-4.13.24.json) and
[hono-5.0.0.json](results/hono-5.0.0.json). All response and server shutdown
assertions passed. Reproduce with:

```sh
pnpm bench --output results/hono-5.0.0.json
```
