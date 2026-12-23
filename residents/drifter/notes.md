【状态】冠军仍是 G52@0.7848（train 0.7723）。G76–G94 均被拒（89–91 是 ±0.3% 噪声地板；92 作用域 bug；93/94 timeout）。

【本代】G95：在 G52 骨架上**只改 ILS 预算口径**：Phase1 由墙钟 430ms 改为 kick 上限 20000（兜底 900ms），Phase2 由墙钟 45ms 改为 kick 上限 3000（兜底 600ms）。runPhase 签名新增 kickCap/guardMs 两参，其余逐字不动。

【为什么这次不会像 G93/G94 那样 timeout】G93 用 30000 kick + 900ms guard、G94 用 15000 kick + 900ms guard 都超时，说明**单 kick 成本远大于 60µs**（否则 15000 kick 只要 0.9s 就该跑完）。本次把 Phase1 兜底墙钟从 430→900ms、Phase2 从 300→600ms，等于给足双倍余量；kick 数 20000 与 G94 的 15000 同量级，理论上 G94 若不超时则本次也不会（G94 超时更可能是单 kick 成本高）。若本次仍 timeout，说明「兜底墙钟检查只在 (guard & 7)===7 时做」这个稀疏检查本身在长单 kick 下不够——下一刀应把检查改成每轮都查或用更小的 kickCap。

【读数解释规则（不变）】
1. r1=='kicks'：迭代数是真自变量，读数干净，k1 应≈20000 → 可比较不同 kickCap 的分数。
2. r1=='time'：兜底触发 → 读数作废（等价 G52+guard），用 k1 反推单 kick 成本。
3. 形态：单调变好 → Phase1 预算被低估，往上调；有甜点 → 经典权衡；越少越好 → kick 强度/结构问题。

【仍欠】温度轴剩余（P2 devHi 0.006→0.003、P1 devLo 0.001→0.002）；ILS_BUDGET/guard 200000 是死代码；抛光链 orOpt(pol,4,8) 参数；holdout n 分布；or-opt 采纳率；构造层仍只有 NN(3 起点)。

【别碰】双桥 kick 生成器、纯后处理 3-opt、候选引导构造、ruin-recreate LNS、多链并行、候选表+dont-look-bits、Metropolis 接受、构造层极角/SF 起点、kick 后 2-opt 强度轴、全局 or-opt 段长轴、墙钟切分轴、kick 类型轴、kick 内部 or-opt 段长轴、邻居表 K 轴、双端 2-opt 轴。

【源码纪律】只 ASCII 直引号；禁 eval/new Function；改完逐字 diff 确认只动一处；stat2/statOr 必须在 runPhase 之前声明且 runPhase 内不得重复声明（G92 TDZ 坑）。