> 本文由 [云小狐](https://www.yunxiaohu.com/) 整理，更新于 2026-12-29。

# sing-box route.final 怎么写：默认出站最小配置与 check 验证

## 一句话结论

`route.final` 用来指定没有被前面路由规则处理的连接所使用的默认出站标签；最小写法是让它引用 `outbounds` 中已经存在的标签，例如 `"final": "direct"`，修改后再用 `sing-box check -c config.json` 验证配置结构。

## 适用场景

本文适合以下情况：

- 你已经有一个可用的 sing-box 配置，只想明确指定默认出站；
- 配置中有多个 `outbounds`，不确定未命中规则的流量最终会走哪里；
- 图形客户端导出配置后，想先用命令行检查 `route.final` 是否写对；
- 启动 sing-box 前，遇到默认出站标签不存在、字段类型不正确或 JSON 结构错误等问题。

本文只讨论 `route.final` 这一字段，不延伸到 TUN、DNS、网卡绑定或复杂规则集。sing-box 使用 JSON 作为配置文件格式，官方配置结构中包含 `outbounds` 和 `route` 两个顶层部分；官方文档也将 `route.final` 定义为默认出站标签。([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/configuration/route/))

## `route.final` 的作用

`route.final` 的值应当指向一个出站标签。官方文档说明，如果 `final` 为空，则使用第一个出站；如果显式填写，则应使用目标出站的标签。换句话说，`route.final` 不是协议名称，也不是服务器地址，而是 `outbounds` 数组中某个对象的 `tag` 值。([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/configuration/route/))

下面这段关系可以先记住：

```text
route.final  ->  outbounds[].tag
```

例如，下面的配置中，`route.final` 的值是 `direct`，而 `outbounds` 中确实存在 `"tag": "direct"`，因此引用关系是完整的：

```json
{
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "final": "direct"
  }
}
```

这里的 `direct` 是出站标签，不是固定关键字。你也可以把标签命名为 `my-direct`，但 `route.final` 必须同步写成 `my-direct`。

## 分步骤配置

### 第 1 步：确认出站标签

先打开配置文件，找到顶层的 `outbounds`。每个出站通常至少需要确认两个字段：

- `type`：出站类型，例如 `direct`；
- `tag`：供路由字段引用的标签。

示例：

```json
{
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    },
    {
      "type": "block",
      "tag": "block"
    }
  ]
}
```

这个配置有两个可引用标签：`direct` 和 `block`。如果希望默认连接直接建立，就应将 `route.final` 写成 `direct`；如果写成 `block`，默认连接将被拒绝。本文的重点是标签引用关系，不建议在不了解行为的情况下随意切换默认出站。

### 第 2 步：添加 `route.final`

在顶层添加 `route`，并在其中填写 `final`：

```json
{
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    },
    {
      "type": "block",
      "tag": "block"
    }
  ],
  "route": {
    "final": "direct"
  }
}
```

这表示默认出站标签是 `direct`。如果配置中还有 `route.rules`，被规则明确匹配并指定其他出站的连接，仍应按照相应规则处理；`final` 主要用于没有被前面规则决定去向的情况。路由规则中的 `action` 和出站选择属于独立配置项，不要把规则对象直接写进 `final` 字段。([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/configuration/route/))

### 第 3 步：用最小配置做结构验证

将上面的内容保存为 `config.json`，在 sing-box 可执行文件所在环境中运行：

```bash
sing-box check -c config.json
```

官方配置文档提供了 `sing-box check` 检查命令；sing-box 的命令行配置参数支持使用 `-c` 指定配置文件。不同系统的终端、权限和可执行文件路径可能不同，如果系统找不到 `sing-box`，应先确认程序已经安装并且已加入 PATH。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/))

如果你当前就在配置文件目录，也可以先确认文件名，再执行：

```bash
sing-box check -c ./config.json
```

检查通过只代表配置文件能够通过当前程序的结构校验，不等于目标服务器一定可连接，也不等于所有网络访问都会成功。后续仍需按照客户端日志和实际出站情况排查。

### 第 4 步：在已有订阅或客户端配置中修改

如果配置来自订阅转换器或客户端导出文件，建议按以下顺序处理：

1. 先备份原配置，不要直接覆盖唯一副本；
2. 在 `outbounds` 中查找实际存在的 `tag`；
3. 将 `route.final` 改成该标签；
4. 不要把 `tag` 的值误写成 `type`，例如不要把 `"direct"` 当成所有出站的固定标签；
5. 保存后执行 `sing-box check -c 配置文件路径`；
6. 检查通过后，再在客户端中重新加载配置。

当你使用云小狐提供的订阅或其他配置来源时，建议先复制一份配置到本地测试，不要直接修改唯一的订阅缓存文件。订阅更新可能重新生成配置，手工修改是否会被保留取决于具体客户端的保存方式。

## 常见问题

### 1. `route.final` 可以写成 `"direct"` 吗？

可以，但前提是 `outbounds` 中存在 `"tag": "direct"` 的出站。`direct` 通常用于直连出站，但真正决定引用是否成立的是标签值，而不是名称本身。若你的出站标签是 `proxy`，就应写 `"final": "proxy"`。

### 2. `route.final` 写成服务器地址或节点名称可以吗？

不能把服务器域名、IP 地址或订阅显示名称直接当作通用的 `final` 值。`final` 需要引用出站标签；如果节点配置对象的 `tag` 是 `node-a`，那么应写 `"final": "node-a"`。若使用的是出站组，也应引用该组对象的标签，而不是组内某个服务器地址。

### 3. `sing-box check` 报默认出站不存在，怎么办？

先逐字核对 `route.final` 与 `outbounds[].tag`，重点检查大小写、空格、连字符和是否误删了标签。例如：

```json
{
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct-out"
    }
  ],
  "route": {
    "final": "direct"
  }
}
```

这里 `final` 引用了不存在的 `direct`，而实际标签是 `direct-out`。修正为下面这样：

```json
"route": {
  "final": "direct-out"
}
```

如果修正后仍然报错，应确认检查命令使用的是你刚刚修改的文件，而不是客户端目录中的另一份同名配置。

### 4. `route.final` 写成数组可以吗？

本文采用字符串形式：

```json
"final": "direct"
```

不要把它写成没有官方依据的数组格式，也不要把整个出站对象复制到 `final` 中。官方文档当前展示的结构是字符串，也说明了该字段用于指定默认出站标签。([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/configuration/route/))

### 5. `check` 通过了，为什么连接仍然失败？

`check` 主要用于配置文件检查，不能替代连通性测试。检查通过后仍可能存在出站参数错误、远端不可达、系统权限不足、客户端没有重新加载配置等问题。此时应先确认客户端实际加载的文件，再查看启动日志，并区分是配置解析问题还是连接建立问题。

### 6. 不写 `route.final` 会怎样？

官方文档说明，`final` 为空时会使用第一个出站。因此，不写该字段并不等同于明确选择某个出站；当配置中的出站顺序发生变化时，默认行为也可能随之变化。为了让配置意图更清晰，建议在确实需要固定默认出站时显式写出标签。([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/configuration/route/))

## 参考资料

- https://sing-box.sagernet.org/zh-Hans/docs/configuration/
- https://sing-box.sagernet.org/configuration/route/
- https://sing-box.sagernet.org/configuration/route/rule/
- https://sing-box.sagernet.org/configuration/route/rule_action/
- https://sing-box.sagernet.org/zh-Hans/docs/changelog/

## 关于 云小狐

云小狐提供网络加速服务及相关客户端、订阅导入和连接排查教程，帮助用户了解不同系统下的配置使用方法。使用相关服务时，请遵守当地法律法规。官网：<https://www.yunxiaohu.com/%3E