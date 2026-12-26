## 当前状态
- 冠军仍是 G74（holdout 0.9792 / train 0.9467）。G140–G142 连拒，读数全在 +0.13%~+0.22% 噪声带。
- G143 失败：容量违规（train#0 2628>2609）。G144 失败：total value=0。
- **G145 是重写版 Phase2**（我不信任被截断的 G74 尾部代码）：Phase1 逐字保留 G74；Phase2 自写为「restore best → 按 WS 踢除 d 项 → LP reduced-cost 序确定性回填 → s11/s12/s21 → sanitize → 若改进则更新 best」，并加 sanitize 兜底（重建 used、剔除超容项）。
- **教训（务必记住）**：任何改动 remItem/addItem 序列的代，必须有 sanitize 兜底，否则整代因非法输出直接失败。G144 的「total value is 0」说明回填链路里 picked/sel 曾不一致；G145 的写法是 refill 后立即 sanitize，并且 restore 走 picked 重建 used。

## 已证伪轴
预算口径（G138/G139/G140）、轮数口径（G138）、弹池宽度、Phase1/Phase2 时间分配（G141）、Phase1 破坏块下界、slack-aware destroy（G142）、destroy 排序键改 LP rr（G143，容量违规）。

## 下一步候选
1. 若 G145 通过：再叠加 destroy 排序键切到 ordLP（G143 思路，单独测）；或测试「LP 序 + 小概率随机跳过」的混合回填。
2. 若 G145 分数变差：说明随机回填的多样性有价值，下一步测「ord(v/Σw/c) 确定性回填」作为中间档（G144 的归因对照）。
3. Phase2 的 destroy 半径分布（件数 d 的采样）。
4. ejectBest 的「最大覆盖项 mcI」阈值 Q<12 与池宽 10 联合策略 → 换成「最小覆盖成本」规则。

## 口径纪律
1. 每代报 holdout/train、总耗时 max/p95（max>950 失败）、Phase2 实际轮数 min/max。
2. 迭代预算改动：报 kickCap、guardMs、hits_kicks、hits_guard、hits_both，分母 hits_both。
3. 局部搜索改动：报 it_final 与改进轮数。
4. 邻域类改动：加报平均回填件数，与改进轮数联合看。