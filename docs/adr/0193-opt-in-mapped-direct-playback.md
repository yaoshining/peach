<!-- translated-from: docs/zh-CN/adr/0193-opt-in-mapped-direct-playback.md sha256:20440259a9d6 -->

# ADR-0193: Direct playback via explicit mappings

**English** · [简体中文](../zh-CN/adr/0193-opt-in-mapped-direct-playback.md)

- Status: Accepted
- Revised by [ADR-0194](0194-opt-in-automatic-115-direct-playback.md) to support automatic lookups alongside manual mappings.

## Context

Streaming a cloud-mounted original through Peach uses server bandwidth. The STRM proxy hides the upstream location. The ledger's asset identity, favorites and watch history must survive a change in playback route.

## Decision

Disable direct playback by default. Each manual mapping binds a reviewed 115 asset's ID, source and original ledger path. After authorization, Peach asks the configured private QMediaSync endpoint for a redirect using the player's User-Agent and returns only a public HTTPS redirect. If direct playback or decoding fails, the built-in player requests a compatible plan through the existing mount. Removing a mapping disables it without changing the ledger.

## Consequences

The authorized client receives a short-lived 115 URL. Keep these URLs out of logs and public messages. Check cross-origin playback, codec support and the upstream User-Agent policy on actual clients. The mapping handles QMediaSync 115 originals.
