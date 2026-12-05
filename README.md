# Eeecho

> AI 口语陪练平台。给一段录音，按雅思口语四项框架给反馈。
>
> 当前阶段（2026-12-05）：发音评估引擎 **OpenPronounce** 已完成本地迁移并通过验收，作为一个 support 模块存在；**Eeecho 主体尚未开始搭建**。

## 1. 设计哲学（Design Philosophy）

Eeecho 的目标：做一个 AI 口语陪练平台，结合 TTS（文字转语音）与 AI，按口语的四项标准给反馈。四项标准是：

- **Fluency and Coherence**（流利度与连贯性）
- **Lexical Resource**（词汇资源）
- **Grammatical Range and Accuracy**（语法多样性与准确性）
- **Pronunciation**（发音）

### 四项框架对所有语言一律适用（2026-12-05 确定）

这四项来自雅思口语评分标准，但已经确认：**框架对所有语言通用，标准按语言重写，刻度不可直接搬**。

1. **维度名通用**：发音、流利连贯、词汇、语法是人类口语能力的四个切面，英语要考，法语、德语、日语也要考。Eeecho 的顶层框架固定为这四项，不随语言改变。
2. **维度内涵按语言重写**：每个维度里的具体标准必须换成目标语言的东西。比如发音——英语有 `/θ/`，法语有鼻化元音 `/ɑ̃/` 和小舌音 `/ʁ/`；词汇——英语的 `exorbitant` 对应法语的 `onéreux`；语法——英语靠时态和语序，法语靠性数配合与动词变位；衔接词——英语 `well / actually`，法语 `d'abord / ensuite`。
3. **分数刻度不可跨语言搬**：雅思 0–9 band 是在英语学习者常模上标定的，不能说法语 6.5 等于雅思 6.5。内部统一用 CEFR（A1–C2）做锚点；报告措辞用"基于雅思四维框架 + 对标 CEFR"，不直接宣称"雅思分数"。
4. **评分 prompt 参考目标语言的官方量表**：法语就参考 DELF/DALF 的 grille（词汇 lexique、形态句法 morphosyntaxe、音系 maîtrise du système phonologique、任务完成、社会语言得体），不要翻译雅思标准。
5. **发音分的可信度按语言标注**：英语的 OpenPronounce 分数在人工评分数据上训练验证过（皮尔逊相关 0.79）；法语用的是通用模型 + 母语偏移校准，源码注释明确说没有法语学习者被评分过。法语发音分在报告里要标注"仅供参考"。
6. **Coherence 靠 LLM 读转写文本**：OpenPronounce 的语速、停顿只覆盖 Fluency 的物理层，逻辑连贯、观点展开必须靠 LLM 评分。

### OpenPronounce 与 Eeecho 的关系

**OpenPronounce 不是 Eeecho 的主体，也不是运行时依赖**。它只是借鉴来的开源发音评估引擎，放在 `support/` 下供学习参考；整个 `support/` 目录已被 `.gitignore` 排除，**不会进入 Eeecho 仓库**。发音评估功能由 Eeecho 独立开发，不直接调用它。

它的价值在于**验证了技术路线可行**：音素级评估能覆盖 Pronunciation 全项和 Fluency 的物理层（语速、停顿、节奏）；其余三项需要后续用 ASR + 大模型补。这套原理和它的架构设计是 Eeecho 独立开发时的参考蓝本。

## 2. 目录地图

```
D:\Eeecho\
├─ README.md                      ← 本文件：项目地图、设计哲学、验收命令
├─ docs\                          ← 项目文档
│  ├─ ARCHITECTURE.md             ← 架构与数据流
│  ├─ Develop-Logs.md             ← 开发日志：决策与取舍
│  ├─ CONVENTIONS.md              ← 红线、约定、验收动作
│  └─ TASKS.md                    ← 待办与当前状态
├─ .gitignore                     ← 排除 support/ 与 WorkBuddy 数据
└─ support\                       ← 借鉴的开源项目，仅本地保留，不进仓库
   └─ OpenPronounce\
      ├─ OpenPronounce-main\      ← 源码（不要直接改）
      ├─ models\                  ← 三个模型共 3.6 GB
      ├─ audio\                   ← 测试音频与文本
      └─ scripts\                 ← 环境与下载脚本
```

以后其他借鉴的开源项目（如 TTS）也放 `support/` 下，同样不进仓库。这个目录相当于本地的"参考资料库"，不是产品代码。

## 3. 环境与启动

**环境**：Windows CMD；Python 3.11（`py -3.11`）；ffmpeg 已安装；espeak-ng 已安装（`C:\Program Files\eSpeak NG\espeak-ng.exe`）。

**新开 CMD 第一步**，先加载环境变量：

```bat
call D:\Eeecho\support\OpenPronounce\scripts\op-env.cmd
```

> 为什么要用 `call`：直接双击 `.cmd` 会开一个新窗口，变量只活在那个窗口里；用 `call` 才会把设置留在你当前这个窗口。这是 Windows 命令行的一个规矩，不是这个项目的特殊要求。

这个命令会：切到源码目录，设置 `OPENPRONOUNCE_PHONEME_MODEL`（音素模型位置）、`OPENPRONOUNCE_ESPEAK`（espeak-ng 位置）、`HF_ENDPOINT`（镜像站）。

**可编辑安装**（迁移后必须重装一次，否则 Python 仍指向旧路径）：

```bat
py -3.11 -m pip install -e "D:\Eeecho\support\OpenPronounce\OpenPronounce-main[app,dev]"
```

**确认安装指向新目录**：

```bat
py -3.11 -c "import openpronounce; print(openpronounce.__file__)"
```

期望输出指向 `D:\Eeecho\support\OpenPronounce\OpenPronounce-main\openpronounce\__init__.py`。

## 4. 验收命令

**英语**（已通过，2026-12-05 结果：score `68.7`，reliable `True`）：

```bat
py -3.11 -c "from openpronounce import load_audio, assess; r=assess(load_audio(r'D:/Eeecho/support/OpenPronounce/audio/Shakespeare.mp3'), 'To be or not to be, that is the question.', acoustic=False); print(r['score'], r['transcribe'])"
```

**法语**（已通过，2026-12-05 结果：score `66.8`，reliable `True`）：

```bat
espeak-ng -v fr -w D:\Eeecho\support\OpenPronounce\audio\fr_test.wav "Bonjour le monde"
py -3.11 -c "from openpronounce import load_audio, assess; r=assess(load_audio(r'D:/Eeecho/support/OpenPronounce/audio/fr_test.wav'), 'Bonjour le monde', lang='fr', acoustic=False); print(r['score'], r['transcribe'])"
```

> 迁移验收当天实际是把法语测试音频生成到系统临时目录，以免改动项目里的 `audio` 素材。上面这条是交接文档里的原始写法，会在 `audio\` 下新增一个 `fr_test.wav`，属于无害的测试产物。

**网页版**：

```bat
py -3.11 -m uvicorn server:app --host 127.0.0.1 --port 8000
```

浏览器打开 `http://127.0.0.1:8000`，语言只用 `en` / `fr`。接口文档在 `http://127.0.0.1:8000/docs`。

> 2026-12-05 17:19 已按用户要求关闭后台服务，端口 8000 当前无监听。需要时重新执行上面的启动命令即可。

## 5. 文档索引

| 文件 | 回答什么问题 |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | 系统怎么运作：录音怎么变成分数 |
| [`docs/Develop-Logs.md`](docs/Develop-Logs.md) | 开发日志：当初为什么这么定 |
| [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md) | 干活要守什么规矩 |
| [`docs/TASKS.md`](docs/TASKS.md) | 接下来做什么、做到哪了 |

## 6. 已知小出入

- 交接文档列出 `scripts\patch_paths.py`，实际目录中不存在；当前只有 `download_models.py` 和 `op-env.cmd`。不影响运行。
- `audio\fr_test.wav` 未预置，法语验收时需按上面的命令临时生成。
- 源码 `languages.py` 里还列着 es/de/it/pt/nl，但对应 ASR 模型没下载。**不要选择这些语言**，否则会尝试联网拉取。
