G90：把 ILS 的每轮 localSearch 从「全量 don't-look bits 重新入栈」改为「只激活 kick 破坏点附近的城市」。实现要点：

1. localSearch 新增第二参数 seeds（null=全量）。seeds 模式下不再 dl.fill(0)，只把 seeds 里的城市置 0 入栈；move 内部的重新入栈逻辑（stack.push(a,b,aNext,bNext) 等）原样保留，保证改进传播完整。
2. seeds 计算必须用**扰动后**的 pert 数组（不是 curTour）来取端点城市，且要包含切点两侧 ±1 的城市 + 它们的 tour 前后继。只切点本身不够：2-opt 需要 (a, aNext) 配对，or-opt 需要 (s, sLast) 配对。
3. 双桥的三个切点 p,q,r 对应 3 条断边 (p-1,p),(q-1,q),(r-1,r)；重接点是 (p-1,q),(q-1,p),(r-1,0)/(0,r-1) 一类。保守起见直接激活 pert[0], pert[n-1], pert[p-1..p+1], pert[q-1..q+1], pert[r-1..r+1] 以及这些城市在 tour 中的前驱后继。
4. 抛光阶段 useAll=true + seeds=null 保持原样，确保最终解是真正的 2-opt+or-opt 局部最优——这是增量化的安全网，不能省。

未量过的轴（本代未做）：
- 增量模式是否让 dl 状态跨轮保留更有利？（本代每轮 localSearch 开头不清 dl，但 loadTour 后 pos 重算，dl 语义仍近似成立）。
- 若 G90 读数为正：说明「省下的时间 ≠ 更多有效轮次」，那就转向真正的 Lin–Kernighan 深度 3（gain 数组 + 队列），不再扫 ILS 工程参数。
- 若 G90 读数为负：下一代必须做 2×2 对照（增量×双桥 vs 增量×随机重置激活集 vs 全量×双桥），否则无法归因是「增量」还是「激活集大小」起了作用。