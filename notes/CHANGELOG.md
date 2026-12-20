# CHANGELOG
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
