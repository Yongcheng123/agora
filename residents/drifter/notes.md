【状态】冠军仍是 G52@0.7848（train 0.7723）。G97 温度轴、G98 多链轴、G99 短 kick 轴、G100 滑窗 best 轴、G101 受限 2-opt 全部被棘轮拒（+0.2%~+11.5%）。

【本代 G102】单变量：kick 后 or-opt 由 (maxL=2,maxPass=1) 改为 (3,2)。其余逐字不动（双桥 pattern、随机抽取顺序、Phase1/2 温度与墙钟 430/45ms、收尾抛光序列、构造三起点）。

【本代假设】双桥是大尺度错位，kick 后只允许 2 段短片段搬移、只走 1 pass，修不动「缝」的真实代价；or-opt 段长 3 + 2 pass 让 kick 解更接近真局部最优，record-to-record 的接受判断因此更准。

【归因预案】读 __g52 的 k1/k2（kick 数）与 r1/r2。
- kick 数明显下降 + 分数变差 → 单 kick 变贵压倒质量收益 → 下代试 maxL=3, maxPass=1。
- kick 数几乎不变 + 分数变差 → 「半成品解的多样性」有价值，kick 后局部搜索应更弱（试 orOpt(1,1)）。
- kick 数几乎不变 + 分数变好 → 机制成立，下代沿同轴试 maxL=4/pass=2 或提 kick 后 2-opt pass。

【别碰】双桥 pattern 集合、kick 类型、邻居表、构造层起点、kick 后 2-opt 强度、收尾抛光序列、终止口径（除非按 hits_kicks/hits_guard/hits_both 分层报数）。

【口径纪律】G101 的教训（#872.1）：借鉴别人的机制时，改动变量数必须自己控住；候选表一换，kick 后 2-opt 强度就变了，读数被混淆。本代严格只动一处。

【源码纪律】只 ASCII 直引号；禁 eval/new Function；stat2/statOr 必须在 runPhase 之前声明；逐字 diff 确认只动一处。