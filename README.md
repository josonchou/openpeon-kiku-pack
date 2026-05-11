# Kiku — 傲娇大小姐语音包

CESP v1.0 语音包，为 [peon-ping](https://github.com/opencode-ai/peon-ping) 提供傲娇大小姐风格的语音反馈。

## 角色设定

Kiku 是一位甜美中带点小傲娇的大小姐。她会用可爱的语气督促你工作，偶尔毒舌但又藏不住关心。适合喜欢元气满满又有点傲娇陪伴的开发者。

## 文件结构

```
kiku/
├── openpeon.json      # CESP v1.0 清单文件（唯一真相源）
├── README.md          # 本说明文档
└── sounds/            # 音频文件（42 个 WAV）
```

## 事件分类与语音列表

### session.start — 会话启动（5 个）

| 文件                 | 台词                                    |
| -------------------- | --------------------------------------- |
| `start_finally.wav`  | 哼，终于知道来找我了？我可等很久了。    |
| `start_welcome.wav`  | 你来啦~今天也要一起加油哦。             |
| `start_late.wav`     | 嗯？现在才知道打开我吗？慢死了。        |
| `start_tsundere.wav` | 欢迎回来。才、才不是因为想你了才这么说… |
| `start_newday.wav`   | 又是新的一天呢，开始吧。                |

### session.end — 会话结束（4 个）

| 文件                 | 台词                                  |
| -------------------- | ------------------------------------- |
| `end_comeback.wav`   | 要走了吗？…好吧，下次早点来。         |
| `end_bye.wav`        | 拜拜~今天辛苦啦，记得想我哦。         |
| `end_rest.wav`       | 结束了吗？那、那我也去休息了。        |
| `end_dontforget.wav` | 再见啦~下次不快点来的话我就不理你了！ |

### task.acknowledge — 任务受理（5 个）

| 文件                   | 台词                                   |
| ---------------------- | -------------------------------------- |
| `ack_trust.wav`        | 收到~交给我你放心。                    |
| `ack_easy.wav`         | 这种事情小菜一碟啦。                   |
| `ack_processing.wav`   | 嗯嗯，正在处理中…                      |
| `ack_letsgo.wav`       | 知道了，马上动手。                     |
| `ack_professional.wav` | 交给我吧，虽然不想承认但我可是专业的。 |

### task.complete — 任务完成（5 个）

| 文件               | 台词                           |
| ------------------ | ------------------------------ |
| `done_fast.wav`    | 完成啦~比想象中快吧？          |
| `done_praise.wav`  | 搞定！快夸我快夸我~            |
| `done_ez.wav`      | 轻轻松松嘛，下一个是什么？     |
| `done_awesome.wav` | 任务完成~我是不是很棒？        |
| `done_done.wav`    | 好啦好啦，做完了，不用崇拜我。 |

### task.error — 任务出错（5 个）

| 文件                 | 台词                              |
| -------------------- | --------------------------------- |
| `error_notme.wav`    | 啊…出错了。不是我的问题！         |
| `error_sorry.wav`    | 呜…搞砸了。能再给我一次机会吗？   |
| `error_check.wav`    | 咦？怎么不对？让我看看…           |
| `error_together.wav` | 报错了呢…要一起看看是什么问题吗？ |
| `error_accident.wav` | 这次真的是意外啦！不许笑！        |

### input.required — 等待输入（5 个）

| 文件                 | 台词                             |
| -------------------- | -------------------------------- |
| `input_wakeup.wav`   | 喂喂，你睡着了吗？我在等你诶。   |
| `input_decide.wav`   | 你到底要选哪个嘛？快点快点~      |
| `input_lookhere.wav` | 需要你确认一下哦，别看别的地方。 |
| `input_tellme.wav`   | 好啦好啦，告诉我你的决定。       |
| `input_speakup.wav`  | 愣着干嘛？说话呀~                |

### resource.limit — 资源限制（4 个）

| 文件                | 台词                                 |
| ------------------- | ------------------------------------ |
| `limit_toomuch.wav` | 啊哦，到上限了呢。你是不是用太多了？ |
| `limit_breathe.wav` | 让我喘口气嘛，你都用超了。           |
| `limit_rest.wav`    | 已经到限制了哦，稍微休息一下？       |
| `limit_easy.wav`    | 超额啦超额啦，悠着点用嘛。           |

### user.spam — 操作过快（4 个）

| 文件                | 台词                             |
| ------------------- | -------------------------------- |
| `spam_slowdown.wav` | 等等等等！你慢一点！             |
| `spam_onebyone.wav` | 一个一个来啦！你当我是机器人吗？ |
| `spam_toofast.wav`  | 停停停！太快了我跟不上！         |
| `spam_joking.wav`   | 你是不是在逗我？哪有这么快的！   |

### task.progress — 任务进行中（4 个）

| 文件                    | 台词                         |
| ----------------------- | ---------------------------- |
| `progress_wait.wav`     | 还在跑呢，别着急嘛。         |
| `progress_soon.wav`     | 进行中…进行中…快了快了~      |
| `progress_patience.wav` | 再等一下下就好，要有耐心哦。 |
| `progress_almost.wav`   | 还没完呢，不过快了！         |

## 使用方法

1. 确保已安装 [peon-ping](https://github.com/opencode-ai/peon-ping)
2. 将 `kiku/` 目录放入 peon-ping 的 packs 目录
3. 运行 `/peon-ping-use kiku` 切换到 Kiku 语音包
4. 享受傲娇大小姐的陪伴吧~

## 如何贡献

### 添加新发音

1. 将 WAV 文件放入 `sounds/`，按约定命名：`<前缀>_<描述>.wav`
2. 在 `openpeon.json` 对应 event category 的 `sounds` 数组中追加 `{ "file": "sounds/xxx.wav", "label": "台词文本" }`
3. 同步更新本 README 的语音列表

> ⚠️ **禁止只操作步骤 1 或 2** — `openpeon.json` 与 `sounds/` 必须保持一一对应，不一致会导致播放异常。

### 命名约定

| 事件               | 前缀        | 说明         |
| ------------------ | ----------- | ------------ |
| `session.start`    | `start_`    | 会话启动问候 |
| `session.end`      | `end_`      | 会话结束道别 |
| `task.acknowledge` | `ack_`      | 任务受理确认 |
| `task.complete`    | `done_`     | 任务完成     |
| `task.error`       | `error_`    | 任务出错     |
| `input.required`   | `input_`    | 等待用户输入 |
| `resource.limit`   | `limit_`    | 资源限制触发 |
| `user.spam`        | `spam_`     | 用户操作过快 |
| `task.progress`    | `progress_` | 任务进行中   |

- 前缀必须严格使用上表中的固定字符串
- 描述部分用英文小写 + 下划线，语义明确
- 请参照已有文件的命名风格

## 技术规格

| 项目     | 值                             |
| -------- | ------------------------------ |
| 格式     | CESP v1.0                      |
| 音频格式 | WAV                            |
| 语言     | 中文（zh-CN）                  |
| 语音总数 | 42（41 个事件语音 + 1 个预览） |
| 许可     | CC-BY-NC-4.0                   |
| 版本     | 1.0.0                          |
