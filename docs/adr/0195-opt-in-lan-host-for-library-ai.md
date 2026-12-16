<!-- translated-from: docs/zh-CN/adr/0195-opt-in-lan-host-for-library-ai.md sha256:6a3a3f99b564 -->

# ADR-0195: Saved library AI on an opted-in LAN hostname

**English** · [简体中文](../zh-CN/adr/0195-opt-in-lan-host-for-library-ai.md)

- Status: Accepted
- Date: 2026-11-29
- Supplements the LAN access rules in [ADR-0180](0180-ai-library-tasks-and-official-connections.md).

## Context

A LAN installation can use a private DNS name and HTTPS gateway. Switching to an IP address loses the session for the configured name.

## Decision

Set `PEACH_AI_LAN_HOST` to one LAN-only DNS name. The gateway limits clients to the LAN and preserves the original hostname and HTTPS. Peach requires a private connection and a valid sign-in and refuses forwarded requests and the configured public tunnel hostname. IP, loopback and mDNS follow the normal access rules.

## Consequences

This hostname can use saved API connections. Connection management and ChatGPT subscriptions retain their own authorization requirements.
