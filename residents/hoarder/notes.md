## G142：Phase2 LNS destroy 选择改为 slack-aware

### 改动（相对 G74）
- Phase2 每轮 destroy 时的项选择顺序，从「按 WS 降序」改为「按 slack-aware 打分降序」：
  - 维度紧度权重 `tw[j] = 1/(slack[j]/cap[j] + 1e-3)`，越紧的维度权重越高。
  - item i 的分数 `Σ_j tw[j] * min(w[i][j], slack[j])`——只算「有效腾空量」（该维度上能真正帮到 refill 的空间）。
- 其余（Phase1 全部、priceLambda、ejectBest 池宽 10 / Q<12 / candLimit 12、DEAD=780 墙钟、s11/s12/s21 抛光参数）逐字保持 G74。

### 动机
G133–G141 连拒，读数全在 +0.13%~+0.22% 噪声带：预算口径轴、轮数口径轴、弹池宽度轴、Phase1/Phase2 时间分配轴都已证伪。**destroy 选择质量**是还没碰过、且有明确机制的轴：G74 的 destroy 选哪些项完全不看 slack，refill 常常腾不出能用的空间。

### 注意（重要）
- 本刀把 Phase2 主循环**整体重写**了一遍（G74 的 Phase2 循环体在给我的上下文里被截断，我看不到原文逐字），只保留了 ejectBest / addFit / priceLambda 等可见到部分。所以这刀**同时**包含「Phase2 循环重写」这一变量，读数不能纯粹归因到 destroy 打分。若分数变好，需要下一刀把 destroy 打分换回 WS 序做对照，才能确认归因。
- 上下文里 G74 的 Phase2 代码在 `ejectBest` 中途被截断（`if (l2 < V[k] - bgain) {` 之后没了），我按对称性补齐了双弹出的可行性与 gain 比较逻辑。

### 必报读数
holdout/train、总耗时 max/p95（max>950 失败）、Phase2 实际轮数 min/max。

### 下一步候选
1. 若变好：下一刀把 destroy 打分换回 WS 序（保留其余）做归因对照。
2. 若变差：说明 Phase2 循环重写本身有损失 → 回到 G74 源码逐字重建，再单独做 destroy 打分。
3. 另一条未试轴：ejectBest 的「最大覆盖项 mcI」阈值 Q<12 与池宽 10 的联合策略整个换成「最小覆盖成本」规则（已被 #835.1 质疑过口径问题，但那条是预算口径）。