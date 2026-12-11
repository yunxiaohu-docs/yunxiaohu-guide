> 本文由 [云小狐](https://www.yunxiaohu.com/) 整理，更新于 2026-12-11。

# sing-box check 报错 unknown field 怎么排查：配置字段与核心版本核对

## 一句话结论

`sing-box check` 报出 `json: unknown field`，通常表示当前运行的 sing-box 核心无法识别配置中的某个字段；最稳妥的处理顺序是：记录完整报错、定位字段所在对象、确认实际核心版本，再按对应版本的官方配置文档修改或回退该字段。

## 适用场景

本文只处理一类具体报错：

```text
FATAL[0000] decode config at config.json: json: unknown field "字段名"
```

它常见于以下情况：

- 把其他客户端、其他配置格式或其他核心生成的配置直接交给 sing-box 使用；
- 配置文件来自较新的模板，但本机实际运行的是较旧的 sing-box 核心；
- 字段拼写、层级或命名方式不符合当前版本的 sing-box 配置结构；
- 修改配置后没有确认命令行调用的到底是哪一个二进制文件。

sing-box 官方文档说明，配置文件使用 JSON，并提供 `sing-box check` 用于检查配置；官方配置页面还会标注部分字段的引入版本，例如 `route.default_interface` 与 `route.auto_detect_interface` 都属于路由配置字段，但两者的适用条件和行为说明不同，不能仅凭字段名称互相替换。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/))

## 分步骤排查

### 第一步：完整保存报错，不要只截取最后一行

先在配置文件所在目录执行检查。Linux、macOS 或 Windows PowerShell 可以使用：

```bash
sing-box check -c ./config.json
```

如果配置文件不在当前目录，请改成实际路径：

```bash
sing-box check -c "/etc/sing-box/config.json"
```

`-c` 指定配置文件的写法可以在 sing-box 官方 GitHub 的问题记录中看到；官方配置文档则明确列出了 `sing-box check` 这一检查命令。([github.com](https://github.com/SagerNet/sing-box/issues/3926))

把以下信息一起保存：

```text
sing-box version
sing-box check -c ./config.json
```

重点不是只看 `unknown field`，而是保留字段名、配置文件路径以及版本输出。比如：

```text
FATAL[0000] decode config at config.json: json: unknown field "example_field"
```

此时真正需要查找的是 `example_field`，而不是泛泛地重装客户端或更换节点。

### 第二步：在配置中搜索报错字段

使用编辑器搜索完整字段名。Linux 或 macOS 可以执行：

```bash
grep -n 'example_field' ./config.json
```

Windows PowerShell 可以执行：

```powershell
Select-String -Path .\\config.json -Pattern 'example_field'
```

如果字段出现多次，先记录它所在的父对象。例如字段可能位于：

```json
{
  "route": {
    "example_field": true
  }
}
```

也可能位于某个 outbound、inbound、DNS server 或 rule 项目内部。相同的字段名放在不同层级，含义可能完全不同，因此不要只把字段复制到另一个位置就认为问题已经解决。

### 第三步：确认当前调用的核心版本与路径

先查看版本：

```bash
sing-box version
```

再确认命令实际调用的是哪个文件：

```bash
which sing-box
```

Windows PowerShell：

```powershell
Get-Command sing-box
```

如果系统中同时存在发行版安装、手动下载版本和图形客户端内置核心，可能会出现“编辑器里看到的是一个版本，命令行检查使用的是另一个版本”的情况。此时应以执行 `sing-box check` 的同一个二进制文件为准，而不是以客户端界面显示的版本为准。

如需明确指定二进制文件，可以这样执行：

```bash
/path/to/sing-box version
/path/to/sing-box check -c ./config.json
```

Windows 示例：

```powershell
.\\sing-box.exe version
.\\sing-box.exe check -c .\\config.json
```

官方安装文档列出了包管理器、手动安装和指定版本安装方式，但没有为所有系统统一规定唯一安装路径；因此排查时确认实际命令路径很重要。([sing-box.sagernet.org](https://sing-box.sagernet.org/installation/package-manager/))

### 第四步：对照当前官方配置页，而不是只参考旧教程

打开报错字段对应的官方配置页面，核对四项内容：

1. 字段是否存在；
2. 字段是否位于正确的父对象下；
3. 字段值是布尔值、字符串、数字、数组还是对象；
4. 页面是否标注了引入版本、弃用状态或平台限制。

例如官方 `route` 文档明确说明，`default_interface` 只支持 Linux、Windows 和 macOS，用于默认绑定指定网卡；`auto_detect_interface` 用于自动绑定默认网卡，并且官方文档注明，当设置了 `auto_detect_interface` 时，`default_interface` 不生效。这个说明只适用于这两个已明确记录的字段，不能推广成其他字段也具有相同规则。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/))

如果你的配置由订阅或客户端自动生成，建议先在客户端完成订阅更新，再导出当前配置进行检查。需要订阅时，可在云小狐获取自己的订阅信息并导入客户端；导入后仍应以客户端实际生成的配置和核心版本为准，不要手工拼接未经确认的字段。

### 第五步：用最小配置判断是字段问题还是整份配置问题

不要直接在几百行订阅配置中反复修改。可以先创建一个只包含基础结构的测试文件：

```json
{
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
    "final": "direct"
  }
}
```

保存为 `minimal.json` 后执行：

```bash
sing-box check -c ./minimal.json
```

如果最小配置可以通过，而原配置仍然出现 `unknown field`，说明问题集中在原配置中的字段、对象层级或版本兼容性，而不是命令本身。此时可以复制原配置的一小段内容到测试文件中，每次只加入一个模块，直到重新出现同一报错。

这种方法也能避免把“配置结构检查”误认为“网络连通性测试”。`check` 主要用于解析和初始化配置；即使检查通过，也不代表订阅节点可用、目标网站可访问或 TUN 已经正常接管流量。

### 第六步：根据字段来源选择修复方式

确认字段确实不被当前核心识别后，通常有三种处理方式：

#### 方案 A：升级到支持该字段的核心

适用于字段在当前官方文档中存在，并且配置模板明确要求较新的 sing-box 版本。升级前应备份配置，并确认新版本仍支持你实际使用的协议、平台和构建功能。不要只替换一个客户端文件而忽略其配套资源或系统服务。

#### 方案 B：删除或改写该字段

适用于该字段不是必需项，或者官方文档显示有新的替代写法。修改前先复制备份：

```bash
cp ./config.json ./config.json.bak
```

Windows PowerShell：

```powershell
Copy-Item .\\config.json .\\config.json.bak
```

修改后重新执行 `sing-box check -c ./config.json`。如果报错字段改变了，说明已经进入下一层校验；这时应继续按新的完整报错排查，而不是一次性删除大量配置。

#### 方案 C：让生成配置的一方输出兼容版本

如果配置来自订阅、面板或图形客户端，手工删除字段可能在下次更新订阅时恢复。更稳定的做法是让生成端按照实际核心版本输出配置，或者在客户端更新核心后再重新导入订阅。第三方项目的 issue 中也能看到，服务端或生成器新增字段，而客户端核心尚未支持时，会导致整份配置解析失败；这类问题本质上是生成端与使用端的版本兼容问题。([github.com](https://github.com/hiddify/hiddify-app/discussions/2163))

## 常见问题

### 1. `unknown field` 是不是说明 JSON 格式写错了？

不一定。JSON 语法错误通常会出现类似 `invalid character`、`unexpected end of JSON input` 等提示；`json: unknown field` 说明解析器已经读到了一个 JSON 字段，但当前配置结构不接受这个字段。仍然需要同时检查字段拼写、层级和核心版本。

### 2. 把报错字段删掉后，`check` 通过了，是否可以直接使用？

不能直接等同。删除字段可能让配置通过结构检查，但也可能改变代理、DNS、路由或传输行为。应继续检查相关对象是否还缺少必需字段，并在合法环境下验证客户端启动、日志和实际连接情况。官方文档中的字段说明、平台限制和版本标记应作为判断依据，而不是只以“能通过 check”为唯一标准。

### 3. 为什么客户端能导入，命令行 `sing-box check` 却失败？

常见原因是两者使用的核心不是同一个版本，或者客户端在导入时转换了配置格式。请分别查看客户端使用的核心版本、命令行 `sing-box version` 输出和 `Get-Command sing-box` 或 `which sing-box` 的路径。只有确认它们指向同一核心后，命令行检查结果才具有直接可比性。

### 4. `sing-box check` 通过后仍然无法连接，下一步查什么？

先区分“配置解析成功”和“网络连接成功”。可以依次查看运行日志、出站标签、域名解析、系统防火墙、客户端代理模式以及订阅是否已经更新。不要因为 `check` 通过就直接判断节点、线路或目标服务一定可用。

### 5. 官方文档没有找到这个字段，能不能继续参考搜索结果里的配置？

不建议直接复制。搜索结果可能对应旧版本、分支版本、第三方封装核心或其他软件。优先确认字段是否出现在 sing-box 官方文档、官方仓库源码或官方 issue 中；如果只能找到第三方资料，应把它视为待核实信息，并结合本机版本做最小实验。

## 参考资料

1. sing-box 官方配置总览：<https://sing-box.sagernet.org/configuration/%3E
2. sing-box 官方路由配置：<https://sing-box.sagernet.org/configuration/route/%3E
3. sing-box 官方安装与包管理：<https://sing-box.sagernet.org/installation/package-manager/%3E
4. sing-box 官方 GitHub issue：`check -c` 配置检查示例：<https://github.com/SagerNet/sing-box/issues/3926%3E
5. sing-box 官方 GitHub issue：`unknown field` 报错示例：<https://github.com/SagerNet/sing-box/issues/620%3E

## 关于 云小狐

云小狐提供网络加速服务与相关客户端、订阅导入和连接排查教程，帮助用户按设备和使用场景完成配置。使用相关服务时，请遵守当地法律法规。官网：<https://www.yunxiaohu.com/%3E