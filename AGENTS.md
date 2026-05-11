# Kiku — Agent 操作指南

## 仓库性质

这不是一个软件项目。这是 **CESP v1.0 语音包**，供 `peon-ping` / OpenPeon 系统使用。
不含代码、构建脚本、测试、或 CI。纯数据仓库。

## 核心文件

| 文件 | 角色 | 使用频率 |
|------|------|---------|
| `openpeon.json` | **清单文件** — CESP v1.0 规格，发音文件的唯一真相源 | 每次变更 |
| `sounds/*.wav` | 实际音频文件（共 41 个） | 新增/替换时 |
| `README.md` | 人读文档 + TTS 合成参考文本 | 查阅即可 |

## 两个必须同步的数据

**`openpeon.json` 的 `categories.*.sounds[]` 数组** 与 **`sounds/` 目录下的文件** 必须一一对应。
每添加或删除一个 `.wav` 文件，必须同时更新 `openpeon.json` 中的对应条目。
不一致会导致播放行为异常。

## 如何添加一个发音

1. 将 WAV 文件放入 `sounds/`，按约定命名：`<前缀>_<描述>.wav`
2. 在 `openpeon.json` 对应 category 的 `sounds` 数组中追加一个 `{file: "...", label: "..."}` 条目
3. 如需，更新 `README.md` 的语音列表表格
4. **禁止**独立操作步骤 1 或 2 —— 二者必须同步

## CESP 事件分类

每个 category 是一个事件触发器。以下是所有 category 及其文件前缀：

| 事件 ID | 文件前缀 | 含义 |
|--------|---------|------|
| `session.start` | `start_` | 会话启动问候 |
| `task.acknowledge` | `ack_` | 任务受理确认 |
| `task.complete` | `done_` | 任务完成 |
| `task.error` | `error_` | 任务出错 |
| `input.required` | `input_` | 等待用户输入 |
| `resource.limit` | `limit_` | 资源限制触发 |
| `user.spam` | `spam_` | 用户操作过快 |
| `session.end` | `end_` | 会话结束 |
| `task.progress` | `progress_` | 任务进行中 |

`openpeon.json` 中的 `category_aliases` 是简便别名（如 `greeting` → `session.start`），**不要新增 alias 指向不存在的 category**。

## 命名约定

- 文件前缀必须严格使用上表的固定字符串
- 描述部分用英文小写+下划线，语义明确（如 `done_fast.wav`、`error_notme.wav`）
- 全仓库已有 41 个文件覆盖全部 9 个类别，新增时请参照现有命名风格

## 重要约束

- `.sisyphus/` 目录是工具内部工作数据，请忽略，不要读取或修改
- 音频文件当前为 WAV 格式，后续可考虑转为 MP3（≤1MB/个，44100Hz）
- `preview.wav` 是可选的预览文件，不影响主功能
- 不存在构建/测试环节，验证方式为人工确认 `openpeon.json` 的有效 JSON 及文件引用是否可解析
