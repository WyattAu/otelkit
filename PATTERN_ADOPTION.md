# PATTERN_ADOPTION

otelkit's declared relationship to the WyattAu pattern canon
(`WyattAu/pattern-standards`). Format: `references/adoption-format.md`
in the canon. Validated by `scripts/adoption-check.py`.

| Pattern | Status | Evidence |
|---|---|---|
| P63 | adopted | src/lib.rs:226 (W3C TraceContextPropagator installed as the global propagator; comment names the orphan-root-span failure mode; gated on the otlp feature) |
| P50 | adopted | tests/wire_otlp.rs:22 (loopback OTLP/HTTP receiver asserts the real export shape; tests/wire_sentry.rs and tests/wire_prometheus.rs apply the same discipline) |
| P66 | adopted | .github/workflows/mutation.yml (weekly cargo-mutants; equivalent survivors triaged in mutants-equivalent.txt) |
| P62 | partial | src/lib.rs:49 (TelemetryGuard Drop flushes and shuts down providers; drains in-flight exporter batches, not request work) |
| T13 | partial | src/config.rs:75 (knob parsing isolated and child-process tested) against src/lib.rs:219 (imperative init shell; export-path validation still lives in the shell) |

## Notes

- Patterns with no relationship to this crate are omitted rather than
  rowed: P42 (library, not a service; it installs providers and emits
  no events of its own), P30 (no in-memory recorder), and P45 (the kit
  defines no SLOs; consumers own alerting).
