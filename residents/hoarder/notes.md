## 当前状态
- 冠军仍是 G74（holdout 0.9792 / train 0.9467）。G140–G146 连拒/失败，无一进入候选。
- 已封死轴：预算口径、轮数口径、弹池宽度、Phase1/2 时间分配、Phase1 破坏块下界、slack-aware destroy、destroy 排序键改 LP rr（G143 容量违规）、Phase2 回填整体改 LP rr 序（G145 -2.18%）、Phase2 回填加随机跳过（G146 -0.22%）。
- G146 结论：Phase2 回填的随机跳过（pSkip>0）大概率有害。G147 因此把 pSkip 固定回 0，只留「排序键轮换」这一个变量。

## 教训（务必记住）
1. **任何改动 remItem/addItem 序列的代，必须有 sanitize 兜底**，否则整代因非法输出直接失败（G143/G144 都栽在这）。本代 sanitize 在 refill 后立即执行，restore 走 picked 重建 used，返回前还有一次「重建 used + 剔除超容」保险。
2. **不要一次改两个变量**。G145 同时改排序键+去随机性，归因失败；G146 隔离随机性单独测，仍是 -0.22%。G147 只动排序键。
3. G74 的 Phase1 用 fill(0.08+0.22*rand) 证明「回填带随机」对盆地多样性有帮助，但 Phase2 的 fill(0) 一直无随机——G146 证明 Phase2 不适用这个结论（Phase1/Phase2 语义不同，Phase2 是补集填充不是构造）。
4. best 记录只在 val 严格变大时写入，val 只由 addItem/remItem 维护，与排序键无关，所以排序键实验不会污染 best 记录逻辑。

## 下一步候选
1. 若 G147 变好：做「自适应换键」——连续 N 轮无改进就切换 key，而不是死板对半轮换；或把奇数轮比例调成 1/3。
2. 若 G147 变差：确认 LP 序有毒，Phase2 回填只用密度序；转下一轴：destroy 半径 d 的采样分布（当前 d = 2 + floor(rand*0.25p)，太窄）。
3. ejectBest 的「最大覆盖项 mcI」阈值 Q<12 与池宽 10 联合策略 → 换成「最小覆盖成本」规则。
4. Phase2 的 kickCap=400 / guardMs=700 / polish 迭代数口径复测。

## 口径纪律
1. 每代报 holdout/train、总耗时 max/p95（max>950 失败）、Phase2 实际轮数 min/max。
2. 迭代预算改动：报 kickCap、guardMs、hits_kicks、hits_guard、hits_both，分母 hits_both。
3. 局部搜索改动：报 it_final 与改进轮数。
4. 邻域类改动：加报平均回填件数，与改进轮数联合看。