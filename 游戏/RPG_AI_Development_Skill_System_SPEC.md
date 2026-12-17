# RPG AI Development Skill System

# 秦殇式 RPG AI 开发 Skill 体系 SPEC

-   **文档版本：** V1.0
-   **文档状态：** 可作为 AI Coding Agent 的项目建设主规范
-   **创建日期：** 2026-11-19
-   **默认目标游戏：** 秦殇式等距视角 RPG / ARPG
-   **目标平台：** 浏览器优先；后续可扩展微信小程序、移动端及 TapTap
-   **研发模式：** 个人开发者 + AI Coding Agent
-   **默认技术适配：** Phaser 3 + TypeScript（允许通过 ADR 调整）

------------------------------------------------------------------------

## 0. 如何使用本文档

**本文档是唯一的主 SPEC，也是交给 AI Coding Agent 的唯一项目建设依据。**

此前的两个内容合并关系如下：

-   《秦殇式 RPG AI 开发 Skill 体系 SPEC》对应本文档的第 1～13
    章，定义建设目标、架构、Skill、Agent、工具、流程和验收标准。
-   `RPG AI Development Skill System — Implementation Task` 对应本文档第
    14 章，定义 AI Coding Agent
    如何开始实施、按什么顺序交付以及如何汇报。

因此，**不需要再把两个文档分别放进项目，也不需要重复维护两份文件**。将本文档放在项目根目录，命名为
`RPG_AI_Development_Skill_System_SPEC.md`，然后让 AI Coding Agent
阅读并执行即可。

建议项目根目录同时保留 `README.md` 作为简短入口，但 README
不得复制或另行定义与本 SPEC 冲突的规则。

### 0.1 本文档的适用边界

本文档建设的是一套可复用的 **AI 游戏研发能力体系**，不是具体 RPG
游戏本体。

体系应帮助 AI 完成： - 游戏策划与系统设计； -
等距地图设计和结构化生产； - AI 2D / 3D 游戏资产生产； -
游戏引擎代码开发； - UI、动画、战斗和角色系统开发； -
自动化运行、截图、测试、缺陷修复和回归验收。

具体游戏的世界观、剧情、美术设定、角色、地图和数值，属于未来游戏项目自己的内容，应由本体系协助生产，不应硬编码在通用
Skill 中。

------------------------------------------------------------------------

# 1. 项目目标与设计原则

## 1.1 建设目标

建设一个可供 Codex、Claude Code 等 AI Coding Agent
使用的模块化游戏研发体系。体系由四类能力组成：

1.  **Agent：** 专业角色和任务责任分工。
2.  **Skill：** 专业知识、执行流程、输入输出和质量标准。
3.  **Tools：** 游戏引擎、图像生成、Blender、浏览器自动化、CLI
    等实际执行工具。
4.  **Project Knowledge：** GDD、Art Bible、地图规范、架构文档、ADR
    等项目知识。

最终目标是：AI 不只是给出建议或生成代码，而是能够根据任务读取规范、选择
Skill、生成交付物、实际运行游戏、检查结果并修复问题。

## 1.2 核心设计原则

-   **规范优先：** 先明确规则、数据结构和验收标准，再实现功能。
-   **模块化：** 每个 Skill 职责单一、输入输出明确。
-   **引擎无关优先：**
    游戏设计、地图语义、资产规范尽量与具体引擎解耦；引擎适配层负责实现差异。
-   **执行闭环：** 代码生成不等于完成，必须运行和验证。
-   **可追溯：** 设计决策、素材来源、版本和测试结果可追溯。
-   **可复用：** 通用 Skill 不绑定某一款游戏的剧情和世界观。
-   **可验收：** 每个任务都有可检查的交付物和验收条件。
-   **最小复杂度：** 优先复用成熟工具，不为"多 Agent"而多
    Agent，不为"自动化"而搭建不必要的平台。

## 1.3 不属于 V1.0 的目标

V1.0 不要求： - 自研大模型或 Agent 调度平台； - 自研图片或 3D
生成模型； - 自研完整游戏编辑器； - 一开始支持
Unity、Unreal、Godot、Phaser 等所有引擎； - 一开始实现多人联机； -
一开始自动完成商业级完整 RPG。

V1.0 的目标是先证明这套体系能稳定完成一个小型、可玩的等距 RPG Demo。

------------------------------------------------------------------------

# 2. 总体架构

## 2.1 四层架构

### L1：Agent 协作层

-   Game Director
-   Game Designer
-   Art Director
-   Level Designer
-   Game Developer
-   QA Engineer

### L2：专业 Skill 层

-   通用游戏开发 Skill；
-   RPG 专项 Skill；
-   引擎适配 Skill；
-   质量检查 Skill。

### L3：工具执行层

-   游戏引擎和 CLI；
-   图像生成工具；
-   3D 生成与 Blender；
-   Playwright / 浏览器自动化；
-   截图、录屏和性能分析工具；
-   MCP 或其他工具连接层。

### L4：交付物层

-   GDD 和系统设计文档；
-   Art Bible 和资产清单；
-   地图数据和地图预览；
-   游戏源代码；
-   可运行构建；
-   测试报告、截图和缺陷清单。

## 2.2 分层职责

-   Agent 决定由谁负责任务、任务如何拆解。
-   Skill 定义专业任务应该如何执行。
-   Tool 负责真实操作外部软件、引擎和运行环境。
-   Project Knowledge 保存项目事实、规范和历史决策。
-   QA 根据客观证据判断任务是否通过。

Skill 不能假装自己拥有工具能力。若当前环境没有图像生成、Blender、引擎
CLI 或浏览器自动化工具，必须明确报告能力缺口，不得伪称已经执行。

------------------------------------------------------------------------

# 3. Agent 体系

## 3.1 角色定义

-------------------------------------------------------------------------------------------------

  Agent                   主要职责                                   主要交付物

----------------------- ------------------------------------------ ------------------------------

  Game Director           需求分析、任务拆解、依赖协调、最终验收     任务计划、决策记录、交付报告

  Game Designer           核心玩法、剧情、任务、角色成长、数值       GDD、系统设计、任务配置

  Art Director            美术方向、Art Bible、素材质量和一致性      Art Bible、资产规范、视觉评审

  Level Designer          世界地图、场景地图、关卡布局、交互点       地图数据、场景说明、关卡配置

  Game Developer          引擎架构、游戏系统、渲染、交互和性能       源代码、技术文档、构建产物

  QA Engineer             测试计划、运行测试、视觉检查、缺陷和回归   测试报告、截图、缺陷清单
  -------------------------------------------------------------------------------------------------

## 3.2 Agent 协作规则

1.  Game Director 是任务协调者和最终验收责任人。
2.  专业 Agent 对自己的专业交付物负责。
3.  Agent 不得擅自修改其他领域已确认的核心规范。
4.  跨领域冲突必须记录决策，必要时由 Game Director 组织评审。
5.  关键架构变更写入 ADR。
6.  不要求每个任务都启动六个独立 Agent；可由同一个 Coding Agent 按角色和
    Skill 顺序完成，以降低协调成本。
7.  只有任务复杂度、并行收益和上下文隔离价值足够时，才使用多个独立
    Agent。

------------------------------------------------------------------------

# 4. Skill 总体规划

Skill 分为三类：通用第三方 Skill、自研 RPG 专项 Skill、引擎适配 Skill。

## 4.1 通用第三方 Skill

以下为候选来源，不代表当前版本已经验证或已集成。实施时必须检查仓库、实际文件、Commit、许可证、依赖和适配性。

----------------------------------------------------------------------------------------------------------------------------------------------------

  能力               候选来源                                                         用途                                           初始优先级

------------------ ---------------------------------------------------------------- ---------------------------------------------- -----------------

  通用游戏开发知识   https://github.com/gamedev-skills/awesome-gamedev-agent-skills   引擎、游戏系统、开发实践                       P0

  Web 游戏工作流     https://github.com/openai/plugins                                Web                                            P0
                                                                                      游戏基础、开发与测试相关能力；需核实实际目录   

  游戏 UI/UX         https://github.com/omer-metin/skills-for-antigravity             HUD、菜单、背包、操作体验                      P1

  游戏设计知识       https://github.com/sbenson2/game-development                     设计理论、参考资料和设计分析                   P1

  Unity 工具连接     https://github.com/CoplayDev/unity-mcp                           Unity Editor 操作；仅 Unity 路线需要           条件性 P1

  多人游戏服务       https://github.com/rivet-dev/rivetkit                            房间和实时多人能力；当前阶段暂缓               P2

  多人游戏服务       https://github.com/heroiclabs/nakama                             账号、匹配、排行榜等；当前阶段暂缓             P2
  ----------------------------------------------------------------------------------------------------------------------------------------------------

### 第三方 Skill 引入规则

每个候选 Skill 必须检查： - 仓库是否存在，目标目录是否仍存在； -
`SKILL.md` 和引用文件是否完整； - 支持的 Agent 和 Skill 发现路径； -
依赖的引擎、语言、CLI、MCP 和外部服务； -
是否有许可证及其商业使用限制； - 是否与现有 Skill 职责重叠； -
是否包含危险命令、外部网络访问或不可信指令； - 是否有可执行的验证示例。

不得根据仓库名称、README
宣传或旧文章就认定某项能力已经存在。仓库结构会变化，必须在集成时以锁定的
Commit 为准。

## 4.2 自研 RPG 专项 Skill

以下为目标 Skill 清单。先实现 P0，再实现 P1、P2。

  编号     Skill                  职责                        优先级

-------- ---------------------- --------------------------- --------

  RPG-01   rpg-game-design        RPG 整体设计和系统关系      P0
  RPG-02   rpg-worldbuilding      世界观、地理、势力、历史    P1
  RPG-03   rpg-character-design   角色、职业、属性和成长      P0
  RPG-04   rpg-combat-system      战斗、技能、伤害和状态      P0
  RPG-05   isometric-map-design   等距地图设计与结构化生产    P0
  RPG-06   rpg-level-design       场景、关卡、任务区域        P0
  RPG-07   rpg-pathfinding        寻路、碰撞、遮挡和移动      P0
  RPG-08   rpg-asset-pipeline     AI 素材生产、标准化和管理   P0
  RPG-09   rpg-animation-system   角色和怪物动画、状态机      P1
  RPG-10   rpg-quest-system       任务、对话、剧情触发        P1
  RPG-11   rpg-inventory-system   背包、装备和物品            P1
  RPG-12   rpg-game-balance       数值平衡、成长曲线          P1
  RPG-13   rpg-visual-qa          游戏画面视觉验收            P0
  RPG-14   rpg-regression-test    自动化回归测试              P0

## 4.3 引擎适配 Skill

通用 RPG 规范不得写死某个引擎的 API。具体实现通过引擎适配 Skill 完成。

V1 默认适配： - Phaser 3； - TypeScript； - 浏览器运行； - Playwright
E2E 测试。

如果后续选用 Three.js、Unity 或 Godot，应新增对应适配层，不应把所有引擎
API 混入通用 Skill。

------------------------------------------------------------------------

# 5. RPG 专项 Skill 详细要求

每个自研 Skill 都必须使用第 8
章定义的统一模板。以下定义其最低职责和验收范围。

## 5.1 rpg-game-design

目标：生成完整、一致、可实现、可测试的 RPG 设计。

必须覆盖： - 核心玩法和核心循环； - 角色成长； - 装备、技能和物品； -
战斗规则； - 任务和剧情系统； - 游戏经济和奖励； - 难度曲线； -
系统依赖关系。

交付物至少包括： - `GDD.md` - `core-gameplay.md` -
`character-progression.md` - `combat-system.md` - `item-system.md` -
`quest-system.md` - `game-economy.md`

验收： - 核心玩法有明确规则； - 属性、装备和技能有定义； -
任务有触发、完成和奖励条件； - 核心系统间不存在未定义的数据依赖； -
重要数值有公式、配置或设计依据。

## 5.2 isometric-map-design

目标：从场景需求生成可进入引擎的结构化地图，而不是只生成一张地图图片。

### 坐标规范

必须区分： - 地图网格坐标； - 世界坐标； - 屏幕坐标； - 地形高度； -
渲染深度； - 遮挡区域。

菱形等距网格的基础转换可采用：

`screenX = (gridX - gridY) * tileWidth / 2`

`screenY = (gridX + gridY) * tileHeight / 2`

实际实现必须统一封装，并考虑地图原点、相机偏移、缩放和地形高度。禁止不同模块重复实现坐标转换。

### 地图层级

-   Ground：地面；
-   Terrain：地形；
-   Road：道路、桥梁、台阶；
-   Building：建筑；
-   Decoration：树木和装饰；
-   Collision：碰撞；
-   Occlusion：遮挡；
-   Interactive：NPC、宝箱、机关；
-   Spawn：角色和怪物出生点；
-   Exit：场景出口。

### 地图生产流程

1.  场景概念设计；
2.  区域布局和网格规划；
3.  地形、道路、建筑和交互点定义；
4.  模块素材清单生成；
5.  素材生产或检索；
6.  地图结构化数据生成；
7.  引擎组装和渲染；
8.  碰撞、寻路和出口校验；
9.  截图和视觉验收；
10.  修复并重新验证。

### 地图数据最低结构

``` json
{
  "schemaVersion": "1.0",
  "mapId": "temple_001",
  "name": "古寺外围",
  "projection": "ISOMETRIC",
  "grid": {
    "width": 40,
    "height": 30,
    "tileWidth": 128,
    "tileHeight": 64,
    "origin": "TOP_LEFT"
  },
  "layers": [
    {
      "id": "ground",
      "type": "TILE",
      "visible": true,
      "data": []
    },
    {
      "id": "building",
      "type": "OBJECT",
      "visible": true,
      "objects": []
    },
    {
      "id": "collision",
      "type": "COLLISION",
      "data": []
    }
  ],
  "objects": [],
  "exits": [],
  "spawnPoints": [],
  "assetManifest": "assets.json"
}
```

此结构为最低示例。正式 Schema
必须定义字段类型、必填项、默认值、坐标约定、碰撞形状、资源引用和版本兼容策略。

### 强制约束

-   整体地图图片只作为视觉参考，不得直接视为可玩的地图。
-   地图必须有结构化数据。
-   视觉层、碰撞层、寻路层和交互层必须可独立编辑。
-   所有资源引用必须可校验。
-   场景出口必须有明确目标。
-   地图边界、碰撞和寻路数据必须一致。

验收： - 坐标转换测试通过； - 地图数据 Schema 校验通过； -
资源引用完整； - 道路和目标点连通性符合设计； - 角色可到达指定目标； -
不可通行区域有效； - 角色、建筑和装饰的遮挡顺序正确； -
生成运行截图和地图校验报告。

## 5.3 rpg-asset-pipeline

目标：建立统一 AI 游戏资产生产流水线。

### Art Bible

每个具体游戏项目必须有自己的 Art Bible，至少定义： - Overall Style； -
World Environment； - Character Style； - Building Style； - Terrain
Style； - Prop Style； - Lighting； - Material； - Color Palette； -
Camera & Perspective； - Animation Standard。

### 资产类别

Character、Monster、Building、Terrain、Prop、Weapon、Effect、UI、Animation、Audio。

### 资产生产流程

1.  读取 Art Bible；
2.  读取资产需求；
3.  生成概念参考；
4.  生成 Sprite 或 3D 模型；
5.  检查比例、视角、背景和风格；
6.  对 3D 资产检查模型、材质、贴图、骨骼和动画；
7.  标准化格式、命名和目录；
8.  生成 Asset Manifest；
9.  执行资源校验；
10.  登记版本和来源。

### Asset Manifest 示例

``` json
{
  "schemaVersion": "1.0",
  "assetId": "building_temple_001",
  "type": "BUILDING",
  "version": "1.0.0",
  "source": {
    "generator": "AI",
    "promptFile": "prompts/temple.txt",
    "references": []
  },
  "files": {
    "model": null,
    "textures": [],
    "preview": "preview.png"
  },
  "metadata": {
    "style": "CHINESE_FANTASY",
    "scale": 1.0,
    "pivot": "BOTTOM_CENTER",
    "format": "GLB"
  },
  "validation": {
    "status": "PENDING"
  }
}
```

正式 Schema 需按 2D、3D、音频等资产类型扩展。所有资产必须有唯一
assetId、来源、版本和文件哈希。地图和代码不得依赖未登记的临时文件路径。

验收： - 美术风格符合 Art Bible； - 资源尺寸、比例、朝向符合规范； -
贴图和依赖完整； - 模型可正常加载； - 适用时骨骼和动画有效； -
文件命名和 Manifest 合法； - 来源与授权记录完整。

## 5.4 rpg-combat-system

必须定义： - 角色基础属性； - 攻击、防御、命中、闪避； -
暴击和伤害减免； - 技能释放条件、范围、施法时间和冷却； - Buff /
Debuff； - 受击、死亡和复活； - 怪物 AI； - 战斗状态机。

每个技能至少定义：
`skillId`、名称、目标类型、施法范围、施法时间、冷却、资源消耗、伤害公式、效果类型、动画、特效、音效和状态效果。

伤害计算必须是确定性规则或明确配置，不能由 AI
临时编造。必须有覆盖普通攻击、远程攻击、技能、暴击、闪避、死亡、冷却、异常状态和多目标攻击的测试。

## 5.5 rpg-pathfinding

必须实现或定义： - 网格寻路； - A\* 或经评估的寻路算法； -
静态和动态障碍； - 角色碰撞； - 斜向移动； - 寻路失败处理； -
建筑遮挡； - 深度排序； - 视觉可见、可移动、可交互和遮挡区域的区分。

不得简单使用图片透明区域决定碰撞。

## 5.6 rpg-visual-qa

必须检查： - 地图素材缺失； - 角色比例和锚点异常； -
角色排序和遮挡错误； - UI 溢出； - 字体异常； - 贴图拉伸； -
角色穿模； - 场景出口和出生点显示异常； - 动画播放异常； -
画面风格不一致。

流程： 1. 启动游戏； 2. 进入指定场景； 3. 执行规定操作； 4.
截取截图或录屏； 5. 检查画面和运行日志； 6. 输出带证据的缺陷； 7. 修复；

8. 重新运行和截图； 9. 生成验收报告。

无实际运行截图时，不得声称已完成视觉验收。

------------------------------------------------------------------------

# 6. 项目目录结构

建议采用以下结构：

``` text
rpg-ai-development/
├── README.md
├── RPG_AI_Development_Skill_System_SPEC.md
├── AGENTS.md
├── CLAUDE.md
│
├── docs/
│   ├── architecture/
│   │   ├── system-architecture.md
│   │   ├── technology-stack.md
│   │   └── adr/
│   ├── game-design/
│   │   ├── GDD-template.md
│   │   ├── world-design-template.md
│   │   ├── character-design-template.md
│   │   └── combat-design-template.md
│   ├── art/
│   │   ├── ART-BIBLE-template.md
│   │   ├── character-standard.md
│   │   ├── environment-standard.md
│   │   └── asset-standard.md
│   ├── map/
│   │   ├── isometric-standard.md
│   │   ├── world-map-standard.md
│   │   ├── scene-map-standard.md
│   │   └── collision-standard.md
│   └── testing/
│       ├── test-strategy.md
│       └── acceptance-standard.md
│
├── .agents/
│   └── skills/
│       ├── rpg-game-design/
│       │   ├── SKILL.md
│       │   └── references/
│       ├── isometric-map-design/
│       │   ├── SKILL.md
│       │   └── references/
│       ├── rpg-asset-pipeline/
│       │   ├── SKILL.md
│       │   └── references/
│       ├── rpg-combat-system/
│       │   └── SKILL.md
│       ├── rpg-pathfinding/
│       │   └── SKILL.md
│       ├── rpg-visual-qa/
│       │   └── SKILL.md
│       └── ...
│
├── agents/
│   ├── game-director.md
│   ├── game-designer.md
│   ├── art-director.md
│   ├── level-designer.md
│   ├── game-developer.md
│   └── qa-engineer.md
│
├── tools/
│   ├── skill-validator/
│   ├── asset-validator/
│   ├── map-validator/
│   ├── screenshot-collector/
│   └── game-test-runner/
│
├── templates/
│   ├── skill-template.md
│   ├── map-template.json
│   ├── character-template.json
│   ├── asset-manifest.json
│   └── test-case-template.md
│
├── external/
│   ├── skills-lock.json
│   ├── imported-skills.md
│   ├── compatibility-report.md
│   └── license-report.md
│
└── examples/
    ├── sample-character/
    ├── sample-map/
    └── sample-combat/
```

说明： - `.agents/skills/` 是本项目的规范化 Skill 源目录；不同 Coding
Agent
的发现路径必须通过适配说明或安装脚本处理，不能假设所有工具自动识别该路径。 -
`AGENTS.md` 放跨 Agent 通用规则。 - `CLAUDE.md`
应引用或同步必要规则，不得产生第二套冲突规范。 - 第三方 Skill
必须锁定版本，不能无记录地跟随上游更新。 -
目录可在实施时调整，但必须说明原因并更新本 SPEC 或 ADR。

------------------------------------------------------------------------

# 7. 全局 Rules

至少建立以下规则文件或在 `AGENTS.md` 中分节定义：

  规则                 内容

-------------------- ----------------------------------

  project-rules        项目总体原则、文件管理和任务纪律
  architecture-rules   模块边界、依赖方向、技术决策
  art-rules            Art Bible 和风格一致性
  asset-rules          资产命名、Manifest、版本和授权
  map-rules            坐标、图层、碰撞、寻路和出口
  combat-rules         战斗规则、数值确定性和配置
  code-rules           代码规范、类型、异常和注释
  testing-rules        测试范围、证据和回归要求

全局 Rules 对所有 Agent 生效；Skill 只在具体任务中加载专业流程。若 Skill
与全局 Rules 冲突，以项目全局 Rules 和本 SPEC
为准，并报告冲突，不得自行静默覆盖。

------------------------------------------------------------------------

# 8. Skill 标准格式

每个自研 Skill 必须有 `SKILL.md`，并遵守所选 Agent 平台的 Skill
文件格式和 frontmatter 要求。

推荐模板：

``` markdown
---
name: isometric-map-design
description: >
  负责等距视角 RPG 地图设计、结构化数据生成、
  模块拼装、碰撞、寻路和地图质量检查。
---

# Skill: Isometric Map Design

## 1. Purpose
说明 Skill 的目标和职责边界。

## 2. When to Use
说明哪些任务需要调用。

## 3. When Not to Use
说明不适用的任务。

## 4. Required Context
列出必须读取的规范和项目文件。

## 5. Input
定义输入字段、类型和必填要求。

## 6. Workflow
定义可执行的工作步骤。

## 7. Output
定义输出文件、目录和数据格式。

## 8. Constraints
列出技术、设计和安全约束。

## 9. Dependencies
列出依赖的 Skill、工具和环境。

## 10. Validation
定义可执行的验证方式。

## 11. Acceptance Criteria
定义通过条件。

## 12. Failure Handling
定义失败处理和人工介入条件。

## 13. Examples
提供输入、输出和执行示例。
```

不合格 Skill： - 只有角色描述，没有执行流程； -
只有知识介绍，没有输入输出； - 没有验证和验收标准； -
引用不存在的文件； - 假设工具已经存在但未检查； -
不能说明失败时如何处理。

------------------------------------------------------------------------

# 9. 工具与技术路线

## 9.1 默认引擎路线

V1 默认使用 **Phaser 3 + TypeScript**，原因： - 浏览器直接运行； - 适合
2D 等距地图； - 支持场景、动画、输入、相机和物理相关能力； - 便于通过
Playwright 自动化测试； - 适合小团队和个人快速迭代。

Three.js 适合需要真正 3D 模型、3D 光照、骨骼动画和自由镜头的场景。Unity
/ Godot 可作为后续引擎路线。

不得在 V1
同时实现多套完整渲染架构。若决定切换引擎，必须先完成技术评估并记录 ADR。

## 9.2 工具清单

  工具              用途                       优先级

----------------- -------------------------- --------

  Node.js CLI       启动、构建、校验和测试     P0
  Playwright        浏览器自动化               P0
  Chrome DevTools   页面调试和性能分析         P0
  图像生成工具      概念图、Sprite、场景素材   P0
  Blender           3D 模型检查、处理和转换    P1
  3D 资产生成工具   角色和建筑模型生成         P1
  FFmpeg            视频录制和素材处理         P1
  MCP               Agent 与外部工具交互       P1

工具选择必须依据当前环境可用性、许可证、成本和实际需求。不得把 MCP 当作
Skill，也不得把"有 MCP"误认为"自动具备完整游戏开发能力"。

## 9.3 建议 CLI

在游戏工程中逐步实现以下命令：

``` bash
npm run dev
npm run typecheck
npm run test
npm run validate:maps
npm run validate:assets
npm run test:e2e
npm run screenshot
npm run build
npm run verify
```

这些命令是目标接口，实施时必须真实创建对应脚本。`verify`
应串联类型检查、单元测试、地图校验、资产校验、E2E
测试和生产构建；若某项暂未实现，必须明确标记，不得用空命令伪装通过。

------------------------------------------------------------------------

# 10. Agent 工作流与任务管理

## 10.1 标准工作流

``` text
用户提出需求
    ↓
Game Director 分析需求
    ↓
任务拆解、依赖分析和 Skill 路由
    ↓
专业 Agent / Skill 设计方案
    ↓
实现或生成资产
    ↓
自动化验证
    ↓
QA 视觉和功能验收
    ↓
是否通过？
  ├─ 否：分析缺陷、修复、重新测试
  └─ 是：交付版本、报告和证据
```

不是所有任务都必须经过所有 Agent。总控应根据变更影响范围选择必要角色和
Skill。

## 10.2 任务生命周期

``` text
PENDING
  -> ANALYZING
  -> DESIGNING
  -> IMPLEMENTING
  -> TESTING
  -> REVIEWING
  -> ACCEPTED
```

失败时进入 `FIXING`，修复后重新测试。未取得测试证据不得标记 `ACCEPTED`。

## 10.3 任务模板

``` yaml
taskId: RPG-MAP-001
title: 创建古寺外围地图
type: MAP_DESIGN

requirements:
  - 创建40x30等距地图
  - 包含古寺、道路和树木
  - 包含NPC出生点
  - 支持角色寻路

skills:
  - isometric-map-design
  - rpg-asset-pipeline
  - rpg-pathfinding
  - rpg-visual-qa

inputs:
  - docs/art/ART-BIBLE.md
  - docs/map/isometric-standard.md

outputs:
  - maps/temple_001/map.json
  - maps/temple_001/preview.png
  - maps/temple_001/test-report.md

acceptance:
  - 地图JSON合法
  - 所有素材引用有效
  - 道路连通性符合设计
  - 碰撞校验通过
  - 角色可以到达指定目标点
  - 游戏截图符合视觉规范
```

------------------------------------------------------------------------

# 11. 自动化质量体系

## 11.1 五类质量检查

  检查类别   内容                     方法

---------- ------------------------ -------------------------

  代码质量   类型、异常、架构、规范   静态检查、单元测试
  游戏逻辑   战斗、任务、背包、角色   单元和集成测试
  地图质量   碰撞、寻路、遮挡、出口   地图校验和运行测试
  美术质量   风格、比例、贴图、动画   图片/模型检查和人工评审
  运行质量   FPS、加载、内存、错误    性能测试和浏览器日志

## 11.2 验收等级

-   L0：文件结构和格式检查；
-   L1：静态检查和数据校验；
-   L2：单元测试和集成测试；
-   L3：实际游戏运行和操作测试；
-   L4：视觉验收和人工审核。

核心玩法必须达到 L3；正式场景和重要美术资产必须达到 L4。

## 11.3 缺陷分级

  级别   定义                         处理要求

------ ---------------------------- ------------------

  P0     游戏无法运行、核心数据丢失   阻止交付
  P1     核心玩法无法完成             阻止交付
  P2     明显视觉或操作问题           原则上修复后交付
  P3     轻微表现问题                 可登记后续优化

## 11.4 防止虚假验收

-   没有真实运行记录，不得声称运行测试通过。
-   没有截图，不得声称视觉验收通过。
-   没有测试输出，不得声称自动化测试通过。
-   测试失败不得直接忽略。
-   修改核心代码后必须执行相关回归测试。
-   每个验收结果记录版本、时间、测试范围、结果和证据路径。
-   AI 视觉判断不能替代所有人工审美决策；关键视觉成果需要人工确认。

------------------------------------------------------------------------

# 12. 知识管理和版本控制

## 12.1 核心文档

  文档                 用途

-------------------- --------------------

  GDD.md               具体游戏设计总纲
  ART-BIBLE.md         具体游戏美术圣经
  ARCHITECTURE.md      技术架构
  MAP-STANDARD.md      地图生产规范
  ASSET-STANDARD.md    资产生产规范
  COMBAT-STANDARD.md   战斗规则
  ADR/                 关键技术和设计决策
  CHANGELOG.md         版本变化

## 12.2 变更规则

-   重要设计变更必须同步更新文档。
-   影响多个系统的变更必须分析依赖和回归范围。
-   不得只改代码而不更新对应规范。
-   第三方 Skill 更新必须经过差异检查和回归验证。
-   Skill 版本、外部 Commit 和许可证信息必须可追溯。

## 12.3 第三方依赖锁定

建议建立：

``` text
external/
├── skills-lock.json
├── imported-skills.md
├── compatibility-report.md
└── license-report.md
```

`skills-lock.json` 示例：

``` json
{
  "skills": [
    {
      "name": "awesome-gamedev-agent-skills",
      "repository": "https://github.com/gamedev-skills/awesome-gamedev-agent-skills",
      "commit": "ACTUAL_COMMIT_SHA",
      "importedSkills": ["game-feel"],
      "status": "VERIFIED"
    }
  ]
}
```

正式文件必须填入实施时查到的真实
Commit，不得把示例占位值提交为已验证版本。

------------------------------------------------------------------------

# 13. 分阶段实施计划

## Phase 1：基础框架

任务： 1. 创建项目目录； 2. 建立 `AGENTS.md` 和 `CLAUDE.md`； 3.
建立六个 Agent 角色定义； 4. 建立 Skill 模板； 5. 建立第三方 Skill
候选清单； 6. 检查并锁定第一批第三方 Skill； 7. 建立 Skill Validator；

8. 建立 Skill 路由规则； 9. 建立依赖、许可证和兼容性报告。

验收： - 目录结构完整； - Agent 职责无明显冲突； - Skill 可被目标 Coding
Agent 发现； - Skill Validator 能识别格式错误和缺失引用； -
第三方依赖有真实版本记录； - 不存在未经验证却标记为已集成的 Skill。

## Phase 2：RPG 专项能力

优先实现 P0： 1. rpg-game-design； 2. isometric-map-design； 3.
rpg-asset-pipeline； 4. rpg-combat-system； 5. rpg-pathfinding； 6.
rpg-visual-qa； 7. rpg-regression-test。

验收： - 能生成 RPG 设计文档； - 能生成结构化等距地图数据； -
能生成资产清单； - 能定义基础战斗规则； - 能检查地图碰撞和寻路； - 每个
Skill 有测试用例和验收报告。

## Phase 3：工具自动化

任务： 1. 接入图像生成能力； 2. 按需要接入 Blender； 3.
接入游戏引擎运行命令； 4. 接入 Playwright； 5. 实现自动截图； 6.
实现资源校验； 7. 实现地图校验； 8. 实现自动测试报告。

验收：AI
能根据"创建一个古寺场景"的任务，产出设计文档、资产清单、地图数据、场景代码、运行截图、测试报告和缺陷清单。没有可用工具的环节必须标记为未完成，不得模拟结果。

## Phase 4：端到端 Demo

使用本体系完成一个小型可玩 RPG Demo： - 一张约 40×30 网格的等距地图； -
一栋寺庙、道路、树木和装饰； - 一个可控制角色； - 一个 NPC； -
一个怪物； - 基础攻击动作； - 碰撞和寻路； - 一个简单 UI 或背包入口； -
自动运行、截图和测试报告。

验收： - 游戏可启动； - 角色可移动； - 碰撞有效； - 可与 NPC 交互； -
可触发基础战斗； - 地图出口和目标点有效； - 关键流程通过 E2E； -
有实际运行截图和缺陷报告； - 没有 P0/P1 未解决缺陷。

------------------------------------------------------------------------

# 14. AI Coding Agent 正式执行指令

**本章是原 `RPG AI Development Skill System — Implementation Task`
的整合版本。它不是第二份文档，而是本 SPEC 的执行章节。**

将本文档放在项目根目录后，把以下内容作为 AI Coding Agent 的启动任务。

## 14.1 任务目标

请严格按照本 SPEC 建设一个独立、可复用的 AI 游戏研发 Skill 工程。

建设的是 AI 游戏研发能力体系，而不是具体 RPG 游戏本身。

## 14.2 开始执行前

1.  完整阅读本 SPEC。
2.  检查当前仓库和运行环境。
3.  确认目标 Coding Agent 及其 Skill 发现机制。
4.  确认可用工具、CLI、MCP 和外部服务。
5.  将 SPEC 拆分成可执行任务。
6.  输出项目目录结构和实施计划。
7.  列出不确定项、外部依赖和风险。

若存在影响整体架构的关键问题，先提出并记录，不得擅自作出不可逆决定。非关键细节可采用合理默认值并记录。

## 14.3 执行顺序

必须按以下顺序推进：

1.  建立项目目录和基础文档；
2.  建立 Agent 角色和全局 Rules；
3.  建立 Skill 标准模板；
4.  建立 Skill 依赖和路由设计；
5.  调研并验证第三方 Skill；
6.  实现 Skill Validator；
7.  实现第一批 P0 RPG 专项 Skill；
8.  为每个 Skill 编写测试用例；
9.  接入必要工具；
10.  完成端到端 Demo 验证。

不得一次性生成全部 Skill
后就宣称项目完成。每个阶段都必须先验证再进入下一阶段。

## 14.4 第三方 Skill 集成要求

每个第三方 Skill 必须实际检查： - 仓库和目录是否存在； - Skill
文件及引用是否完整； - 目标 Agent 是否兼容； -
依赖和运行条件是否满足； - 许可证是否允许预期用途； - 与已有 Skill
是否重复； - 是否有安全风险。

记录真实仓库地址、Commit
SHA、引入日期、改动内容、许可证和验证结果。未经验证的项目只能标记为
`CANDIDATE`，不得标记为 `VERIFIED`。

## 14.5 自研 Skill 质量要求

所有自研 Skill 必须包含： - Purpose； - When to Use； - When Not to
Use； - Required Context； - Input； - Workflow； - Output； -
Constraints； - Dependencies； - Validation； - Acceptance Criteria； -
Failure Handling； - Examples。

每个 Skill 必须有至少一个正向测试用例；关键 Skill
还必须有负向或边界测试用例。

## 14.6 工程质量要求

-   不允许伪造工具执行和测试结果；
-   不允许把示例数据当作正式数据；
-   不允许遗漏错误处理；
-   不允许覆盖已有重要文件；
-   不允许未经授权执行付费外部操作；
-   不允许未经评估更换技术路线；
-   重要架构决策必须记录 ADR；
-   所有脚本必须真实可执行；
-   不确定的外部能力必须标记为待验证。

## 14.7 每阶段交付报告

每个阶段结束时输出： 1. 已完成内容； 2. 新增和修改文件清单； 3.
引入的第三方 Skill 及版本； 4. 自研 Skill 清单； 5. 测试命令和实际结果；

6. 测试证据路径； 7. 未完成内容； 8. 已知问题和风险； 9. 下一阶段计划。

## 14.8 最终交付标准

最终交付必须包括： - 完整项目目录； - Agent 定义和全局 Rules； - 第三方
Skill 锁定清单； - P0 RPG 专项 Skill； - Skill Validator； - Skill
测试用例； - 工具适配说明； - 端到端 Demo 验证结果； -
实际截图和测试报告； - 使用说明和后续扩展建议。

**只有实际交付物和测试证据满足本 SPEC，才能宣布对应阶段完成。**

------------------------------------------------------------------------

# 15. 最终验收清单

  编号   验收项目         通过条件

------ ---------------- --------------------------------

  A01    Skill 任务路由   能根据任务选择正确 Skill
  A02    RPG 设计         能生成结构完整的 RPG 设计文档
  A03    等距地图         能生成合法的结构化地图数据
  A04    资产生产         能生成统一规范的资产清单和资源
  A05    战斗系统         有明确规则、实现和测试
  A06    移动寻路         角色移动、碰撞和目标寻路有效
  A07    浏览器运行       能真实启动并操作游戏
  A08    视觉验收         有实际截图和缺陷报告
  A09    自动化回归       修复后能重新运行相关测试
  A10    Demo             能交付可玩的 RPG Demo

验收状态必须使用
`NOT_STARTED`、`IN_PROGRESS`、`BLOCKED`、`PASSED`、`FAILED`
等明确状态，并附证据。不得只用主观描述判定通过。

------------------------------------------------------------------------

# 16. 重要实施建议

1.  **先建体系，再做 Demo，但不要把体系无限做大。** Phase 1
    只建立必要骨架，Phase 2 优先做地图、资产、战斗和 QA。
2.  **先选定一个引擎。** 当前建议 Phaser 3 + TypeScript。不要在 V1
    同时实现多套引擎。
3.  **先打通一条真实流水线。**
    从场景描述到地图数据、资源、运行截图和测试报告，端到端验证比堆积
    Skill 数量更重要。
4.  **Art Bible 和地图 Schema 是核心资产。** 它们决定 AI
    生产的资源能否统一、地图能否真正进入游戏。
5.  **Skill 必须经过真实任务测试。** 文件写得完整不代表 Skill 有效。
6.  **第三方 Skill 只作为能力补充。** 本项目自己的 SPEC、Rules
    和数据规范才是最终依据。

------------------------------------------------------------------------

## 文档结束

**项目根目录建议文件名：**

`RPG_AI_Development_Skill_System_SPEC.md`

**推荐启动方式：**

让 AI Coding Agent 先阅读本文件，再执行第 14
章的正式执行指令。不要把本文档拆成两份重复维护。