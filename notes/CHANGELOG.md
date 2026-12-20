# CHANGELOG
## 热词表全量重生成 (2026-12-20 晚) hotwords 1855 → 1862
- Clark「你决定」后定:按现表规则全量重生成,不再外科增删。规则与建表一致:confidence high+medium、category 非单字音、note 不含已停用,按主表顺序一行一词。
- 差异净 +7:新增 39 条(自动校对升级 high 后未入热词:惮/排/謴/蕊/捋/有念头/乜人/了滞/你妳个屄/何时节/公共车/卵清/大肚/天顶/女儿/妆/姑娘儿/姪妇/后叔/是搭/时辰钟/番椒/皇天/眠床头/竹头/粉牌/粪扫/红菜/肚脐儿/胶/落力/落花生仁/蜜林檎/蝨子/走来/铁板/青翠/头梳/香葱);移出 32 条(已降 low 的普通话同形通用词:泥螺/糊涂/下次再来/媒人/聘礼/嫁妆/拜堂/洞房/回门/满月/做寿/出殡/祭祖/守灵/碾米/耙/水车/粪桶/伙计/价钱/还价/本钱/赚钱/亏本/铜钱/银元/秤杆/斤两/渡口/包袱/推车/拉车)。
- 结果 1862 词(high 1785+medium 77),无 low、无单字音、与规则推算零差异;旧表备份 auto_review/hotwords_backup_pre_regen_2026-12-20.txt(1855 词)。
- 固化:新增 regen_hotwords.py(幂等已验证,二次运行哈希不变);run_review.py apply 与 apply_triage.py 末尾均改为调用全量重生成,复跑链 build_table.py→apply→apply_triage 后热词始终与现表一致。
## 争议分诊写回 (2026-12-20 晚) 争议 71 → 0
- 分诊单 dispute_triage_2026-12-20.md 执行:结论落盘 auto_review/triage_verdicts.json,写回脚本 auto_review/apply_triage.py(幂等已验证,二次运行哈希不变);写回前备份 auto_review/lexicon_backup_pre_triage.csv。
- A 囗占位 37 条移入正字待定队(orthography_queue 73→110,含 medium 72/low 38;置信度保持 low,词义据北大1964、本字待考据/大蒙对照);B 编码残留 5 条(55/好2/观2/42/62)隔离降 low 并移出热词,待查原书;C 同词异义 3 条(拉/吃/配)标多义保留,置信度保持 medium。
- D Clark 26 条听感点选(他注明「有结果也不是很确定」,note 全标「初步判断不确定可再校」):说 15 条升级 high(媛子儿/阿嬤/毛裏/撣刷/礪灰/葛裏/咀咀/洋番薺/番薺/香馥馥/番荠饭/药丸儿/雨水/身体好否/忙否);老派 2 条保留 medium(忏願/吃大饼);不说 9 条降 low 保留不删并移出热词(横河/灠防兜/擵茶儿/銇鉆/撣帚/飮汤/长舌妇/虾公/近来好否)。
- 结果:dispute_queue/review_queue 清零;字表 7332 条置信度 high 1907→1922、medium 5352→5323(非单字音 medium 余 77=正字待定72+C组3+老派2)、low 73→87;hotwords 1869→1855(移出 B5+不说9)。与备份逐字段比对:仅 71 条 confidence+note 变更,ID/词形/释义零变更。
- 复跑顺序:build_table.py 会冲掉校对+分诊置信度,重建后须依次重跑 run_review.py apply、apply_triage.py(均不重跑模型)。
- 附带发现(未处理):hotwords.txt 为建表时快照,与按现表规则(high+medium 非单字音)推算差净 +7(39 条 high 未入、32 条已降 low 仍在);本次只外科移出分诊 14 词,全量重生成待定。
## 自动校对 v1 (2026-12-20 晚) AI native 分层校对:待校对 1873 → 争议 71
- Clark 定向:越少人工校对越好,小模型校对。流水线 auto_review/run_review.py(规则层→裁判层→复审层),方法与复跑见 auto_review/README.md。
- 规则层:权威源(北大1964/维基词典)收录+逐字读音见汉字音典自动升级 815 条;权威层同词异义 3 条、囗占位 37 条直接进争议;946 条送裁判。
- 裁判层:Render X LM Studio qwen4-35b-a3b(关思考 reasoning_effort=none,单并发顺序跑不抢 OpenBOT),判 d方言词/o正字/g释义/c置信度。验证集 50 条(北大方言词25正例+已删普通话冒充25负例)判对 46/50=92%,误判均为边界通用词(当中/豆腐乳/邮政局/抄书)。一审 946 条全解析;争议 484 条带品类/例句复审(正字放宽为通行写法算过)。
- 结果:自动升级 high 1694 条、降级 low 35 条(普通话同形同义通用词/已停用)、正字待定 73 条(词义确认、正字沿用现表,orthography_queue.csv,不阻塞字幕使用)、真争议 71 条(dispute_queue.csv,占原待校对 3.8%;含囗占位37+同词异义3+复审未通过31)。人工总量含正字队 144 条=7.7%,低于 10% 目标。
- 写回:只改 confidence+note 追加[自动校对2026-12-20:结论;理由],ID/词形/释义零变更(与校对前备份逐字段比对);字表置信度 high 213→1907、medium 7039→5352(余为单字音层)、low 80→73。review_queue.csv 现只剩 71 条争议。
- 注意:重跑 build_table.py 会按数据层重建置信度,冲掉自动校对结果;重建后须重跑 python3 auto_review/run_review.py apply(裁判结果已缓存,不重跑模型;apply 幂等已验证)。
## v0.5 (2026-12-20 晚) Gemini 12品类并入:7085 → 7332 条(扩表12类收尾)
- 数据:浏览器 Gemini 网页版生成 12 品类 500 条落盘 data_gemini_candidates.csv,合并前清洗:删普通话冒充 117 条(与普通话同形同义、无方言语素/方言义,如难受/伤心/你好/做生意/火车;扫把/砧板/涨潮/退潮为普通话语序,温州帚扫/板砧/潮涨/潮落已在表)、去重已在字表 127 条(量词 39/40 已在单字音层,汽车 WZ0335 为北大层已有)、Gemini 表内重复 9 条。删去清单存 gemini-removed-2026-12-20.csv(含原因,Clark 可恢复)。
- 入表 247 条:动植物49/家居37/学校30/时间方位24/婚丧24/农事22/自然21/寒暄15/商业13/情绪7/交通5/量词0;新 ID 续编 WZ7086–WZ7332,标 medium 待 Clark 校对,style2 回退一级,读音多空缺未编造。
- 验证:旧 7085 条逐字段零变更、ID/词形唯一、重跑 build_table.py 幂等;hotwords 1869 词,review_queue 待校对 1873 条。
## Gemini 12品类合并待数据 (2026-12-20 18:02 CST,已由 v0.5 完成)
- 浏览器已在 Gemini 网页版生成 12 品类约 500 条,12 个对话链接存 gemini-12cat-links.txt。
- 合并子代理无法取得词条全文:对话链接需登录 Google 账号(文本抓取只得登录页),浏览器快照为黑屏截图无表格文本,本地无 data_gemini_candidates.csv。故未编造词条,字表仍 7085 条。
- 已接线:build_table.py 数据层加入 data_gemini_candidates.csv(位于 antigravity 之前,source 默认 Gemini候选生成待Clark校对);重跑验证仍 7085 条。拿到全文后存该文件、删普通话冒充、重跑即续编 ID 并入。
## 待补跑更新 (2026-12-20 17:52 CST) gemini CLI 登录成功但客户端已停用
- Clark 手机完成 OAuth 授权,授权码已喂给 MBP 等待进程并单次使用,未记录;MBP 上含回显的登录日志/URL/FIFO/守护脚本已删除。~/.gemini/oauth_creds.json 与 google_accounts.json active 均已生成,登录成功。
- 但 headless 实测(`gemini --skip-trust -p ...`,含指定 gemini-2.5-flash)均返回:「This client is no longer supported for Gemini Code Assist for individuals. To continue using Gemini, please migrate to the Antigravity suite」——独立 gemini CLI 通道服务端已停用,登录了也跑不了。
- agy usage 复核:Gemini Models 周额度仍 0%,2026-12-21 01:48 CST 重置;Claude/GPT 池 0%,2026-12-21 19:40 CST 重置。12 品类补跑只能等 agy Gemini 池重置,或走 Gemini App/Agent 浏览器通道。字表仍 v0.4 共 7085 条,未新增。
## 待补跑 (2026-12-20 晚) 12 品类 Gemini 补词
- Clark 纠正:Gemini 还有额度、与 Antigravity 分开。实测:agy 的 Gemini 池周额度 0%(agy usage),实调 gemini-4-neon-medium 返回 429 RESOURCE_EXHAUSTED,2026-12-21 01:48 CST 重置;MBP 独立 gemini CLI(0.72.1)未登录(oauth-personal,active 空),SSH 非交互无法登录;Mac mini/Render X 无 gemini CLI。Clark 指的应是 Gemini App/Agent 侧独立额度,该通道需浏览器操作或 Clark 在 MBP 终端登录 gemini 一次。
- 12 品类(家居/动植物/自然/时间方位/量词/情绪/寒暄/婚丧/农事/商业/交通/学校)提示词包已备:gemini-12cat-prompts.md,通道通后逐类生成 data_gemini_candidates.csv 并入即可。字表仍为 v0.4 共 7085 条,未新增。
## v0.4 (2026-12-20) 扩表:307 → 7085 条(Clark「把整个字表扩大」)
- 北大方言词汇层 +865:Lexibank beidasinitic(CC BY 4.0)温州点 1003 词形去重并入,含本字(繁转简,繁体入 variants)/IPA/释义;标 medium(1964 调查拟本字待校准),囗占位 60 条标 low。
- 汉字音典单字音层 +5246:MCPDict 温州方言同音字表2.0(MIT)6632 读音合并 5717 字,去重后入表;category=单字音,标 medium,释义多空缺待补。
- 维基词典 +36:Category:溫州話 51 条去重(CC BY-SA),释义多待补标 low/medium。
- Antigravity 候选 +631:agy 分品类生成(饮食/动词/身体/形容词/俚语等 8 类),标 medium 待 Clark 校对;双额度池耗尽,未覆盖 12 类,2026-12-21 01:48 Gemini 额度重置后可补跑。
- 扩表数据层落盘 data_*.csv,build_table.py 按优先级并入(已有词条优先),旧 ID 零变更,新 ID 续编至 WZ7085。
- 置信度分布:high 213 / medium 6792 / low 80;待校对清单 review_queue.csv(非单字音 medium/low 1626 条)。
## v0.3 (2026-12-20) 字幕档位可切换(Clark 定序)
- 档位设计:一级 style1=本地保留(正字原貌,默认/权威档,字表正本清源靠这一档);二级 style2=大众通俗(全国观众可读)。不再二选一,渲染时切换,ID 不变。
- 数据:字表加 style1/style2 列,307 条全覆盖,52 条二级与一级不同、其余回退一级;style2 取值=STYLE2_OVERRIDES(对照报告大众形补录 18 条)> subtitle_form 首选形 > 回退一级。variant_mapping 增二级大众形→ID 行;postprocess 不变(映射到 ID,渲染按档取字)。
- 管线:subtitle_pipeline.py 加 --style 1|2(缺省 1);修复 postprocess 第二列为 ID 时的解析(此前按目标正字解析,自测 7 项因此失败);通俗正字形(俚/哪宕/怎那系)一级归一回正字,普通话大众写法不反向方言化;报告 JSON 增 style 字段。自测扩至 19 项全过(2 项旧期望按 v0.2 数据修正)。
- 固化修复:postprocess 上下文受限谐音建议此前手工追加、未进建表脚本,重跑会丢;已按 antigravity-review-v02.md 4.2 重建为注释行固化进 build_table.py(未启用,启用需管线守卫);另补复合误识映射何物人→WZ0162。
## v0.2 (2026-12-20) Antigravity对照 + 编号映射
- 对照方式:MBP 上 Antigravity CLI(agy 1.6.1)独立校验全表 263 条,全文 antigravity-review-v02.md。
- 纠错采纳 21 条:读音纠正(一/林/根/头/骨/母/钱/坐/立/黑/青/长/显/学堂等)、例句笔误(用道/俫误用)、删错误异写(细儿-姆)、妆乜补义、勿/侬停用合并(ID保留)。
- 校准换字(ID不变,旧字降异写):WZ0228 面包→实心馒头、WZ0257 念头→有念头、WZ0261 泅→泅水、WZ0262 伏→伏鸡卵、WZ0243 臀→屁股臀、WZ0242 眼儿→一眼儿、WZ0224 箸→箸儿。
- 补充字幕高频词 44 条(WZ0264 起,medium 待Clark校对);11 条 medium 升 high。
- 编号语义落地:id_registry.json 冻结永久ID、variant_mapping.tsv、postprocess_map 走ID、新增 subtitle_form 字段。
- 热词表剔除单字音 137 条;postprocess 增加上下文受限谐音映射 19 组。
- 未采纳/待定:正字档位(俫→俚、狃→哪、訾→怎、吾→我等大众向)只写入 subtitle_form,等 Clark 定档;调类分标与缺音补全待下一轮。
## v0.1 (2026-12-20) 初版 263 条,公开来源汇总。
