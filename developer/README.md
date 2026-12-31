# obs — developer guide

Status: draft. Generated for org-wide developer automation; review before turning this into a PR.

## Purpose

A minimal observable-wrapper toolkit. The `obsgen` codegen (subpackage `cmd/obsgen`) reads a struct and generates a trace decorator that wraps exported methods in OpenTelemetry spans and prefixes returned errors with `[Label] Method`. The runtime core is tiny: `Observer` interface and `ApplyTransform` helper. The package wires into the DI pipeline as a resource transform decorator.

## Core types

| Entity | Role |
| --- | --- |
| `Observer` | interface: `Observe() any` — returns a decorated wrapper |
| `ApplyTransform(v any) any` | if `v` implements `Observer`, returns `v.Observe()`; otherwise returns `v` unchanged |
| `obsgen -type=<Struct>` | CLI generator (flag `-type`, required): reads `.go` files in the current directory, generates `<typename_lowercase>_obs_gen.go` decorator |

## Usage

Generate the decorator with `go:generate`:

```go
//go:generate obsgen -type=Repo
```

Wire into the DI pipeline by registering `ApplyTransform` as a resource transform:

```go
res.Transform(obs.ApplyTransform)
```

When the pipeline runs `res.Transform`, each resource passes through `ApplyTransform`. If the resource implements `Observer`, the pipeline receives the trace-decorated version with enriched errors.

Example error output:

```
[card-storage] Save: empty data
```

The decorator prefixes errors as `[Label] Method: <original error>` when a method returns an error.

## Rules

1. Run `obsgen` through `//go:generate obsgen -type=StructName`.
2. If the struct has a `Label() string` method, its value is used as the span label; otherwise the label is empty.
3. Any method with a `context.Context` parameter, in any position (matched by type string), gets wrapped in a span.
4. Keep `NewResource`, `BuildConfig`, and `Observe` on the base struct — the generator omits them from the decorator; the decorator embeds `*<Type>` and delegates to it.
5. `ApplyTransform` is passive: non-`Observer` types pass through unchanged.

## Integration

- Connection point: `res.Transform(obs.ApplyTransform)` in `Pipeline.Transforms` within the app.
- Single dependency: `go.opentelemetry.io/otel` v1.44.0.
- Pass-through for `RegisterMetrics` and testdata files with prometheus are in-progress work[^1].

[^1]: Work in progress: `RegisterMetrics` pass-through and Prometheus-based testdata files — uncommitted at the time of drafting; not present in v0.20.1.
