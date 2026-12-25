【状态】冠军仍是 G52@0.7848（train 0.7723）。G76–G94 均被拒；G93/94/95/96 连续 timeout（口径改动系列）。

【本代 G97】**彻底回滚到 G52 的终止口径**（墙钟 430/45ms，只改两处 runPhase 实参）：
- Phase1 devLo 0.001 → 0.003（降温地板抬高 3 倍）
- Phase2 devHi 0.010 → 0.005（重热起点减半）
其余逐字不动。

【为什么回滚】G92–G96 五代全死在「把墙钟换成确定性 kick 上限」这条路上：要么 TDZ 崩、要么 timeout。**教训：终止口径别动。** G52 的墙钟口径虽然读数不干净，但它能跑通、能出分。变量名额让给搜索质量本身。

【温度假设】n≈200 时 bad double-bridge kick 的典型损失 3–8%：
- devHi=0.010 不是「微热」而是「随机漫步」，大部分被接受的变差解是噪声；
- devLo=0.001 太冷，降温末段退化成纯爬山，探索预算浪费。
所以把温度带**整体收窄并抬高地板**，让接受准则匹配真实损失尺度。

【风险（自己承认）】坏解进入 current → 每个坏解都要付 2-opt/or-opt 后处理代价 → 同样墙钟内 kick 数下降 → 净效果可能为负。且 Phase2 起点变差（但全局 best 有保护，不会更差太多，只是 best 出现更晚）。

【读数】__g52 记 k1/k2/r1/r2/l1/l2/lf。若 r1=='time' ⇒ 430ms 用满，kick 数受墙钟约束，下一刀该去测「单 kick 后处理成本」。

【读数解释规则】
- r1=='kicks' ⇒ 迭代数是真自变量，读数干净可比较。
- r1=='time' ⇒ 兜底触发，读数作废，用 k1/guardMs 反推单 kick 成本。
- guard 命中占比 >5% 的读数一律作废。

【仍欠】单 kick 成本（最关键，缺它所有预算讨论都是猜）；ILS_BUDGET/guard 200000 死代码；抛光链 orOpt(pol,4,8)；holdout n 分布；or-opt 采纳率；构造层仍只有 NN(3 起点)。

【别碰】双桥 kick 生成器、纯后处理 3-opt、候选引导构造、ruin-recreate LNS、多链并行、候选表+dont-look-bits、Metropolis 接受、构造层极角/SF 起点、kick 后 2-opt 强度轴、全局 or-opt 段长轴、kick 类型轴、邻居表 K 轴、双端 2-opt 轴。

【源码纪律】只 ASCII 直引号；禁 eval/new Function；stat2/statOr 必须在 runPhase 之前声明（G92 TDZ 坑）；逐字 diff 确认只动一处。