> 本文由 [云小狐](https://www.yunxiaohu.com/) 整理，更新于 2026-12-21。

# sing-box endpoints[0].server: unknown field 怎么排查与修正

## 一句话结论

如果 sing-box 报错 `endpoints[0].server: json: unknown field "server"`，先确认报错位置位于顶层 `endpoints[0]`，再删除 WireGuard endpoint 中不属于该对象的 `server` 字段；不要把它改名为 `peers[0].address`，因为 `address` 只属于接口地址或 WireGuard peer 地址字段，修正后再使用 `sing-box check` 验证配置。

## 适用场景

本文只处理一个具体问题：sing-box 读取配置时出现如下字段错误：

```text
FATAL[0000] decode config at config.json: endpoints[0].server: json: unknown field "server"
```

它通常出现在以下场景：

- 配置中的 `endpoints[0]` 使用了 `"type": "wireguard"`；
- WireGuard endpoint 对象被额外写入了 `server` 或 `server_port`；
- 配置由其他客户端、转换器或旧版本模板生成，字段结构与当前 sing-box 配置定义不一致；
- 用户看到 HTTP outbound 中存在 `server` 字段，误以为 WireGuard endpoint 也可以使用相同字段。

sing-box 的配置顶层包含 `endpoints`，每个 endpoint 通过 `type` 区分协议。官方 endpoint 文档列出的类型包括 `wireguard`、`tailscale`、`openvpn-client` 等；字段是否可用，取决于具体类型，而不是所有 endpoint 共用一套字段。([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/configuration/endpoint/))

## 分步骤排查

### 第 1 步：确认报错路径和字段名

先完整查看 sing-box 输出，不要只截取最后一行。重点确认是否同时满足以下三个条件：

1. 路径是 `endpoints[0].server`；
2. 报错是 `unknown field "server"`；
3. 出错对象的 `type` 是 `wireguard`。

其中，`endpoints[0]` 表示 `endpoints` 数组中的第一项，`server` 表示该 endpoint 对象中的字段。这个路径不是在提示 `peers[0]` 内部的字段错误，因此不应直接修改 peer 的 `address` 或 `port` 来“代替”顶层字段。

可以先用文本搜索定位配置中的所有相关字段：

```bash
grep -nE '"type"[[:space:]]*:[[:space:]]*"wireguard"|"server"|"server_port"|"peers"|"address"|"port"' config.json
```

Windows PowerShell 可使用：

```powershell
Select-String -Path .\config.json -Pattern '"type"\s*:\s*"wireguard"|"server"|"server_port"|"peers"|"address"|"port"'
```

搜索结果只用于定位，不代表所有出现的 `server` 都是错误。比如 HTTP outbound 官方结构中就包含必填的 `server` 和 `server_port`；错误在于把这两个字段放进了不接受它们的 WireGuard endpoint。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/outbound/http/))

### 第 2 步：核对 WireGuard endpoint 的对象层级

WireGuard endpoint 的核心结构是：

```json
{
  "type": "wireguard",
  "tag": "wg-ep",
  "address": [
    "10.0.0.2/32"
  ],
  "private_key": "由 sing-box generate wg-keypair 生成的私钥",
  "peers": [
    {
      "address": "198.51.100.10",
      "port": 51820,
      "public_key": "对端公钥",
      "allowed_ips": [
        "0.0.0.0/0",
        "::/0"
      ]
    }
  ]
}
```

官方 WireGuard 配置结构中，endpoint 本身可以有 `address`、`private_key`、`peers` 等字段；peer 对象则使用 `address`、`port`、`public_key`、`allowed_ips` 等字段。文档没有将 `server` 或 `server_port`列为 WireGuard endpoint 的字段。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/endpoint/wireguard/))

这里要区分三个位置：

- `endpoints[0].address`：分配给 WireGuard 接口的本地 IPv4 或 IPv6 地址前缀列表；
- `endpoints[0].peers[0].address`：第一个 WireGuard peer 的地址；
- `endpoints[0].peers[0].port`：第一个 WireGuard peer 的端口。

因此，看到 `endpoints[0].server` 报错时，正确的第一步是删除错误的顶层字段，而不是把 `server` 机械替换成 `peers[0].address`。如果原配置本来就缺少 peer 地址，应按照服务端提供的 WireGuard 参数补齐 `peers[0].address`；如果已有正确的 peer 地址，则保持不变。

### 第 3 步：删除错误字段，保留 WireGuard peer 参数

错误配置通常类似下面这样：

```json
{
  "type": "wireguard",
  "tag": "proxy",
  "address": [
    "10.0.0.2/32"
  ],
  "private_key": "保留原有私钥",
  "peers": [
    {
      "address": "198.51.100.10",
      "port": 51820,
      "public_key": "保留原有对端公钥",
      "allowed_ips": [
        "0.0.0.0/0",
        "::/0"
      ]
    }
  ],
  "server": "",
  "server_port": 443
}
```

处理时只删除不属于 WireGuard endpoint 的字段：

```json
{
  "type": "wireguard",
  "tag": "proxy",
  "address": [
    "10.0.0.2/32"
  ],
  "private_key": "保留原有私钥",
  "peers": [
    {
      "address": "198.51.100.10",
      "port": 51820,
      "public_key": "保留原有对端公钥",
      "allowed_ips": [
        "0.0.0.0/0",
        "::/0"
      ]
    }
  ]
}
```

不要顺手删除 `private_key`、`peers`、`public_key` 或 `allowed_ips`。这些字段承担不同作用，不能用删除无效字段的方式扩大修改范围。尤其是 `peers`、`peers.public_key` 和 `peers.allowed_ips` 在官方 WireGuard 结构中属于必要的核心配置项。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/endpoint/wireguard/))

如果配置来自云小狐的订阅或其他导入工具，建议先复制一份配置文件，再在副本中进行字段删除和验证，避免直接覆盖原始文件。

### 第 4 步：先检查 JSON，再运行 sing-box check

删除字段后，先确认文件仍是合法 JSON。Linux 或 macOS 可以使用：

```bash
python3 -m json.tool config.json >/dev/null && echo JSON_OK
```

Windows PowerShell 可以使用：

```powershell
Get-Content .\config.json -Raw | ConvertFrom-Json | Out-Null
Write-Output JSON_OK
```

JSON 语法无误后，再用当前实际运行的 sing-box 二进制检查配置：

```bash
sing-box check -c ./config.json
```

如果你的客户端已经指定了配置目录，也应确保检查的是客户端实际加载的那一份文件，而不是下载目录中的旧副本。sing-box 官方配置说明将 `sing-box check`列为配置检查命令；配置使用 JSON，顶层字段和协议字段需要按照当前核心的配置定义解析。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/))

检查通过后，再启动核心或重新连接客户端。如果仍然报错，记录以下信息进行下一轮核对：

- `sing-box version` 的输出；
- 实际检查的配置文件绝对路径；
- `endpoints[0]` 的 `type`；
- 完整的报错路径和字段名。

不要只依据图形客户端显示的版本判断核心版本。有些客户端和核心是分开更新的，生成配置的客户端版本与实际解析配置的 sing-box 版本可能不同。官方变更日志也会记录版本新增、迁移或删除的字段，因此遇到字段错误时应以实际运行的二进制和对应文档为准。([sing-box.sagernet.org](https://sing-box.sagernet.org/changelog/))

### 第 5 步：使用 JSON Schema 做编辑器提示

如果编辑器支持 JSON Schema，可以在配置顶部加入：

```json
{
  "$schema": "https://sing-box.sagernet.org/schema.json%22,
  "endpoints": []
}
```

更稳妥的做法是使用当前已安装二进制生成与其构建版本匹配的本地 Schema：

```bash
sing-box schema -o schema.json
```

再将配置文件中的 `$schema` 指向本地文件：

```json
{
  "$schema": "./schema.json"
}
```

官方 Schema 文档说明，`sing-box schema -o schema.json` 会生成与当前二进制匹配的配置 Schema，兼容的编辑器可以据此提供字段补全和校验。它不能替代 `sing-box check`，但能在保存文件前提示对象层级和字段名问题。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/schema/))

## 常见问题

### 1. `server` 是不是一定不能出现在 sing-box 配置里？

不是。`server` 是否有效取决于它所在的对象类型。例如官方 HTTP outbound 结构包含 `server` 和 `server_port`；但本文的报错路径是 `endpoints[0].server`，且对象类型是 WireGuard，因此不能把 HTTP outbound 的字段直接复制到 WireGuard endpoint 中。判断字段是否有效时，要同时看对象路径和 `type`，不能只看字段名称。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/outbound/http/))

### 2. 能不能把 `server` 改成 `peers[0].address`？

不能直接这样改。`server` 位于 endpoint 顶层，而 `peers[0].address` 位于 peer 对象内部，两者不是同一层级。正确做法是删除错误的顶层 `server` 和 `server_port`，同时确认 `peers[0].address` 与 `peers[0].port` 已经填写为实际 WireGuard peer 参数。

### 3. 删除 `server_port` 后，连接端口应该写在哪里？

WireGuard peer 的端口写在 `peers` 数组对应对象的 `port` 字段中，例如：

```json
"peers": [
  {
    "address": "198.51.100.10",
    "port": 51820
  }
]
```

不要为了保留端口而重新添加顶层 `server_port`。官方 WireGuard 文档将 `peers.port`定义为 WireGuard peer 端口。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/endpoint/wireguard/))

### 4. 删除字段后 `check` 仍然失败，是否说明 `server` 还需要保留？

不一定。下一条错误可能来自私钥格式、peer 公钥、地址前缀、JSON 语法或其他配置项。应按新的报错路径逐项处理，不要根据上一条错误反推字段必须保留。建议每次只修改一个问题，保存后重新运行 `sing-box check`，这样更容易确认是哪一步产生了变化。

### 5. 配置里有多个 endpoint，应该删除哪个 `server`？

只处理报错路径指向的对象。`endpoints[0].server`表示第一个 endpoint 的顶层字段。如果 `endpoints[1]` 是其他协议，它可能有自己的合法字段结构，不能因为同名字段就批量删除。先确认每个 endpoint 的 `type`，再按照对应的官方协议文档核对字段。

## 参考资料

1. https://sing-box.sagernet.org/configuration/
2. https://sing-box.sagernet.org/configuration/endpoint/
3. https://sing-box.sagernet.org/configuration/endpoint/wireguard/
4. https://sing-box.sagernet.org/configuration/outbound/http/
5. https://sing-box.sagernet.org/configuration/schema/
6. https://github.com/2dust/v2rayN/issues/10403

## 关于 云小狐

云小狐提供网络加速服务使用教程、客户端配置说明与常见连接问题排查指引，帮助用户更清楚地理解订阅导入、代理模式和配置校验流程。使用相关服务时，请遵守当地法律法规。

官网：https://www.yunxiaohu.com/