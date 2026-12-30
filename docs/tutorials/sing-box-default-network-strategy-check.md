> 本文由 [云小狐](https://www.yunxiaohu.com/) 整理，更新于 2026-12-30。

# sing-box default_network_strategy 怎么写：default 与 fallback 的区别及 check 验证

## 一句话结论

`route.default_network_strategy` 用于设置路由层面的默认网络接口选择策略；`default` 表示连接设备默认网络，或连接 `network_type` 指定的网络，`hybrid` 表示同时连接目标网络，`fallback` 则是在首选网络不可用或超时后尝试备用网络。修改后可以先用 `sing-box check` 检查配置结构，但检查通过不等于当前设备一定具备相应网络接口，也不等于运行时行为已经验证。

## 适用场景

本文只围绕 `route.default_network_strategy` 展开，适合以下情况：

- 配置中出现 `default_network_strategy`，但不确定它应放在什么位置；
- 不清楚 `default` 和 `fallback` 是否都代表“先用 Wi-Fi、失败后切蜂窝网络”；
- 想使用 `network_type` 指定网络类型；
- 修改配置后，希望用一个最小 JSON 文件检查字段是否能被当前 sing-box 核心解析；
- 需要区分路由层默认策略与出站自身的拨号策略。

官方拨号字段文档说明，`network_strategy` 仅支持启用了 `auto_detect_interface` 的 Android 和 Apple 图形界面客户端。可用策略包括 `default`、`hybrid` 和 `fallback`；路由配置中的 `default_network_strategy` 使用同一套策略定义。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/shared/dial/))

## 分步骤配置

### 第一步：确认字段所在位置

`default_network_strategy` 位于配置根对象的 `route` 中，不是根对象字段，也不是 `route.rules` 内的单条规则字段。基本结构如下：

```json
{
  "route": {
    "default_network_strategy": "default"
  }
}
```

在实际配置中，它通常与 `auto_detect_interface`、`default_network_type`、`default_fallback_network_type` 和 `default_fallback_delay` 一起出现在 `route` 对象内。路由文档将这些字段列为路由配置字段，并说明 `default_network_strategy` 可以被出站自身的 `network_strategy` 覆盖；如果出站设置了 `bind_interface`、`inet4_bind_address` 或 `inet6_bind_address`，路由层的默认网络策略不会生效。([sing-box.sagernet.org](https://sing-box.sagernet.org/zh-Hans/docs/configuration/route/))

### 第二步：准确理解 `default`

`default` 是默认策略。按照官方定义，它用于连接设备默认网络，或者连接 `network_type` 指定的网络。

这里最容易出现的误解，是把 `default` 直接理解成“先连接 Wi-Fi，失败后再连接蜂窝网络”。这种“首选网络不可用后进入备用网络”的关系属于 `fallback` 的含义，不应仅凭 `default` 推断出来。

因此，可以这样区分：

- 没有设置 `network_type` 时，默认使用设备的默认网络；
- 设置了 `network_type` 时，使用该字段指定的网络类型；
- `default` 本身不等于“首选网络 + 备用网络”的回退配置；
- 如果需求明确是首选网络失败后尝试其他网络，应检查 `fallback` 以及对应的 `fallback_network_type`。

官方文档还将 `network_type` 定义为用于 `default` 或 `hybrid` 的网络类型，或者用于 `fallback` 的首选网络类型。可用值包括 `wifi`、`cellular`、`ethernet` 和 `other`。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/shared/dial/))

### 第三步：区分 `hybrid` 和 `fallback`

三种策略可以按下面的方式理解：

| 策略值 | 官方定义的重点 | 不应如何理解 |
| --- | --- | --- |
| `default` | 连接设备默认网络，或连接 `network_type` 指定的网络 | 不要把它直接当成备用网络切换机制 |
| `hybrid` | 同时连接所有网络，或同时连接 `network_type` 指定的网络 | 不要把它理解为只连接一个网络 |
| `fallback` | 同时连接默认网络或指定的首选网络；首选网络不可用或超时后尝试备用网络 | 不要省略首选网络与备用网络的区别 |

如果配置目标是“只使用设备当前默认网络”，可以先围绕 `default` 验证。如果目标是“优先使用 Wi-Fi，Wi-Fi 不可用时尝试蜂窝网络”，则应围绕 `fallback`、首选网络类型和备用网络类型验证，不能只修改 `default_network_strategy` 的值。

`fallback_network_type` 只用于 `fallback` 策略，表示首选网络不可用或超时后使用的备用网络类型。官方文档说明，如果没有明确设置备用网络类型，默认会使用除首选网络以外的其他网络。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/shared/dial/))

### 第四步：编写最小配置

下面的配置只保留一个 `direct` 出站和必要的路由字段，方便先检查 JSON 结构。示例使用 `fallback`，将 `wifi` 设为首选网络，将 `cellular` 设为备用网络：

```json
{
  "log": {
    "level": "info"
  },
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "auto_detect_interface": true,
    "default_network_strategy": "fallback",
    "default_network_type": [
      "wifi"
    ],
    "default_fallback_network_type": [
      "cellular"
    ],
    "final": "direct"
  }
}
```

字段作用如下：

- `default_network_strategy`：路由层面的默认网络策略；
- `default_network_type`：在当前策略下指定默认或首选网络类型；
- `default_fallback_network_type`：使用 `fallback` 时指定备用网络类型；
- `final`：没有其他路由规则匹配时使用的出站标签；
- `auto_detect_interface`：与自动检测网络接口有关，是否支持以及如何生效要以客户端和平台文档为准。

这个示例的重点是展示字段层级和字段之间的关系，不代表所有系统都具备 Wi-Fi 与蜂窝网络接口，也不代表所有 sing-box 图形客户端都支持相同的网络策略能力。实际使用服务订阅时，可以在云小狐提供的订阅配置之外，先复制一份本地配置进行验证，避免直接修改自动生成文件后又被订阅更新覆盖。

### 第五步：使用 `sing-box check` 检查配置

将示例保存为 `config.json`，在已安装 sing-box 的环境中执行：

```bash
sing-box check -c config.json
```

sing-box 官方配置文档将 `sing-box check` 列为配置检查命令。它适合发现 JSON 格式错误、字段位置错误、字段类型不匹配或当前核心无法识别的配置项。([sing-box.sagernet.org](https://sing-box.sagernet.org/zh/configuration/))

检查通过后，还需要注意以下边界：

1. `check` 通过只表示当前核心能够检查或解析这份配置；
2. 它不能替代运行时连接测试；
3. 它不能保证设备当前存在 `wifi`、`cellular` 或其他指定网络；
4. 它不能证明出站没有设置更具体的绑定字段；
5. 它不能证明当前客户端实现了该策略的全部运行逻辑。

如果命令报错，应先确认执行的二进制文件与实际运行配置属于同一个 sing-box 环境，再检查完整配置，而不是只检查复制出来的片段。

### 第六步：合并到实际配置时逐项检查

最小配置能够通过后，再把字段合并到实际配置，建议按照以下顺序操作：

1. 确认 `default_network_strategy` 位于 `route` 对象；
2. 确认值是 `default`、`hybrid` 或 `fallback`；
3. 如果使用 `fallback`，再检查首选网络和备用网络字段；
4. 检查具体出站是否存在 `network_strategy`；
5. 检查具体出站是否存在 `bind_interface`、`inet4_bind_address` 或 `inet6_bind_address`；
6. 不要把 `default_network_strategy` 与 `default_interface` 混作同一套配置意图；
7. 合并完成后，对最终配置文件再次执行 `sing-box check`。

路由文档明确说明，出站自身的 `network_strategy` 可以覆盖路由层的 `default_network_strategy`。同时，出站绑定接口或本地地址时，路由层默认网络策略不会替代这些更具体的绑定设置。([sing-box.sagernet.org](https://sing-box.sagernet.org/zh-Hans/docs/configuration/route/))

## 常见问题

### 1. `default` 是否表示 Wi-Fi 失败后自动切到蜂窝网络？

不能这样直接理解。`default` 表示连接设备默认网络，或者连接 `network_type` 指定的网络；它本身不是“首选网络失败后尝试备用网络”的完整表达。

如果需要明确描述首选网络和备用网络，应使用 `fallback`，并检查 `default_network_type` 与 `default_fallback_network_type` 是否符合目标。不要仅把 `default_network_strategy` 改成 `default`，就认为已经完成了 Wi-Fi 到蜂窝网络的故障回退配置。

### 2. `default_network_strategy` 应写在 `route` 还是出站中？

路由层默认值写在 `route` 中，字段名是 `default_network_strategy`。如果某个出站需要单独设置策略，使用的是出站拨号字段 `network_strategy`，两者作用范围不同。

```json
{
  "route": {
    "default_network_strategy": "default"
  },
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct",
      "network_strategy": "hybrid"
    }
  ]
}
```

上面的片段只用于说明字段层级。实际配置还应保留完整的入站、出站和其他必要字段。排查时可以先删除出站级覆盖项，只验证路由层默认值，再逐项恢复。

### 3. 为什么 `sing-box check` 通过，但网络策略看起来没有生效？

因为配置检查和运行时行为是两个环节。`check` 主要用于检查配置是否能被当前核心处理，并不能证明当前平台具备指定网络，也不能代替实际连接测试。

还应检查：

- 当前客户端是否属于官方文档所述的支持范围；
- 是否满足该策略要求的 `auto_detect_interface` 条件；
- 出站是否设置了 `network_strategy` 覆盖路由默认值；
- 出站是否设置了接口或本地地址绑定；
- 是否把 `default` 误解成了 `fallback`。

### 4. `default_network_type` 和 `default_fallback_network_type` 可以随意互换吗？

不可以。前者用于 `default` 或 `hybrid`，在 `fallback` 中表示首选网络类型；后者用于 `fallback`，表示首选网络不可用或超时后尝试的备用网络类型。

例如，下面的结构表达的是“Wi-Fi 为首选、蜂窝网络为备用”：

```json
{
  "route": {
    "default_network_strategy": "fallback",
    "default_network_type": [
      "wifi"
    ],
    "default_fallback_network_type": [
      "cellular"
    ]
  }
}
```

如果把两个字段的位置或含义混淆，即使 JSON 格式正确，也可能与预期的网络选择逻辑不同。

### 5. 为什么订阅更新后，手动添加的字段消失了？

部分客户端会在订阅更新时重新生成配置文件，直接编辑生成文件可能会被覆盖。遇到这种情况，应先备份原配置，再查看客户端是否提供本地覆写、额外配置或自定义配置入口。

字段合并完成后，应检查客户端实际加载的最终配置，而不是只查看编辑器中的临时文件。确认最终文件仍包含 `route.default_network_strategy` 后，再执行：

```bash
sing-box check -c config.json
```

不要用本文的最小配置替换完整订阅配置。最小配置仅用于验证字段结构，真实配置通常还包含入站、出站、DNS、规则和客户端运行所需的其他内容。

## 参考资料

- https://sing-box.sagernet.org/configuration/shared/dial/
- https://sing-box.sagernet.org/zh-Hans/docs/configuration/route/
- https://sing-box.sagernet.org/zh/configuration/route/
- https://sing-box.sagernet.org/zh/configuration/

## 关于 云小狐

云小狐提供网络加速服务及相关客户端、订阅导入和连接排查教程，帮助用户了解不同平台上的配置操作。使用相关服务时，请根据所在地区和设备平台选择合适的客户端，并遵守当地法律法规。

官网：https://www.yunxiaohu.com/