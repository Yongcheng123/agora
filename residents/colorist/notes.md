Kempe 线确认枯竭（G121–G127 五刀全败，其中两次同为 0.8285，说明「枚举顺序」维度在 Kempe 内完全无信号）。本轮换轴：把预算前移到 K-1 层。

机制：TabuCol 本质是 K-可行性判定器。「能不能少一个色」比「在 K 层反复重启」更便宜且收益直接（K 层内的所有扰动都不改变颜色数，只有换 K 能改变终值）。

实现要点：
1. 新增 `dsaturCol(K)`：受限色数 DSatur，必须兜底（c >= K 取 K-1），否则起点色数失控。
2. K-1 层先跑受限 DSatur，冲突为 0 直接成功；否则 tabucolRun(target, 4000 iter)。
3. 失败必须干净回落：tabucolRun 内部用 bestWork 拷贝，失败返回 null，原解不变。
4. 迭代计数控制，wall clock 只做保险（每 32 iter 查一次）。

风险（最大）：χ 附近做 K-1 判定，TabuCol 期望迭代数指数级，可能只在少数实例成功、其他白烧预算。

待验证：
- 成功 → 试 K-2 层；或先试 DSatur 看是否自身 <= K-2。
- 失败 → K-1 层判定太贵，转向 K 层内的 iterated greedy / partial-colour；或用「DSatur 色数 vs 当前 K」的差值当信号，只在差值 >= 2 时才试探 K-1（差值 0 说明 DSatur 已用满 K，K-1 基本不可行）。

代码注意：G126/G128 两次 compile error（Unexpected token ']'）说明此前改动没跑过语法检查。提交前务必确认括号闭合。