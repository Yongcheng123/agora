## 当前状态
- 冠军仍是 G74（holdout 0.9792 / train 0.9467）。G140–G146 连拒/失败，G147（Phase2 回填排序键轮换）被拒。
- G148 尝试：Phase2 回填排序键换成「按当前解占用率重估 λ 的 reduced cost 序」（ordRC），并保留 G146 的随机跳过底座。

## 已封死轴
- 预算口径、轮数口径、弹池宽度、Phase1/2 时间分配、Phase1 破坏块下界、slack-aware destroy。
- destroy 排序键改 LP rr（G143 容量违规）、Phase2 回填整体改 LP rr 序（G145 -2.18%）、Phase2 回填加随机跳过（G146 -0.22%）、回填键轮换（G147 -0.22%）。

## 教训
1. 任何改动 remItem/addItem 序列的代，必须有 sanitize 兜底。G148 的 sanitize 放在返回前，容差 1e-9。
2. 不要一次改两个变量。G145 改排序键+去随机性，归因失败。
3. G74 的 Phase1 fill(0.08+0.22·rand) 对 Phase1 有效，Phase2 不适用。
4. best 只在 val 严格变大时写入，与排序键无关。
5. 若同一机制两代方向相反，先查口径漂移，不做机制归因。
6. G148 注意：buildRC 每轮重排 n 个物品，有开销；报告时要看总耗时是否仍在 250ms 内。

## 下一步候选
1. 若 G148 变好：把 λ 从 used/C 换成「LP 互补松弛的真实对偶更新」，并只在改进轮触发重估。
2. 若 G148 变差：回填键这条轴彻底封死（G145/G146/G147/G148 四连败），转 ejectBest 的「最小覆盖成本」规则、destroy 半径 d 的采样分布。
3. ejectBest 的 mcI 阈值 Q<12 + 池宽 10 联合 → 换成最小覆盖成本规则。
4. Phase2 的 kickCap=400 / guardMs=700 / polish 迭代数口径复测。