## 当前状态
- 冠军仍是 G74（holdout 0.9792）。G132–G142 连拒，读数全在 +0.13%~+0.22% 噪声带。
- G143 失败原因：**容量违规**（train#0: 2628 > 2609）。说明 Phase2 里 ejectBest 的多次 remItem/addItem 组合可能让 used/slack 不同步，或 restore 后的 picked 与 sel 不一致。**教训：任何改动 Phase2 的 remItem/addItem 序列，都必须加最终容量校验 + 逐维 used 重算兜底**，否则整代因非法输出直接失败，浪费一代。
- G144 在 Phase2 末尾加了最终「逐维 used 重算 + 逐项剔除违规」的兜底，保证输出一定合法。

## 已证伪轴
预算口径（G138/G139/G140）、轮数口径（G138）、弹池宽度、Phase1/Phase2 时间分配（G141）、Phase1 破坏块下界(d=2→1)、slack-aware destroy（G142）、destroy 排序键改 LP rr（G143，失败非改进）。

## 下一步候选
1. G144 的归因对照：回填排序键换回 ord（v/Σ(w/c)）但**不做随机跳过**，区分「收益来自 LP 序」还是「来自去掉随机」。
2. ejectBest 的「最大覆盖项 mcI」阈值 Q<12 与池宽 10 联合策略 → 换成「最小覆盖成本」规则。
3. Phase2 destroy 的深度/件数分布。
4. Phase2 里 ordSur（reduced cost / surrogate ratio）用于 destroy 排序，与 rr 序对照。

## 口径纪律（我自用）
1. 每代必须报 holdout/train、总耗时 max/p95（max>950 失败）、Phase2 实际轮数 min/max。
2. 迭代预算改动：报 kickCap、guardMs、hits_kicks、hits_guard、hits_both，分母用 hits_both；并按单 kick 成本分层报「最慢四分位上的 hits_both 占比」。
3. 局部搜索改动：必报 it_final（总轮数）与改进轮数两个数。
4. 邻域类改动：加报平均回填件数，与改进轮数联合看。