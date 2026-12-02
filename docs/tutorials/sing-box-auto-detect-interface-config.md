> 本文由 [云小狐](https://www.yunxiaohu.com/) 整理，更新于 2026-12-02。

# sing-box auto_detect_interface 配置方法：TUN 模式如何验证默认网卡绑定

## 一句话结论

在 sing-box 配置的顶层 `route` 对象中设置 `"auto_detect_interface": true`，可以让出站连接默认绑定系统默认网卡；但仅凭 sing-box 成功启动，不能证明出站连接已经建立，必须通过实际代理请求进行验证。该字段官方列出的支持平台为 Linux、Windows 和 macOS，主要用于 TUN 场景下减少路由回环。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/))

## 适用场景

本文只处理一个字段：`route.auto_detect_interface`。它适合以下情况：

- 使用 sing-box 的 TUN 入站，并启用了 `auto_route`；
- 电脑同时存在 Wi-Fi、以太网、VPN、虚拟机或容器网卡；
- 不想手动填写 `eth0`、`en0` 或 Windows 网卡名称；
- 想先验证自动绑定逻辑，再逐步加入 DNS、规则集和其他配置；
- 配置可以启动，但仍然不确定代理请求是否真的经过了预期的出站路径。

官方 Route 文档将该字段定义为：默认把出站连接绑定到系统默认 NIC，以避免 TUN 下的路由回环。它不是监听端口、代理协议或 DNS 开关，也不会单独创建 TUN 网卡。TUN 文档则把它列为 `auto_route` 场景下可用于避免流量回环的方案之一。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/))

如果订阅来自云小狐，建议先导入客户端并确认客户端实际使用的配置内容，再单独检查 `route` 对象中是否存在该字段。不要在第一次排查时同时修改 TUN、DNS、远程规则集和多个网卡绑定选项，否则很难判断问题来自哪一层。

## 分步骤配置

### 第一步：确认字段位置和数据类型

`auto_detect_interface` 位于顶层 `route` 对象中，值是 JSON 布尔值。最小写法如下：

```json
{
  "route": {
    "auto_detect_interface": true
  }
}
```

下面两点需要特别注意：

1. `true` 不能写成字符串 `"true"`；
2. 字段应放在 `route` 下，不应放到 `tun` 入站对象内。

错误示例：

```json
{
  "tun": {
    "auto_detect_interface": true
  }
}
```

这不是官方定义的字段层级。配置文件采用 JSON 结构，`route`、`inbounds` 和 `outbounds` 是顶层对象中的不同部分。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/))

### 第二步：使用最小配置检查结构

下面配置包含一个 `mixed` 入站、一个 `direct` 出站和目标字段。`mixed` 入站同时提供 SOCKS 和 HTTP 代理服务，监听地址为 `127.0.0.1`，端口为 `2080`；`final` 指向 `direct` 出站。

```json
{
  "log": {
    "level": "info"
  },
  "inbounds": [
    {
      "type": "mixed",
      "tag": "mixed-in",
      "listen": "127.0.0.1",
      "listen_port": 2080
    }
  ],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "auto_detect_interface": true,
    "final": "direct"
  }
}
```

这份配置的第一用途是检查当前 sing-box 是否能接受字段结构并正常启动。启动成功只能说明配置被读取、入站能够尝试监听，不能说明已经发生了出站连接，也不能据此判断默认网卡绑定是否有效。

`mixed` 入站官方定义为 SOCKS4、SOCKS4A、SOCKS5 和 HTTP 服务器，因此可以使用 HTTP 代理请求触发一次真实的出站连接。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/inbound/mixed/))

### 第三步：启动后发起实际代理请求

启动 sing-box 后，不要只观察进程是否存在。请通过 `127.0.0.1:2080` 发起实际请求，例如使用 curl：

```bash
curl --proxy http://127.0.0.1:2080/ https://example.com/ -I
```

如果需要明确使用 HTTP 代理，也可以写成：

```bash
curl -x http://127.0.0.1:2080/ https://example.com/ -I
```

这一步才会让 `mixed` 入站接收到请求，并由 `final: "direct"` 选择 `direct` 出站。请求是否成功，还会受到域名解析、目标地址可达性、系统防火墙和当前网络状态影响，因此请求失败不能直接等同于 `auto_detect_interface` 写错。

验证时应分别记录三个结果：

- sing-box 是否成功启动并监听 `127.0.0.1:2080`；
- curl 是否确实连接到了本地代理端口；
- 代理请求是否完成了从入站到出站的完整链路。

如果只完成第一项，最多说明配置可以运行，不能说明字段完成了预期的网络绑定工作。

### 第四步：把最小配置放入 TUN 场景

确认 mixed 代理请求能够工作后，再将字段放入实际 TUN 配置的 `route` 对象。例如，只展示与本文字段相关的结构：

```json
{
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "address": [
        "172.19.0.1/30"
      ],
      "auto_route": true
    }
  ],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "auto_detect_interface": true,
    "final": "direct"
  }
}
```

这只是字段位置示例，不是适用于所有系统的完整 TUN 配置。TUN 权限、平台支持、地址规划和客户端实现仍需以当前系统及官方文档为准。官方说明中，`auto_route` 会把默认路由设置到 TUN；为避免流量回环，可以使用 `route.auto_detect_interface`、`route.default_interface` 或 `outbound.bind_interface` 等方案。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/inbound/tun/))

### 第五步：不要同时混用多个默认网卡方案

第一次验证时，建议只保留：

```json
{
  "route": {
    "auto_detect_interface": true
  }
}
```

不要同时加入 `route.default_interface` 来做同一项测试。官方 Route 文档明确写明，设置 `route.auto_detect_interface` 后，`route.default_interface` 不生效；如果具体出站设置了 `outbound.bind_interface`，则 `auto_detect_interface` 对该出站也不生效。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/))

因此，看到配置中同时存在多个网卡绑定选项时，应先确认实际生效规则，而不是把启动结果简单归因于某一个字段。

### 第六步：逐项恢复原配置

最小配置和一次真实代理请求都通过后，再恢复原配置，建议顺序如下：

1. 保留 `route.auto_detect_interface: true`，加入实际使用的出站配置；
2. 发起一次实际代理请求，确认入站和出站仍然连通；
3. 加入本地路由规则，再次测试；
4. 加入远程 rule-set 或其他客户端选项，单独测试下载和匹配；
5. 最后恢复 DNS、TUN 平台选项及其他高级功能。

每次只增加一类配置，并保留上一份可用文件。这样可以判断问题是字段位置、出站连接、TUN 路由，还是其他配置项导致的。

## 常见问题

### 1. sing-box 启动成功，是否代表 `auto_detect_interface` 已经验证成功？

不代表。启动成功只能说明程序能够读取配置并完成启动流程。本文的最小配置中，`mixed` 入站不会因为进程启动就自动访问外部地址；必须通过 `curl --proxy http://127.0.0.1:2080/ ...` 或其他代理客户端发起请求，才会触发一次实际出站连接。

如果没有代理请求，就没有足够依据判断默认网卡绑定是否参与了连接过程。这也是配置检查和网络行为验证的区别：前者检查结构，后者需要真实流量。

### 2. 这个字段需要填写网卡名称吗？

不需要。`auto_detect_interface` 是布尔字段，使用 `true` 开启自动检测，使用 `false` 关闭。它的作用是让出站连接默认绑定系统默认 NIC，而不是要求用户填写某个具体接口名称。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/))

如果你的目标是固定绑定某个明确网卡，应按照官方文档核对 `route.default_interface` 或出站级绑定选项的适用条件，不要把网卡名称写到 `auto_detect_interface` 中。

### 3. 为什么设置了字段，仍然出现连接失败？

先按触发阶段排查：

1. 本地 `127.0.0.1:2080` 是否真的监听；
2. curl 是否使用了正确的 HTTP 代理地址；
3. sing-box 是否收到了代理请求；
4. `direct` 出站是否能访问目标地址；
5. 系统是否存在其他 VPN、虚拟网卡或防火墙规则；
6. 是否同时配置了 `outbound.bind_interface`，导致该出站不再使用自动检测；
7. 当前配置是否已经加入了 DNS、远程规则集或其他尚未验证的功能。

该字段只处理默认网卡绑定，不能修复订阅内容错误、目标地址不可达、证书问题、权限不足或 DNS 配置错误。

### 4. `route.default_interface` 和 `auto_detect_interface` 应该怎么选？

如果希望由系统自动选择默认网卡，可以单独使用 `auto_detect_interface`。如果需要指定明确的网卡名称，则应按官方文档使用 `default_interface`，但不要把两者当作同时生效的叠加选项。官方说明明确指出，设置 `auto_detect_interface` 后，`default_interface` 不生效。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/))

实际排查时，建议先完成自动检测方案的单项验证，再根据明确的网络需求改为固定接口方案。

### 5. Android 或 iPhone 能否直接照搬这份配置？

不能直接假设可以。官方 Route 文档列出 `auto_detect_interface` 的支持平台为 Linux、Windows 和 macOS；TUN 和图形客户端还涉及平台权限、VPN 接口及客户端自身实现。移动端配置应以对应客户端和当前版本的官方文档为准，不应仅凭桌面端 JSON 示例判断可用性。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/))

## 参考资料

- <https://sing-box.sagernet.org/configuration/route/%3E
- <https://sing-box.sagernet.org/configuration/inbound/tun/%3E
- <https://sing-box.sagernet.org/configuration/inbound/mixed/%3E
- <https://sing-box.sagernet.org/configuration/%3E
- <https://sing-box.sagernet.org/configuration/schema/%3E

## 关于 云小狐

这是一个提供网络加速服务及相关客户端使用教程的平台，内容覆盖订阅导入、配置更新和常见连接问题排查。使用相关服务时，请遵守当地法律法规。

官网：<https://www.yunxiaohu.com/%3E