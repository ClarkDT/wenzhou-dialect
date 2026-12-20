# 温州话 ASR 第一实测结果（2026-12-20，Render X CPU）

## 装了什么
- **Dolphin-CN-Dialect `small.cn.prompt`**（0.4B，DataoceanAI + 清华，Apache-2.0），
  唯一明确点名温州话（包内 `languages.py` 有 `zh-WENZHOU`）的本地开源模型。
  按调研结论（`../ASR-RESEARCH.md`）选它，**没装 SenseVoiceSmall**（开源版无吴语）、没装 Whisper。
- 位置：Render X `C:\Tools\wenzhou-asr\`（独立 venv，Python 3.12，总占用 2.94GB）
  - `venv\`：`dataoceanai-dolphin 20260513` + `torch 2.16.0+cpu` / `torchaudio 2.11.1`（清华镜像）
  - `models\small.cn.prompt.pt`：1.47GB，ModelScope `DataoceanAI/dolphin-cn-dialect-small-prompt` 下载
  - `hotwords.txt`：字表 257 词副本；`samples\` 样本；`results\` 结果；脚本见下
- **纯 CPU 推理**（`CUDA_VISIBLE_DEVICES=""` + CPU 版 torch）：显存全程没碰，
  矩阵跑前后 VRAM 都是 15708MiB（LM Studio 的 35B 原样常驻），没有停/挤任何 Clark 的服务。
- 踩坑记录：dolphin 包不声明 torch 依赖需另装；torchaudio 新版 `load()` 要 torchcodec+ffmpeg 共享 DLL，
  测试脚本里用 soundfile 给 `torchaudio.load` 打了垫片绕过（`transcribe_test.py` 内）。

## 样本（详见 SAMPLES.md）
1. 真温州话教学视频（B站林伟业老师《温州话对"完美"的最佳解释》BV1Vh411s7X6，77s，普通话讲解+温州话复读，无逐字稿）
2. 真温州话学术单字音（Phil Rose 温州声调录音，香东西风关背/酒手草表好/北作竹，有字表）
3. 普通话合成（SAPI Huihui，8.6s，有参考文本）——只验管线

**没有带正字逐字稿的温州话句子级公开语料可下**（Wenzhou Spoken Corpus 需申请、
WenetSpeech-Wu 基准是上海/苏州话）。所以下面的温州话质量是定性+单字下限，
**句子级真实质量待 Clark 录音**，框架已搭好（见文末一键复测）。

## 量化结果（矩阵：region auto/WENZHOU × 热词关/开，257 词）
原始数据 `matrix.json`（28 跑次，含词级时间戳）。

### 普通话（管线验证）
- 4 配置全部 **CER 0%**（31/31 字全对，无标点输出），RTF 0.22–0.26。管线通。

### 温州话教学视频（定性）
- 普通话讲解段基本听对，如 seg2：「这个完美的这个对完美的这个诠释完美的话我们在这个哪里可以看到呢
  诶我们会经常看到的一些游戏里面的一些装备他们很多都会达到那个完美级别…」
- 温州话复读段被听成**稳定的普通话谐音串**，不同配置间高度一致：
  - 反复出现的说法 → 「楼退楼退」（seg3 两次；seg1 变体「揉腿/楼退/柔退」）
  - 另一说法 → 「愚美/与美」「欲求多重/月久多终/月久多终有一种愚昧有节奏」
- 解读：模型听得见音节结构、输出谐音稿，不是正字；但误识别**稳定可复现**，
  正适合填 `postprocess_map.tsv`（谐音→正字确定性替换），前提是 Clark 确认这几个说法
  的正字到底是什么（视频讲的是「完美」的温州话说法）。
- 特征词命中（吾/渠/匄/眙/嬉/何乜/訾那/明朝/该日/能界等 15 词）：**0**。
  这段音频里本来也未必有这些词，不能据此判死刑，但「直接出正字」确实没发生。

### 温州单字音（下限参考，孤立单字+1988 老录音）
| 参考 | auto 无热词 | WENZHOU 无热词 | 热词开 |
|---|---|---|---|
| 香东西风关背 | 西东C烘嘎掰 | 西东C烘嘎掰 | 西红东西 |
| 酒手草表好 | 九修车别喝 | **酒**修车别喝 | 九儿小车别喝 |
| 北作竹 | 把主教改取 | 把主教改取 | 百猪就该去 |

- 对上字的只有 东/西/酒 约 3/14；其余是谐音或乱码。单字无上下文本来就苛刻，
  只说明「靠单字音对正字」这条路不通，句子级要等 Clark 录音再判。

### 热词（257 词）效果
- 机制是通的：IVa 开热词后出现「百」（在热词表里），Ia 从「西东C烘嘎掰」变成全汉字的「西红东西」。
- 但整体只是谐音之间小幅洗牌，**没有把输出拉向温州正字**，特征词命中仍为 0，
  耗时 +约 10%。可能原因：257 词多为单字、太散，两阶段过滤后真正注入的很少；
  且样本里目标词本来就不出现。Clark 录音（例句朗读，目标词真出现）才是热词的公平测试。

### region 参数
- `WENZHOU` 与 auto 差异很小（auto 把这段判成 zh-CN）；单字音 IIa 上 WENZHOU 对了「酒」。
  建议 Clark 录音时两档都跑（脚本默认就是）。

### 速度 / 资源（Ryzen 5 7500F，10 线程）
- 模型加载 3.5s；RTF：短句 0.09–0.14，30s 段 0.30–0.38（约 3 倍速于实时，离线字幕够用）
- RAM：分段跑峰值 4.6GB；**77s 不切分直接跑 RAM 涨到 9.4GB 且 6 分钟没跑完（已终止）**
  → 长音频必须先 VAD/切 ≤30s 段再识别，字幕管线要加这一步。
- VRAM：0 占用（CPU 版 torch），LM Studio/Diffusers.js 不受影响。
- 词级时间戳：有（`matrix.json` 的 `word_timestamps`），可直接做字幕对齐；无标点，需后处理。

## 结论
1. Dolphin 在 Render X 上 CPU 跑通了，不抢显存、速度够离线字幕、热词和词时间戳接口都真实可用。
2. 现成模型**不出温州正字**：温州话段→稳定谐音稿，普通话段→准确普通话稿。
   项目形态与调研预期一致：ASR 谐音/语义稿 → 热词 biasing → `postprocess_map.tsv` 替换 → Clark 校对。
3. 热词和 WENZHOU region 在现有样本上增益微弱，但样本里目标词不出现，**不能定论**；
   Clark 例句朗读录音是决定性测试（正字命中率 + 热词前后对比）。

## Clark 录音后一键复测
录三组（每组 1–2 分钟，wav/m4a 均可先转 wav）：①字表例句朗读 ②日常口语自述 ③温州话夹普通话。
在 Render X 上：
```powershell
cd C:\Tools\wenzhou-asr
.\run_clark.ps1 C:\path\to\rec1.wav C:\path\to\rec2.wav
```
自动跑 region auto/WENZHOU × 热词关/开，结果 JSON 在 `results\clark_<时间>.json`
（含每配置文本、词时间戳、RTF、特征词命中）。把录音对应的正字稿给 Muse，
即可算 CER + 正字命中率，并把误识别逐条填进 `postprocess_map.tsv`。
长录音请先切 ≤30s 段（或让 Muse 切）。

## Render X 环境速查
- 目录 `C:\Tools\wenzhou-asr\`：`venv\Scripts\python.exe`、`transcribe_test.py`（矩阵测试）、
  `run_clark.ps1`（一键复测）、`prepare_samples.py`（样本制备）、`hotwords.txt`、`refs.json`
- CLI 直跑：`venv\Scripts\dolphin.exe <wav> --model small.cn.prompt --model_dir C:\Tools\wenzhou-asr\models --lang_sym zh --region_sym WENZHOU --device cpu --hotword_list_path hotwords.txt --use_prompt_hotword true --use_two_stage_filter true`
- 本地副本：`~/workspace/your_files/wenzhou-dialect/asr-test/`（脚本、SAMPLES.md、RESULT.md、matrix.json/log）
- 所有一次性计划任务（Install/Torch/First/Matrix/Full）已同会话删除，无 armed 任务残留。
