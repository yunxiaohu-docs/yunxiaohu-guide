> 本文由 [云小狐](https://www.yunxiaohu.com/) 整理，更新于 2026-11-29。

# sing-box download_detour 如何迁移到 http_client：远程 rule-set 配置修正

## 一句话结论

远程 `rule-set` 中如果仍使用 `download_detour` 指定下载出站，应改为 `http_client`，并在顶层 `http_clients` 中定义对应的 HTTP Client；官方文档将远程规则集的 `download_detour` 标记为 sing-box 1.14.0 弃用字段，并说明将在 sing-box 1.16.0 移除。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/rule-set/))

## 适用场景

本文只处理一个配置迁移点：远程规则集对象中的 `download_detour` 如何迁移到 `http_client`。

适合以下情况：

- 配置中存在 `type: "remote"` 的远程规则集；
- 远程规则集对象中使用了 `download_detour`；
- 更新规则集时出现弃用提示；
- 准备升级到不再支持旧字段的 sing-box 版本；
- 希望让规则集下载使用一个可以复用、明确命名的 HTTP Client。

这里的“远程规则集”是指 `rule_set` 列表中 `type` 为 `remote` 的对象。本文不讨论 TUN、DNS、路由接口、节点测速或订阅服务选择，也不扩展到其他配置字段。

需要特别说明的是，不要把字段范围写成“`download_detour` 只能出现在远程规则集对象中”。不同历史版本或旧配置中可能还出现其他名称相近的下载出站字段；如果你的文件中还存在 `route.default_download_detour` 等未在本文示例中的字段，应按对应版本的官方 migration 文档或配置 schema 单独核对，不能直接套用本文的替换规则。本文只处理 `rule_set[].download_detour`。

## 分步骤迁移

### 第一步：定位远程规则集中的旧字段

在配置文件中搜索 `download_detour`，先确认它是否位于 `type: "remote"` 的规则集对象内。一个待迁移的结构可以写成下面这样：

```json
{
  "route": {
    "rule_set": [
      {
        "type": "remote",
        "tag": "rules-example",
        "format": "binary",
        "url": "https://example.com/rules-example.srs%22,
        "download_detour": "proxy",
        "update_interval": "1d"
      }
    ]
  }
}
```

在这个片段中，`download_detour` 的值 `proxy` 是出站标签。它不是固定关键字，也不是 HTTP Client 标签。实际配置中应填写已经存在的出站 `tag`；如果现有出站标签不同，就保留实际标签名称。

官方 rule-set 文档说明，`download_detour` 用于指定下载规则集时使用的出站，但该字段从 sing-box 1.14.0 起已弃用，替代字段是 `http_client`。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/rule-set/))

### 第二步：在顶层定义共享 HTTP Client

迁移后的写法需要把原来“直接指定出站”的关系放进 HTTP Client 的拨号字段中。顶层配置支持 `http_clients`，它与 `route`、`inbounds`、`outbounds` 等项目处于同一层级：

```json
{
  "http_clients": [
    {
      "tag": "rules-download",
      "detour": "proxy"
    }
  ]
}
```

这里的字段关系是：

- `tag: "rules-download"`：共享 HTTP Client 自身的标签；
- `detour: "proxy"`：HTTP Client 使用的上游出站标签；
- `proxy`：必须与配置中某个出站对象的 `tag` 完全一致。

需要注意，`detour` 属于 HTTP Client 使用的 Dial Fields，不应写成 `dialer.detour`。官方 Dial Fields 文档列出的结构中，`detour` 与 `bind_interface`、`connect_timeout` 等字段处于同一层级，其含义是上游出站的标签。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/shared/dial/))

换句话说，下面这种结构才是本文所依据的写法：

```json
{
  "http_clients": [
    {
      "tag": "rules-download",
      "detour": "proxy"
    }
  ]
}
```

不要根据其他组件的写法自行增加一层 `dialer`，也不要把普通出站标签直接当作 `http_client` 值，除非该标签同时确实是顶层 `http_clients` 中某个 HTTP Client 的标签。

如果你的远程规则集 URL 由云小狐提供的配置或订阅内容生成，迁移时仍应以导入后实际配置中的出站标签为准，不要把 `proxy` 当成固定名称。

### 第三步：用 `http_client` 替换 `download_detour`

在远程规则集对象中删除 `download_detour`，加入共享 HTTP Client 的标签：

```json
{
  "http_clients": [
    {
      "tag": "rules-download",
      "detour": "proxy"
    }
  ],
  "route": {
    "rule_set": [
      {
        "type": "remote",
        "tag": "rules-example",
        "format": "binary",
        "url": "https://example.com/rules-example.srs%22,
        "http_client": "rules-download",
        "update_interval": "1d"
      }
    ]
  }
}
```

迁移关系可以概括为：

```text
旧写法：rule_set[].download_detour = "proxy"
新写法：rule_set[].http_client = "rules-download"
        http_clients[rules-download].detour = "proxy"
```

`http_client` 的字符串形式应填写顶层 `http_clients` 中某个条目的 `tag`。官方 HTTP Client 文档明确说明，字符串值用于引用共享 HTTP Client；HTTP Client 本身再通过 Dial Fields 设置连接方式。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/shared/http-client/))

因此，下面的写法通常是不正确的：

```json
{
  "type": "remote",
  "tag": "rules-example",
  "format": "binary",
  "url": "https://example.com/rules-example.srs%22,
  "http_client": "proxy"
}
```

除非顶层确实存在一个 `tag` 为 `proxy` 的 `http_clients` 条目，否则这里的 `proxy` 只是出站标签，不是共享 HTTP Client 标签。正确做法是把出站标签放到 HTTP Client 的 `detour` 中，再让规则集引用 HTTP Client 标签。

### 第四步：检查是否需要默认 HTTP Client

如果每个远程规则集都明确写出 `http_client`，可以不配置默认值。若多个远程规则集需要使用同一个下载客户端，也可以在 `route` 中设置 `default_http_client`：

```json
{
  "http_clients": [
    {
      "tag": "rules-download",
      "detour": "proxy"
    }
  ],
  "route": {
    "default_http_client": "rules-download",
    "rule_set": [
      {
        "type": "remote",
        "tag": "rules-example",
        "format": "binary",
        "url": "https://example.com/rules-example.srs%22,
        "update_interval": "1d"
      }
    ]
  }
}
```

官方路由文档说明，`route.default_http_client` 是远程规则集使用的默认 HTTP Client 标签；当远程规则集没有单独设置 `http_client` 时，会使用该值。如果该字段为空但顶层定义了 `http_clients`，则使用列表中的第一个 HTTP Client。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/))

为了降低迁移时的歧义，建议先使用第三步的显式写法。这样可以直接从每个远程规则集看到它使用的 HTTP Client，不会因为后续修改默认客户端而意外影响其他规则集。

还需要注意，官方文档同时说明：如果既没有配置 `http_clients`，也没有配置 `route.default_http_client`，旧的隐式 HTTP Client 行为本身也已弃用，并计划在 sing-box 1.16.0 移除。长期配置不应依赖“自动使用默认出站”的旧行为。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/rule-set/))

### 第五步：删除旧字段并检查标签

迁移后，远程规则集应类似下面这样：

```json
{
  "type": "remote",
  "tag": "rules-example",
  "format": "binary",
  "url": "https://example.com/rules-example.srs%22,
  "http_client": "rules-download",
  "update_interval": "1d"
}
```

不要同时保留两个字段：

```json
{
  "type": "remote",
  "tag": "rules-example",
  "format": "binary",
  "url": "https://example.com/rules-example.srs%22,
  "download_detour": "proxy",
  "http_client": "rules-download"
}
```

这种写法没有完成迁移，因为旧字段仍然存在。完成修改后，至少检查以下关系：

1. `http_clients` 位于顶层，而不是放进 `route`；
2. `http_clients[].tag` 与 `rule_set[].http_client` 完全一致；
3. `http_clients[].detour` 填写的是已有出站标签；
4. 远程规则集仍保留必要的 `type`、`tag`、`format` 和 `url`；
5. 远程规则集对象中不再出现 `download_detour`；
6. 如果使用 `route.default_http_client`，其值也必须对应一个顶层 HTTP Client 标签。

### 第六步：使用当前客户端执行配置检查

sing-box 官方配置介绍提供了 `sing-box check` 命令，用于检查配置文件；也提供了 `sing-box format` 命令用于格式化配置。迁移完成后，可以先执行：

```bash
sing-box check -c config.json
```

如果本机使用的命令行版本支持该参数，检查通过后再启动客户端。不同图形客户端可能集成了不同版本的 sing-box，因此“官方文档中的字段存在”不等于“你当前客户端已经支持”；最终仍应以客户端实际集成版本、日志和配置校验结果为准。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/))

## 常见问题

### 1. `download_detour` 还能继续使用吗？

官方文档已将远程规则集的 `download_detour` 标记为 sing-box 1.14.0 弃用字段，并说明将在 sing-box 1.16.0 移除。旧版本是否仍能接受该字段，要看实际运行的 sing-box 版本；从维护角度看，不应在新配置中继续使用它。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/rule-set/))

### 2. `http_client` 可以直接填写普通出站标签吗？

通常不可以。`http_client` 的字符串形式是共享 HTTP Client 的标签，而不是普通出站的标签。普通出站标签应放在共享 HTTP Client 的 `detour` 字段中，然后由远程规则集通过 `http_client` 引用该 HTTP Client。

例如，`proxy` 是出站标签，`rules-download` 是 HTTP Client 标签，关系应是：

```text
http_clients[].tag    = "rules-download"
http_clients[].detour = "proxy"
rule_set[].http_client = "rules-download"
```

### 3. `detour` 应该写在 `dialer` 下面吗？

本文对应的 HTTP Client 配置中不应自行增加 `dialer` 层。HTTP Client 支持 Dial Fields，而官方 Dial Fields 结构将 `detour` 列为直接字段，因此示例使用：

```json
{
  "tag": "rules-download",
  "detour": "proxy"
}
```

如果你的配置还包含其他拨号参数，应按照当前版本的 HTTP Client 和 Dial Fields 官方文档核对字段层级，不要套用其他组件的旧格式。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/shared/dial/))

### 4. 不写远程规则集的 `http_client` 会怎样？

如果远程规则集没有单独设置 `http_client`，sing-box 会尝试使用 `route.default_http_client` 指定的客户端；当该字段为空但顶层存在 `http_clients` 时，官方文档说明会使用列表中的第一个客户端。若两者都没有配置，则会落入已弃用的隐式默认行为，不建议将其作为长期配置方案。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/rule-set/))

### 5. 为什么配置校验提示找不到 HTTP Client？

优先检查三个字符串是否完全一致：远程规则集中的 `http_client`、顶层 `http_clients` 条目的 `tag`、以及该 HTTP Client 中 `detour` 对应的出站 `tag`。其中任意一个拼写、大小写或层级不正确，都可能导致引用失败。

还要确认 `http_clients` 是顶层数组，而不是误放在 `route` 内。例如下面的层级是正确方向：

```json
{
  "http_clients": [],
  "outbounds": [],
  "route": {}
}
```

具体错误信息仍应以当前客户端的校验输出为准。

### 6. 旧配置中还出现 `route.default_download_detour` 怎么办？

本文不对该字段做迁移结论，也不建议把它直接替换成 `route.default_http_client`。请先确认该字段对应的 sing-box 版本、配置 schema 和官方 migration 文档，再单独处理。本文的替换范围仅是远程规则集对象中的 `download_detour`。

## 参考资料

- https://sing-box.sagernet.org/configuration/rule-set/
- https://sing-box.sagernet.org/configuration/shared/http-client/
- https://sing-box.sagernet.org/configuration/shared/dial/
- https://sing-box.sagernet.org/configuration/route/
- https://sing-box.sagernet.org/configuration/
- https://sing-box.sagernet.org/deprecated/

## 关于 云小狐

该平台整理网络加速服务相关的客户端安装、订阅导入、规则模式和连接排查教程，本文仅整理 sing-box 官方文档中的配置迁移信息。更多使用说明请访问 https://www.yunxiaohu.com/%EF%BC%8C%E5%B9%B6%E9%81%B5%E5%AE%88%E5%BD%93%E5%9C%B0%E6%B3%95%E5%BE%8B%E6%B3%95%E8%A7%84%E3%80%82