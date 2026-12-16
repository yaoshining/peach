# ADR-0195：馆藏 AI 使用指定的局域网主机名

[English](../../adr/0195-opt-in-lan-host-for-library-ai.md) · **简体中文**

- 状态：已采纳
- 日期：2026-11-29
- 关系：补充 [ADR-0180](0180-ai-library-tasks-and-official-connections.md) 的局域网访问规则。

局域网部署可能使用内部 DNS 和 HTTPS 网关。用户已在这个地址登录，切换到 IP 会更换浏览器会话。

`PEACH_AI_LAN_HOST` 可登记一个局域网专用 DNS 主机名。网关须以连接来源限制访问，并保持原主机名和 HTTPS。Peach 验证私网连接、HTTPS 和有效登录，拒绝转发请求头与配置的公网隧道主机名。未登记时沿用 IP、回环和 mDNS 规则。

该主机名可以使用已保存的 API 连接。AI 连接管理沿用原入口，ChatGPT 订阅继续限本机回环。
