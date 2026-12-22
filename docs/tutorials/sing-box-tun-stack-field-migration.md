> 本文由 [云小狐](https://www.yunxiaohu.com/) 整理，更新于 2026-12-22。

# sing-box TUN stack 字段废弃怎么排查与迁移

## 一句话结论

如果 `sing-box check` 或启动日志提示 TUN 配置中的 `stack` 字段已废弃，通常不需要把它改成另一个字段；按照 sing-box 官方迁移说明，直接删除 `stack`，再用同一个版本的 `sing-box check` 验证配置即可。官方文档说明，`stack` 自 sing-box 1.15.0 起废弃，并计划在 1.17.0 移除；移除后将使用 sing-tun 自带的 TCP/IP 协议栈。([sing-box.sagernet.org](https://sing-box.sagernet.org/zh/migration/))

## 适用场景

本文只处理一个字段：TUN 入站中的 `stack`。适合以下情况：

- 配置文件能够被正常解析，但检查结果出现 `stack` 相关的废弃提示；
- 配置文件在更新 sing-box 后无法启动，错误位置指向 `inbounds` 下的 TUN 配置；
- 旧教程或旧客户端生成的配置仍然包含类似 `"stack": "system"`、`"stack": "gvisor"` 或 `"stack": "mixed"` 的内容；
- 你想在导入云小狐订阅或其他 sing-box 配置后，先完成单字段迁移，再继续排查其他问题。

本文不讨论 DNS、TUN 地址、路由网卡绑定、代理协议和订阅转换问题。这样可以避免把多个变量混在一起，便于确认这次修改是否只影响 `stack` 字段。

## 分步骤排查与迁移

### 第一步：确认实际执行的是哪个 sing-box

先不要直接修改配置。不同客户端、不同系统服务或不同终端，可能调用的是不同的 sing-box 二进制文件。先查看当前命令对应的版本：

```bash
sing-box version
```

如果系统提示找不到命令，说明当前终端没有找到 `sing-box`，不能据此判断配置本身有问题。此时应在实际运行 sing-box 的客户端、服务目录或终端环境中执行检查。不要只根据图形客户端显示的版本号推断命令行程序版本，最好让“检查配置”和“运行配置”使用同一份核心程序。

### 第二步：找到 TUN 入站中的 `stack`

sing-box 使用 JSON 作为配置格式，常见的 TUN 配置位于 `inbounds` 数组中，入站对象的 `type` 为 `tun`。一个包含旧字段的最小示例如下：

```json
{
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "address": [
        "172.19.0.1/30"
      ],
      "stack": "system"
    }
  ]
}
```

这里需要关注的只有这一行：

```json
"stack": "system"
```

`stack` 是 TUN 入站字段，不要把它误认为路由字段，也不要把它移动到 `route`、`outbounds` 或其他对象中。官方迁移文档给出的处理方式不是改名，而是删除该选项。([sing-box.sagernet.org](https://sing-box.sagernet.org/zh/migration/))

### 第三步：删除 `stack`，保留其他配置

迁移后的最小示例如下：

```json
{
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "address": [
        "172.19.0.1/30"
      ]
    }
  ]
}
```

修改时只删除 `stack` 这一项，不要顺手改动 `address`、入站类型、路由规则或其他字段。一次只改一个字段，后续如果出现新的错误，才能确认它是否来自下一处配置。

如果 `stack` 不是最后一个字段，需要同时处理逗号。例如下面的写法在删除后会留下多余逗号：

```json
{
  "type": "tun",
  "stack": "system",
}
```

正确写法应为：

```json
{
  "type": "tun"
}
```

JSON 对象最后一个成员后不能保留逗号。若配置文件是由客户端自动生成，建议先复制一份备份，再在副本上修改。

### 第四步：使用 `sing-box check` 验证

官方配置文档列出了 `sing-box check` 检查命令。进入配置文件所在目录后执行：

```bash
sing-box check -c config.json
```

如果配置依赖相对路径下的资源文件，也应在实际运行环境中检查，避免只检查一个脱离配置目录的 JSON 文件。某些客户端会把主配置和附属文件放在同一目录，具体参数以你使用的客户端或服务启动方式为准。

检查时重点观察两类结果：

1. 原先指向 `stack` 的提示是否消失；
2. 是否出现新的、与 `stack` 无关的错误。

如果 `stack` 提示已经消失，但检查结果仍然有其他报错，不要把所有问题都归因于这次迁移。此时应记录新的完整错误文本，再单独处理下一项。`sing-box check` 的作用是验证配置，不能替代真实启动，也不能证明网络连通、代理认证或远端服务一定正常。([sing-box.sagernet.org](https://sing-box.sagernet.org/zh-Hans/docs/configuration/))

### 第五步：确认运行配置也已更新

检查通过后，还要确认客户端或系统服务加载的是修改后的文件。常见误区包括：

- 修改了下载目录中的副本，但客户端实际使用的是缓存目录；
- 修改了 `config.json`，但服务启动参数指向另一个文件；
- 终端中的 `sing-box check` 检查的是手动指定的文件，图形客户端却仍在使用旧配置；
- 订阅更新后，客户端重新生成配置，把已删除的旧字段再次写回。

因此，迁移完成后应重新打开实际使用配置的客户端，或按原来的服务管理方式重新加载配置。Linux systemd 服务可以先查看服务状态与日志，确认启动参数和配置路径；不要在未确认路径的情况下重复修改多个文件。

## 常见问题

### 1. `stack` 可以改成 `gvisor` 或 `mixed` 吗？

不建议把迁移理解为简单替换。官方当前迁移说明是删除 `stack`，使用 sing-tun 自带的 TCP/IP 协议栈；官方废弃功能列表也明确把 TUN `stack` 标记为废弃，而不是要求用户改成某个新的 `stack` 值。([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/deprecated/))

如果旧配置中写的是 `gvisor` 或 `mixed`，仍然先按本文处理：删除 `stack`，然后用同一个核心版本执行 `sing-box check`。不要为了消除提示而随意增加未在当前版本文档中确认的字段。

### 2. 删除 `stack` 后，TUN 一定能正常工作吗？

不一定。删除字段只能完成这一项迁移，不能保证权限、系统路由、客户端能力、网络接口或其他配置都正确。`check` 通过代表配置结构和字段检查没有发现相应问题，不代表 TUN 已经成功创建，也不代表所有流量都已经按预期转发。

如果检查通过但启动失败，应保留完整启动日志，并确认实际运行的核心版本、配置路径和平台权限。后续排查应围绕新的具体错误展开，不要重新添加已废弃的 `stack`。

### 3. 官方文档说的是 1.15.0 和 1.17.0，我的版本需要立刻修改吗？

应以你实际安装的 sing-box 版本和检查结果为准。官方文档目前说明：`stack` 自 1.15.0 起废弃，并将在 1.17.0 移除；如果你的版本已经给出废弃提示，建议现在就删除，避免未来升级后从“提示”变成“不识别字段”。如果当前版本尚未提示，也可以先在备份副本上迁移并验证，不要直接覆盖唯一配置文件。([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/deprecated/))

### 4. `sing-box check` 没有输出，是不是检查失败了？

不能仅凭“没有输出”判断失败或成功。不同版本和调用方式的终端输出可能不同，应该同时查看命令退出状态，并确认命令确实指向目标配置。Linux、macOS 或类 Unix shell 可以使用：

```bash
sing-box check -c config.json
echo $?
```

通常需要结合退出状态、终端是否返回错误以及实际启动结果判断。Windows PowerShell 下可查看上一条命令的状态，但具体表现取决于程序和调用方式。最重要的是不要只看客户端界面是否暂时没有弹窗。

### 5. 只删除 `stack` 后又出现新的 unknown field，怎么办？

先不要连续修改多个字段。保存新的完整错误，记录字段路径、错误文本和 `sing-box version` 输出，然后对照当前版本的官方配置文档逐项核对。本文只处理 TUN 的 `stack` 字段，新的错误应作为新的独立问题处理；如果错误来自其他字段，不能套用本文的迁移结论。

## 参考资料

- https://sing-box.sagernet.org/zh/migration/
- https://sing-box.sagernet.org/zh/docs/deprecated/
- https://sing-box.sagernet.org/zh/docs/configuration/inbound/tun/
- https://sing-box.sagernet.org/zh-Hans/docs/configuration/
- https://sing-box.sagernet.org/zh/changelog/

## 关于 云小狐

云小狐提供网络加速服务及相关客户端、订阅导入和连接排查教程，帮助用户按步骤完成常见配置操作。使用相关服务时，请遵守当地法律法规。

官网：https://www.yunxiaohu.com/