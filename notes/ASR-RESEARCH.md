# 温州话 ASR 选型调研（2026-12-20）

> 目的：为温州话（吴语瓯语）方言字幕/语音转文字选第一实测模型。约束：Render X（RTX 4060 Ti 16GB，LM Studio 35B 常驻占 ~15GB VRAM、Diffusers.js 也要显存）、不买 API、Clark 母语校对、已有字表 v0.1（263 条 + `hotwords.txt` 257 词 + 后处理映射）。
> 方法：只查公开官方文档/模型卡/论文，区分三档证据：**①明确点名温州话 ②声称支持吴语/中文方言 ③实测数据**。所有链接为调研当日（2026-12-20）可达页面。

## 结论先行

**第一实测：Dolphin-CN-Dialect `small.cn.prompt`（0.4B）** —— 这是目前公开模型里**唯一明确点名支持 Wenzhou（zh-WENZHOU）**的本地开源模型，且原生支持热词文件（可直接喂 `hotwords.txt`）、词级时间戳、Apache-2.0、ModelScope 国内下载，体积小到可先在 CPU 上跑、完全不跟 LM Studio 抢显存。

**同批对照（同一段录音一起跑）：**
1. **Qwen3-ASR-1.7B**（声称吴语 + 上下文 biasing 可塞字表；需腾 ~4GB 显存或等 LM Studio 空窗）
2. **Fun-ASR-Nano-2512**（声称 7 大方言含吴语 + 热词 + 时间戳，800M）
3. **faster-whisper large-v3-turbo**（基线对照组，预期最差，但字幕管线最成熟）

**必须先说清的预期管理**：没有任何证据表明现成模型能直接输出温州话**正字**（吾/渠/匄/眙…）。所有「方言 CER」数字大概率以**普通话归一化文本**为参考（听懂意思、写成普通话），与「方言正字转写」是两回事（见下「关键口径问题」）。所以本项目的真实形态大概率是：ASR 出普通话语义稿/谐音稿 → 热词 biasing 拉向正字 → `postprocess_map.tsv` 确定性替换 → Clark 校对。第一实测要测的正是「热词能把输出拉多远」。

---

## 关键口径问题：两个互相矛盾的温州 CER

| 来源 | 温州话结果 | 口径 |
|---|---|---|
| Dolphin-CN-Dialect 论文 Table 1（arXiv:2605.08961，2026-05） | Dolphin-0.4B **2.25%**、FireRed-AED 2.42%、Qwen3-1.7B 3.19%、Fun-ASR-Nano 4.08%、Paraformer-zh 4.29%、SenseVoice-S 20.50% | 内部 Haitan 测试集，未披露温州子集的说话人/场景/参考文本规范；同表 wu=9.49%、shanghai=7.81%、minnan=20.74%，温州反而最容易——高度可疑是**带口音普通话或普通话归一化参考**，不能按「真温州话正字 CER 2.25%」理解 |
| GLAD-CSpeech（Interspeech 2026，真方言基准；此处为二手解读页，未核原文） | Qwen3-ASR 温州 **86.17%**（成都 4.42%）；温州与梅县客家在所有基线最差 | 参考文本为**方言层转写**而非普通话归一化，区分真方言与带腔普通话——这才是 Clark 场景的口径 |
| WenetSpeech-Wu 基准（上海/苏州吴语，9.75h） | Paraformer 64.92%、Dolphin-small 26.93%（CER） | 真吴语 ASR；温州瓯语与太湖片吴语互通度更低，只会更难 |

**解读**：厂商表里的个位数 CER = 「听懂方言、输出普通话」的能力；真方言正字转写目前是 60–86% CER 的未解问题。选型因此不看厂商 CER 排名，看：是否点名温州、热词机制强不强、能不能微调、字幕时间戳、显存占用。

来源：https://arxiv.org/html/2605.08961v1 ；https://nanless.github.io/audio-research-portal/posts/conference-interspeech-2026-conference-paper-id-xu26j-interspeech-cabcda6a43/ （二手解读，引用需谨慎）；https://huggingface.co/datasets/ASLP-lab/WenetSpeech-Wu

---

## 对比表（本地开源）

| 模型 | 温州/吴语证据档 | 参数/显存 | 热词/biasing | 时间戳/字幕 | 许可 | 国内下载 |
|---|---|---|---|---|---|---|
| **Dolphin-CN-Dialect small.cn / small.cn.prompt** | **①点名 Wenzhou**（22 方言含 Wu、Shanghai、Wenzhou）；论文温州 CER 2.25%（口径存疑，见上） | 0.4B；fp16 权重 ~0.8GB，CPU 可跑 | ✅ 两种：encoder deep-biasing（small.cn）/ prompt 热词（small.cn.prompt），`--hotword_list_path hotwords.txt` 直接喂文件 | ✅ 词级时间戳（2026-05-09 版起全系支持）；⚠️ 无标点输出 | Apache-2.0 | ModelScope + HF（hf-mirror） |
| **Qwen3-ASR-1.7B / 0.6B**（2026-01-29 开源） | ②22 种中文方言含**吴语、浙江**，未点名温州；GLAD 真方言口径温州 CER 86.17% | 1.7B（fp16 权重 ~3.4GB+激活）/ 0.6B（~1.2GB+）；与 LM Studio 并存需 0.6B 或腾显存 | ✅ context/prompt biasing（自由文本塞字表子集）；可强制 language | ⚠️ 本体无时间戳，需另挂 Qwen3-ForcedAligner-0.6B（11 语种，中文在内） | Apache-2.0 | ModelScope（Qwen 系原生）+ hf-mirror |
| **Fun-ASR-Nano-2512**（2025-12） | ②7 大方言含**吴语** + 26 种口音，未点名温州；Dolphin 论文表温州 4.08%（口径同上） | 800M，fp16 ~1.6GB+；FunASR 加载，可 vLLM | ✅ `hotwords=[...]` 参数 | ✅ 返回时间戳 + 标点 | Apache-2.0（模型卡为准） | ModelScope `FunAudioLLM/Fun-ASR-Nano-2512` + HF |
| **FireRedASR2-AED**（2026-02，FireRedASR2S） | ②20+ 方言含 **Wu、Shanghai**，未点名温州；Dolphin 表温州 2.42%、wu 10.21% | 1.1B，fp16 ~2.3GB；LLM 版 8B+ 不适合当前显存局面 | ❌ 未见热词接口（有外部 LM rescoring） | ✅ AED 版词级时间戳+置信度；LLM 版无时间戳；另有 VAD/LID/标点模块 | Apache-2.0 | HF（hf-mirror）；ModelScope 有镜像入口（模型卡 🤖 图标） |
| **SenseVoiceSmall** | ❌ 开源版只支持普通话/粤语/英/日/韩五语，**无吴语**（「50+ 语言」是未开源的研究版口径）；Dolphin 表温州 20.50% 垫底 | 234M，CPU 友好 | ❌ 无热词 | ⚠️ 本体无逐句时间戳，靠 FunASR VAD 切分 | 仓库 MIT；HF 模型页为 model-license，商用逐条核 | ModelScope `iic/SenseVoiceSmall` |
| **Paraformer-zh / SeACo-Paraformer**（本地开源版） | ❌ 本地版是**普通话**模型（60k 小时普通话训练）；WenetSpeech-Wu 真吴语 CER 64.92%。注意云端 Paraformer-v2 是另一回事（见云端表） | 220M，~0.9GB fp32，CPU 可跑 | ✅ SeACo 版热词偏置（`paraformer-zh` 即 SeACo） | ✅ 字符级时间戳，字幕管线最成熟 | Apache-2.0（模型卡为准） | ModelScope 原生 |
| **Whisper large-v3 / large-v3-turbo** | ❌ 99 语种含中文（zh），无方言概念、无温州证据；中文 CER 本就弱于国产模型 | 1.55B/~10GB VRAM（官方口径）；turbo 809M/~6GB | ⚠️ `initial_prompt` 伪前文提示（非指令），只影响首窗（新版有 carry 选项） | ✅ 段+词级时间戳，SRT 生态最好 | MIT（代码）；HF 模型卡 large-v3 标 Apache-2.0，以所用 checkpoint 为准 | hf-mirror |
| **faster-whisper**（CTranslate2） | 同 Whisper 本体 | int8 量化：large-v3 权重 ~1.5GB、turbo 更小；4060 Ti 上远快于实时 | ✅ `initial_prompt` + `hotwords` 参数 | ✅ 词级时间戳 + 内置 Silero VAD | MIT | hf-mirror（Systran 转换权重） |
| **whisper.cpp** | 同 Whisper 本体 | ggml 量化：turbo-q5_0 仅 547MiB，CPU/GPU 均可 | ⚠️ `--prompt` 初始提示 | ✅ SRT 输出；词级靠 `-ml 1`（实验性） | MIT | HF ggml 仓库（hf-mirror） |
| **Qwen2-Audio-7B-Instruct**（2024-08） | ❌ 8 语种含粤语，无吴语；已被 Qwen3-ASR 全面替代 | 8.2B，BF16 ~16GB+，与当前显存局面冲突 | ⚠️ 自然语言指令（可写「用温州话正字转写」类 prompt，但无证据有效） | ❌ 无时间戳 | Apache-2.0 | ModelScope + hf-mirror |

### 逐个要点

**Dolphin-CN-Dialect（DataoceanAI + 清华，2026-05-09 发布）**：原 Dolphin（2025-03，arXiv:2503.20212）就有 zh-WU / zh-SHANGHAI / **zh-WENZHOU** 地区 token；CN-Dialect 版做方言均衡采样 + 热词双机制。`small.cn.prompt` 的 prompt 热词带两阶段过滤，设计上就是为几百到上千热词准备的——与 257 词热词表正好对口。缺点：无标点（需外挂标点模型或后处理）、生态新、温州子集训练数据量未披露。来源：https://huggingface.co/DataoceanAI/dolphin-cn-dialect-base ；https://arxiv.org/html/2605.08961v1

**Qwen3-ASR（2026-01-29）**：context biasing 是同类最强的——可以把「吾=我、渠=他、匄=给、眙=看…」的正字说明 + 高频词表整段塞进 context，这是唯一能表达「转写规范」而非只是词表的接口。代价：时间戳要再跑一个 ForcedAligner；1.7B 与 LM Studio 抢显存（0.6B 可先行）。来源：https://arxiv.org/html/2601.21337 ；方言表见 https://k2-fsa.github.io/sherpa/onnx/qwen3-asr/index.html

**Fun-ASR-Nano-2512（通义实验室，2025-12-15）**：7 大方言（吴/粤/闽/客/赣/湘/晋）+ 热词 + 时间戳 + 标点，一个 FunASR AutoModel 调用全齐，工程上最省事。吴语训练数据以哪片为主未披露（大概率太湖片）。来源：https://huggingface.co/FunAudioLLM/Fun-ASR-Nano-2512

**FireRedASR2-AED（小红书 FireRedTeam，2026-02-12）**：方言平均 CER 在厂商口径下最强梯队，词级时间戳+置信度对字幕校对有用（低置信段标记给 Clark 重点听）。无热词是硬伤——字表 v0.1 在它身上只能走后处理。来源：https://arxiv.org/html/2603.10420 ；https://huggingface.co/FireRedTeam/FireRedPunc/blob/main/README.md （含方言清单）

**SenseVoiceSmall / Paraformer-zh（本地）**：都不支持吴语，排除为温州话主力；但 Paraformer 的字符级时间戳 + 热词管线可作「普通话语义稿」对照。SenseVoice 官方口径澄清：https://github.com/QwenAudio/SenseVoice

**Whisper 系**：只作基线。turbo + faster-whisper int8 是字幕管线（VAD/词时间戳/SRT）最成熟的组合，若其他模型输出不可用，它至少能出带时间轴的谐音稿供人工改。

---

## 云端 API（只调研，不购买）

| 服务 | 方言声称 | 温州话在内？ | 热词/时间戳 | 备注 |
|---|---|---|---|---|
| **讯飞**（实时语音转写大模型 / 极速录音转写大模型） | 中英 + **202 种方言免切识别**，官方文档逐个列名 | ✅ **明确列「温州话」**（浙江段：杭州/宁波/温州/嘉兴/湖州/绍兴/金华/衢州/舟山/台州/丽水） | 有个性化热词（听写线）；转写线带时间戳 | 云端唯一点名温州的；文档称可领免费额度——若将来要一个「云端上限参照」测同一段录音，这是首选，但需注册/领额度，属 Clark 拍板事项 |
| **阿里云百炼**（Qwen-Audio-ASR / Qwen3-ASR-Flash / Paraformer-v2） | Qwen-Audio-3.1：粤/吴/闽南/客/赣/湘/晋；Paraformer-v2：上海话、吴语等 17 种方言 | ❌ 未点名温州（只有「吴语/上海话」） | ✅ 热词+上下文；✅ 时间戳；Qwen-Audio-3.1 另有「保留方言表达」开关（官方明确区分「识别方言」与「保留方言文本表达」——印证口径问题） | 本地已有同族开源版，云端无增量理由 |
| **腾讯云 ASR** | 大模型引擎 31 种方言：上海/苏州/杭州/宁波/无锡/吴语… | ❌ 未点名温州（宁波话是甬江片，与瓯语不同） | ✅ 热词增强版；词级时间戳限部分引擎 | — |
| **火山引擎豆包语音** | 上海话/闽南/四川/陕西/粤语等；LID 标签有 `speech_dia_wuu` 吴语（含上海话） | ❌ 未点名温州；且官方注明上海话为「普通话文本输出」（听懂但写普通话） | ✅ 热词/替换词；✅ 时间戳 | 「普通话文本输出」标注再次印证口径问题 |

来源：讯飞 https://www.xfyun.cn/doc/spark/asr_llm/rtasr_llm.html 、https://www.xfyun.cn/doc/asr/speedTranscription/API.html ；阿里 https://help.aliyun.com/zh/model-studio/asr-model ；腾讯 https://cloud.tencent.com/document/product/1093/35682 ；火山 https://docs.volcengine.com/docs/doubao-voice/product-overview-22?lang=zh （均 2026-12-20 查阅）

---

## 显存与 Render X 落地

- LM Studio 常驻 ~15/16GB 时，**任何 GPU ASR 都进不去**，包括 0.4B 的 Dolphin（权重 0.8GB + 激活 + CUDA 上下文，余量不够稳）。
- 因此第一实测走 **CPU**：Dolphin small.cn（0.4B）、SenseVoice、Paraformer 都是 CPU 可跑量级；48GB RAM 毫无压力。字幕是离线批处理，CPU 慢几倍可接受。
- 若要跑 Qwen3-ASR-1.7B / FireRed-AED 对照，安排在 LM Studio 卸载或 Diffusers.js 空窗的 GPU 时段批量跑，不要常驻。
- 下载：国产模型（Dolphin/Qwen/Fun-ASR/FireRed）优先 ModelScope；Whisper 系走 `HF_ENDPOINT=https://hf-mirror.com`。按 Clark 既有规则，下载慢就主动切镜像。

## 推荐实测协议（给下一步执行）

1. Clark 录三组、每组 1–2 分钟：①字表例句朗读（有正字参考）②日常口语自述（真方言）③温州话夹普通话/英文（code-switch）。
2. 同批跑四模型：Dolphin small.cn.prompt（热词开/关各一遍）、Qwen3-ASR-0.6B 或 1.7B（context 塞正字说明+高频词）、Fun-ASR-Nano-2512（hotwords 喂 257 词）、faster-whisper turbo（initial_prompt 塞词表）。
3. 双指标评分：**语义 CER**（对普通话译文）+ **正字命中率**（263 词中特征词 吾/渠/匄/眙/嬉/何乜/訾那 等是否输出正字而非谐音/普通话词）。后者决定项目形态。
4. 误识别样本逐条填入 `postprocess_map.tsv`（README 已规划，这是最有价值一步）。
5. 若正字命中率全线接近零：结论不是换模型，而是走「语义稿 + 热词/后处理 + Clark 校对」，或积累录音语料后对 Dolphin/Qwen3-ASR 做 LoRA 微调（两者均 Apache-2.0、字表例句可当朗读稿起步）。

## 备选与淘汰理由

- **备选一 Qwen3-ASR-1.7B**：若 Dolphin 输出全是普通话且热词拉不动，Qwen 的 context 规范注入是最有希望把输出形态掰向正字的机制。
- **备选二 FireRedASR2-AED**：若目标降级为「听懂出语义稿 + 精确时间轴」，它的时间戳+置信度最适合字幕校对流。
- **淘汰**：SenseVoiceSmall（无吴语）、本地 Paraformer-zh（普通话模型）、Qwen2-Audio（无吴语+太重+被替代）、Whisper 作主力（无方言证据，只留基线）。
- **云端参照（可选、需 Clark 批准注册/领免费额度）**：讯飞 202 方言线是唯一点名温州的云服务，可作效果上限标尺；不买套餐。
