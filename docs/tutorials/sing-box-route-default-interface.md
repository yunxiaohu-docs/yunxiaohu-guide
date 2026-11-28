> 本文由 [云小狐](https://www.yunxiaohu.com/) 整理，更新于 2026-11-28。

# sing-box route.default_interface 怎么写：TUN 固定网卡配置与 check 排查

## 一句话结论

如果你在 Linux、Windows 或 macOS 上使用 sing-box 的 TUN 入站，并希望出站连接默认绑定到指定网卡，可以在顶层 `route` 对象中设置 `default_interface`；如果配置文件保存在本地，应使用带 `-c` 参数的 `sing-box check -c /实际路径/config.json` 检查这份文件，而不是只执行未指定文件的检查命令。`default_interface` 与 `auto_detect_interface` 不能按“自动识别失败后再回退到固定网卡”的方式理解：官方说明是，设置了 `auto_detect_interface` 时，`default_interface` 不生效。([sing-box Route 官方文档](https://sing-box.sagernet.org/configuration/route/))

## 适用场景

本文只处理一个配置字段：`route.default_interface`，并补充与它直接相关的配置文件检查命令。它适合以下场景：

- 使用 sing-box TUN 入站，并需要避免 TUN 自动路由形成回环；
- 设备同时存在以太网、Wi-Fi、虚拟网卡或其他 VPN 网卡；
- 希望出站连接默认使用一张明确的物理网卡；
- 修改配置后，想确认检查命令确实读取了刚保存的那个 JSON 文件；
- 日志中出现与默认网卡、路由或出站连接有关的错误，需要先排除字段位置和接口名称问题。

官方 Route 配置将 `default_interface` 定义为默认绑定到指定网卡的字段，支持平台列为 Linux、Windows 和 macOS，主要用途是在 TUN 场景下避免路由环路。该字段位于顶层 `route` 对象中，不属于 TUN 入站，也不属于某一个具体 outbound。([sing-box Route 官方文档](https://sing-box.sagernet.org/configuration/route/))

如果你的配置没有使用 TUN 或类似的自动路由场景，通常不需要为了“固定网卡”随意添加该字段。绑定到不存在、已断开或不是当前默认出网路径的接口，可能使 sing-box 无法连接代理服务器。

## 分步骤配置

### 第一步：确认系统实际使用的网卡名称

`default_interface` 的值必须是系统识别到的网络接口名称。它不是 Wi-Fi 名称、路由器 SSID、代理节点名称，也不是订阅名称。不要直接照抄网上的 `eth0` 或 `en0`，应先从本机命令输出中确认。

#### Linux

查看接口列表：

```bash
ip link
```

查看默认路由当前使用的接口：

```bash
ip route
```

也可以进一步查询访问某个目标地址时使用的路径：

```bash
ip route get 1.1.1.1
```

输出中常见类似 `dev eth0` 的内容，其中 `eth0` 只是示例。实际环境中也可能是 `ens18`、`enp3s0` 或其他名称，应以命令输出为准。

#### macOS

查看默认路由：

```bash
route get default
```

查看硬件端口与设备名的对应关系：

```bash
networksetup -listallhardwareports
```

macOS 上常见设备名可能是 `en0` 或 `en1`，但不同设备和网络状态可能不同。最终填写的是系统接口设备名，而不是“Wi-Fi”等服务显示名称。

#### Windows

在 PowerShell 中查看网络配置：

```powershell
Get-NetIPConfiguration
```

查看网络适配器名称和状态：

```powershell
Get-NetAdapter
```

Windows 中的接口别名可能包含空格、中文或自定义名称，应完整复制系统显示的名称。不要仅根据 Linux 或 macOS 示例推断 Windows 的接口值。

### 第二步：在 `route` 下添加字段

官方配置结构中，`default_interface` 位于 `route` 对象内，值为字符串。一个只展示相关结构的写法如下：

```json
{
  "route": {
    "default_interface": "eth0"
  }
}
```

其中 `eth0` 只是示例，必须替换为本机实际接口名。JSON 字符串需要使用双引号，不能写成下面这样：

```json
{
  "route": {
    "default_interface": eth0
  }
}
```

如果字段放在 `inbounds` 的 TUN 对象内，或者直接放在配置文件根部，都不是官方 Route 结构中的正确位置。sing-box 使用 JSON 配置，顶层结构包含 `inbounds`、`outbounds` 和 `route` 等对象；`default_interface` 应作为 `route` 的成员出现。([sing-box 配置总览](https://sing-box.sagernet.org/configuration/))

### 第三步：不要把它当作自动识别的回退值

官方同时提供了 `auto_detect_interface` 和 `default_interface`。前者用于默认绑定系统默认网卡，后者用于默认绑定指定网卡；Route 文档明确说明，设置 `auto_detect_interface` 后，`default_interface` 不生效。([sing-box Route 官方文档](https://sing-box.sagernet.org/configuration/route/))

因此，固定网卡时可以只保留：

```json
{
  "route": {
    "default_interface": "eth0"
  }
}
```

如果你的配置中已经有下面这一项：

```json
{
  "route": {
    "auto_detect_interface": true,
    "default_interface": "eth0"
  }
}
```

不要把它理解为“优先自动识别，失败后使用 `eth0`”。根据官方字段说明，启用 `auto_detect_interface` 时，`default_interface` 不生效。若目标是固定接口，应移除自动识别配置或将其关闭；若目标是跟随系统默认网卡，则使用自动识别逻辑，不要同时期待固定接口字段覆盖它。

还要检查具体 outbound 是否设置了 `bind_interface`。Dial Fields 文档将 `bind_interface` 定义为出站级别的网卡绑定字段。如果某个 outbound 自己指定了绑定接口，就不能仅凭 `route.default_interface` 推断该 outbound 一定会使用全局默认接口。([sing-box Dial Fields 官方文档](https://sing-box.sagernet.org/configuration/shared/dial/))

### 第四步：放入完整配置中的正确位置

下面是一个用于说明字段位置的最小 JSON 示例：

```json
{
  "$schema": "https://sing-box.sagernet.org/schema.json%22,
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
    "default_interface": "eth0"
  }
}
```

这个示例只用于展示 JSON 层级。TUN 地址、出站类型、接口名称和其他路由选项，都需要根据本机环境与已安装版本调整。示例中的 `eth0` 不能直接复制到所有 Linux、Windows 或 macOS 设备。

如果你使用云小狐提供的订阅或自建 sing-box 配置，应先将客户端生成的配置保存为本地文件，再确认该文件允许手工编辑后添加字段。不要把 `default_interface` 直接追加到订阅链接本身。远程配置更新后，客户端可能重新生成配置，因此需要重新确认字段是否仍然存在。

### 第五步：使用指定配置文件执行 `sing-box check`

sing-box 官方配置总览提供了 `sing-box check` 检查命令；同时，官方更新日志说明 sing-box 支持使用 `--config` 或简写 `-c` 指定配置文件。要检查刚刚保存的具体文件，应明确写出文件路径：([sing-box 配置总览](https://sing-box.sagernet.org/configuration/)) ([sing-box 更新日志](https://sing-box.sagernet.org/changelog/))

```bash
sing-box check -c /path/to/config.json
```

例如，配置文件位于当前目录的 `config.json`，可以执行：

```bash
sing-box check -c ./config.json
```

Windows PowerShell 示例：

```powershell
sing-box check -c .\config.json
```

这里的 `/path/to/config.json` 和 `./config.json` 只是路径写法示例，必须替换为实际文件位置。不要只执行：

```bash
sing-box check
```

然后把检查结果直接当成“刚保存的配置已经验证”。未指定文件时，实际读取方式可能取决于当前安装版本、启动目录或其他默认配置设置；明确使用 `-c` 可以减少检查错文件的风险。如果当前版本的命令行帮助信息与本文示例不同，应先执行：

```bash
sing-box check --help
```

并以已安装版本的帮助信息为准。

`sing-box check` 主要用于发现配置解析、JSON 结构或字段问题，不能证明系统中一定存在同名网卡，也不能证明该网卡当前有可用网关。因此，检查通过后仍需确认接口状态和实际连接结果。

### 第六步：按顺序排查检查通过后的问题

如果 `sing-box check -c` 报 JSON 解析错误，先检查逗号、双引号、括号以及字段值类型。

如果提示未知字段或字段位置错误，确认 `default_interface` 是否位于顶层 `route` 对象中，而不是 TUN 入站、outbound 或配置根部。

如果配置检查通过但启动后仍无法连接，按以下顺序核对：

1. `default_interface` 的名称是否与系统命令输出完全一致；
2. 该接口是否处于启用状态；
3. 系统默认路由是否仍然经过该接口；
4. 配置中是否启用了 `auto_detect_interface`；
5. 具体 outbound 是否单独设置了 `bind_interface`；
6. 客户端是否在启动时重新生成或覆盖了本地配置。

不要在还没有确认字段位置和接口名称之前，立即加入 DNS、规则集或多组路由规则。一次只修改一个变量，更容易判断问题来自配置语法、网卡状态还是客户端覆盖行为。

## 常见问题

### 1. `default_interface` 应该填写什么？

应填写操作系统实际识别到的网络接口名称，例如 Linux 中可能是 `eth0`，macOS 中可能是 `en0`，Windows 中则应以 `Get-NetAdapter` 显示的接口别名为准。它不是 Wi-Fi 的 SSID，也不是代理节点名称。示例名称只能作为格式参考，不能代替本机检查。

### 2. 为什么设置了 `default_interface`，它却没有生效？

首先检查是否设置了 `route.auto_detect_interface`。官方文档的表述是：设置 `auto_detect_interface` 后，`default_interface` 不生效。这里应理解为自动识别配置影响固定接口配置，而不是“设置 `default_interface` 后它自己随机失效”。固定接口时，应避免同时启用自动识别；如果具体 outbound 设置了 `bind_interface`，还要按该 outbound 的配置继续核对。([sing-box Route 官方文档](https://sing-box.sagernet.org/configuration/route/)) ([sing-box Dial Fields 官方文档](https://sing-box.sagernet.org/configuration/shared/dial/))

### 3. 把 `default_interface` 写进 TUN 入站可以吗？

不可以。它属于顶层 `route` 配置。TUN 入站中的 `auto_route` 是入站相关字段，而 `default_interface` 是路由层面的默认网卡字段。放错位置可能导致 `sing-box check -c` 报字段未知、结构不符合预期或配置无法启动。

### 4. 为什么直接执行 `sing-box check`，没有检查我刚改的文件？

因为命令没有明确指定配置文件。对于已经保存到本地的配置，建议使用：

```bash
sing-box check -c /实际路径/config.json
```

`-c` 是 `--config` 的简写。官方更新日志说明 sing-box 支持使用该参数加载配置文件；如果当前安装版本的帮助输出存在差异，应使用 `sing-box check --help` 核对实际语法。([sing-box 更新日志](https://sing-box.sagernet.org/changelog/))

### 5. `sing-box check -c` 通过后，是否代表网卡配置一定正确？

不代表。检查命令主要验证配置文件能否被读取和解析，不能替代操作系统层面的网卡检查。你仍然需要确认接口名称真实存在、接口已启用，并且系统能够通过它访问默认网关。配置检查通过但连接失败时，应先回到系统接口和路由表排查。

### 6. Android 能否直接照抄 `eth0` 或 `en0`？

不能直接照抄。官方 Route 文档列出的 `default_interface` 支持平台是 Linux、Windows 和 macOS，并未将 Android 列在该字段的支持平台中。因此，Android 用户应根据所使用客户端和对应平台文档核对配置，不要把桌面系统接口示例直接套用到 Android。([sing-box Route 官方文档](https://sing-box.sagernet.org/configuration/route/))

### 7. 如何让编辑器提示配置字段？

sing-box 提供 JSON Schema。配置文件可以使用官方 Schema 地址：

```json
{
  "$schema": "https://sing-box.sagernet.org/schema.json%22
}
```

从 sing-box 1.14.0 起，官方文档还提供了根据当前安装二进制生成 Schema 的命令：

```bash
sing-box schema -o schema.json
```

如果你需要与本机编译特性保持一致，应优先参考当前安装版本生成的 Schema，而不是仅凭网络示例判断字段是否存在。([sing-box JSON Schema 官方文档](https://sing-box.sagernet.org/configuration/schema/))

## 参考资料

1. sing-box Route 配置文档：<https://sing-box.sagernet.org/configuration/route/%3E
2. sing-box 配置总览：<https://sing-box.sagernet.org/configuration/%3E
3. sing-box Dial Fields 文档：<https://sing-box.sagernet.org/configuration/shared/dial/%3E
4. sing-box JSON Schema 文档：<https://sing-box.sagernet.org/configuration/schema/%3E
5. sing-box 更新日志：<https://sing-box.sagernet.org/changelog/%3E

## 关于 云小狐

云小狐提供网络加速服务及相关客户端、订阅导入和连接排查说明，帮助用户按设备和使用场景整理配置。使用相关服务时，请先核对客户端支持的配置格式，并遵守当地法律法规。

官网：<https://www.yunxiaohu.com/%3E