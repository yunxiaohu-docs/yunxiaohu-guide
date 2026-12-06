> 本文由 [云小狐](https://www.yunxiaohu.com/) 整理，更新于 2026-12-06。

# sing-box route.default_interface 单字段迁移：固定默认网卡并用 check 验证

## 一句话结论

如果你需要让 sing-box 的默认出站连接固定使用某一块物理网卡，可以在顶层 `route` 对象中设置 `default_interface`；迁移时只改这一项，先用 `sing-box check -c` 验证配置结构，再启动服务观察实际日志。官方文档说明，该字段用于将默认出站连接绑定到指定网卡，并且当前支持 Linux、Windows 和 macOS。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/index.md))

## 适用场景

本文适合以下情况：

- 电脑同时存在有线网卡、无线网卡、虚拟网卡或容器网卡，需要指定默认出口。
- 使用 TUN 入站后，想把 sing-box 发往上游服务器的默认连接固定到物理网卡。
- 原配置中已经有完整的入站、出站和路由规则，只想迁移一个字段，不希望同时调整 DNS、规则集或 TUN 参数。
- 配置文件可以启动，但你不确定 `default_interface` 应该放在哪里，或者修改后想先做静态检查。

本文只讨论 `route.default_interface` 这一字段，不对其他路由字段、DNS 组合或 TUN 综合配置作结论。网卡名称必须以当前操作系统实际显示的名称为准；不要把网卡的显示名称、IP 地址和接口名称混用。

## 第一步：确认目标网卡名称

`default_interface` 的值应填写操作系统识别到的接口名称，例如 Linux 中常见的 `eth0`、`ens3`、`enp3s0` 或 `wlan0`，Windows 中可能是 `Ethernet`、`Wi-Fi` 等，macOS 中常见的是 `en0` 或 `en1`。名称只是示例，不能直接照抄。

Linux 可以执行：

```bash
ip link
```

或查看默认路由对应的接口：

```bash
ip route
```

Windows PowerShell 可以执行：

```powershell
Get-NetAdapter | Format-Table -AutoSize
```

macOS 可以执行：

```bash
networksetup -listallhardwareports
```

记录实际接口名称后，再写入配置。若设备上存在多个同名相近的虚拟接口，建议同时查看接口状态，确认目标接口处于启用状态。接口名称错误时，JSON 语法可能仍然正确，但运行阶段无法按预期绑定，因此不能只依赖编辑器的语法高亮。

## 第二步：只迁移 `route.default_interface`

在现有配置的顶层增加或修改 `route.default_interface`。它位于 `route` 对象内部，而不是放在 `outbounds`、`inbounds` 或某个单独节点对象里。

最小可运行示例：

```json
{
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
    "final": "direct",
    "default_interface": "en0"
  }
}
```

上例中的 `en0` 只是示例值。请将它替换为第一步查到的真实接口名称。官方配置说明对 `default_interface` 的定义是：默认将出站连接绑定到指定网卡，以避免 TUN 场景中的路由回环；该字段的作用范围是默认出站连接，不等于为每一条规则单独创建路由。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/index.md))

如果你的现有配置已经有 `route` 对象，不要再新增第二个 `route` 对象，而是在原对象中添加字段。例如原配置是：

```json
"route": {
  "final": "proxy"
}
```

迁移后改为：

```json
"route": {
  "final": "proxy",
  "default_interface": "en0"
}
```

JSON 对象中的字段之间使用英文逗号分隔，最后一个字段后面不能添加逗号。配置文件通常还包含订阅导入的出站节点，因此建议先复制一份备份，再只修改这一处。使用云小狐订阅时，也应把该字段放在客户端生成或维护的 sing-box 配置中能够保留的 `route` 对象内，避免直接改写订阅源文件导致更新后被覆盖。

## 第三步：用 `sing-box check` 做最小验证

保存后，先不要立即启动长期运行的服务。进入 sing-box 可执行文件所在目录，执行：

```bash
sing-box check -c config.json
```

如果配置文件不在当前目录，请使用完整路径：

```bash
sing-box check -c /etc/sing-box/config.json
```

官方源码中，`check` 子命令会读取配置并尝试创建配置实例；创建失败时返回错误，创建成功后关闭实例。因此它适合用于启动前检查 JSON 结构、字段类型以及部分配置初始化问题，但它不能替代运行时的网络连通性验证。([github.com](https://github.com/SagerNet/sing-box/blob/testing/cmd/sing-box/cmd_check.go))

检查结果可以按以下方式判断：

1. 命令无错误退出：说明当前核心能够接受这份配置，至少 `route.default_interface` 的位置和字符串类型没有触发配置检查错误。
2. 出现 `decode config`、JSON 解析或字段路径错误：先检查逗号、括号、引号，以及 `default_interface` 是否确实位于 `route` 内。
3. 配置检查通过但启动后仍无法连接：继续确认接口名称、接口状态和系统路由，不要据此反推 JSON 字段写法一定错误。

## 第四步：启动并观察接口日志

确认检查通过后，再使用与当前部署方式对应的启动命令：

```bash
sing-box run -c config.json
```

如果使用 systemd，可先手动检查，再重启服务：

```bash
sudo sing-box check -c /etc/sing-box/config.json
sudo systemctl restart sing-box
sudo journalctl -u sing-box -n 100 --no-pager
```

启动日志中若出现网络初始化或默认接口相关信息，可以用来辅助确认核心识别到了哪块网卡。日志只能说明 sing-box 的运行状态，不能单独证明所有应用流量都已经按预期经过指定接口；需要结合系统路由表、客户端连接状态和实际访问结果判断。

## 常见问题

### 1. `default_interface` 应该写网卡名、IP 地址还是网关地址？

应填写接口名称，例如 `en0`、`eth0` 或 `Ethernet`，不要填写 `192.168.1.10` 这类 IP 地址，也不要填写默认网关的 IP。官方字段描述使用的是指定 NIC，也就是网络接口，而不是地址或网关。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/index.md))

### 2. 为什么 `sing-box check` 通过，启动后仍然连不上？

`check` 主要验证配置能否被读取和初始化，并不代表目标接口当前一定在线，也不代表上游服务器能够从该接口访问。请重新确认接口名称是否发生变化，尤其是在 Windows 网络适配器重命名、Linux 云主机更换网卡或 macOS 外接网络设备变化之后。

还要检查是否把字段误写进了某个 outbound。`route.default_interface` 位于顶层 `route` 对象中；如果只需要修改默认出站绑定位置，应先保持其他节点不变，避免同时引入 DNS、规则或 TUN 变量。

### 3. 可以把 `default_interface` 写成空字符串吗？

不建议为了“先占位”而写空字符串。空值的实际行为可能取决于核心版本和其他配置，本文不对空值作推断。需要固定接口时，应填写操作系统当前真实存在的接口名称；暂时不需要固定时，则应按照所使用版本的官方配置说明决定是否省略该字段，而不是写入一个未经验证的占位值。

### 4. 修改字段后，订阅更新会不会把它覆盖？

如果客户端每次更新订阅都会重新生成完整 sing-box 配置，手工修改可能被覆盖。建议先确认客户端是否支持本地覆写、配置片段合并或自定义模板；如果不支持，就在每次更新后重新检查 `route.default_interface` 是否仍然存在。不要直接修改远程订阅内容，也不要把订阅链接中的访问凭证发布到公开位置。

### 5. `default_interface` 和某个具体出站的接口绑定有什么区别？

`route.default_interface` 是路由层的默认接口设置，官方说明它用于默认出站连接；而拨号字段中的 `bind_interface` 是具体拨号配置中的接口字段。两者位于不同配置层级，不能因为名称相似就把一个字段机械替换成另一个字段。本文只迁移 `route.default_interface`，不对具体 outbound 的绑定策略作统一结论。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/index.md))

## 参考资料

- [sing-box Route 配置：default_interface](https://sing-box.sagernet.org/configuration/route/)
- [sing-box TUN 配置：避免路由回环](https://sing-box.sagernet.org/configuration/inbound/tun/)
- [sing-box Dial Fields：bind_interface 与拨号字段](https://sing-box.sagernet.org/configuration/shared/dial/)
- [sing-box 官方源码：check 子命令](https://github.com/SagerNet/sing-box/blob/testing/cmd/sing-box/cmd_check.go)

## 关于 云小狐

云小狐提供网络加速服务与多系统客户端使用指引，帮助用户完成订阅导入、配置更新和常见连接问题排查。使用相关服务时，请遵守当地法律法规。

官网：[https://www.yunxiaohu.com/](https://www.yunxiaohu.com/)