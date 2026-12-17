# Sanctuary 3D World POC

# AI Coding Implementation SPEC

**文档版本：** V1.0
**项目阶段：** Technical POC（技术可行性验证）
**项目代号：** Sanctuary
**开发模式：** One Developer + AI Coding
**目标周期：** 2 周
**目标预算：** USD 50～200（不含个人开发时间）
**目标平台：** PC 浏览器、移动端浏览器
**文档用途：** 直接指导 AI Coding 完成项目初始化、3D 场景开发、角色交互、多人同步、性能验证和测试。



链接：

blender（建筑、人物、模型、动画）：https://www.blender.org/?utm_source=chatgpt.com

substance3D（材质和贴图）: https://www.adobe.com/products/substance3d.html?utm_source=chatgpt.com

mixamo（人物骨骼动画和动作素材）：https://www.mixamo.com/?utm_source=chatgpt.com

meshy（AI 辅助生成 3D 模型）：https://www.meshy.ai/?utm_source=chatgpt.com

gITF（3D 模型交付格式）：https://www.khronos.org/gltf/?utm_source=chatgpt.com







# 1. 项目背景与目标

## 1.1 项目背景

Sanctuary 是一个 Browser-first 的多人在线 3D 虚拟禅意空间。

用户无需下载客户端，通过浏览器即可进入一个具有东方禅意氛围的 3D 寺庙庭院。

用户可以：

- 在 3D 寺庙中自由行走。
- 观察寺庙建筑、庭院、佛像和自然环境。
- 控制自己的虚拟角色。
- 与其他用户共同出现在同一个空间。
- 进行合十、静坐等动作。
- 听到环境音乐和自然声音。

产品体验参考 Sansa AI Virtual Temple，但本项目不以简单复刻为目标。

Sanctuary 的长期目标是打造一个视觉表现更好、交互体验更自然、支持多人共处并具备 AI 能力的 Web 3D 世界。

## 1.2 当前阶段目标

当前只开发 Sanctuary 3D World POC。

POC 的核心任务不是实现完整产品，而是验证以下技术问题：

1. AI 能否生成足够可用的 3D 场景资产。
2. Babylon.js 能否在浏览器中呈现具有较好视觉品质的寺庙场景。
3. 角色能否自然行走、转向和播放动作。
4. 两个浏览器客户端能否实时看到彼此。
5. PC 和中端手机能否保持可接受的运行性能。
6. 一个人加 AI Coding 能否完成整个基础开发闭环。

## 1.3 POC 最终交付物

最终必须交付一个可以实际运行的 Web 应用：

用户打开浏览器后：

1. 进入 Sanctuary。
2. 看到一个完整的 3D 寺庙庭院。
3. 可以控制小和尚角色行走。
4. 可以执行合十、静坐动作。
5. 可以通过鼠标或触摸操作摄像机。
6. 可以输入昵称进入多人房间。
7. 第二个浏览器打开同一房间，可以看到第一个用户。
8. 两个用户可以实时看到彼此的位置和动作。
9. 场景具备基本光影、环境音效和氛围。
10. PC 和移动端均可以完成基本体验。

**POC 通过标准：上述功能必须在真实浏览器中运行，不能只通过单元测试、截图或者代码审查证明完成。**

# 2. 项目范围

## 2.1 P0：本次必须实现

| 模块     | 功能                       | 优先级 |
| -------- | -------------------------- | ------ |
| Web 应用 | 页面初始化和加载状态       | P0     |
| 3D 引擎  | Babylon.js 场景初始化      | P0     |
| 3D 场景  | 寺庙庭院、主殿、地面、植物 | P0     |
| 3D 资产  | AI 生成资产导入            | P0     |
| 角色     | 小和尚 Avatar              | P0     |
| 角色控制 | 行走、停止、转向           | P0     |
| 角色动画 | Idle、Walk、Pray、Meditate | P0     |
| 相机     | 鼠标、键盘和触摸控制       | P0     |
| 多人     | 创建/加入房间              | P0     |
| 多人     | 角色位置同步               | P0     |
| 多人     | 角色动作同步               | P0     |
| 多人     | 进入、离开事件             | P0     |
| 音频     | 基础环境音                 | P0     |
| 兼容性   | PC 浏览器                  | P0     |
| 兼容性   | 移动端浏览器               | P0     |
| 测试     | 自动化测试和手工验收       | P0     |

## 2.2 P1：有余力再实现

- 场景光照细节优化。
- 简单的环境粒子效果。
- 角色昵称显示。
- 角色头顶名称标签。
- 基础断线重连。
- 场景加载进度展示。
- 音量控制。

## 2.3 本次明确不实现

以下内容不允许 AI Coding 擅自扩展：

- 用户注册和登录。
- 完整用户中心。
- 数据库持久化。
- AI 禅语。
- AI 祝福。
- AI 祈愿。
- 佛珠计数。
- 木鱼交互。
- 复杂佛教仪式。
- 语音聊天。
- 好友系统。
- 私聊。
- NFT。
- Web3 钱包。
- 数字资产。
- 经济系统。
- 角色商城。
- 多个寺庙场景。
- 完整后台管理系统。

这些功能属于后续产品版本。

POC 期间优先保证场景质量、角色体验和多人同步。

# 3. 技术选型

## 3.1 固定技术栈

| 技术           | 选型              | 用途               |
| -------------- | ----------------- | ------------------ |
| 前端框架       | React             | 页面和 UI          |
| 开发语言       | TypeScript        | 前后端统一语言     |
| 构建工具       | Vite              | 前端构建           |
| 3D 引擎        | Babylon.js        | 3D 世界            |
| 3D 模型格式    | GLB/glTF          | 模型和动画         |
| 实时通信       | Colyseus          | 多人房间和状态同步 |
| 服务端运行环境 | Node.js           | 实时服务           |
| 包管理         | pnpm              | 依赖管理           |
| 单元测试       | Vitest            | 业务和工具测试     |
| 浏览器测试     | Playwright        | E2E 测试           |
| 代码质量       | ESLint + Prettier | 代码规范           |
| 容器化         | Docker            | 本地及后续部署     |

## 3.2 技术约束

以下技术决策为项目约束：

1. 3D 引擎必须使用 Babylon.js。
2. 不允许改成 Three.js。
3. 不允许使用 Unity WebGL 替代。
4. 不允许使用 Unreal Engine 替代。
5. 不允许使用 Java/Spring Boot 开发 POC 后端。
6. 多人实时服务必须使用 Colyseus。
7. 前后端统一使用 TypeScript。
8. 3D 模型统一采用 GLB/glTF。
9. 必须支持 WebGL 2。
10. 可以优先使用 WebGPU，但 WebGPU 不可用时必须自动降级到 WebGL 2。

如果某个技术组件无法满足要求，AI 必须先说明问题、提供证据和替代方案，不得直接修改技术栈。

## 3.3 版本管理

AI Coding 在初始化项目时必须：

- 选择当前稳定且互相兼容的依赖版本。
- 优先使用官方稳定版本，不使用实验性版本作为核心依赖。
- 在 package.json 中锁定版本范围。
- 提交 pnpm-lock.yaml。
- 记录 Node.js 版本要求。
- 记录 Babylon.js、Colyseus、React 的实际版本。
- 不允许每次构建时自动升级依赖。

需要优先参考：

- Babylon.js：https://doc.babylonjs.com/
- Colyseus：https://docs.colyseus.io/
- React：https://react.dev/
- Vite：https://vite.dev/
- Playwright：https://playwright.dev/
- TypeScript：https://www.typescriptlang.org/

# 4. 系统架构

## 4.1 整体架构

```
                  Browser
                     |
          React + TypeScript + Vite
                     |
             Sanctuary Web App
                     |
          +----------+-----------+
          |                      |
       React UI              Babylon.js
          |                      |
          |                 3D Scene
          |                 Avatar
          |                 Animation
          |                 Camera
          |                 Audio
          |                      |
          +----------+-----------+
                     |
                  WebSocket
                     |
               Colyseus Server
                     |
                Room Manager
                     |
             Player State Sync
                     |
              Other Players
```

POC 暂时不需要 NestJS 业务 API，也不需要 PostgreSQL 和 Redis。

当前所有玩家信息仅保存在实时房间内存中。

用户离开房间后，其状态可以被清理。

后续版本再引入：

- NestJS：用户、祈愿、AI 等业务 API。
- PostgreSQL：业务数据持久化。
- Redis：跨节点状态、缓存和协调。
- CDN/Object Storage：3D 资产、纹理、音频分发。

## 4.2 Monorepo 结构

使用 pnpm workspace。

建议目录：

```
sanctuary/
├── apps/
│   ├── web/
│   │   ├── src/
│   │   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── pages/
│   │   │   ├── features/
│   │   │   ├── game/
│   │   │   │   ├── engine/
│   │   │   │   ├── scene/
│   │   │   │   ├── camera/
│   │   │   │   ├── character/
│   │   │   │   ├── controls/
│   │   │   │   ├── animation/
│   │   │   │   ├── audio/
│   │   │   │   ├── multiplayer/
│   │   │   │   └── assets/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   ├── styles/
│   │   │   └── main.tsx
│   │   └── package.json
│   │
│   └── realtime/
│       ├── src/
│       │   ├── rooms/
│       │   ├── schemas/
│       │   ├── handlers/
│       │   ├── config/
│       │   └── index.ts
│       └── package.json
│
├── packages/
│   ├── shared/
│   │   ├── src/
│   │   │   ├── types/
│   │   │   ├── constants/
│   │   │   └── protocols/
│   │   └── package.json
│   │
│   └── asset-manifest/
│       ├── src/
│       └── package.json
│
├── assets/
│   ├── environment/
│   ├── characters/
│   ├── props/
│   ├── textures/
│   └── audio/
│
├── scripts/
│   ├── validate-assets/
│   └── generate-manifest/
│
├── docs/
│   ├── PRD.md
│   ├── TECH_SPEC.md
│   ├── ASSET_GUIDE.md
│   ├── POC_ACCEPTANCE.md
│   └── DEVELOPMENT_LOG.md
│
├── docker/
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── .env.example
├── .gitignore
└── README.md
```

AI 可以在不改变整体架构的前提下调整局部目录，但不得把所有逻辑放在一个文件中。

# 5. 3D 场景设计

## 5.1 场景目标

POC 只需要一个寺庙庭院。

场景名称：

```
Zen Temple Courtyard
```

整体视觉方向：

- 东方禅意。
- 半写实 3D。
- 柔和电影级光影。
- 自然环境。
- 有空间纵深。
- 不使用廉价低多边形风格。
- 不使用过度卡通化的建筑。
- 避免材质风格不统一。

## 5.2 场景组成

场景至少包括：

| 组件     | 数量    | 说明           |
| -------- | ------- | -------------- |
| 主殿     | 1       | 场景核心建筑   |
| 石板路   | 1 组    | 连接入口和主殿 |
| 池塘     | 1       | 提供空间层次   |
| 松树     | 2～4    | 环境装饰       |
| 竹子     | 2～4 组 | 环境装饰       |
| 佛像     | 1       | 静态展示       |
| 香炉     | 1       | 场景装饰       |
| 石灯     | 2～4    | 场景装饰       |
| 围墙     | 1 组    | 限制活动范围   |
| 庭院地面 | 1 组    | 行走区域       |

以上数量是初始目标，可以根据 AI 生成资产质量调整，但必须保证场景完整。

## 5.3 场景布局

建议采用以下布局：

```
+----------------------------------+
|                                  |
|       Pine Tree     Bamboo       |
|                                  |
|             Main Hall            |
|          +-------------+         |
|          | Buddha      |         |
|          +-------------+         |
|                                  |
|    Stone Path                    |
|                                  |
|              Courtyard           |
|                                  |
|   Pond                 Lantern   |
|                                  |
|        Player Spawn Area         |
|                                  |
+----------------------------------+
```

场景需要：

- 明确的出生点。
- 明确的可行走区域。
- 明确的建筑碰撞区域。
- 明确的摄像机活动范围。

## 5.4 视觉效果

POC 至少实现：

1. 环境光。
2. 方向光。
3. 基础阴影。
4. PBR 材质。
5. 天空背景。
6. 远近景层次。
7. 适当的雾效。
8. 池塘基础水面效果。

如果真实实时水面影响性能，可以先使用简单 Shader 或静态水面，不要求复杂水体模拟。

不要求第一版实现天气系统、季节变化和昼夜循环。

## 5.5 场景性能要求

- 使用静态网格合批或适当的实例化。
- 重复植物和装饰尽可能使用实例化。
- 合理使用阴影，避免所有物件都产生实时阴影。
- 使用 LOD 或简化模型。
- 控制透明材质数量。
- 避免高面数模型直接进入正式场景。
- 避免加载大量 4K 纹理。
- 不允许每帧重复创建大量临时对象。

# 6. AI 生成 3D 资产规范

## 6.1 生成工具

优先测试：

- Meshy：https://www.meshy.ai/
- Tripo：https://www.tripo3d.ai/
- Blender：https://www.blender.org/

Meshy 和 Tripo 作为 3D 资产生成工具。

Blender 用于资产检查、简单修复、调整比例、处理材质和导出。

POC 不要求 AI 完全自动完成所有资产处理，但必须形成可重复的生成和验收流程。

## 6.2 生成原则

不要一次性生成完整寺庙。

应该拆分生成：

- 建筑模块。
- 佛像。
- 香炉。
- 石灯。
- 树木。
- 竹子。
- 地面装饰。
- Avatar。

所有资产必须遵循统一视觉风格。

## 6.3 美术风格参考

AI 生成模型时统一使用以下描述：

```
Oriental Zen Buddhist Temple,
semi-realistic 3D game asset,
cinematic environmental art,
traditional Chinese architecture,
natural wood materials,
subtle weathering,
soft natural lighting,
high quality PBR textures,
realistic proportions,
clean geometry,
game-ready asset,
no background,
no text,
no watermark.
```

针对不同资产追加具体描述。

例如：

```
A traditional Chinese Buddhist temple wooden lantern,
semi-realistic 3D game asset,
oriental zen aesthetic,
weathered natural wood,
clean geometry,
PBR material,
isolated object,
game-ready GLB model.
```

## 6.4 资产格式

统一采用 GLB。

资产目录：

```
assets/
├── environment/
│   ├── temple_main_hall.glb
│   ├── temple_wall.glb
│   ├── stone_path.glb
│   └── pond.glb
│
├── characters/
│   └── little_monk.glb
│
├── props/
│   ├── buddha_statue.glb
│   ├── incense_burner.glb
│   ├── stone_lantern.glb
│   └── wooden_fish.glb
│
├── nature/
│   ├── pine_tree.glb
│   ├── bamboo.glb
│   └── lotus.glb
│
└── audio/
    ├── wind.mp3
    ├── birds.mp3
    └── temple_ambient.mp3
```

## 6.5 资产预算

以下是建议初始预算，具体可以根据视觉效果和设备性能调整。

| 类型     | 建议三角面数 |
| -------- | ------------ |
| Avatar   | 10K～25K     |
| 佛像     | 10K～40K     |
| 主殿     | 20K～60K     |
| 香炉     | 1K～8K       |
| 石灯     | 1K～8K       |
| 普通装饰 | 500～5K      |

必须记录每个资产：

- 文件大小。
- 三角面数。
- 纹理分辨率。
- 材质数量。
- 是否有动画。
- 是否有碰撞体。
- 是否通过浏览器加载测试。

## 6.6 资产验收

每个模型必须经过以下检查：

1. GLB 文件可以正常解析。
2. 模型尺寸合理。
3. 模型方向正确。
4. 材质和纹理正常。
5. 不存在明显破面。
6. 不存在异常透明。
7. 不存在明显的贴图错位。
8. 不存在明显的模型比例错误。
9. 模型可以在 Babylon.js 中正常显示。
10. 模型加载不会导致严重性能问题。

如果 AI 生成的资产无法满足要求：

- 可以重新生成。
- 可以使用 Blender 进行简单修复。
- 可以使用简化版本。
- 可以使用占位模型暂时替代。

禁止因为某个模型质量不好而阻塞整个 POC。

## 6.7 AI 资产生产记录

每个正式资产需要保留：

```
asset-name/
├── source-reference.png
├── generation-prompt.md
├── original-model.glb
├── optimized-model.glb
└── asset-info.json
```

asset-info.json 示例：

```
{
  "name": "stone_lantern",
  "type": "prop",
  "format": "glb",
  "sourceTool": "Meshy",
  "triangleCount": 5000,
  "textureResolution": "1024",
  "hasAnimation": false,
  "hasCollision": true,
  "optimized": true,
  "status": "approved"
}
```

这些字段需要根据实际生成结果填写，不允许伪造。

# 7. Avatar 角色系统

## 7.1 角色目标

POC 只需要一个基础角色：

```
Little Monk
```

角色视觉要求：

- 东方小和尚形象。
- 半写实、略带卡通感。
- 身体比例自然。
- 服饰符合禅意。
- 能够在庭院中自然移动。
- 不能使用明显廉价的低多边形风格。

## 7.2 模型要求

角色模型需要：

- 骨骼。
- 蒙皮。
- 合理的关节结构。
- 正确的坐标方向。
- 可播放多个动作。

如果 AI 工具无法生成合适的骨骼模型，可以：

1. 先生成静态角色。
2. 使用 Blender 或其他工具处理绑定。
3. 使用 Mixamo 等工具辅助生成基础动作。
4. 导出 GLB。
5. 在 Babylon.js 中验证动画。

Mixamo：https://www.mixamo.com/

## 7.3 必须具备的动作

| 动作 | Animation Name | 用途     |
| ---- | -------------- | -------- |
| 站立 | Idle           | 默认状态 |
| 行走 | Walk           | 移动状态 |
| 合十 | Pray           | 用户交互 |
| 静坐 | Meditate       | 用户交互 |

如果角色模型暂时无法生成全部动作，必须使用统一占位角色和动画验证控制系统，不允许直接删除动画模块。

## 7.4 动画切换

角色状态：

```
type CharacterAction =
  | 'idle'
  | 'walk'
  | 'pray'
  | 'meditate';
```

状态规则：

- 默认状态为 idle。
- 有移动输入时进入 walk。
- 停止移动后进入 idle。
- 用户触发合十时进入 pray。
- 用户触发静坐时进入 meditate。
- Pray 和 Meditate 期间不允许继续移动。
- 用户退出特殊动作后恢复 idle。

动作切换必须避免明显的瞬间跳变。

优先使用动画 Cross Fade 或 Babylon.js AnimationGroup 的权重过渡机制。

## 7.5 角色移动

移动要求：

- 使用键盘 WASD。
- 支持方向键。
- 支持手机虚拟摇杆。
- 支持点击地面移动作为可选增强功能。
- 角色朝向移动方向。
- 具有合理移动速度。
- 建筑和墙体不能穿透。

初始移动速度：

```
const PLAYER_MOVE_SPEED = 3.0;
```

实际数值需要根据场景比例调整。

# 8. 摄像机和输入系统

## 8.1 PC 操作

| 操作     | 行为                           |
| -------- | ------------------------------ |
| W        | 向前移动                       |
| S        | 向后移动                       |
| A        | 向左移动                       |
| D        | 向右移动                       |
| 方向键   | 移动                           |
| 鼠标拖动 | 旋转观察                       |
| 鼠标滚轮 | 拉近或拉远                     |
| ESC      | 退出当前特殊动作或关闭交互面板 |

## 8.2 移动端操作

- 左侧虚拟摇杆控制角色移动。
- 右侧拖动区域控制相机旋转。
- 双指缩放控制相机距离。
- 屏幕按钮触发合十和静坐。

移动端必须考虑：

- 触控区域不能过小。
- UI 不遮挡主要游戏视野。
- 不允许页面滚动抢占游戏触摸事件。
- 不允许双击浏览器导致缩放影响操作。
- 适配不同屏幕比例。

## 8.3 摄像机

建议采用 Babylon.js ArcRotateCamera 或适合第三人称角色控制的自定义相机方案。

要求：

- 角色始终处于可见区域。
- 可以旋转观察。
- 可以调整观察距离。
- 相机不能穿透明显的场景障碍。
- 相机距离有最小和最大限制。
- 相机不能无限向下旋转。
- 相机跟随角色移动。

默认参数应在配置文件中集中管理，不要散落在多个组件中。

# 9. 多人实时系统

## 9.1 目标

通过 Colyseus 实现多人共享空间。

POC 至少支持：

- 两个浏览器同时进入。
- 两个客户端进入同一个房间。
- 看到对方的 Avatar。
- 看到对方移动。
- 看到对方的特殊动作。
- 看到玩家加入和离开。

## 9.2 房间设计

房间名称：

```
sanctuary_courtyard
```

初始配置：

```
const ROOM_CONFIG = {
  roomName: 'sanctuary_courtyard',
  maxClients: 10
};
```

POC 先使用单房间验证。

房间容量暂定 10 人，不代表已经具备 10 人并发生产能力。

## 9.3 玩家数据结构

```
interface PlayerState {
  sessionId: string;
  playerId: string;
  nickname: string;

  position: {
    x: number;
    y: number;
    z: number;
  };

  rotationY: number;

  action: CharacterAction;

  connectedAt: number;
}
```

注意：

- sessionId 由 Colyseus 管理。
- playerId 在 POC 中可以使用临时随机 ID。
- nickname 由客户端输入。
- 不能将客户端传来的 position 不经校验直接用于服务端状态更新。

## 9.4 通信协议

客户端向服务端发送：

### player

```
{
  "position": {
    "x": 1,
    "y": 0,
    "z": 2
  },
  "rotationY": 1.57
}
```

### player

```
{
  "action": "pray"
}
```

### player

```
{
  "nickname": "Little Monk"
}
```

服务端向客户端广播：

### player

包含新玩家基础信息。

### player

包含离开玩家的 sessionId。

### player

包含玩家 sessionId 和动作状态。

### player

包含房间玩家状态快照或由 Colyseus Schema 同步的状态变化。

实际实现时优先使用 Colyseus Schema State Synchronization，不要为了方便把所有数据都设计成自定义 JSON 广播。

## 9.5 同步策略

不能每次浏览器渲染帧都向服务器发送位置。

建议：

- 本地角色使用本地预测移动。
- 服务器维护权威位置状态。
- 客户端按固定频率上报位置。
- 初始同步频率建议 10～15 次/秒。
- 远端角色使用插值显示。
- 服务端对坐标、速度和动作进行基础校验。
- 网络异常时不能让整个 3D 场景崩溃。

远端玩家的位置插值可以采用：

```
renderPosition = lerp(
  previousPosition,
  targetPosition,
  interpolationFactor
);
```

需要避免：

- 角色瞬移。
- 角色抖动。
- 角色突然旋转。
- 动画状态不同步。

不要直接把远端角色的位置设置为最新网络包的位置，否则在网络抖动时会产生明显跳动。

## 9.6 安全性

POC 虽然不做完整安全系统，但必须：

- 限制昵称长度。
- 对昵称进行基本字符处理。
- 限制玩家移动速度。
- 限制非法坐标。
- 限制动作枚举。
- 限制消息频率。
- 不信任客户端输入。
- 避免通过客户端消息修改其他玩家状态。

# 10. 音频系统

## 10.1 POC 音频目标

至少提供：

- 环境风声。
- 鸟鸣。
- 轻柔的寺庙环境音乐。

可选：

- 木鱼声音。
- 钟声。
- 水流声音。

## 10.2 技术实现

使用 Babylon.js AudioEngine 或经过验证的 Web Audio 实现。

要求：

- 支持播放和暂停。
- 支持音量控制。
- 不允许在用户未交互时强行自动播放有声音乐。
- 页面失去焦点时可以降低音量或暂停。
- 音频加载失败不能影响场景运行。

所有音频文件必须确认具有合法使用授权。

# 11. Web UI

## 11.1 页面布局

页面尽量简洁。

主要界面：

```
+------------------------------------------------+
| Sanctuary                         Online: 2    |
|                                                |
|                                                |
|                                                |
|              3D Temple World                   |
|                                                |
|                                                |
|                                                |
|                                                |
|                                                |
|  [Joystick]                    [Pray] [Sit]    |
|                                                |
|  [Music]                                      |
+------------------------------------------------+
```

PC 和移动端使用不同的控制布局。

## 11.2 进入流程

1. 用户打开首页。
2. 展示 Sanctuary 标题。
3. 展示进入按钮。
4. 用户输入昵称。
5. 点击进入。
6. 加入 Colyseus 房间。
7. 初始化玩家角色。
8. 显示 3D 世界。

POC 可以使用匿名昵称，不需要登录。

## 11.3 加载状态

必须提供：

- 初始化加载状态。
- 3D 资产加载状态。
- 多人连接状态。
- 连接失败状态。
- 重试入口。

不能让用户长时间面对黑屏。

# 12. 性能和兼容性要求

## 12.1 目标设备

至少测试：

- Windows 或 macOS 桌面浏览器。
- Chrome。
- Edge 或 Safari。
- iOS Safari。
- Android Chrome。

不要求所有设备表现完全一致，但不能只在开发者自己的电脑上验证。

## 12.2 FPS 目标

| 设备      | 目标       |
| --------- | ---------- |
| 中高端 PC | 60 FPS     |
| 普通 PC   | 45～60 FPS |
| 中端手机  | 30 FPS     |

以上为目标，不是未经测试的承诺。

## 12.3 资源性能

要求：

- 避免超大 GLB 文件。
- 纹理优先控制在 1K～2K。
- 合理使用纹理压缩。
- 采用资源异步加载。
- 重复模型使用实例化。
- 避免高频内存分配。
- 避免内存泄漏。
- 页面离开时正确释放 Babylon.js Engine 和资源。

后续可以考虑：

- Meshopt。
- Draco。
- KTX2。
- LOD。
- 资源分包。
- CDN 缓存。

POC 阶段先保证模型正常加载和基础性能，不要为了引入优化技术而增加不必要的复杂度。

## 12.4 性能监控

开发模式下必须能够查看：

- FPS。
- 当前玩家数量。
- 当前加载模型数量。
- 场景初始化时间。
- 资源加载时间。
- 网络 RTT（可测量时）。
- 最近一次网络同步时间。

# 13. 开发任务拆分

AI Coding 必须按照以下顺序开发。

每完成一个阶段，先提交阶段报告，再进入下一阶段。

## Phase 0：项目初始化

目标：创建可运行的 Monorepo。

任务：

1. 初始化 pnpm workspace。
2. 创建 apps/web。
3. 创建 apps/realtime。
4. 创建 packages/shared。
5. 配置 TypeScript。
6. 配置 ESLint。
7. 配置 Prettier。
8. 配置 Vitest。
9. 配置 Playwright。
10. 配置统一启动脚本。
11. 创建 README。
12. 创建环境变量示例。

验收：

- pnpm install 成功。
- Web 应用可以启动。
- Realtime 服务可以启动。
- TypeScript 编译成功。
- ESLint 检查通过。
- 基础测试通过。

交付：

- 完整项目结构。
- package.json。
- pnpm-lock.yaml。
- README.md。
- .env.example。

## Phase 1：Babylon.js 场景

目标：在浏览器中加载一个 3D 寺庙庭院。

任务：

1. 创建 Babylon.js Engine。
2. 实现 WebGPU 初始化。
3. WebGPU 不可用时回退 WebGL 2。
4. 创建 Scene。
5. 创建 Camera。
6. 创建 Light。
7. 创建 Ground。
8. 创建 Sky。
9. 创建基础建筑和植物。
10. 实现 GLB 模型加载器。
11. 实现资源加载进度。
12. 实现 Engine 生命周期管理。

初期允许使用程序化占位模型，但最终必须替换为实际 AI 生成资产。

验收：

- 页面可以显示完整 3D 场景。
- 相机可以正常旋转和缩放。
- 场景不存在严重闪烁。
- WebGL 2 可以运行。
- WebGPU 不可用时可以降级。
- 资源加载失败时有明确错误处理。

## Phase 2：AI 3D 资产接入

目标：接入至少 5 个真实 AI 生成模型。

资产至少包括：

- 主殿或建筑模块。
- 佛像。
- 松树或竹子。
- 石灯或香炉。
- 其他庭院装饰。

任务：

1. 生成资产参考图。
2. 生成 AI 3D 模型。
3. 导出 GLB。
4. 检查材质和纹理。
5. 检查模型尺寸。
6. 检查三角面数。
7. 使用 Blender 修复必要问题。
8. 导入 Babylon.js。
9. 完成场景布局。
10. 记录资产信息。

验收：

- 至少 5 个真实 AI 生成资产成功导入。
- 不存在明显模型损坏。
- 资产风格基本统一。
- 资源能够正常加载。
- 场景视觉完整。

如果 AI 生成工具无法提供可用资产，必须报告具体失败原因和替代方案，不允许伪造 AI 生成资产的验收结果。

## Phase 3：Avatar 和控制

目标：实现一个可以在场景中移动的小和尚。

任务：

1. 导入 Avatar。
2. 加载动画。
3. 创建 CharacterController。
4. 实现 Idle。
5. 实现 Walk。
6. 实现 Pray。
7. 实现 Meditate。
8. 实现键盘输入。
9. 实现移动端虚拟摇杆。
10. 实现相机跟随。
11. 实现角色碰撞。
12. 实现动作切换。

验收：

- 角色可以正常行走。
- 角色方向与移动方向一致。
- 停止移动后播放 Idle。
- Pray 可以正常触发。
- Meditate 可以正常触发。
- 特殊动作期间不能移动。
- 角色不能穿透主要建筑和围墙。
- 移动端触控可以操作。

## Phase 4：多人实时同步

目标：两个浏览器可以进入同一个寺庙。

任务：

1. 初始化 Colyseus Server。
2. 创建 Sanctuary Room。
3. 定义 PlayerState。
4. 实现用户加入。
5. 实现用户离开。
6. 实现昵称同步。
7. 实现位置同步。
8. 实现动作同步。
9. 实现远端角色创建。
10. 实现远端角色销毁。
11. 实现位置插值。
12. 实现断线重连。
13. 实现基本输入校验。

验收：

- 两个浏览器能够加入同一个房间。
- 两边都能看到对方。
- 移动可以实时同步。
- 合十和静坐可以同步。
- 用户离开后其他用户能正确移除其角色。
- 网络异常不会导致整个场景崩溃。
- 多次进入和退出不会产生重复角色。

必须使用两个独立浏览器上下文进行验证，不能仅通过服务端单元测试证明多人功能完成。

## Phase 5：音频和 UI

任务：

1. 实现进入页面。
2. 实现昵称输入。
3. 实现进入按钮。
4. 实现加载状态。
5. 实现连接状态。
6. 实现音频初始化。
7. 实现环境音乐。
8. 实现音量控制。
9. 实现 PC UI。
10. 实现移动端 UI。

验收：

- 用户能够完成进入流程。
- 页面不会长时间黑屏。
- 音频播放行为符合浏览器自动播放限制。
- UI 不会严重遮挡 3D 场景。
- 移动端控制区域可以正常使用。

## Phase 6：测试和优化

任务：

1. 执行单元测试。
2. 执行集成测试。
3. 执行 Playwright E2E。
4. 测试双客户端同步。
5. 测试浏览器刷新。
6. 测试断网和重连。
7. 测试手机触控。
8. 测试资源加载。
9. 测试性能。
10. 修复高优先级问题。
11. 输出最终验收报告。

# 14. 测试规范

## 14.1 单元测试

使用 Vitest。

需要测试：

- 角色状态转换。
- 角色移动速度计算。
- 坐标校验。
- 昵称校验。
- 动作枚举校验。
- 玩家状态初始化。
- 房间配置。

## 14.2 集成测试

需要测试：

- Web 客户端连接 Colyseus。
- 加入房间。
- 退出房间。
- 玩家状态同步。
- 动作消息广播。
- 断线处理。

## 14.3 E2E 测试

使用 Playwright。

至少实现：

### Test 1：页面初始化

- 打开页面。
- 页面正常加载。
- 3D 场景初始化成功。
- 没有致命 JavaScript 错误。

### Test 2：进入房间

- 输入昵称。
- 点击进入。
- 成功加入房间。
- 显示当前在线状态。

### Test 3：角色移动

- 按下 W。
- 角色位置发生变化。
- 松开按键。
- 角色停止移动。

### Test 4：动作切换

- 触发 Pray。
- 验证角色动作改变。
- 触发 Meditate。
- 验证角色动作改变。

### Test 5：多人同步

使用两个独立 Browser Context：

- Context A 进入房间。
- Context B 进入相同房间。
- A 能看到 B。
- B 能看到 A。
- A 移动。
- B 观察到 A 移动。
- A 执行 Pray。
- B 观察到 A 执行 Pray。

### Test 6：异常处理

- 断开网络。
- 验证出现连接异常提示。
- 恢复网络。
- 验证能够重新连接或重新进入。

注意：WebGL 和 WebGPU 在自动化环境中可能受到硬件加速限制。不能因为 Playwright 环境无法提供真实 GPU 能力，就直接宣称真实设备性能不达标。性能验收必须另行进行实际设备测试。

## 14.4 性能测试

至少记录：

| 指标             | 测试结果 |
| ---------------- | -------- |
| 首次加载时间     | 实测     |
| 场景资源总大小   | 实测     |
| FPS              | 实测     |
| 内存占用         | 实测     |
| 两客户端同步延迟 | 实测     |
| 手机运行情况     | 实测     |
| 网络断开恢复情况 | 实测     |

所有结果必须来自实际测试，不允许使用估算值冒充实测值。

# 15. 配置管理

## 15.1 环境变量

创建：

```
.env.example
```

示例：

```
VITE_REALTIME_URL=ws://localhost:2567

REALTIME_PORT=2567

NODE_ENV=development

ROOM_MAX_CLIENTS=10
```

禁止将密钥写入源码。

POC 不需要配置 AI Provider 密钥，因为本阶段 AI 主要用于开发和资产生成，不需要在运行时调用 AI。

## 15.2 运行脚本

根目录提供：

```
pnpm install

pnpm dev

pnpm dev:web

pnpm dev:realtime

pnpm build

pnpm test

pnpm test:e2e

pnpm lint

pnpm typecheck
```

要求：

- pnpm dev 可以同时启动 Web 和 Realtime。
- Web 和 Realtime 可以独立启动。
- build 必须检查所有应用。
- test 必须执行测试。
- lint 必须执行代码规范检查。
- typecheck 必须执行 TypeScript 类型检查。

README 必须写明所有命令的用途。

# 16. 代码质量要求

AI Coding 必须遵守：

1. 使用 TypeScript strict 模式。
2. 不允许大量使用 any。
3. 3D 场景逻辑与 React UI 分离。
4. 网络通信逻辑独立封装。
5. 角色控制逻辑独立封装。
6. 场景资源加载逻辑独立封装。
7. 配置项集中管理。
8. 错误必须有日志。
9. 页面退出时正确释放资源。
10. 不允许通过 setTimeout 等临时方式掩盖状态同步问题。
11. 不允许将整个项目写在一个 App.tsx 文件中。
12. 不允许忽略 TypeScript 编译错误。
13. 不允许删除失败测试来让测试通过。
14. 不允许用伪造数据代替真实多人通信。
15. 不允许把静态截图作为 3D 功能完成的证明。

## 16.1 3D 生命周期管理

特别注意 Babylon.js 生命周期：

- Engine 只能按预期初始化一次。
- Scene 必须正确销毁。
- Observer 必须移除。
- Event Listener 必须移除。
- AnimationGroup 必须正确释放。
- 角色 Mesh 必须正确释放。
- 音频资源必须正确处理。
- React 组件卸载时不能留下持续运行的渲染循环。

# 17. AI Coding 执行规则

这是本 SPEC 最重要的执行部分。

AI Coding 不能直接把整个项目一次性全部生成。

必须按照阶段逐步执行。

## 17.1 开发模式

每次任务遵循：

```
读取 SPEC
   |
理解当前阶段目标
   |
检查现有代码
   |
制定实现计划
   |
编写代码
   |
执行构建
   |
执行测试
   |
修复问题
   |
输出阶段报告
   |
等待下一阶段
```

## 17.2 每阶段交付报告

每个阶段完成后，必须输出：

```
阶段名称：

1. 本阶段目标
2. 实际完成的功能
3. 修改的文件
4. 新增的依赖
5. 执行的命令
6. 测试结果
7. 未完成事项
8. 已知问题
9. 是否满足验收标准
10. 下一阶段建议
```

不能只说“已完成”。

## 17.3 遇到问题时

如果遇到：

- 官方 API 变化。
- 依赖版本冲突。
- 3D 模型格式问题。
- Babylon.js 渲染问题。
- Colyseus 同步问题。
- 移动端兼容性问题。

AI 必须：

1. 说明具体问题。
2. 定位原因。
3. 给出至少一个可行修复方案。
4. 选择与当前技术架构最一致的方案。
5. 修复后执行测试。
6. 更新 DEVELOPMENT_LOG.md。

不得擅自改变核心技术栈。

## 17.4 资产缺失时

如果暂时没有 AI 生成的真实资产：

- 可以使用 Babylon.js 程序化几何体。
- 可以使用占位模型。
- 可以使用合法的免费素材。

但是：

必须在最终报告中区分：

- 真实 AI 生成资产。
- 免费第三方素材。
- 程序化生成模型。
- 临时占位模型。

不能把程序化生成的方块或圆柱体说成已经完成 AI 3D 资产生产。

## 17.5 任务拆分粒度

每次只实现一个明确的功能模块。

例如：

不建议：

“完成整个多人系统。”

建议：

1. 创建 Colyseus Server。
2. 创建 Sanctuary Room。
3. 实现玩家加入。
4. 实现玩家离开。
5. 实现位置同步。
6. 实现动作同步。
7. 实现远端角色插值。
8. 实现断线恢复。

每个任务必须能独立验证。

# 18. POC 最终验收标准

POC 最终必须满足以下条件。

| 编号    | 验收项目   | 通过条件                     |
| ------- | ---------- | ---------------------------- |
| POC-001 | Web 页面   | 浏览器可以正常打开           |
| POC-002 | 3D 引擎    | Babylon.js 初始化成功        |
| POC-003 | 渲染兼容   | WebGL 2 可运行，WebGPU 可选  |
| POC-004 | 场景       | 完整寺庙庭院                 |
| POC-005 | AI 资产    | 至少 5 个真实 AI 生成模型    |
| POC-006 | Avatar     | 小和尚角色正常显示           |
| POC-007 | 动作       | Idle、Walk、Pray、Meditate   |
| POC-008 | PC 控制    | 键盘和鼠标正常               |
| POC-009 | 手机控制   | 触控操作正常                 |
| POC-010 | 多人进入   | 两个客户端进入同一房间       |
| POC-011 | 多人显示   | 能看到彼此角色               |
| POC-012 | 位置同步   | 移动可以同步                 |
| POC-013 | 动作同步   | 特殊动作可以同步             |
| POC-014 | 环境音效   | 可以正常播放                 |
| POC-015 | 资源加载   | 无严重模型加载错误           |
| POC-016 | PC 性能    | 目标 60 FPS                  |
| POC-017 | 手机性能   | 目标 30 FPS                  |
| POC-018 | 异常处理   | 断线有提示且可恢复或重新进入 |
| POC-019 | 自动化测试 | 核心 E2E 通过                |
| POC-020 | 项目文档   | README 和验收报告完整        |

最终输出：

```
docs/
├── DEVELOPMENT_LOG.md
├── POC_ACCEPTANCE_REPORT.md
├── ASSET_INVENTORY.md
├── PERFORMANCE_REPORT.md
└── KNOWN_ISSUES.md
```

# 19. 项目开发顺序与时间安排

建议周期：

| 时间   | 任务              | 目标               |
| ------ | ----------------- | ------------------ |
| Day 1  | 项目初始化        | Monorepo 可运行    |
| Day 2  | Babylon.js 初始化 | 浏览器显示场景     |
| Day 3  | 场景搭建          | 第一版庭院         |
| Day 4  | AI 资产生成       | 至少 5 个模型      |
| Day 5  | 资产导入和优化    | 视觉效果初步完成   |
| Day 6  | Avatar            | 角色正常显示       |
| Day 7  | 动画和移动        | 行走、合十、静坐   |
| Day 8  | Colyseus          | 服务端和房间       |
| Day 9  | 多人同步          | 两个浏览器互相可见 |
| Day 10 | 音频和 UI         | 完整基础体验       |
| Day 11 | 手机适配          | 移动端操作         |
| Day 12 | 自动化测试        | E2E 通过           |
| Day 13 | 性能优化          | PC 和手机测试      |
| Day 14 | 验收和文档        | 输出 POC 报告      |

如果 AI 资产生成质量不理想，可以额外预留 3～5 天。

不要为了赶进度而降低最终验收标准。

# 20. 后续版本规划（当前不开发）

POC 验证通过后，再考虑：

## V1.0：Sanctuary Basic World

- 完整寺庙庭院。
- 多人实时共处。
- Avatar。
- 行走、合十、静坐。
- 木鱼、佛珠、上香。
- 环境音效。
- 匿名用户。

## V1.1：Emotional Experience

- 更多角色动作。
- 更丰富的环境。
- 昼夜切换。
- 雨天、雪天。
- 更多互动体验。
- 用户个人空间。

## V1.2：AI Sanctuary

- AI 禅语。
- AI 祝福。
- AI 祈愿。
- AI 冥想引导。
- AI 场景导览。

## V1.3：Multi-space

- 多个寺庙。
- 不同文化风格的空间。
- 用户自定义空间。
- 更多社交互动。
- 活动和主题空间。

以上是未来规划，不允许在 POC 阶段提前实现。

# 21. 给 AI Coding 的第一条执行指令

请先完整阅读本文件。

你现在是 Sanctuary 项目的主程 AI Engineer。

你的任务不是一次性生成整个项目，而是按照本 SPEC 的开发阶段逐步完成。

请首先执行 Phase 0：项目初始化。

具体要求：

1. 检查当前工作目录。
2. 如果目录已有项目代码，先分析现有结构，不允许直接覆盖。
3. 创建 pnpm Monorepo。
4. 创建 apps/web、apps/realtime、packages/shared。
5. 初始化 React + TypeScript + Vite。
6. 初始化 Colyseus Server。
7. 配置统一 TypeScript、ESLint、Prettier。
8. 配置 Vitest 和 Playwright 的基础环境。
9. 配置统一启动脚本。
10. 创建 README.md 和 .env.example。
11. 执行 pnpm install。
12. 执行构建、类型检查和基础测试。

完成后输出 Phase 0 阶段报告。

**当前阶段禁止提前实现完整 3D 场景、多人业务和 AI 功能。**

只有 Phase 0 验收通过后，才进入 Phase 1。

在每个阶段结束时，必须主动检查 SPEC 对应的验收条件，并如实报告通过项、未通过项和未完成项。

项目始终以本 SPEC 为唯一实施基准。任何技术变更都必须先说明原因和影响，得到项目负责人确认后才能执行。

# 22. 最终项目原则

Sanctuary 项目的研发始终遵循以下原则：

1. 先证明核心技术可行，再开发完整产品。
2. 先做好一个场景，再扩展多个场景。
3. 视觉品质优先于功能数量。
4. AI 生成资产必须经过验收。
5. PC 和手机都必须真实测试。
6. 多人同步必须真实运行，不能模拟。
7. 所有功能必须具备可验证的验收条件。
8. 不为追求架构先进而引入不必要的复杂度。
9. 不允许 AI 自行偏离技术选型。
10. 不允许 AI 虚报完成情况。

**Sanctuary 的核心不是做一个能显示 3D 模型的网站，而是打造一个让用户愿意停留、愿意探索、愿意与其他人共同体验的虚拟空间。**

POC 的最终成功标准是：

**用户打开浏览器，进入寺庙，看到一个足够漂亮的世界，能够控制自己的角色，并且能够真实地感受到其他人的存在。**