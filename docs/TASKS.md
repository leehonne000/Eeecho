# 待办与当前状态

> 每次开工先读这个文件，收工更新它。
> 状态标记：`待办` → `进行中` → `已完成` / `已暂停`。

**最后更新**：2026-12-06 15:00

## 当前状态一句话

"听"这一侧两条轨已通（OpenPronounce 英/法、Pronunciada 日语）。"说"这一侧现在**两条路线并行且都已本机跑通**：GPT-SoVITS v5 整合包在 `support/`，IndexTTS 2.5 源码部署在 `support/index-tts/`（WebUI 7860，8 GB 显存可用）。**两条都未最终选定**，取舍等实测数据。Eeecho 主体尚未开始搭建，当前阶段仍是"立文档 + 摸清组件"。

## 已完成

| 事项 | 日期 | 验收证据 |
|---|---|---|
| OpenPronounce 迁入 `D:\Eeecho\support\OpenPronounce\` | 2026-12-05 | 目录结构与模型文件数核对：phone_model 6 个、en 6 个、fr 5 个 |
| 可编辑安装重指向新目录 | 2026-12-05 | `pip show` 显示 Editable project location 为新路径；`import` 输出指向新 `__init__.py` |
| 源码模型路径改为本地 | 2026-12-05 | 全项目搜索无 `D:\temp` 残留；`speech.py`、`languages.py` 均指向新目录 |
| `/pronunciation` 关闭联网参考音 | 2026-12-05 | `server.py` 第 64 行为 `acoustic=False` |
| 英语验收 | 2026-12-05 | score `68.7`，`reliable=True`，转写正常，错误词为空 |
| 法语验收 | 2026-12-05 | score `66.8`，`reliable=True` |
| 网页版启动验收 | 2026-12-05 | `GET /` 返回 HTTP 200，页面标题正常 |
| 关闭后台服务 | 2026-12-05 17:19 | 后台任务已停止，端口 8000 无监听，HTTP 请求连接失败 |
| 建立文档骨架 | 2026-12-05 | 初始五份文档建于 docs/ |
| 确定四项框架跨语言规则 | 2026-12-05 | 查证雅思官方 band descriptor 与 DELF/DALF 评分表，结论写入根目录 README 第 1 节与开发日志 |
| 调整文档结构 | 2026-12-05 17:57 | README 移至根目录并并入 Design Philosophy；DECISIONS 重命名为 Develop-Logs；删除旧文件；交叉引用已同步 |
| 排除 support/ 并明确独立开发 | 2026-12-05 18:06 | 新建 .gitignore 排除 support/（含 3.6 GB 模型）；相关文档措辞改为"独立开发，不直接调用" |
| 调研日语发音评估方案（Pronunciada） | 2026-12-05 18:40 | 克隆到 `support/Pronunciada/` 并手动安装试跑；确认输出为"接受概率 + 纠错证据"式，日语长短音/促音检出率约 95–99%（FLEURS 母语录音），高低重音不评 |
| 确定发音评判按语言分两轨 | 2026-12-05 19:05 | 架构对照写入 ARCHITECTURE.md 第 2 节；归类规则写入 CONVENTIONS.md C8；决定记录写入 Develop-Logs.md |
| 文档按读者重新分工 | 2026-12-05 19:25 | README 改为用户视角（是什么/怎么用 + 中英文鸣谢），移除全部本地 support 路径；ARCHITECTURE 改为设计细节（算法与出处）；CONVENTIONS 新增 C9 鸣谢约定 |
| 确定"说"的技术路线 | 2026-12-05 21:35 | 选 GPT-SoVITS（MIT、中英日、8 GB 可微调、Windows 整合包）；排除 F5-TTS（无日语、权重 CC-BY-NC）与 XTTS v2（无音素控制、CPML）；决定写入 Develop-Logs |
| 建立"想 / 说 / 听"分工 | 2026-12-05 21:20 | LLM+RAG=想、GPT-SoVITS=说、OpenPronounce/Pronunciada=听、Eeecho=编排层；写入 ARCHITECTURE 第 1 节 |
| GPT-SoVITS v5 部署到 `support/` | 2026-12-05 22:14 | 解压 `GPT-SoVITS-v5-20261005.7z` → `support/GPT-SoVITS-v5-20261006/`，18 GB；底模（v2/v4/v5）随包自带，无需另下；主界面 9874 / 推理 9872 / API 9880 |
| 建 `temp/` 临时区 | 2026-12-05 21:34 | 写入 `.gitignore`；`git check-ignore` 验证生效；首个文件为 `temp/GPT-SoVITS-源码部署.md` |
| IndexTTS 2.5 部署到 `support/index-tts/` | 2026-12-06 | 源码 + uv 环境（Python 3.11.9）；权重 5.2 GiB（ModelScope）+ 辅助模型约 2.8 GiB（hf_cache）；9 个关键文件按字节精确校验全对；WebUI 起于 7860 |
| 确认 IndexTTS 发音控制语法 | 2026-12-06 | 读源码 `infer_v2_5.py` 与 `pinyin.vocab`：中文 `<行\|XING2>` 走 SPECIAL_TOKEN_2、英文 `<think\|TH IH1 NG K>` 走 SPECIAL_TOKEN_1、日文 `<鍵\|かぎ>` 不加 token 直接替换假名；写入 ARCHITECTURE 5.4 |
| 确定对比式反馈设计（ABAB 四段） | 2026-12-06 | 两种错误素材（学员原音切片 / 合成模拟错误版）+ 四段序列 + 0.5–1.5 秒约束 + 音素造错写法（TH→S、+OW0）；写入 ARCHITECTURE 5.7 |
| 明确"说"保留两条并行路线 | 2026-12-06 | GPT-SoVITS（MIT）与 IndexTTS（bilibili 协议）**不互为替代**；六维对照表写入 ARCHITECTURE 5.2，许可证差异写入第 9 节 |

## 待办

### 第一阶段：地基（当前）

| 事项 | 状态 | 说明 |
|---|---|---|
| 确认新文档体系是否符合预期 | 待办 | 用户看过后再决定是否调整 |
| 确定 Git 提交策略 | 待办 | 项目已有 `.git` 仓库（2 次提交）；当前文档改动尚未提交，是否提交由用户决定 |
| 清理 `D:\temp` 旧副本 | 待办 | **必须先保留 `D:\temp\.workbuddy`**；清理前按红线 R2 确认 |

### 第二阶段：Eeecho 主体骨架

| 事项 | 状态 | 说明 |
|---|---|---|
| 明确 Eeecho 技术栈与目录结构 | 待办 | 需要用户先确认方向。四项框架已定为对所有语言通用（见 README 第 1 节） |
| 为 en/fr 各建一份评分标准"语言包" | 待办 | 按目标语言官方量表写，法语参考 DELF/DALF grille；不翻译雅思标准 |
| 打通最小链路：录音 → 发音评估分 + ASR 转写 | 待办 | 关键第一步，先拿到两类信号；发音评估由 Eeecho 独立开发，按语言分轨（英/法音素对齐式、日语拍与证据式，见 ARCHITECTURE.md 第 2 节） |
| 设计 TTS 方案（示范句、正确发音对比、反馈朗读） | 进行中 | **两线并行**，见 ARCHITECTURE 5.2。已实测：IndexTTS WebUI 跑通零样本克隆。下一步：含 /θ/ 的句子做 A/B（带标注 vs 不带），ASR 回读验证标注是否生效 |
| 验证合成对照组的可辨性（5.7 的生死线） | 待办 | 同一参考音造三组"错误/正确"（TH→S、/kt/+OW0、/nd/+OW0），盲听能否一遍分辨。分不出说明合成质量不够，先调参数，别急着做教学设计 |
| 切音与强制对齐落地 | 待办 | 学员原音切片（0.5–1.5 秒）依赖"听"层给出音素起止时间；这是 5.7 ABAB 的前置条件，也是"听"与"说"在数据上的接缝 |
| 建立音素集映射表 | 待办 | "说"（g2p_en / pyopenjtalk）与"听"（CMUdict / espeak / ZIPA IPA）三套符号必须映射到同一张表，否则示范音与评分基准对不上（见 ARCHITECTURE 1.2） |
| 延迟打点与分屏出结果 | 待办 | 打点 T0 录音结束 / T1 转写完成 / T2 发音分出 / T3 LLM 首 token / T4 点评完成 / T5 反馈音频可播，跑 10 次取中位数；设计"先出转写+发音分，点评流式补上" |
| 示范音预生成与缓存 | 待办 | 题库固定，可按选定音色批量合成并缓存，练习时延迟归零（见 ARCHITECTURE 5.5） |
| 设计日语轨（拍与证据式）文本前端与特判模块 | 待办 | 汉字读音需形态素分析 + 读音词典（如 OpenJTalk / pyopenjtalk）；长短音/促音/清浊是必判项；高低音高重音可作为差异化能力补 |
| 设计本地服务与 OpenPronounce 的调用方式 | 待办 | 建议走 HTTP 接口，保持模块隔离；GPT-SoVITS 同理，走 `api_v2.py`（API 9880），不改其源码 |

### 第三阶段：雅思四项评分

| 事项 | 状态 | 说明 |
|---|---|---|
| 写 Lexical Resource / Grammatical Range / Coherence 的 LLM 评分 prompt | **已暂停** | 用户说过"先别着急写"，等明确指示再解除 |
| 写合并 OpenPronounce + LLM 结果的报告脚本 | **已暂停** | 同上 |
| 评估 AGPL-3.0 / GPL-3.0 商用合规 | 待办 | 商用分发前必须做 |

## 下一步建议

按用户偏好，不替你做决定。如果继续推进，我建议顺序是：

1. 你先扫一眼根目录 README 和 docs 下的四份文档，有不顺手的地方现在改（文档越早改越省事）。
2. 确认 `D:\temp` 旧副本可以清理（保留 `.workbuddy`），把空间腾出来。
3. 等你说"开始搭骨架"，我们再从**最小可跑通链路**动手：一段录音同时拿到发音分和转写文本。那是后面所有报告的地基。

## 已知限制（写进任务背景，别踩）

- 模型训练在 2–12 词短句，长文本必须拆句。
- `reliable=false` 时不要展示分数，按 `reasons` 提示重录。
- 只有 `en` / `fr` 可用；`es/de/it/pt/nl` 模型未下载。
- `score` 不是雅思 band，是专家 0–10 分 ×10。
- GPT-SoVITS 参考音频有硬校验：必须 3–10 秒，超出直接报错。
- 本机 8 GB 显存：v2Pro 推理够用；微调 SoVITS batch=1、GPT batch=2；不开 DPO（< 12 GB 训不了）。
- GPT-SoVITS 整合包在 `support/`（18 GB，已 gitignore）；不修改其源码，只通过 `api_v2.py` 或命令行调用。
- IndexTTS 是**非标准开源许可**（bilibili 模型使用许可协议）：月活 >1 亿或年收入 >1 亿人民币需另申请商业许可。自用与开源不受影响，但它给不了 MIT 的自由度。
- IndexTTS 本机 8 GB 实测：`--fp16` 必需；显存 <10 GB 时**自动跳过 QwenEmotion**，"用一句话描述情感"不可用（滑条与参考音控制仍可用）；不要开 `--cuda_kernel`（需 nvcc 且多占 1–2 GB）。
- `uv run` 每次都必须带 `--extra webui`，否则它会把 `gradio` 当多余依赖卸掉。
