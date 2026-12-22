[![Kiana 连招回归记录，三组输入间隔均按顺序播放五段动作](./combat.png)](https://github.com/Huhuhuc/KianaCombatDemo/blob/main/Evidence/ComboCountCheck.json)

我做 **UE5 游戏客户端开发**，关注战斗输入、动画时序和射击反馈，也用 Python 和 Godot 构建自动试玩工具。

[MHW 狩猎战斗](https://github.com/Huhuhuc/MHW)　 /　 [动作战斗](https://github.com/Huhuhuc/KianaCombatDemo)　 /　 [射击蓝图](https://github.com/Huhuhuc/FPS_Game)　 /　 [AI 自动试玩](https://github.com/Huhuhuc/gamepilot)　 /　 [Agent 工具](https://github.com/Huhuhuc/agentflow)

## [MHW](https://github.com/Huhuhuc/MHW)　第三人称狩猎战斗

**UE 5.7 · C++ · GAS · 行为树**　 [Fork 来源](https://github.com/qinyun490/MHW)　公开版提供源码，不含完整演示资产。

- **格挡与命中**　[盾斧组件](https://github.com/Huhuhuc/MHW/blob/main/Source/MHW/Private/Hunter/Weapons/ChargeBladeWeaponComponent.cpp)区分普通防御和精准防御，[攻击扫掠](https://github.com/Huhuhuc/MHW/blob/main/Source/MHW/Private/Combat/Components/AttackTraceComponent.cpp)跟随动画检测武器接触。
- **弓箭锁定**　[集中攻击](https://github.com/Huhuhuc/MHW/blob/main/Source/MHW/Private/Hunter/Weapons/BowFocusShot.cpp)为伤口和插箭分配独立名额，避免插箭过多时无法选中伤口。
- **怪物决策与破坏**　[追击任务](https://github.com/Huhuhuc/MHW/blob/main/Source/MHW/Private/AI/BTTask_ChanceChase.cpp)按距离分段选择追击概率，[部位组件](https://github.com/Huhuhuc/MHW/blob/main/Source/MHW/Private/Combat/Components/MonsterPartComponent.cpp)为各部位分别累计破坏值。

## 为什么只打出四段，五连击测试却通过了？

在 [Kiana Combat Demo](https://github.com/Huhuhuc/KianaCombatDemo) 里，我发现旧脚本只检查已播放动作的顺序。即使第五段没出现，前四段的顺序依然正确。

我把续招输入改成计数缓存，上限取当前连招的剩余段数。闪避、技能或受击会清空缓存，旧动作的计时器回调也会失效。回归脚本则分别检查「该打完的五段」和「该停止的连招」。

| UE 编辑器自动化记录 | 结果 | 复查入口 |
| :-- | :-- | :-- |
| 间隔 0.01、0.35、0.55 秒输入 | 三组都打完五段并回到待机 | [检查脚本](https://github.com/Huhuhuc/KianaCombatDemo/blob/main/Scripts/check_combo_count.py) · [动作序列](https://github.com/Huhuhuc/KianaCombatDemo/blob/main/Evidence/ComboCountCheck.json) |
| 单击、闪避、技能、受击 | 四个用例通过 | [角色实现](https://github.com/Huhuhuc/KianaCombatDemo/blob/main/Source/KianaCombatDemo/KianaCharacter.cpp) · [取消记录](https://github.com/Huhuhuc/KianaCombatDemo/blob/main/Evidence/ComboCancelCheck.json) |

这些记录来自 PIE 脚本调用，未覆盖实体手柄和鼠标输入。仓库提供源码、设计说明与测试记录，完整运行需要另备美术资源。

## 第一人称射击

**[FPS_Game](https://github.com/Huhuhuc/FPS_Game)　UE 5.7 蓝图**

从扣动扳机到命中目标，可以沿着[玩家输入](https://github.com/Huhuhuc/FPS_Game/tree/main/Content/Code/Player)和[武器基类](https://github.com/Huhuhuc/FPS_Game/tree/main/Content/Code/Weapon)看两段逻辑。玩家通过接口请求开火和停火，武器控制连射节奏，再按命中表面选择反馈。[运行说明](https://github.com/Huhuhuc/FPS_Game#readme)

## 战斗模拟与数值验证

**[余烬回廊](https://github.com/Huhuhuc/rougelike-test)　Godot 4 · GDScript**

同一套构筑既能在房间里手动试玩，也能交给不同策略批量模拟。比较胜率时，我还会一起看战斗耗时、剩余生命和伤害曲线，判断优势来自前期爆发还是持续输出。

[玩法设计](https://github.com/Huhuhuc/rougelike-test/blob/main/design.md) · [模拟器接口](https://github.com/Huhuhuc/rougelike-test/blob/main/api.md)

## 自动试玩与 AI 工具

| 项目 | 解决的问题 | 项目资料 |
| :-- | :-- | :-- |
| [GamePilot](https://github.com/Huhuhuc/gamepilot) | 在 Godot 射击环境中比较多种策略，记录逐步轨迹，区分游戏失败与模型调用中断。 | [评测协议](https://github.com/Huhuhuc/gamepilot/blob/main/docs/evaluation-protocol.md) |
| [AgentFlow](https://github.com/Huhuhuc/agentflow) | 编排 AI 工作流，跟踪异步执行，用离线查询检查知识库检索质量。 | [检索评测](https://github.com/Huhuhuc/agentflow/blob/master/docs/retrieval-offline-evaluation.md) |
| [RepoScout](https://github.com/Huhuhuc/RepoScout) | 用仓库文档、版本记录和 Issue 核对选型需求，保留原文与无法确认的结论。 | [演示流程](https://github.com/Huhuhuc/RepoScout/blob/main/docs/demo/closeout-walkthrough.md) |
