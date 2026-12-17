# Kafka

Kafka Tool 风格的侧边栏数据查询面板。

- **界面**：侧边栏面板列表中的「Kafka」入口。连接栏管理 broker 地址（支持 SSL 与 SASL PLAIN/SCRAM），下方三个视图：消息订阅、Topics、消费者组。
- **连接生命周期**：连接由你手动点「连接」启动；切换窗口/面板不会断开（Host 端空闲 15 分钟才回收，回来自动恢复现场并重新加载最新数据）；DSH 退出时全部自动断开，重启后保持断开、等你手动连接。
- **Agent 工具**：`kafka_query`（连接、topic/分区位点、消费者组 lag、peek 最新消息、按 offset 读单条消息），与面板共享 Host 端连接，全部只读。
- **消息订阅**：同时订阅多个 topic，可从最新、最早、指定时间戳或指定 offset 开始；列表只展示元数据（时间戳、topic、partition、offset、key、大小），虚拟滚动承载数万条缓冲；「加载更早」按分区向前翻页；点击行打开详情弹窗，按需拉取 payload，支持 Hex / 文本 / JSON（自动 pretty）三种查看方式。topic 选择器支持关键字过滤、「全选过滤结果」与「清空选择」（选择器旁的 ✕ 可一键清空已选）。
- **列宽**：消息流、Topics、消费者组，以及 Topics / 消费者组两处 offset 明细表，表头右缘都可拖动调整列宽——和 db-browser 的结果网格同一套实现（拖动时直接写 `<col>` 宽度、松手才提交一次状态，拖动开始先快照列宽再切 `table-layout: fixed`，所以不跳列）。全部数据列表共用同一个 `VirtualTable`。
- **过滤**：按分区、key 内容、offset 范围过滤当前缓冲。
- **Topics**：topic 列表（名称、分区数，数千个 topic 也能秒开），展开行按需加载该 topic 各分区的 begin/end offset 与消息量，一键送去订阅。展开后列表与详情之间是可拖动的分栏（`react-resizable-panels` 的 `Group / Panel / Separator`，垂直方向，默认 220px，可拖动或用方向键调整，双击分隔条恢复默认）。
- **消费者组**：组列表（状态、成员数），展开查看各 topic 分区的已提交位点与 lag；列表与详情同样是可拖动的垂直分栏。
- **刷新**：手动刷新按钮 + 可配置秒数间隔的自动刷新（polling）。

## 连接配置

面板表单的 broker、SSL、SASL 用户名与刷新间隔保存到插件自己的配置目录：

```
$DSH_HOME/plugins/kafka-tool/config.json
默认 ~/.dsh/plugins/kafka-tool/config.json
```

密码只在页面内存，不写入文件。文件结构：

```json
{
  "connection": {
    "brokers": ["10.0.0.1:9092"],
    "ssl": false,
    "sasl": { "mechanism": "plain", "username": "my-user" }
  },
  "refresh": { "enabled": true, "intervalSec": 10 }
}
```

插件 Config 的 `brokers` / `ssl` / `sasl` 只作为首次启动的部署默认值，运行时以文件为准：

```yaml
config:
  brokers: ['10.0.0.1:9092']
  ssl: false
  # sasl: { mechanism: plain, username: my-user }   # plain | scram-sha-256 | scram-sha-512
```

## 在其他终端安装

```bash
git clone <remote-url> dsh-kafka-tool-plugin
cd dsh-kafka-tool-plugin
pnpm install --prod   # 安装 kafkajs（唯一的运行时依赖）
```

然后在 DSH 的 **Plugins → Add plugin** 中选择该目录（本地目录以 link 方式装入，依赖从目录内的 `node_modules` 解析）；升级时 `git pull` 后在插件管理中重载即可。

## 测试

```bash
pnpm test
```

- `test/client.test.mjs`：面板模块注册、locale 字典完整性（无需 Kafka）。
- `test/host.test.mjs`：Host 端纯函数与路由校验（无需 Kafka）。
- `test/kafka.test.mjs`：端到端集成测试，需要可连接的 broker（默认 `localhost:9092`，可用 `KAFKA_TOOL_TEST_BROKERS` 指定；不可达时自动跳过）。测试会自建并清理临时 topic 与消费者组。

## 限制

- 详情拉取的 payload 超过 256 KiB 会被服务端截断；列表中的 key 截断到 8 KiB。
- 页面消息缓冲上限 5 万条：实时追加丢弃最旧的，历史翻页丢弃最新的（均有提示）。
- 「加载更早」每次点击每分区回填 100 条。
- 认证支持 TLS + SASL PLAIN/SCRAM；Kerberos、OAuth、mTLS 证书暂不可配置。

## 客户端构建

`client.js` 是**生成产物**，源码在 `src/client.js`。`build/client.mjs` 用 esbuild 把源码（含 `react-resizable-panels`）打成 CJS，再包回 `window.__ModuleLoader__.load({ id, factory })` 信封；`react`、`react-dom`、`react/jsx-runtime` 保持 external，由宿主模块表提供。产物不压缩，便于评审 diff 与调试。

```bash
pnpm build   # 重新生成 client.js
pnpm test    # pretest 先检查 client.js 是否与 src 一致，过期则失败，再跑测试
```

改界面请改 `src/client.js`，不要手改 `client.js`；改完运行 `pnpm build`，把源码和产物一起提交。`test/panels.render.test.mjs` 用真实 React 19 静态渲染产物，并校验产物只 require 宿主模块表里的名字。

DSH 0.3 的客户端使用 React 19；`@guozhi5658/srp-table` 最新的 peer 范围仍只写到 React 18。这里在 `pnpm-workspace.yaml` 的 `peerDependencyRules.allowedVersions` 中放行该依赖的 React 19，并由 React 19 的真实渲染测试覆盖。

## 开发约定：冷启动陷阱

Host 侧服务**禁止在 `apply()` 里一次性 `ctx.get()` 后就用**——冷启动时未声明依赖的行之间没有启动顺序保证，服务可能还没发布，静默跳过会导致注册永远不发生（曾因此出现面板 HTTP 404）。一律用 `ctx.inject(['tools'], ...)` 延迟到服务发布后注册（本插件的工具注册即如此；面板数据走 `connection/request` 事件，天然无时序问题）。改动 Host 端注册路径后，必须做一次完整 DSH 重启冒烟。
