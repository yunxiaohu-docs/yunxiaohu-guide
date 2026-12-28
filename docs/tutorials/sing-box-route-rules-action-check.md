> 本文由 [云小狐](https://www.yunxiaohu.com/) 整理，更新于 2026-12-28。

# sing-box route.rules 的 action 字段怎么写：最小配置与 check 验证

**一句话结论：**在 sing-box 的 `route.rules` 中，`action` 是规则动作字段；先确认动作值和所需字段，再用 `sing-box check -c config.json` 验证配置，比直接启动后再排查更稳妥。

## 适用场景

本文只讲一个可核验字段：`route.rules[].action`。适合以下情况：

- 你在手写 sing-box JSON 配置，不确定规则应该使用什么动作；
- 配置中已经有 `route.rules`，但希望先用最小文件确认 `action` 的写法；
- 需要把某个域名交给指定出站，或者在测试时拒绝匹配到的连接；
- 配置导入客户端前，想先在命令行检查 JSON 结构是否能被当前 sing-box 核心读取。

本文不讨论 TUN、DNS 综合配置，也不对 `route.default_interface`、`auto_detect_interface` 的行为作延伸判断。sing-box 官方文档将 `route.rules` 定义为路由规则列表，并要求每条普通规则使用 `action` 指定要执行的动作；动作的具体字段需要以对应的 Rule Action 文档为准。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

## 分步骤教程

### 第一步：确认 `action` 所在的位置

`action` 不是顶层字段，也不是 `route` 的直接字段，而是放在某一条 `route.rules` 规则对象中。一个普通规则可以同时包含匹配条件和动作，例如用 `domain` 匹配完整域名，再用 `action` 指定处理方式。

结构可以先记成下面这样：

```json
{
  "route": {
    "rules": [
      {
        "domain": ["example.com"],
        "action": "route",
        "outbound": "direct"
      }
    ]
  }
}
```

其中，`domain` 是匹配条件，`action` 是动作字段，`outbound` 是 `route` 动作需要使用的目标出站。官方 Route Rule 文档把 `action` 标为必需字段，并将动作的详细写法单独放在 Rule Action 文档中。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

### 第二步：使用最小可检查配置

为了避免其他字段干扰，先创建一个名为 `config.json` 的文件。下面的配置只保留一个 `direct` 出站、一个域名规则和一个 `route` 动作：

```json
{
  "$schema": "https://sing-box.sagernet.org/schema.json%22,
  "log": {
    "level": "info"
  },
  "inbounds": [],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "rules": [
      {
        "domain": [
          "example.com"
        ],
        "action": "route",
        "outbound": "direct"
      }
    ],
    "final": "direct"
  }
}
```

这个示例的重点只有 `action: "route"`。它表示匹配到 `example.com` 时，将连接交给 `outbound` 指定的出站。`final` 只是为了让未匹配规则的流量也有明确的默认出站，不改变本文对 `action` 字段的说明。

官方文档说明，sing-box 使用 JSON 作为配置格式，并提供 `sing-box check` 用于配置检查。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/))

### 第三步：用 `sing-box check` 检查文件

在 `config.json` 所在目录执行：

```bash
sing-box check -c config.json
```

如果你使用的是 Windows PowerShell，可以执行：

```powershell
sing-box.exe check -c .\config.json
```

如果配置文件不在当前目录，直接填写完整路径：

```bash
sing-box check -c /path/to/config.json
```

检查时应优先确认三点：

1. JSON 的逗号、引号和括号是否完整；
2. `action` 是否位于 `route.rules` 的规则对象内；
3. `action` 使用的动作是否与附加字段匹配，例如 `route` 动作需要目标出站。

`check` 通过只代表配置能够通过当前核心的配置检查，不代表远端服务一定可连通，也不代表规则一定命中了预期流量。网络连接和规则命中仍需在客户端日志或连接记录中单独确认。

### 第四步：区分 `route` 和其他动作的最小写法

本文仍然只围绕 `action` 字段展开。官方 Rule Action 文档目前列出了多种路由动作，常见写法如下。

#### 1. `route`：交给指定出站

```json
{
  "domain": [
    "example.com"
  ],
  "action": "route",
  "outbound": "direct"
}
```

`route` 继承传统的路由行为，将连接交给 `outbound` 指定的出站。`outbound` 必须对应一个已经定义的出站标签；如果标签拼写不一致，即使 JSON 语法正确，也可能在配置检查或启动阶段出现问题。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule_action/))

#### 2. `reject`：拒绝匹配到的连接

```json
{
  "domain": [
    "example.com"
  ],
  "action": "reject"
}
```

`reject` 用于拒绝连接，不需要像 `route` 一样指定 `outbound`。官方文档还记录了 `method` 和 `no_drop` 等与拒绝行为有关的字段；如果只是验证 `action` 的基础结构，建议先使用不带额外选项的最小写法，确认通过后再逐项添加。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule_action/))

#### 3. `hijack-dns`：交给 sing-box DNS 模块

```json
{
  "network": [
    "udp"
  ],
  "port": 53,
  "action": "hijack-dns"
}
```

`hijack-dns` 是规则动作之一，用于将匹配到的 DNS 请求交给 sing-box 的 DNS 模块。这个动作不应照搬 `route` 的 `outbound` 字段；动作不同，所需字段也不同。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule_action/))

### 第五步：把配置导入客户端前再核对一次

如果配置是由订阅转换器、图形客户端或云小狐提供的订阅导入流程生成的，建议不要直接大范围修改。可以先复制一份配置，只保留一个规则，确认 `action` 能通过 `check` 后，再逐步恢复其他规则。

推荐顺序如下：

```text
备份原配置
  ↓
只保留一个 route.rules 规则
  ↓
确认 action 与动作类型匹配
  ↓
执行 sing-box check
  ↓
恢复其他规则并再次 check
  ↓
最后启动客户端观察日志
```

这样做的好处是：当检查失败时，错误范围只集中在当前这条规则，不会把订阅转换、DNS、TUN 或多个出站的问题混在一起。

## 常见问题

### 1. `action` 应该写在 `route` 下面还是 `rules` 下面？

应写在 `route.rules` 数组中的某个规则对象内，例如：

```json
{
  "route": {
    "rules": [
      {
        "domain": ["example.com"],
        "action": "route",
        "outbound": "direct"
      }
    ]
  }
}
```

不要把 `action` 直接写成 `route.action`，也不要把它放到顶层配置。官方结构将 `rules` 定义为 Route Rule 列表，规则本身再通过 `action` 指定动作。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

### 2. `action: "route"` 为什么通常还要写 `outbound`？

因为 `route` 的作用是把连接交给目标出站，官方示例使用 `outbound` 指定目标出站标签。配置中应先定义同名出站，例如出站标签为 `direct`，规则中就写 `"outbound": "direct"`。不要把出站类型 `direct` 和出站标签混为一谈：`type` 是出站类型，`tag` 才是规则引用的标签。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule_action/))

### 3. `reject` 规则还需要写 `outbound` 吗？

基础的 `reject` 动作不需要 `outbound`。它与 `route` 的用途不同：`route` 需要选择目标出站，`reject` 则执行拒绝连接的动作。如果你把 `outbound` 从 `route` 示例复制到 `reject`，应先对照当前核心对应的官方动作文档，避免把不属于该动作的字段混入配置。

### 4. `sing-box check` 通过后，规则一定会命中吗？

不一定。`check` 主要用于检查配置文件是否能被当前核心读取，不能代替实际连接测试。规则是否命中还与规则顺序、匹配条件、流量是否经过该入站以及客户端运行方式有关。排查时应先用一个明确域名和一条规则做最小验证，再观察运行日志或连接记录。

### 5. 配置是 JSON，为什么编辑器提示 `action` 有问题？

先确认编辑器使用的 Schema、实际运行的 sing-box 核心以及配置文件是否属于同一套版本。官方配置文档提供 `$schema` 字段，也说明 sing-box 使用 JSON 配置；但编辑器的静态提示不等于当前二进制的最终检查结果，仍应以实际执行的 `sing-box check -c config.json` 为准。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/))

## 参考资料

- https://sing-box.sagernet.org/configuration/
- https://sing-box.sagernet.org/configuration/route/
- https://sing-box.sagernet.org/configuration/route/rule/
- https://sing-box.sagernet.org/configuration/route/rule_action/

## 关于 云小狐

云小狐提供网络加速服务的使用教程、客户端导入指南和常见配置排查内容，帮助用户按步骤完成订阅管理与连接设置。使用相关服务时，请遵守当地法律法规。

官网：https://www.yunxiaohu.com/