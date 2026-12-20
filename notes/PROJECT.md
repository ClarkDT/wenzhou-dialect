# 温州话方言字幕 / 语音转文字项目

维护：Muse（Clark 2026-12-20 交办，可与 Antigravity 协作）。Clark 是温州话母语者与最终校对者。

目标链路：**温州话语音 → 正字字幕 + 普通话翻译字幕（双语 SRT）**

## 四块现状（2026-12-20）

### 1. 字表（并行线维护）
- `wenzhou_lexicon.csv/json`：v0.2 共 307 条（v0.1 263 条经 Antigravity 对照扩充，见 `antigravity-review-v02.md`、`CHANGELOG.md`）。
- 编号热更新：每条永久 ID（WZ####，`id_registry.json`），正字是可替换属性——证据指向新字时只换注册表当前字、旧字降异写并记变更，字幕/映射/引用不动。
- `hotwords.txt` 热词表、`postprocess_map.tsv` 误识别→正字映射、`variant_mapping.tsv` 异写映射。
- 待 Clark：口音片区（鹿城/瑞安/乐清/平阳）、medium/low 条目校对、字幕形态层级（正字到什么程度）。

### 2. 语音识别（已实测，结论：无现成正字输出）
- 选型调研见 `ASR-RESEARCH.md`。第一实测 **Dolphin-CN-Dialect `small.cn.prompt`**（0.4B，唯一明确点名温州话的本地模型，zh-WENZHOU token，原生热词+词级时间戳，Apache-2.0）。
- 已装 Render X `C:\Tools\wenzhou-asr\`（独立 venv，纯 CPU 推理，VRAM 零占用，不与 LM Studio/Diffusers.js 抢显存；模型 1.47GB 走 ModelScope）。
- 实测（`asr-test/RESULT.md`，28 跑次矩阵）：普通话 CER 0%、RTF 0.22–0.26；真温州话段（B站林伟业老师教学视频 BV1Vh411s7X6）普通话讲解基本听对，温州话复读输出稳定谐音串、不出正字、特征词命中 0；热词机制通但只小幅洗牌谐音，未拉向正字（样本无目标词，不能定论）；长音频必须切 ≤30s（77s 不切 RAM 涨到 9.4GB）。
- 预期管理：没有现成模型能直接输出温州正字（Dolphin 论文温州 CER 2.25% 应为普通话归一化口径；方言层基准 CER 可达 86%）。真实形态 = ASR 谐音/语义稿 → 热词拉向正字 → 后处理映射 → Clark 校对。
- 同批对照候选（同一段录音一起跑）：Qwen3-ASR-1.7B（context biasing 注入正字规范）、Fun-ASR-Nano-2512（热词+时间戳+标点工程省事）、faster-whisper turbo 基线。SenseVoiceSmall 开源版无吴语，已淘汰。
- 云端上限标尺：讯飞是唯一官方文档逐个列名含「温州话」的云服务（称可领免费额度）；注册/领额度需 Clark 拍板，未购买。

### 3. 语料（最大缺口，等 Clark 录音）
- 公开带正字逐字稿的温州话句子级语料不可得（Wenzhou Spoken Corpus 需申请；WenetSpeech-Wu 是上海/苏州话）。
- Clark 录音协议（三组，各 1–2 分钟，切 ≤30s 段）：
  1. 例句朗读：照字表 `example` 例句读（公平测热词与正字命中）；
  2. 日常自述：自由讲日常（测真实口语）；
  3. 温普夹杂：自然 code-switch（测混说鲁棒性）。
- 录法：手机录音即可，安静环境、距嘴 20–30cm，wav/m4a 都行；同时给正字稿（或先录后对稿）。
- 用途：双指标评分（语义 CER + 特征词正字命中率）、误识别样本填 `postprocess_map.tsv`、积累微调语料（音频+正字对齐）。

### 4. 字幕输出 + 翻译层（管线雏形已跑通）
- `subtitle_pipeline.py`（纯标准库）：ASR 分段 JSON/纯文本 → 后处理映射（最长匹配、三层防误伤、全部经 ID 注册表解析当前正字）→ SRT；`--bilingual` 输出正字+普通话双行。
- 翻译层：规则映射（字表 `mandarin` 释义按 ID 保证术语一致）先行，LLM 接口已留（`--translator llm --llm-cmd`，提示词带命中术语表，失败自动回退规则译文）。
- 测试：模拟样本替换 21 处、普通话陷阱句零误伤、翻译术语命中 37 处、12 个 unittest 全过。用法见 `PIPELINE.md`，示例在 `examples/`。
- 局限：守卫启发式、规则翻译不调语序不消歧、纯文本时间估算；真实误识别样本进来后才算数。

## 下一步（按优先级）
1. **Clark 录三组音** → 一键复测（Render X `cd C:\Tools\wenzhou-asr; .\run_clark.ps1 <录音.wav>`，自动四配置对比）→ 算 CER+正字命中率 → 误识别填映射表。
2. 同批对照 Qwen3-ASR-1.7B / Fun-ASR-Nano，定主力 ASR。
3. 字表继续扩（《温州话词语考释》摘录、Lexibank 读音层）+ Clark 校对争议项。
4. 语料够量后评估 LoRA/适配器微调；讯飞云端标尺测不测 Clark 定。

## 分工
- Muse：项目维护、ASR 实测与管线、字表工程、语料整理与评分。
- Antigravity：字表对照校验（已完成 v0.2 一轮）、独立复核。
- Clark：录音语料、正字与口音最终裁定、云端服务拍板。
