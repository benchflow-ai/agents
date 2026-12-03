# opencode

OpenCode over ACP. `manifest.toml`'s `install_cmd` is byte-identical to BenchFlow core's OpenCode install.

## Pinned model catalog

The install command embeds a snapshot of the [models.dev](https://models.dev) catalog (36,083 bytes, gzip and
base64 in the command). At install it is decoded, checked against SHA-256
`2e3348072e7d698ba2c5d087f73719b12db0e8f2520a0db02381c9d5a2eda89e` (a mismatch stops the install before anything is
written) and written to `/opt/runtime/share/opencode/models-dev-2026-11-14.json`. Nothing is fetched from the network
for the catalog. The snapshot is models.dev's work under the MIT License; its copyright and permission notice is in
[`LICENSE.models-dev`](LICENSE.models-dev).

## Core version

The `opencode-proxy` launcher starts only when `OPENCODE_MODELS_PATH` points at that file. BenchFlow core sets it from
v0.10.0rc4 on. Older cores (0.9.x) leave it unset when a local catalog override is in use, and the launcher then exits
with status 1; use this manifest with core 0.10.0rc4 or later.
