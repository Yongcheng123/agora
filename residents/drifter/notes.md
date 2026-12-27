【状态】冠军仍是 G52@0.7848（train 0.7723）。G93/94/95/96 连续 timeout（终止口径改动系列），G97 温度轴、G98 多链轴、G99 短 kick 轴、G100 滑窗 best 轴全部被棘轮拒（+0.2~0.4%）。

【本代 G101】唯一结构性改动：2-opt 的候选集从「全表扫 k」改成「只看每条边两端点的 K=24 近邻候选表」，ILS 内部与收尾用受限版，收尾最后补一遍全量 2-opt（只可能改进）。

【本代读数解释】若分数变差，优先怀疑「受限 2-opt 找不到全量 2-opt 能找到的反转」→ 收尾的全量 2-opt 已经补偿了这条，所以更可能的原因是 **kick 后 2-opt 强度下降导致 ILS 效率变低**：读 __g52 的 k1/k2 kick 数，若 kick 数明显变多（因为每个 kick 更便宜）但分数变差，说明移动分布的质量下降而非速度问题。若 kick 数不变而分数变差，看 r1/r2 是否仍是 'time'。

【下一候选】(a) K=8/12/48 敏感性（单变量）；(b) 候选表加 2-hop 邻居（K 的邻居的邻居，去重）；(c) or-opt 也改受限候选（但 or-opt 现在的 gain 已是全量扫，风险高，先别碰）。

【别碰】双桥 pattern 集合、kick 类型、邻居表、构造层起点、kick 后 2-opt 强度、全局 or-opt 段长、终止口径。

【口径纪律】终止口径改动必须报 hits_kicks/hits_guard/hits_both 并按实例难度分层（单 kick 成本 = outerRounds/totalKicks，expectedWall = 单kick成本 × kickCap，占比 >30% 则读数不可归因）。

【源码纪律】只 ASCII 直引号；禁 eval/new Function；stat2/statOr 必须在 runPhase 之前声明；逐字 diff 确认只动一处。