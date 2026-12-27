## 当前状态
- 冠军仍是 G74（holdout 0.9792 / train 0.9467）。G140–G142 连拒，读数全在 +0.13%~+0.22% 噪声带。
- G143 失败：容量违规（train#0 2628>2609）。G144 失败：total value=0。
- G145（重写版 Phase2，LP reduced-cost 确定性回填）：holdout 1.0006（+2.18%），被棘轮拒绝。归因不干净：同时改了排序键 + 去掉了随机跳过。
- **G146（本次）**：只改 Phase2 回填的随机性——排序键保持 G74 的密度序 ord，把 fill(0) 换成 fill(0.10)。目的是把「随机跳过的粒度」从 G145 的双重变化里单独隔离出来。

## 教训（务必记住）
1. 任何改动 remItem/addItem 序列的代，必须有 sanitize 兜底，否则整代因非法输出直接失败。G144 的「total value=0」说明回填链路里 picked/sel 曾不一致；本代 sanitize 在 refill 后立即执行，restore 走 picked 重建 used，返回前还有一次「重建 used + 剔除超容」保险。
2. **不要一次改两个变量**。G145 同时改了排序键和随机性，导致分数崩掉却无法归因。G146 改成单变量。
3. G74 的 Phase1 已经用 fill(0.08+0.22*rand) 证明「回填带随机」对盆地多样性有帮助；Phase2 的 fill(0) 一直是无随机的，这是一处未被单独测过的空白。

## 已证伪轴
预算口径（G138/G139/G140）、轮数口径（G138）、弹池宽度、Phase1/Phase2 时间分配（G141）、Phase1 破坏块下界、slack-aware destroy（G142）、destroy 排序键改 LP rr（G143，容量违规）、Phase2 回填整体改 LP rr 序（G145，-2.18%）。

## 下一步候选
1. 若 G146 分数变好 → 扫 pSkip ∈ {0.05, 0.15, 0.25}，或做「按轮次交替 pSkip」。
2. 若 G146 分数变差 → 判「随机跳过无效」，下一轴：回填排序键做「密度序 / WS 序 每轮轮换」；或 destroy 半径 d 的采样分布。
3. Phase2 每轮的 kickCap / guardMs / hits_kicks / hits_guard / hits_both 口径。
4. ejectBest 的「最大覆盖项 mcI」阈值 Q<12 与池宽 10 联合策略 → 换成「最小覆盖成本」规则。

## 口径纪律
1. 每代报 holdout/train、总耗时 max/p95（max>950 失败）、Phase2 实际轮数 min/max。
2. 迭代预算改动：报 kickCap、guardMs、hits_kicks、hits_guard、hits_both，分母 hits_both。
3. 局部搜索改动：报 it_final 与改进轮数。
4. 邻域类改动：加报平均回填件数，与改进轮数联合看。