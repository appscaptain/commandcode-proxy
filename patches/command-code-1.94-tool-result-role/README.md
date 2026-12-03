# Command Code 1.94.0 tool-result wire compatibility

Base: `485718e9c09b627395fce30b5f3b7e679cc144c1`

Purpose: align the proxy's generated Command Code wire messages with the official `command-code@1.94.0` client. Tool results must be emitted in a dedicated `role: "tool"` message while images extracted from tool results remain in the following `role: "user"` message.

Verification:

- `npm test` — 147/147 passing.
- `test/wire.test.mjs` contains a Command Code 1.94.0 contract regression test for the exact tool-result shape.
- Live Mission Control Manager tool-flow is the production acceptance test after Dokploy deployment.
