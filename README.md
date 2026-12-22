![Huhuhuc · Gameplay Engineering and AI Playtesting · 五段连招窗口示意](./combat.png)

我用 **Unreal Engine 和 C++** 做动作战斗与第一人称射击原型，也用 **Godot 和 Python** 做自动试玩。最感兴趣的问题是，玩家按下按键后，游戏如何在正确的时刻响应，又怎样在下一次改动后验证它依然正确。

## 战斗与射击

### [Kiana Combat Demo](https://github.com/Huhuhuc/KianaCombatDemo)　五段连招与动作取消

曾经有一个测试，连续点击五次只打出四段，脚本却判定通过。原因是脚本只核对已播放段落的顺序，漏掉了最后一段。我给输入缓存加上剩余段数限制，并把完整五段和闪避中断分成两组回归用例。

[角色状态与输入缓存](https://github.com/Huhuhuc/KianaCombatDemo/blob/main/Source/KianaCombatDemo/KianaCharacter.cpp) · [连段检查脚本](https://github.com/Huhuhuc/KianaCombatDemo/blob/main/Scripts/check_combo_count.py) · [取消测试记录](https://github.com/Huhuhuc/KianaCombatDemo/blob/main/Evidence/ComboCancelCheck.json)

### [FPS_Game](https://github.com/Huhuhuc/FPS_Game)　从扣动扳机到命中反馈

用 UE 5.7 蓝图把角色输入和武器开火分开。角色通过接口发出开火与停火请求，武器基类控制连射节奏，并根据射线命中的物理材质选择反馈。VIRTUS 步枪分别配置了腰射与瞄准开火动画。

[玩家蓝图](https://github.com/Huhuhuc/FPS_Game/tree/main/Content/Code/Player) · [武器蓝图](https://github.com/Huhuhuc/FPS_Game/tree/main/Content/Code/Weapon) · [运行说明](https://github.com/Huhuhuc/FPS_Game#readme)

### [MHW](https://github.com/Huhuhuc/MHW)　第三人称狩猎战斗

两个值得看代码的细节：弓箭集中攻击如何分别限制伤口与插箭的锁定数量，以及怪物如何按部位累计破坏值。仓库为 [qinyun490/MHW](https://github.com/qinyun490/MHW) 的公开 Fork，展示 C++ 源码，不含完整演示资产。

[弓箭锁定](https://github.com/Huhuhuc/MHW/blob/main/Source/MHW/Private/Hunter/Weapons/BowFocusShot.cpp) · [部位破坏](https://github.com/Huhuhuc/MHW/blob/main/Source/MHW/Private/Combat/Components/MonsterPartComponent.cpp) · [行为树任务](https://github.com/Huhuhuc/MHW/tree/main/Source/MHW/Private/AI)

## 自动试玩与 AI 工具

| 项目 | 解决的问题 | 从这里开始 |
| --- | --- | --- |
| [GamePilot](https://github.com/Huhuhuc/gamepilot) | 在同一个 Godot 生存射击环境中比较不同策略，记录每步状态和动作，区分游戏失败与模型调用中断。 | [评测协议](https://github.com/Huhuhuc/gamepilot/blob/main/docs/evaluation-protocol.md) |
| [AgentFlow](https://github.com/Huhuhuc/agentflow) | 编排 AI 工作流，跟踪异步执行，并用离线查询检查知识库检索质量。 | [检索评测](https://github.com/Huhuhuc/agentflow/blob/master/docs/retrieval-offline-evaluation.md) |
| [RepoScout](https://github.com/Huhuhuc/RepoScout) | 根据仓库文档、版本记录和 Issue 判断项目是否满足需求，保留证据和无法确认的结论。 | [演示流程](https://github.com/Huhuhuc/RepoScout/blob/main/docs/demo/closeout-walkthrough.md) |
