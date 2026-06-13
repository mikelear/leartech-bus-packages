# leartech-bus-packages

Service-specific Go packages for the leartech messaging bus. Verbatim fork of
`spring-financial-group/mqube-go-packages` with module paths renamed.

## Submodules

- `notificationservice/v8` — notification HTTP client (forked from
  `mqube-go-packages/notificationservice/v8@v8.30.0`). Used by maestro for
  Slack alerting; stubbed at the call site in maestro for now.

Additional submodules can be added on demand when consumers need them.
