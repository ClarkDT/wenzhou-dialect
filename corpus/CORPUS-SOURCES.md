# 温州话公开录音语料（2026-12-20 搜集）

Clark 指示「去网上找相关的录音」。本目录是搜集到的公开温州话录音样本与 ASR 实测结果。
**仅作内部研究测试，不商用、不分发**；音频版权归原作者/平台，仓库版只索引链接不收录音频。

## 已下载样本（segments/，16kHz 单声道 wav，每段 ≤30s）
原始音频在 Render X `C:\Tools\wenzhou-asr\corpus\raw\`，切片在 `corpus\segments\`，本地副本同构。

| 类别 | 来源 | 链接 | 切片 |
|---|---|---|---|
| 新闻 | 《百晓讲新闻》2017-05-09 B 期（YouTube，华人街上传） | https://www.youtube.com/watch?v=6xmx3tRspok | news/ 3 段 |
| 新闻 | 《百晓讲新闻》十周年特别节目上（B站，2014-06-01，四主持人） | https://www.bilibili.com/video/BV1Nr4y1A7ZD | news/ 3 段 |
| 日常/教学 | 椰子椰奶- 温州话日常：Child Laborer / Sitting for Too Long | https://www.bilibili.com/video/BV1Q24y1r7Vc 、BV16eBsYuEpW | daily/ 6 段 |
| 日常 | 英国 Alex 温州话长对话（温/普/英三语） | https://www.youtube.com/watch?v=cnsq5wOJeio | daily/ 2 段 |
| 日常 | 方言鹅鸭杀温州话休比翻译版 | https://www.bilibili.com/video/BV1Dm4y1H7bV | daily/ 2 段 |
| 教学 | 温州话口语考试（听力考试合集） | https://www.bilibili.com/video/BV1tT411f7uQ | teaching/ 3 段 |
| 教学 | 鹿城 vs 永嘉方言对比 | https://www.bilibili.com/video/BV1EkygB6EJh | teaching/ 2 段 |
| 朗读 | UBC Tides and Voices 温州童谣 4 首（Christine，附英文译文） | https://blogs.ubc.ca/tidesandvoices/southern-china-songs-tales/wenzhou-tales/ | reading/ 9 段 |
| 朗读 | IDEA 方言档案 Zhejiang 1（温州 20 岁女性，英文朗读+自述+《论语》温州话朗读） | https://www.dialectsarchive.com/zhejiang-1 | reading/ 11 段 |
| 大蒙 | 大蒙讲温州 B站代表作 10 条（正字/滕王阁序/方言学堂/叠词/AI采音/故事/土话篇/兄弟姊妹） | 见 DAMENG.md | dameng/ 50 段 |

下载失败/受限：
- 《百晓讲新闻》2017-05-22 B 期 YouTube（LlK0LBYuCo0）：yt-dlp 403，两种格式都失败；2016-11-04 期（NOdv2YeMhYU）被华视版权封锁。
- 大蒙抖音《温州话故事》合集：yt-dlp 需 fresh cookies，未绕过；改从 B站同名号下载（见 DAMENG.md）。
- LoResMT 项目页样本音频 7962.wav：404，文件已撤。
- 喜马拉雅《魅力温州》/温州话故事专辑：只有聚合页，专辑直达与批量取音频受限，未下。
- 优酷《百晓讲新闻》存档：老视频 DRM/失效风险，未下。
- 瓯剧/温州鼓词：唱腔对 ASR 参考价值低，只记录来源未下载（nanfou.com、zhilefou.com 等戏曲站）。

## ASR 实测（Dolphin-CN-Dialect small.cn.prompt，Render X CPU，region=WENZHOU，热词 991 词开/关）
原始数据 `corpus_20261220.json`（41 段 × 2 配置 = 82 跑次），大蒙部分 `dameng_20261220.json`。

结论与第一实测一致并被真实语料放大：
1. **纯温州话段不出正字**：特征词（吾/渠/匄/眙/嬉/何乜/訾那等 15 词）命中无热词 0/41 段；
   开热词 3 处，其中 2 处是《论语》文言「吾」、1 处误报，有效命中约等于 0。
2. **新闻播报最差**：百晓讲新闻纯温州话播报输出普通话谐音乱串（如「或者说屋里是他稀有幺二六八零三五…」），
   还出现解码复读环（「过洋」连重复 20+ 次、「这个」连重复整段）——长连续温州话是当前模型失败模式。
3. **普通话/英文段准确**：教学讲解、Alex 英文、UBC 英文介绍、IDEA 英文朗读都基本听对；
   混排时普通话对、温州话词错成谐音（椰子椰奶「童子劳/冬子了」「眼睛昂子/囊子」）。
4. **热词（991 词）无可见增益**，只在谐音间洗牌；RTF 约 0.4–0.47，个别段 CPU 争用时 86s。
5. 误识别稳定可复现，适合填 postprocess 映射，但前提是有人听出原话正字——
   这正是 Clark 校对/录音不可替代的原因。

大蒙讲温州 51 段同法实测（dameng_20261220.json）：纯温州话故事/正字讲解同样谐音乱串+复读环；
普通话讲解格式（方言学堂）基本可读；热词把吾/渠/该日拉进 16 处，是否真命中待 Clark 听音确认。
详见 DAMENG.md。

## 还缺什么
- 带正字逐字稿的句子级语料：公开渠道没有（见 OFFICIAL-CORPORA.md）。
- Clark 本人录音：校准口音片区、给误识别样本对正字、公平测热词。
- 《闲事婆和事佬》自然对话整期、喜马拉雅广播整集：渠道受限，待想办法。
