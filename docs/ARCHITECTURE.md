# Eeecho 架构与数据流

> 这份文档讲清楚一件事：**一段录音是怎么变成一份发音反馈的**。
> 读完你应该能回答：接口有哪些、数据经过哪些模块、分数从哪来、哪些坑要避开。

## 1. 一句话比喻

把 OpenPronounce 想成一家**发音体检中心**：

- **前台**接单（网页 / HTTP 接口）
- **领班**看单子决定走哪条流程（`assess()` 分流）
- **几个专业工位**各管一摊（音素识别、文字转音素、对齐、打分）
- **仓库**存放工具和大部头资料（本地模型、ffmpeg、espeak-ng）

## 2. 四层架构

| 层 | 对应文件 | 职责 |
|---|---|---|
| 接口层 | `server.py`，`templates/`、`static/` | FastAPI 提供网页和 6 个 HTTP 接口 |
| 编排层 | `openpronounce/__init__.py`、`speech.py` | `assess()` 按"有无预期文本"分流；`speech.py` 汇总各工位结果 |
| 算法层 | `g2p.py`、`phones.py`、`gop.py`、`scorer.py` | 四个工位，每个只干一件事 |
| 资源层 | `models/`、`models/asr_models/`、`phone_model/`、espeak-ng、ffmpeg | 模型与外部程序 |

### 各工位职责

- `audio.py`：把任何格式的音频解码成 16 kHz 单声道的一串数字（波形）；检查录音质量；生成参考发音。
- `g2p.py`：Grapheme-to-Phoneme，文字转音素。英语查内置 CMUdict 词典，其他语种调用 espeak-ng。
- `phones.py`：音素识别。让模型逐帧听出"实际发出的音"，并给出每个音的置信度和时间位置。
- `gop.py`：Goodness of Pronunciation，发音优度。把"应该发的音"对齐到"听到的音"上，算出约 60 个特征。
- `scorer.py`：把特征喂给梯度提升树，输出人类评分员风格的四项分数。
- `speech.py`：总流水线，把以上全部结果拼成最终 JSON。

## 3. 核心洞见：两条路线对照音素

普通语音识别（ASR）会**自动纠错**。比如你想说 `designer` 但发音含糊，ASR 很可能直接输出一个合法单词 `developer`，错误就被悄悄抹掉了。

OpenPronounce 不靠这条路判分，而是把**声音**和**文字**都翻译成同一种"中间语言"——**音素**（语音的最小单位，用国际音标 IPA 表示），然后拿两份清单对照：

```
声音路线：录音 → ffmpeg 解码 → phones.py → 听到的音素 h ə l oʊ ...
文字路线：句子 → g2p.py 查词典 → 应该的音素 h ə l oʊ ...
                         ↓ 两路在 gop.py 强制对齐处汇合
                    逐音判断对错 → 词模型判断错词 → scorer.py 打分
                         ↓
                    结果 JSON
```

旁边还有一条支线：`speech.py` 调用 ASR 模型做文字转写（只用于 `transcribe` 字段和词错误率），并提取音高（pYIN）与能量（RMS）曲线。

## 4. 一次请求的完整旅程

以 `POST /pronunciation` 为例：

1. **接单**：`server.py` 的 `_load_upload()` 把上传文件暂存，交给 `audio.load()` 用 ffmpeg 解码成 16 kHz 单声道波形；临时文件用完即删。
2. **体检**：`audio.quality()` 查时长、音量、削波、信噪比，问题写进 `audio_quality.issues`。
3. **听音**：`phones.recognize_phones()` 让音素模型逐帧输出概率，解码成听到的音素序列 + 置信度 + 时间区间。
4. **查字典**：`g2p.phones_by_word()` 把预期句子变成"应该发的音素"。
5. **对齐**：`gop.analyze()` 把两份音素按时间贴上去，算特征；`word_mdd_*.json` 词模型给出"这个音/词读错的概率"。
6. **打分**：`scorer.py` 的梯度提升树把特征映射成人类评分员的 0–10 分，再 ×10 得到 0–100，产出 `total / accuracy / fluency / prosodic` 四项。
7. **汇总**：`speech.py` 把以上结果、转写、韵律曲线、`reliable` / `reasons` 拼成一个 JSON 返回。

> 被关掉的第 8 步：`acoustic=False` 会跳过"TTS 合成母语参考音 → 两段音频编码成向量 → DTW 对齐算距离"这条支线。详见 [`Develop-Logs.md`](Develop-Logs.md)。

## 5. 模型清单与术语

### 两类模型

| 类型 | 文件 | 大小 | 作用 |
|---|---|---|---|
| 大模型① 音素识别 | `models/phone_model/`（Wav2Vec2 + espeak 标签） | 约 1.2 GB | 声音 → 音素；评分主力，多语言共用 |
| 大模型② 单词转写 | `models/asr_models/en`、`fr` | 各约 1.2 GB | 声音 → 文字；只给转写和词错率 |
| 小模型（JSON） | `openpronounce/models/*.json` | 几 MB | 特征 → 错词概率、四项分数；在人评数据上训练 |

**模型是什么**：从大量数据里学出来的"判断规则包"，不是人写的 if-else 代码。大模型负责"听懂"，小模型负责"按人的标准打分"。

**ASR 是什么**：Automatic Speech Recognition，自动语音识别，把声音变成文字。上面②就是 ASR；①也能听声音，但输出音素而不是文字，所以不会被"自动纠正"掉发音错误。

其他会遇到的术语：

- **音素 / IPA**：语音的最小单位。英语 `the` 大约是 `/ðə/`。
- **G2P**：文字转音素，见上文。
- **GOP**：发音优度，衡量"这个音按预期发出来的可能性"。
- **DTW**：Dynamic Time Warping，动态时间规整。把长短不同的两条序列对齐，比如同一个句子的两遍朗读。
- **CTC**：模型输出音素/字符时处理"一帧对应多个音"的对齐方式。
- **梯度提升树**：很多棵决策树接力纠错的机器学习模型。
- **Wav2Vec2**：Meta 提出的自监督语音表示模型，能从音频里学出有用的特征。

### 当前语言支持

只有 `en` 和 `fr` 的模型在本地。源码里列着 `es/de/it/pt/nl`，但模型未下载，选了会尝试联网。

## 6. HTTP 接口

启动：`py -3.11 -m uvicorn server:app --host 127.0.0.1 --port 8000`

| 接口 | 表单字段 | 返回 |
|---|---|---|
| `POST /pronunciation` | `file`、`expected_text`、`lang`（默认 en） | 完整发音分析，Eeecho 主用 |
| `POST /free` | `file`、`lang` | 自由说话：转写、分数、说不清的词 |
| `POST /speech2text` | `file`、`lang` | `{"transcript": ...}` |
| `POST /phonemes` | `text`、`lang` | 音素列表及对应单词 |
| `POST /tts` | `text`、`lang` | 参考发音 wav |
| `GET /languages`、`/health`、`/docs` | — | 语言表、健康检查、接口文档 |

调用示例：

```bat
curl -F "file=@D:/Eeecho/support/OpenPronounce/audio/Shakespeare.mp3" -F "expected_text=To be or not to be, that is the question." -F "lang=en" http://127.0.0.1:8000/pronunciation
```

## 7. 结果字段怎么读

| 字段 | 含义 |
|---|---|
| `score` | 0–100 总分，等于 `scores.total` |
| `scores` | `total`、`accuracy`、`fluency`、`prosodic` 四项，0–100 |
| `differences.errors[]` | 每个读错的词：`word`、`expected`/`actual`（IPA）、`confidence`、`phones[]` |
| `differences.words[]` | 每个词的详细情况，含时间区间、`mispronounced`、`missing` |
| `reliable` / `reasons` | 这次评分能不能信；不能信时给出原因 |
| `prosody.f0` / `energy` | 音高与能量曲线（属于发音的一部分，不是独立维度） |
| `transcribe` | ASR 转写结果 |
| `formula_score` / `acoustic_distance` | 当前是 `null`，因为 `acoustic=False` 跳过了参考音对比 |

**两个必须记住的解释**：

1. `score` 不是雅思 band。它来自专家 0–10 分 ×10；干净的成人朗读约 80 分，70 多分是正常偏好区间。
2. 分数只是摘要，`differences.errors[]` 的错词诊断才有用。模型训练在 2–12 词短句上，长文本必须拆句，否则 `reliable=false`。

## 8. 与四项框架的对照

四项标准的定义与"对所有语言一律适用"的确定结论见根目录 [`README.md`](../README.md) 第 1 节。这里只说 OpenPronounce 覆盖了什么：

- **Pronunciation**：OpenPronounce 全覆盖（音素对错、错词诊断、音高能量曲线）。
- **Fluency and Coherence**：物理层（语速、停顿、节奏）由 `prosody` 和 `scorer` 的特征覆盖；逻辑连贯、观点展开**不覆盖**，需 ASR + 大模型。
- **Lexical Resource**、**Grammatical Range and Accuracy**：**不覆盖**，需 ASR + 大模型。

注意：框架对多语言通用，但 OpenPronounce 的分数可信度按语言不同——英语在人评数据上验证过，法语用通用模型 + 母语偏移校准，报告里要标注"仅供参考"。

## 9. 许可证

OpenPronounce 是 AGPL-3.0，espeak-ng 是 GPL-3.0。学习与自用没问题；未来若商用分发，必须评估合规（AGPL 要求基于它改出的服务向用户提供源码，闭源销售通常需要隔离设计或商业授权）。
