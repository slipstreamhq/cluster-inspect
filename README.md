# glommio-cluster-inspect

Pure-Rust `#![no_std]` + `alloc`, `#![forbid(unsafe_code)]` cluster inspection schema, configurable [`AdminConfig`], and Prometheus exposition formatter shared across:

- **Bare-metal UEFI** (`glommio-metal-cluster-core`, `glommio-metal-node`, `MetalAsyncService`)
- **Linux `io_uring` Glommio** (`glommio-actors-http`)
- **Tokio** (`actors-tokio`)
- **Flink-inspired live observer UI** (`glommio-cluster-observer`)

## Endpoints

By default `AdminConfig` serves three collision-free endpoints under `/_glommio` (either on dedicated internal port `:9644` or mounted on an application listener):

- `<prefix>/cluster` (`application/json`): [`ClusterInspectSnapshot`]
- `<prefix>/metrics` (`text/plain; version=0.0.4; charset=utf-8`): [`format_prometheus_metrics`]
- `<prefix>/health` (`application/json`): [`HealthInspect`]

## License

Dual-licensed under `Apache-2.0 OR MIT`.
