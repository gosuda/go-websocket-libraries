# go-websocket-libraries

Go WebSocket Library Comparison

**Libraries Benchmarked:**

- https://github.com/gorilla/websocket
- https://github.com/lxzan/gws
- https://github.com/gobwas/ws
- https://github.com/lesismal/nbio
- https://github.com/coder/websocket

**Latest Benchmark Results:**

<!-- BENCHMARK_TABLE_START -->
**Last Updated:** Mon, 30 Nov 2026 12:19:49 UTC

| Library                                         | Version         | Throughput (MB/s) | Avg Latency (ms) |
| ----------------------------------------------- | --------------- | ----------------- | ---------------- |
| [coder/websocket](https://github.com/coder/websocket) | v1.8.15 | 205.16 | 37.81 |
| [gobwas/ws](https://github.com/gobwas/ws) | v1.5.0 | 253.03 | 30.70 |
| [gorilla/websocket](https://github.com/gorilla/websocket) | v1.5.3 | 570.18 | 13.57 |
| [lesismal/nbio](https://github.com/lesismal/nbio) | v1.7.2 | 252.72 | 30.68 |
| [lxzan/gws](https://github.com/lxzan/gws) | v1.10.2 | 727.06 | 10.71 |
<!-- BENCHMARK_TABLE_END -->

**Performance Over Time: Throughput (MB/s):**

![Benchmark Performance Graph](benchmark_performance.png)
## Benchmark environment

On 2026-11-26, measurement moved from GitHub-hosted `ubuntu-latest` to `depot-ubuntu-24.04`. Results recorded before and after that date use different machines. Do not interpret a change across that boundary as a library improvement or regression.

The publisher runs on explicit workflow dispatch and checks out current `main`. Automatic weekly runs are disabled. Workflow dispatch is supported by the [GitHub workflow provenance build type](https://github.com/actions/buildtypes/blob/main/workflow/v1/README.md). The attestation keeps the workflow's triggering revision and identifies the measured source in the dependency named `benchmarkSource`, whose URI contains its immutable commit. Consumers select that name instead of relying on dependency order. The result bundle includes the dependency files used for the measurement. Runs using this workflow share a non-cancelling publisher group, with pending refreshes coalesced. Reruns of older, immutable workflow definitions can still overlap; ordinary non-forced pushes reject stale histories. Depot runtime and billing savings have not been measured.

