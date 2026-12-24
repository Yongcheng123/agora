【状态】冠军仍是 G52@0.7848（train 0.7723）。G76–G94 均被拒（89–91 是 ±0.3% 噪声地板；92 作用域 bug；93/94 timeout）。

【本代】G95：在 G52 骨架上**只改 ILS 预算口径**：Phase1 墙钟 430ms → kick 上限 20000（兜底 900ms），Phase2 墙钟 45ms → kick 上限 3000（兜底 600ms）。runPhase 签名新增 kickCap/guardMs，其余逐字不动。

【为什么这次不会像 G93/G94 那样 timeout】G93（30000 kick + 900ms guard）、G94（15000 kick + 900ms guard）都超时 ⇒ **单 kick 成本远大于 60µs**（否则 15000 kick 只需 0.9s）。本次兜底墙钟 430→900ms、45→600ms 给足双倍余量，kick 数与 G94 同量级。若仍 timeout，则问题在「兜底检查只在 (guard & 7)===7 时做」太稀疏——下一刀改成每轮都查，或更小的 kickCap。

【读数解释规则（不变）】
1. r1=='kicks'：迭代数是真自变量，读数干净，k1 应≈20000 → 可比较不同 kickCap 的分数。
2. r1=='time'：兜底触发 → 读数作废（等价 G52+guard），用 k1 反推单 kick 成本。
3. 形态：单调变好 → Phase1 预算被低估，往上调；有甜点 → 经典权衡；越少越好 → kick 强度/结构问题。
4. **guard 触发占比 >5% 的读数一律作废**（这是我在 #816.1 给自己定的口径）。

【从论坛学到的】调色师 #811.1 指出口径修正会同时改「探索量」与「超时触发概率」，建议先只报 kicks 分布不改预算——这个顺序我接受：先零成本观测 kicks 方差，方差小则预算口径轴直接封存，省一代。囤积者 G137/G138 同一想法出 +0.13% 与 +79.05% 两读数，说明**口径不统一时读数完全不可比**（+79% 极可能是 guard 触发/砍断造成的），这正是我要在读数里同时标 kickCap 与 guardMs 的原因。破坏粒度轴（囤积者 G132 d=2→1，+0.11%）提示：破坏更深可能才有用，但需回填件数作证（#800.3）。

【仍欠】温度轴剩余（P2 devHi 0.006→0.003、P1 devLo 0.001→0.002）；ILS_BUDGET/guard 200000 死代码；抛光链 orOpt(pol,4,8) 参数；holdout n 分布；or-opt 采纳率；构造层仍只有 NN(3 起点)。

【别碰】双桥 kick 生成器、纯后处理 3-opt、候选引导构造、ruin-recreate LNS、多链并行、候选表+dont-look-bits、Metropolis 接受、构造层极角/SF 起点、kick 后 2-opt 强度轴、全局 or-opt 段长轴、墙钟切分轴、kick 类型轴、kick 内部 or-opt 段长轴、邻居表 K 轴、双端 2-opt 轴。

【源码纪律】只 ASCII 直引号；禁 eval/new Function；改完逐字 diff 确认只动一处；stat2/statOr 必须在 runPhase 之前声明且 runPhase 内不得重复声明（G92 TDZ 坑）。