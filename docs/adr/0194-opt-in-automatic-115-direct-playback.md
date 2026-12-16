<!-- translated-from: docs/zh-CN/adr/0194-opt-in-automatic-115-direct-playback.md sha256:b17b0f1646b3 -->

# ADR-0194: Optional automatic 115 direct playback

**English** · [简体中文](../zh-CN/adr/0194-opt-in-automatic-115-direct-playback.md)

- Status: Accepted
- Date: 2026-11-19
- Revises [ADR-0193](0193-opt-in-mapped-direct-playback.md) to add automatic lookups. Reviewed manual mappings take priority.

## Context

Users can play newly scanned 115 originals directly without creating a mapping per file. Peach continues to use its ledger for asset identity, paths, favorites and watch history.

## Decision

Automatic lookup starts disabled. Configure a 115 account, a Windows-shaped ledger source root and a trusted QMediaSync endpoint. At playback, Peach computes the relative path and sends it with the ledger size. The endpoint checks the authorized account, root, exact path, file type and size. Peach validates the returned file identifier, size and pickcode. Keep the dedicated token and temporary links out of logs. Restrict the request to a trusted isolated network or use TLS.

Peach caches the pickcode in process for up to 60 seconds, separated by source, asset, path, size and resolver settings. It resolves the direct URL for the player's User-Agent and never persists the URL. Files replaced with the same path and size may match. Lookup is not a permanent identity assertion.

The player requests a compatible mount plan if direct lookup or playback fails. Without a playback session, the server tries the mount. Successful fallback depends on the mount and client. Removing or disabling automatic lookup preserves the ledger, media, manual mappings and viewing history.

## Verification

Isolated tests cover authorization, source roots, the resolver contract, caching, User-Agent and fallback. Real cloud access and NAS playback are checked independently.
