> 本文由 [云小狐](https://www.yunxiaohu.com/) 整理，更新于 2026-12-23。

# sing-box WireGuard reserved 字段报错怎么排查

一句话结论：如果 `sing-box check` 报错指向 `endpoints[0].peers[0].reserved`，先把 `reserved` 校正为包含 3 个字节的 JSON 数组，例如 `[0, 0, 0]`，再重新执行 `sing-box check -c config.json`；不要把它写成地址、端口、字符串或长度不正确的数组。

## 适用场景

本文只处理一个字段：WireGuard endpoint 对等方对象中的 `peers.reserved`。适合以下情况：

- 使用 sing-box 的 WireGuard endpoint 配置时，启动前检查失败；
- 日志中出现 `invalid reserved value for peer`、`required 3 bytes` 或类似的 `reserved` 路径；
- 配置由订阅转换器、脚本或手工编辑生成，无法确定 `reserved` 是否应该保留；
- 只想先验证一个字段，不希望同时修改 TUN、DNS、路由和其他出站配置。

WireGuard endpoint 的官方配置结构中，`peers` 是对等方列表，单个对等方可以包含 `address`、`port`、`public_key`、`allowed_ips`、`persistent_keepalive_interval` 和 `reserved` 等字段。官方示例把 `reserved` 写成 `[0, 0, 0]`，文档对它的说明是 WireGuard 保留字段字节。([sing-box.sagernet.org](https://sing-box.sagernet.org/zh-Hans/docs/configuration/endpoint/wireguard/))

## 分步骤排查

### 1. 先确认报错路径

先不要根据报错中的 `peer 0` 猜测服务器地址是否错误。重点查看字段路径：

```text
endpoints[0].peers[0].reserved
```

这表示：

- `endpoints[0]`：第一个 endpoint；
- `peers[0]`：该 endpoint 中的第一个 WireGuard peer；
- `reserved`：当前需要检查的字段。

如果报错路径不是 `reserved`，例如指向 `private_key`、`public_key` 或 `allowed_ips`，就不应套用本文的修改方式。本文只处理 `peers.reserved`。

### 2. 检查 `reserved` 的 JSON 类型

正确写法是 JSON 数组，常见的最小写法如下：

```json
"reserved": [0, 0, 0]
```

下面这些写法不要使用：

```json
"reserved": "0,0,0"
```

```json
"reserved": [0, 0]
```

```json
"reserved": [0, 0, 0, 0]
```

```json
"reserved": ""
```

第一种和第五种是字符串，不是字节数组；第二种和第三种的数组长度不符合当前 WireGuard reserved 字段的要求。SagerNet/sing-box 的问题记录中，`reserved` 长度异常会在 `sing-box check -c config.json` 阶段报出 `invalid reserved value for peer`，而包含 3 个元素的数组可以通过该项检查。([github.com](https://github.com/SagerNet/sing-box/issues/4514))

### 3. 将错误字段改成最小正确值

假设原配置中对应内容如下：

```json
{
  "type": "wireguard",
  "tag": "wg-ep",
  "address": ["10.0.0.2/32"],
  "private_key": "请替换为实际的私钥",
  "peers": [
    {
      "address": "203.0.113.10",
      "port": 51820,
      "public_key": "请替换为实际的对端公钥",
      "allowed_ips": ["0.0.0.0/0"],
      "reserved": [0, 0, 0]
    }
  ]
}
```

如果原配置是 `[0, 0]`、`[0, 0, 0, 0]` 或字符串，应只修改这一处：

```diff
- "reserved": [0, 0]
+ "reserved": [0, 0, 0]
```

或者：

```diff
- "reserved": "0,0,0"
+ "reserved": [0, 0, 0]
```

不要顺手把 `peers.address` 改成 `server`，也不要把 endpoint 的 `address` 和 peer 的 `reserved` 混为一谈。endpoint 顶层的 `address` 用于分配给 WireGuard 接口的 IP 前缀；peer 对象中的 `reserved` 则是保留字段字节，两者作用不同。官方 WireGuard endpoint 文档分别列出了这两个字段。([sing-box.sagernet.org](https://sing-box.sagernet.org/zh-Hans/docs/configuration/endpoint/wireguard/))

### 4. 保存后先运行 JSON 语法检查

在执行 sing-box 检查前，先确保文件本身是合法 JSON。Linux 或 macOS 中可以使用：

```bash
python -m json.tool config.json > /dev/null
```

Windows PowerShell 中可以使用：

```powershell
python -m json.tool config.json | Out-Null
```

如果命令没有报错并返回成功，说明基本 JSON 语法没有问题。若出现 `Expecting property name`、`Extra data` 或类似信息，应先修复逗号、引号和括号，不能直接判断为 WireGuard 字段错误。

### 5. 使用 sing-box 检查配置

sing-box 官方配置文档列出了 `check` 子命令，用于在启动前检查配置；指定配置文件时使用 `-c`：

```bash
sing-box check -c config.json
```

如果你的配置还依赖独立的配置目录，可以同时指定目录：

```bash
sing-box check -c config.json -D ./config
```

配置由云小狐订阅或其他转换工具生成时，也建议先保存一份原文件，再只修改 `peers[0].reserved`，方便比较变更范围。sing-box 的配置文档同时列出了 `check` 和 `format` 等命令，但本文只使用 `check` 做字段验证。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/index.md))

### 6. 根据检查结果决定下一步

如果 `check` 不再指向 `reserved`，说明这一字段已经不再是当前阻塞点。此时不要继续修改 `reserved`，而应根据新的报错路径处理下一个独立问题。

如果仍然出现类似以下信息：

```text
invalid reserved value for peer 0
```

请重新确认：

1. 编辑的是 sing-box 实际读取的那份配置文件；
2. `reserved` 位于 `endpoints[0].peers[0]`，而不是另一个未生效的配置副本；
3. 数组中确实有 3 个整数元素；
4. 没有把全角逗号、引号或注释混入 JSON；
5. 使用的 sing-box 核心版本与配置生成工具的目标版本一致。

官方 WireGuard endpoint 示例中的 `reserved` 默认结构是 `[0, 0, 0]`。如果你并不需要为该 peer 设置特殊保留字节，可以优先使用这个明确的 3 元素数组，而不是删除字段后继续猜测转换器的默认行为。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/endpoint/wireguard/))

## 常见问题

### 1. `reserved` 可以直接删除吗？

是否可以删除取决于配置生成器和当前核心版本对缺省值的处理，不能仅凭一份旧配置推断。为了排查当前报错，最稳妥的做法是先保留字段并写成官方示例中的 `[0, 0, 0]`，执行 `sing-box check -c config.json`。如果检查通过，再根据实际需求决定是否由生成器统一移除该字段。

### 2. `reserved` 是不是 WireGuard 服务器地址？

不是。服务器或 peer 地址通常对应 `peers.address`，端口对应 `peers.port`；`reserved` 表示 WireGuard 保留字段字节。把地址、端口或服务器名称填入 `reserved`，会导致类型或长度检查失败。([sing-box.sagernet.org](https://sing-box.sagernet.org/zh-Hans/docs/configuration/endpoint/wireguard/))

### 3. 为什么配置看起来像正确的 WireGuard 配置，`check` 仍然失败？

WireGuard 的密钥、地址、端口和 `reserved` 是不同字段，某一项格式正确并不代表其他字段也正确。订阅转换、配置迁移或手工合并时，最容易出现字段类型被转换成字符串、数组元素数量被截断或多出一个元素的情况。因此应按照报错路径逐项检查，而不是只查看整个配置是否“像 WireGuard”。

### 4. `reserved` 写成十六进制字符串可以吗？

本文不建议这样写。官方 endpoint 示例使用的是 JSON 数组形式 `[0, 0, 0]`，问题记录中也以数组形式验证长度。除非你使用的具体核心版本官方文档明确支持其他格式，否则应使用 3 个整数构成的数组。([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/configuration/endpoint/wireguard/))

### 5. `check` 通过后是否代表 WireGuard 一定能连接？

不代表。`check` 主要用于配置语法和初始化阶段的验证，不能替代实际网络连接测试。检查通过后，仍可能因为私钥、公钥、对端地址、端口、允许 IP、系统权限或远端服务状态等原因无法建立隧道。本文只确认 `peers.reserved` 字段的配置形式，不对其他连接问题作结论。

## 参考资料

- sing-box 官方文档：WireGuard endpoint（中文）
  - https://sing-box.sagernet.org/zh-Hans/docs/configuration/endpoint/wireguard/
- sing-box 官方配置文档：Configuration
  - https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/index.md
- SagerNet/sing-box Issue：WireGuard `reserved` 字段校验示例
  - https://github.com/SagerNet/sing-box/issues/4514
- sing-box 官方文档：WireGuard endpoint（英文）
  - https://sing-box.sagernet.org/en/docs/configuration/endpoint/wireguard/

## 关于 云小狐

云小狐提供网络加速服务的使用教程、客户端配置说明和常见连接问题排查内容，帮助用户按步骤完成订阅导入与配置验证。使用相关服务时请遵守当地法律法规。官网：https://www.yunxiaohu.com/