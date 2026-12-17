**1.** **Awesome Gamedev Agent Skills**

GitHub: [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills?utm_source=chatgpt.com)

- 自动识别 Godot、Unity、Unreal、Phaser、Three.js 等引擎。

- 根据任务自动加载对应的技能。

- 覆盖游戏 AI、物理、地图、RPG、程序化生成、存档、音频等。

- 包含技能校验和实际引擎测试。

  项目介绍称，其 366 个盲测任务中，技能路由准确率达到 98.7%。这是作者公布的测试数据，不代表游戏生成质量。

  适合做整个游戏项目的基础 Skill 库。

**2.** **Claude Code Game Studios**

GitHub: [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios?utm_source=chatgpt.com)

- 游戏总监、技术总监、制作人。

- 游戏策划、程序、美术、音频、剧情、QA 等专业 Agent。

- 从游戏设计、任务拆解到开发、测试、发布。

- 包含 Hooks、Rules、文档模板和质量检查流程。

  注意：这是 Claude Code 项目级开发框架，不是简单安装一个 Skill 就能获得全部能力。

  适合一个人加 AI Coding 开发完整 RPG。

**3.** **Godogen**

最值得研究的自动化开发方案

支持 Godot、Bevy、Babylon.js、Three.js

GitHub: [Godogen 项目介绍](https://gameskill.dev/skills/godogen?utm_source=chatgpt.com)

- 输入游戏描述，AI 尝试自主构建游戏。

- 生成游戏资源。

- 启动游戏引擎并验证结果。

- 可以生成可运行的游戏工程和录制结果。

  它更接近自主游戏开发工作流，而非单纯的知识库。

  适合研究 AI 如何形成生成、运行、观察、修复的闭环。

**4.** **Unity Skills**

官方维护

Unity 官方游戏开发技能

GitHub: [Unity-Technologies/skills](https://github.com/Unity-Technologies/skills?utm_source=chatgpt.com)

- Unity 2D、Tilemap、UI、渲染、音频等。

- 支持 Claude Code、Copilot、Cursor 等。

- 配合 Unity CLI，可以直接驱动编辑器、构建和测试。

  如果最终选择 Unity，这是比通用 Skill 更值得信任的引擎专用知识来源。

**5.** **MCP for Unity**

工具执行能力

AI 与 Unity 编辑器之间的桥梁

GitHub: [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp?utm_source=chatgpt.com)

- 让 AI 操作 Unity 编辑器。

- 管理场景、资源、脚本。

- 执行编辑器操作，而不只是生成代码。

  这是 MCP 工具，不是 Skill。两者配合才更有价值。

# 替换

### **4. game-ui-design：找到更值得替换的版本**

建议替换

我推荐两个：

**A.** **game-ui-ux**

GitHub：[parodyband/game-ui-ux](https://github.com/parodyband/game-ui-ux?utm_source=chatgpt.com)

它关注的是游戏 UI，而不是普通网页 UI：

- HUD、菜单、背包、装备、技能栏。
- 战术预览和游戏操作反馈。
- 键盘、手柄导航。
- UI 状态与游戏状态同步。
- 让界面真正具有游戏风格，而不是 SaaS 后台风格。

**B. OpenAI Game Studio 的 game-ui-frontend**

GitHub：[OpenAI Game Studio](https://github.com/openai/plugins/blob/main/plugins/game-studio/skills/game-studio/SKILL.md?utm_source=chatgpt.com)

这是我更建议你深入研究的方案。它把浏览器游戏的基础架构、UI、素材生产和测试拆分成多个专业 Skill。

其 UI 专项 Skill 与游戏测试 Skill 可以协同工作。

我的选择：

- 想要独立的 UI 专项能力：parodyband/game-ui-ux。
- 想要完整浏览器游戏开发流程：OpenAI Game Studio。



### **5. game-design-theory：有更值得研究的设计知识库**

建议替换

这里我推荐两个不同方向的项目。

**A.** **Game Development Advisor**

GitHub：[sbenson2/game-development](https://github.com/sbenson2/game-development?utm_source=chatgpt.com)

这个项目比较特别，它不是简单告诉 AI 游戏应该怎么设计，而是把设计建议与 GDC 演讲、学术研究和专业书籍联系起来。

涉及：

- 游戏机制设计。
- 游戏手感。
- 游戏系统设计。
- 游戏制作流程。
- 设计决策的依据与参考资料。

它比较适合解决一个问题：AI 提出的游戏设计方案究竟有没有专业依据？

**B.** **Game Design Skill**

GitHub：[Game Design Skill](https://github.com/oleg-riazantsev/skills-saschb/blob/main/skills/productivity/game-design/SKILL.md?utm_source=chatgpt.com)

这个项目使用 MDA、核心循环、玩家动机、经济系统、平衡性等框架分析游戏。

尤其适合：

- RPG 角色成长系统。
- 装备与技能设计。
- 任务奖励。
- 战斗机制。
- 经济和数值平衡。

**我的建议：两个都值得采用。**

一个负责设计理论与专业依据，一个负责具体机制分析和设计。

# 秦殇

**针对你的秦殇式 RPG，我认为还缺少三个关键 Skill**

优先级 P0

**1. Isometric RPG Map Designer**

专门负责等距地图生产。

- 等距坐标与世界坐标转换。
- 地图网格、地形、道路、建筑。
- 遮挡关系和角色排序。
- 碰撞区域与寻路网格。
- 地图模块拼装和场景出口。
- 整体地图与模块素材混合生产。

优先级 P0

**2. RPG Asset Pipeline**

专门负责 AI 美术资源生产。

- 统一美术风格。
- 角色、建筑、道具、地形规范。
- 2D Sprite 与 3D 模型转换。
- GLB、贴图、骨骼、动画规范。
- 模型比例和材质标准化。
- 素材命名、目录及版本管理。

优先级 P1

**3. RPG Combat & Character System**

专门负责 RPG 战斗和角色系统。

- 角色属性与成长。
- 装备、武器、技能。
- 怪物 AI。
- 攻击判定和伤害计算。
- 动画状态机。
- 战斗数值平衡。

# 区别

这里有一个很重要的区别：

- **Skill**：告诉 AI 应该怎么做。
- **Agent**：让 AI 承担一个专业角色。
- **MCP**：让 AI 真正操作外部软件和工具。
- **工作流框架**：规定从需求到交付的全过程。

真正强大的游戏开发 AI 系统，需要这四者协同，而不是堆积大量 SKILL.md 文件。

## 按照这些约束，我会这样组合：

![image-20261119172449859](/Users/k02/Library/Application Support/typora-user-images/image-20261119172449859.png)



**第一部分：直接使用成熟 Skill**

先使用 Awesome Gamedev Agent Skills，不必自己从零编写所有游戏开发知识。

**第二部分：借鉴 Game Studios**

重点研究它的 Agent 分工、任务工作流、质量门禁。

不建议一开始就引入全部 49 个 Agent。你是一个人开发，太复杂反而增加协调成本。

**第三部分：建立自己的 RPG 专项 Skill**

这是最关键的。

通用游戏开发 Skill 不可能完全理解你要做的秦殇式 RPG。建议额外建立：

| 自定义 Skill        | 主要职责                       |
| ------------------- | ------------------------------ |
| rpg-game-design     | RPG 游戏策划规范               |
| isometric-map       | 等距地图生成与坐标转换         |
| rpg-level-design    | 场景设计、地图关卡、地形       |
| rpg-character       | 角色属性、装备、技能、动画     |
| rpg-combat          | 即时战斗、攻击判定、伤害计算   |
| rpg-pathfinding     | A*、寻路、遮挡、碰撞           |
| game-asset-pipeline | AI 美术资源生成、标准化、导入  |
| game-visual-qa      | 游戏截图、视觉验收、自动化测试 |

特别是 `isometric-map` 和 `game-asset-pipeline`，建议投入更多精力。这两项会直接决定你的游戏地图和美术资源能不能保持统一。