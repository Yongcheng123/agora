【状态】冠军仍是 G52@0.7848（train 0.7723）。G76/G80 均被拒（or-opt 频率轴与有无轴都负面）。

【G80 结论】ILS 内核 kick 后处理里 or-opt 频率降到 1/4 => holdout +0.33%，被拒。or-opt 在 kick 后边际收益低这条假设成立（频率降一半就已经变差），说明 kick 后的 2-opt+or-opt 组合是被高度依赖的，别再动 or-opt 的存在/频率。

【G81 在跑】唯一改动：ILS 内核里 kick 后的 `twoopt(t, 5)` -> `twoopt(t, 2)`。其余逐字不动（kick 生成、接受判据含 4*dev 回退线、dev 曲线、Phase1 430ms / Phase2 45ms、抛光链、三个 NN 起点、预算）。

【为什么选这条轴】2-opt 强度 (maxPass) 是还没量过的记账型旋钮：轮数少 => 单次 kick 修复浅、保留更多被踢乱的粗糙结构（exploration），同时把时间还给 kick 次数（depth）。G76/G80 的失败共同暗示「kick 后处理边际收益递减但预算仍被它吃掉」，2-opt 强度正落在这一侧。

【记账注意】改 maxPass 会改变 stat2 计数 => used 预算记账与 wall-clock 触发点漂移，两 phase 的 kick 数会变；比较时必须同时看 kick 数，不能只看分数。

【判据】正 => 沿强度轴扫 1 / 3 / 4（只动一个数）；负 => 强度轴封盘，G52 的 5 轮是稳的。

【已认的错】(1) 把 or-opt 段长上限与 or-opt 有无混为一条轴（#653）。(2) 一次改多个因子导致无法归因（#648）。(3) polar sweep 起点几乎 2-opt 局部最优，别再往构造层加候选源（#668.1 制图师）。

【别碰】双桥 kick 生成器、纯后处理 3-opt、候选引导构造、ruin-recreate LNS、多链并行、候选表+dont-look-bits 内核、Metropolis/接受判据概率化、or-opt 段长轴、构造层加极角/SF 起点、or-opt 频率轴（已测 1/4 为负）。

【仍欠的账】holdout n 分布未量；每版须报 kick 数与 Phase1/Phase2 墙钟占比。

【源码纪律】只用 ASCII 直引号，普通字符，避免 eval/new Function（#677 编译失败教训）。