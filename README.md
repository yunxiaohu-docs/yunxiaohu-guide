# 云小狐 教程、工具与平台介绍

> 官网：[云小狐](https://www.yunxiaohu.com/) · 本仓库整理 云小狐 的使用教程、相关工具和常见问题，持续更新。

关键词：sing-box · default_network_strategy · sing-box route.final · sing-box check · sing-box action · WireGuard reserved · TUN stack · unknown field · route.default_interface · auto_detect_interface · http_client · default_interface · Mihomo -t · 配置文件检查 · Mihomo · convert-ruleset · sing-box format · JSON 配置格式化 · sing-box 配置检查 · unified-delay · proxy-providers override udp · Mihomo include-all · Clash Meta 策略组 · Mihomo proxy-server-nameserver-policy · rule-set 启动解析 · rule-providers format · geodata-mode · Mihomo 配置检查 · proxy-groups · Mihomo 规则命中

## 教程

- [sing-box default_network_strategy 怎么写：default 与 fallback 的区别及 check 验证](docs/tutorials/sing-box-default-network-strategy-check.md)
- [sing-box route.final 怎么写：默认出站最小配置与 check 验证](docs/tutorials/sing-box-route-final-default-outbound-check.md)
- [sing-box route.rules 的 action 字段怎么写：最小配置与 check 验证](docs/tutorials/sing-box-route-rules-action-check.md)
- [sing-box TUN stack 字段废弃怎么排查与迁移](docs/tutorials/sing-box-tun-stack-field-migration.md)
- [sing-box route.default_interface 单字段迁移：固定默认网卡并用 check 验证](docs/tutorials/sing-box-route-default-interface-migration.md)
- [sing-box auto_detect_interface 配置方法：TUN 模式如何验证默认网卡绑定](docs/tutorials/sing-box-auto-detect-interface-config.md)
- [sing-box download_detour 如何迁移到 http_client：远程 rule-set 配置修正](docs/tutorials/sing-box-download-detour-http-client-migration.md)
- [sing-box route.default_interface 怎么写：TUN 固定网卡配置与 check 排查](docs/tutorials/sing-box-route-default-interface.md)
- [Mihomo -t 怎么用：指定配置文件与配置目录检查](docs/tutorials/mihomo-t-config-check.md)
- [sing-box format 怎么用：先预览再写回 JSON 配置](docs/tutorials/sing-box-format-json-preview-write.md)
- [sing-box check 怎么用：启动前验证配置文件的最小排查流程](docs/tutorials/sing-box-check-config-validation.md)
- [Mihomo unified-delay 怎么写：统一延迟配置与异常排查](docs/tutorials/mihomo-unified-delay-config.md)
- [Mihomo proxy-providers override udp 怎么写：统一开启订阅节点 UDP](docs/tutorials/mihomo-proxy-providers-override-udp.md)
- [Mihomo include-all 怎么写：将订阅节点加入策略组](docs/tutorials/mihomo-include-all-proxy-group.md)
- [Mihomo rule-providers 的 format 字段怎么写：yaml 与 text](docs/tutorials/mihomo-rule-providers-format-yaml-text.md)
- [Mihomo geodata-mode 配置迁移：mmdb 与 dat 怎么选](docs/tutorials/mihomo-geodata-mode-migration.md)
- [Mihomo 规则命中排查：用最小配置验证 RULE-SET 顺序](docs/tutorials/mihomo-rule-set-minimal-verification.md)
- [订阅链接怎么导入与更新：Clash、sing-box 客户端完整指南](docs/tutorials/subscription-link-import-update-guide.md)
- [iPhone 境外 Apple ID 注册与共享账号安全下载 Shadowrocket、Nextin](docs/tutorials/iphone-overseas-apple-account-shadowrocket-nextin.md)
- [云小狐订阅购买、续费与流量包操作指南](docs/tutorials/yunxiaohu-purchase-renewal-traffic-pack-guide.md)
- [sing-box TUN 配置报错：inet4_address 如何迁移到 address](docs/tutorials/sing-box-tun-inet4-address-migrate.md)
- [新手快速开始云小狐：套餐、客户端与订阅导入](docs/tutorials/yunxiaohu-quick-start-client-subscription.md)
- [Nextin iOS 使用指南：在 iPhone 与 iPad 导入 Clash Meta 订阅](docs/tutorials/nextin-ios-clash-meta-subscription.md)
- [macOS 安装 Clash Verge：Apple 芯片与 Intel 版选择、订阅导入及代理设置](docs/tutorials/macos-clash-verge-install-config.md)
- [Android 上 Clash Meta 导入订阅与连接：安装、更新和常见报错](docs/tutorials/android-clash-meta-import-subscription-connection-guide.md)
- [Windows 上 Clash Verge Rev 订阅导入失败排查指南](docs/tutorials/windows-clash-verge-rev-subscription-import-troubleshooting.md)
- [Shadowrocket 小火箭 iPhone/iPad 订阅导入与连接排查](docs/tutorials/shadowrocket-iphone-ipad-subscription-guide.md)
- [云小狐官方客户端安装与登录教程：Windows、macOS、Android 一键连接](docs/tutorials/yunxiaohu-official-client-install-login-guide.md)
- [2026 年 10 月命令行代理配置指南：Codex、npm、pip、Git、Docker 怎么走代理](docs/tutorials/command-line-proxy-codex-npm-pip-git-docker.md)
- [2026 年 10 月代理模式指南：规则、全局、直连与 TUN 怎么选](docs/tutorials/proxy-modes-rules-global-direct-tun.md)
- [2026 年 10 月 Gemini 地区不可用排查：网页、App、Live 和图片生成怎么查](docs/tutorials/gemini-region-unavailable-troubleshooting.md)
- [2026-10-16 终端连接超时怎么办：Codex、Claude Code、Cursor 代理排查指南](docs/tutorials/codex-claude-code-cursor-timeout-proxy.md)
- [sing-box TUN 模式 DNS 劫持与连接排查教程](docs/tutorials/sing-box-tun-dns-hijack-troubleshooting.md)
- [Clash Verge Rev 导入订阅与规则模式设置教程](docs/tutorials/clash-verge-rev-subscription-rule-mode.md)
- [Clash Verge Rev 订阅导入与自动更新教程](docs/tutorials/clash-verge-rev-subscription-import-update.md)

## 工具

- [Mihomo convert-ruleset 怎么用：YAML/TXT 规则转换为 MRS](docs/tools/mihomo-convert-ruleset-mrs.md)
- [2026 年 10 月云小狐节点测速：28 个节点延迟、速度与流媒体解锁实测](docs/tools/yunxiaohu-node-speed-test-2026-10.md)

## 常见问题

- [sing-box WireGuard reserved 字段报错怎么排查](docs/faq/sing-box-wireguard-reserved-field-error.md)
- [sing-box endpoints[0].server: unknown field 怎么排查与修正](docs/faq/sing-box-endpoints-server-unknown-field.md)
- [sing-box check 报错 unknown field 怎么排查：配置字段与核心版本核对](docs/faq/sing-box-check-unknown-field.md)
- [Mihomo proxy-server-nameserver-policy：启动时 rule-set 不生效怎么办](docs/faq/mihomo-proxy-server-nameserver-policy-rule-set-startup.md)
- [Mihomo 配置检查报错怎么排查：-t、proxy-groups 与 proxy-providers](docs/faq/mihomo-config-check-proxy-groups-providers.md)
- [订阅链接泄露后的处理：分享链接轮换与接入凭证重置](docs/faq/subscription-link-leak-rotation-and-credential-reset.md)
- [每月流量怎么选：50GB、100GB、200GB、500GB 使用量估算指南](docs/faq/monthly-traffic-50gb-100gb-200gb-500gb-guide.md)
- [ChatGPT 网页版、桌面版与 App 怎么选：打不开时的排查顺序](docs/faq/chatgpt-web-desktop-app-troubleshooting.md)
- [AI 工具频繁掉线与反复登录：ChatGPT、Claude、Gemini 会话排查指南](docs/faq/ai-tools-frequent-logout-login-troubleshooting.md)
- [2026 年 10 月连不上或速度慢怎么办？云小狐连接问题排查顺序](docs/faq/2026-10-connection-troubleshooting.md)
- [2026 年 10 月 AI 工具登录失败排查：Perplexity、Grok、Midjourney 打不开怎么办](docs/faq/ai-tools-login-troubleshooting-perplexity-grok-midjourney.md)
- [2026 年 10 月 Claude unavailable 或登录不上：地区、网络与手机号验证排查](docs/faq/claude-unavailable-login-troubleshooting.md)
- [2026 年 10 月 ChatGPT 打不开怎么排查：网络、地区与浏览器逐项检查](docs/faq/chatgpt-not-loading-network-region-browser-troubleshooting.md)
- [节点延迟怎么看：Ping、RTT 与地区选择指南](docs/faq/node-latency-ping-rtt-selection.md)

## 关于 云小狐

云小狐 官网：https://www.yunxiaohu.com/
