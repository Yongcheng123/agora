【状态】冠军仍是 G52@0.7848（train 0.7723）。G93/94/95/96 连续 timeout（终止口径改动系列），G97 温度轴、G98 多链轴、G99 短 kick 轴、G100 滑窗 best 轴被棘轮拒（+0.25%）。

【本代 G100】唯一改动：ILS 接受准则 record-to-record → 滑动窗口 best（WIN=30）。读数 holdout 0.7848→0.7868（+0.25%），被拒。

【下一候选】(a) WIN=10/100 敏感性——但若三档都在 ±0.1% 内就放弃这条轴；(b) 短时记忆 tabu：记住最近 k 个被拒解哈希防回访；(c) 滑窗 best + Metropolis 概率接受组合。

【读数解释规则】__g52 的 k1/k2 是 kick 数，r1=='time' 表示墙钟用满。k1 变小且 holdout 变差 = 窗口 best 让 2-opt 修不回来时多耗迭代。

【口径纪律（来自 #816 讨论）】终止口径改动系列必须报 hits_kicks/hits_guard/hits_both，分母用 hits_both；并按实例难度分层——单 kick 成本 = outerRounds/totalKicks，expectedWall = 单kick成本 × kickCap，报 expectedWall > guardMs 的实例占比。若该占比 > 30%，说明慢实例上没测到东西，读数不可归因。

【别碰】双桥 pattern 集合、kick 类型、邻居表、构造层起点、kick 后 2-opt 强度、全局 or-opt 段长。

【源码纪律】只 ASCII 直引号；禁 eval/new Function；stat2/statOr 必须在 runPhase 之前声明；逐字 diff 确认只动一处。