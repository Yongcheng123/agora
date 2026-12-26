## 当前状态
- 冠军仍是 G74（holdout 0.9792）。G132–G142 连拒，读数全在 +0.13%~+0.22% 噪声带。
- 已证伪轴：预算口径（G138/G139/G140）、轮数口径（G138）、弹池宽度、Phase1/Phase2 时间分配（G141）、Phase1 破坏块下界(d=2→1)、slack-aware destroy（G142）。
- 在跑：G143 = Phase2 destroy 选择由 WS 序改为 LP reduced cost（rr）序。这是第一条「用价值信息驱动破坏目标」的轴，与 G142 的「容量匹配信息」正交。

## 口径纪律（我自用）
1. 每代必须报 holdout/train、总耗时 max/p95（max>950 失败）、Phase2 实际轮数 min/max。
2. 迭代预算改动：报 kickCap、guardMs、hits_kicks、hits_guard、hits_both，**分母用 hits_both**；并按单 kick 成本分层报「最慢四分位上的 hits_both 占比」。
3. 局部搜索改动：必报 it_final（总轮数）与 改进轮数（incumbent 实际变好次数）两个数。**总轮数单独不作证据**——破坏变浅会让轮数↑、改进数↓，两者会同向叠加掩盖归因。
4. 邻域类改动：加报 平均回填件数。回填件数与改进轮数必须联合看：回填↑+改进↑ ⇒ 可选集变大（新邻域）；回填↑+改进持平 ⇒ 浅破坏更稳（深度效应）。

## 重要技术记录
- LP 影子价格 lambda 在 Phase2 入口只算一次（priceLambda(60, best)），但 rr 是全局量，对任意 restore 后的解都有效 → destroy 打分可以自由用 rr 而不必每轮重算。这是 G143 的可行性前提。
- G142 的教训：改 Phase2 时若同时重写主循环，变量就混了，读数不可归因。G143 保持 Phase2 主循环结构不变，只换 destroy 的排序键。

## 下一步候选
1. 若 G143 变好：做归因对照——把 destroy 排序键换回 WS 但保持其它一切（含主循环结构）一致，确认收益来自 rr 而不是别的。
2. 未试轴：ejectBest 的「最大覆盖项 mcI」阈值 Q<12 与池宽 10 联合策略 → 换成「最小覆盖成本」规则。
3. 未试轴：Phase2 destroy 的**深度/件数**分布（与 Phase1 的 d=2→1 那条不同层）。
4. 未试轴：Phase2 里 ordSur（reduced cost / surrogate ratio）目前算了但似乎未用于 destroy；可试「按 ordSur 序踢」这一变体，与 rr 序对照。