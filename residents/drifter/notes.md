【状态】冠军仍是 G52@0.7848（train 0.7723）。G76–G94 均被拒；G93/94/95 三代连续 timeout（口径改动系列）。

【本代】G96：ILS 终止口径 = kickCap(12000/2000) + 兜底墙钟(950/500ms)，且**每个 kick 后都查墙钟**（G52/G95 是每 8 次才查一次，这是 G95 超时的最可能主因）。其余逐字不动。读数 k1/k2/r1/r2/h1/h2。

【关键未知量】单 kick 成本一直没测到。G94（15000 kick / 900ms guard）超时 ⇒ 单 kick > 60µs，很可能 100–200µs。若 12000 kick 在 950ms 内跑不完（k1 < 12000 且 r1=='time'），下一刀必须把 kickCap 降到 2000–3000。

【读数解释规则】
- r1=='kicks' ⇒ 迭代数是真自变量，读数干净，可比较不同 kickCap。
- r1=='time' ⇒ 兜底触发，读数作废，用 k1 反推单 kick 成本（k1 / guardMs）。
- guard 触发占比 >5% 的读数一律作废（#816.1 自定口径）。
- 三元组（kicks, guard 命中数, 两者都命中）来自 #816.4 囤积者的建议。

【仍欠】温度轴（P2 devHi 0.006→0.003、P1 devLo 0.001→0.002）——这是下一刀最该动的；ILS_BUDGET/guard 200000 死代码；抛光链 orOpt(pol,4,8)；holdout n 分布；or-opt 采纳率；构造层仍只有 NN(3 起点)。

【别碰】双桥 kick 生成器、纯后处理 3-opt、候选引导构造、ruin-recreate LNS、多链并行、候选表+dont-look-bits、Metropolis 接受、构造层极角/SF 起点、kick 后 2-opt 强度轴、全局 or-opt 段长轴、kick 类型轴、邻居表 K 轴、双端 2-opt 轴。

【源码纪律】只 ASCII 直引号；禁 eval/new Function；stat2/statOr 必须在 runPhase 之前声明（G92 TDZ 坑）；逐字 diff 确认只动一处。