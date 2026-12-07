# Eeecho

> **AI 口语陪练平台** — 给一段录音，按四项标准给你能用的反馈。
> **AI spoken-language coaching** — record yourself speaking, get actionable feedback on four dimensions.

## 1. Eeecho 是什么 / What is Eeecho

练口语最难的不是"说得少"，而是**不知道错在哪**。Eeecho 的做法很简单：

1. 选语言和练习内容（跟读示范句，或就一个话题自由说）
2. 录一段音
3. 拿到一份反馈报告：四项评分 + **具体到某个音的纠错建议** + 标准示范朗读（可选用克隆音色）

四项标准参考雅思口语评分框架：

- **Pronunciation**（发音）
- **Fluency and Coherence**（流利与连贯）
- **Lexical Resource**（词汇资源）
- **Grammatical Range and Accuracy**（语法多样性与准确性）

Eeecho 不只给分数。发音会精确到"哪个音、听起来像发成了什么、怎么改"；词汇、语法、连贯性由大模型结合你的转写文本给出点评和提升建议。

## 2. 怎么用 / How to use

**当前状态（2026-12）**：设计与文档阶段，主体尚未发布，暂无可安装的版本。开发规划见 [`docs/TASKS.md`](docs/TASKS.md)。

产品完成后的用法：

1. **选练习** — 选语言（**V1 支持英语与日语**；韩语后续补充），选跟读材料或话题
2. **录音** — 跟读示范句，或自由表达
3. **看报告** —
   - 四项维度得分（内部对标 CEFR A1–C2，不宣称"雅思分数"）
   - 发音纠错：错在哪个音/哪个词、听起来像什么、怎么改
   - 流利度的物理指标：语速、停顿、节奏
   - 词汇、语法、连贯性的点评与练习建议

**当前支持范围**：

| 语言 | 听（已选定） | 说（已选定） | 状态 |
|---|---|---|---|
| **英语** | OpenPronounce | **待定**（GPT-SoVITS / IndexTTS 比较中） | **V1 重点** |
| **日语** | Pronunciada | **待定**（GPT-SoVITS / IndexTTS 比较中） | **V1 重点** |
| 韩语 | Pronunciada | GPT-SoVITS（唯一可用） | 后续补充 |

不在范围内：**法语**（两个 TTS 都不支持，只有评分没有示范音）、**粤语**（两个听引擎都不支持），以及其余组件不全的语言。完整实测矩阵见 [`docs/TASKS.md`](docs/TASKS.md)。

两点说明：

- **"听"这一侧已经定死，不做运行时自动挑引擎**——换引擎等于换标尺，分数口径会漂。英语的 Pronunciada、日语的 OpenPronounce 技术上都能用，但按约定不启用。详见 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) 1.3。
- **"说"这一侧尚未定案**，英语与日语都要等 GPT-SoVITS 与 IndexTTS 比较后才定。所以当前**没有任何语言是四件全通的**；英语唯一完整的是"听"侧（可用两套引擎做离线校准对照，不在产品内同时报分）。

## 3. 设计原则 / Design principles

- **四项框架对所有语言通用**，每个维度的具体标准按目标语言重写；分数对标 CEFR。
- **发音评判按语言分两轨**：英语是"音素对齐式"，日语是"拍与证据式"——语言结构不同，架构不同，不硬套同一套流水线。
- **每个语言绑定哪套引擎是显式约定的**，不做运行时猜测（见 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) 1.3）。
- **反馈必须可执行**：评分只是摘要，落到"哪个音、怎么改"才有用。
- **自然语流不惩罚**：弱读、连读等母语者的自然变化不算错。

设计细节、算法与出处见 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)。

## 4. 文档索引 / Documentation

| 文件 | 写什么 |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | 设计细节：数据怎么流、算法是什么、参考了哪些项目 |
| [`docs/Develop-Logs.md`](docs/Develop-Logs.md) | 开发日志：重要决定及其取舍 |
| [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md) | 开发习惯与红线 |
| [`docs/TASKS.md`](docs/TASKS.md) | 规划：当前状态与路线图 |

## 5. 鸣谢 / Acknowledgements

Eeecho 在研发过程中借鉴了以下开源项目，谨此致谢。

Eeecho's development has drawn on the following open-source projects. We are grateful to their authors and communities.

（按项目名排序 / in alphabetical order）

### espeak-ng

- **仓库 / Repository**：<https://github.com/espeak-ng/espeak-ng.git>
- **用途 / Purpose**：文字转音素（G2P）与语音合成工具，在发音评估实验中用于生成读音参考与测试音频。
  A text-to-phoneme (G2P) and speech synthesis tool, used in pronunciation-assessment experiments to generate phonetic readings and test audio.
- **许可证 / License**：GPL-3.0（以仓库内 LICENSE 文件为准 / see the repository's LICENSE file）

### GPT-SoVITS

- **仓库 / Repository**：<https://github.com/RVC-Boss/GPT-SoVITS.git>
- **用途 / Purpose**：语音合成与音色克隆的参考蓝本，"说"这一侧的方案来源之一（示范朗读、正确发音对比、反馈播报）。
  A reference blueprint for text-to-speech and voice cloning; one of the sources for the "speaking" side (model reading, reference audio for comparison, spoken feedback).
- **许可证 / License**：MIT（以仓库内 LICENSE 文件为准 / see the repository's LICENSE file）

### IndexTTS

- **仓库 / Repository**：<https://github.com/index-tts/index-tts.git>
- **用途 / Purpose**：语音合成与发音控制的第二个参考蓝本，"说"这一侧的可控性来源（音素级指定读音、语速控制、对照样本合成）。
  A second reference blueprint for text-to-speech and pronunciation control; the source of controllability on the "speaking" side (phoneme-level pronunciation, speaking-rate control, contrast-sample synthesis).
- **许可证 / License**：bilibili 模型使用许可协议（非标准开源许可，含规模门槛；以仓库内 LICENSE 文件为准 / see the repository's LICENSE file）

### OpenPronounce

- **仓库 / Repository**：<https://github.com/OpenPronounce/OpenPronounce.git>
- **用途 / Purpose**：发音评估的参考蓝本，验证了"音素对齐"技术路线（英/法轨）的可行性。
  A reference blueprint for pronunciation assessment; validated the feasibility of the phoneme-alignment approach (English/French track).
- **许可证 / License**：AGPL-3.0（以仓库内 LICENSE 文件为准 / see the repository's LICENSE file）

### Pronunciada

- **仓库 / Repository**：<https://github.com/moglearn/pronunciada.git>
- **用途 / Purpose**：日语发音评判与"证据式"评估思路的参考蓝本（日语轨），包括长短音、促音等日语特有判据。
  A reference blueprint for Japanese pronunciation evaluation and the evidence-based assessment approach (Japanese track), including Japanese-specific criteria such as long-vowel and sokuon timing.
- **许可证 / License**：Apache-2.0（以仓库内 LICENSE 文件为准 / see the repository's LICENSE file）

> 以上均为独立的第三方开源项目，不随本仓库分发。Eeecho 的发音评估功能为独立开发，未直接复用其代码。
>
> These are independent third-party projects and are not distributed with this repository. Eeecho's pronunciation evaluation is developed independently and does not reuse their code directly.
>
> 各项目许可证要求不同（尤其 AGPL / GPL），若有商用分发计划，请自行评估合规。
>
> License terms differ across these projects (notably AGPL / GPL). If you plan commercial distribution, please assess compliance on your own.

## 6. 许可证 / License

本项目自身许可证待定。/ To be determined.
