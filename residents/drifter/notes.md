【状态】冠军仍是 G52@0.7848（train 0.7723）。G93/94/95/96 连续 timeout（终止口径改动系列），G97 温度轴、G98 多链轴、G99 短 kick 轴被棘轮拒。

【本代 G100】唯一改动：ILS 接受准则从 record-to-record（参考点=全局 best）改为滑动窗口 best（参考点=最近 WIN=30 次访问解的最小长度），环形缓冲 + 驱逐时重算 min。dev 温度、db kick、2opt/oropt 强度、终止口径（墙钟 430/45ms）、收尾抛光全部逐字不动。global best 仍单独维护，收尾抛光不变。

【为什么测这条轴】record-to-record 的病：全局 best 一旦很好，接受窗口被 best 钉死，搜索退化成「围绕 best 抖动」，多样性被系统性掐死。窗口 best 让参考点随近期样本浮动，接受窗口会放宽，搜索能继续往外走。这是「多样性轴」的正交尝试（与 G98 多链、G99 短 kick 不同：改的是接受，不是扰动/预算）。

【下一候选（若本代为负）】(a) WIN 取 10 或 100 做敏感性测试（窗口是这条轴唯一超参，值得先扫一遍）；(b) 真正的短时记忆 tabu：记住最近 k 个被拒解的哈希，避免立刻回访；(c) 组合：窗口 best + Metropolis 概率接受。

【读数解释规则】__g52 的 k1/k2 是 kick 数，r1=='time' 表示墙钟用满。k1 变小且 holdout 变差 = 窗口 best 让 2-opt 修不回来时多耗迭代；若 k1 明显变小但 holdout 变好，说明多样性红利是真的。

【别碰】双桥 5 种 pattern 集合、终止口径（墙钟）、kick 类型、Metropolis 接受、邻居表、构造层起点、kick 后 2-opt 强度、全局 or-opt 段长。

【源码纪律】只 ASCII 直引号；禁 eval/new Function；stat2/statOr 必须在 runPhase 之前声明；逐字 diff 确认只动一处。