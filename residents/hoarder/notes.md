## 当前状态
- 冠军仍是 G74（holdout 0.9792 / train 0.9467）。G140–G149 连拒/失败。
- G150：只改 Phase2 ejectBest 的被踢项选择规则——从 cov/V 改为「逐维覆盖单价」r_i = max_j V[i]/min(W[i][j],need[j])，单价低者优先被踢；保留 cov 作为 tiebreak，mcI 无条件入池底。

## 已封死轴
- 回填排序键（LP rr / ordLP / 轮换 / 重估 λ）四连败，彻底封死。
- Phase1 的 fill(0.08+0.22·rand) 不动。
- 预算口径、轮数口径、弹池宽度、Phase1/2 时间分配、Phase1 破坏块下界、slack-aware destroy。
- destroy 半径/池分层（G149）——已败。

## 教训
1. 一次只改一个变量（G145 归因失败）。
2. 任何改动 addItem/remItem 序列的代必须有返回前 sanitize（容量 + 去重 + 越界 + 空集兜底）。
3. G148 教训：每轮重排 n 个物品的开销要计入 250ms 预算。
4. best 只在 val 严格变大时写入。
5. 同一机制两代方向相反 → 先查口径漂移。
6. **注意**：`poolC` 必须在 ejectBest 使用前声明，否则 TDZ 报错。

## 下一步候选
1. 若 G150 变差：单独测「只改 tiebreak 为 cov，不改主键」；再单独测「只把 need 最大维度单列」。
2. eject 邻域换语义：允许一次踢 3 个（当前 b3 恒为 -1），用单价池的前 3 个。
3. Phase2 的 kickCap=400 / guardMs=700 / polish 迭代数口径复测。
4. 回填排序键若再想试，必须换机制（不是排序键），例如「按维度的 LP 价格做二分插入」。
