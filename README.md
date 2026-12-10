# Cinematic Story Skills

两个面向 AI 影视创作的 Agent Skill 能力包，一个负责**故事**，一个负责**影像**，可独立使用，也可串联工作。

| Skill | 版本 | 职责 | 规模 |
|---|---|---|---|
| [`story-director`](story-director/) | 2.1.0 | 故事导演：创意、结构、人物、关系、冲突、对白、表演 | 26 文件 |
| [`cinematic-visual-director`](cinematic-visual-director/) | CVS 1.3.2 | 影像导演：机位、景别、焦距、构图、灯光、材质、视频提示词 | 70 文件 |

## 设计理念

两个 Skill 遵循同一条分工边界：

- **故事导演**决定「观众该接收到什么信息」——人物、动机、因果、情绪、潜台词、表演意图。
- **影像导演**决定「用什么视觉手段传达这些信息」——镜头、光线、构图、质感。
- 故事导演不替影像导演决定具体焦距和灯光参数；影像导演不静默修改剧情与人物。

衔接点在 `story-director/PRODUCTION/VISUAL_DIRECTOR_HANDOFF.md` 与
`cinematic-visual-director/references/10_STORY_DIRECTOR_HANDOFF.md`。

## 快速使用

把整个目录放入支持 Agent Skill 的环境，让 agent 先读 `SKILL.md`，再按需加载参考文件。

```
story-director/                  → 读 SKILL.md
cinematic-visual-director/       → 读 SKILL.md
```

**不要只复制 `SKILL.md`** —— references、templates、examples 都是必需的。

## story-director 2.1.0

主动型 AI 故事导演。不是被动写手，而是会诊断问题、提出方案、推动项目前进的创作伙伴，同时保留用户的最终决定权。

**2.1 的主要升级**：将人物表演能力融入原有人物、关系、冲突、节奏、对白和连续性系统，核心推导为

> 人物长期行为基础 → 当前场景目标/障碍/策略 → 可观察行为 → 对方反应 → 关系或情节后果

按场景需要选择 **Level 1/2/3 表演深度**（自然生活 / 关系互动 / 关键情绪），避免日常戏过度戏剧化、关键戏表演不足，也避免另建平行的表演子系统。

- 专业模块：`STORY_CRAFT/`（人物、关系、冲突、因果、结构）、`PERFORMANCE_CRAFT/`（对白、潜台词、表演推导）、`PRODUCTION/`（短视频、连续性、影像交接）
- 决策引擎：`DECISION_ENGINE.md`（含表演深度路由）
- 案例库：`CASEBOOK/`（原创、专业、失败边界、迁移案例）
- 评估：`EVALUATION/`（测试场景、评分标准、跨模型对照）
- 证据标签：`[SOURCE]` / `[SYNTHESIS]` / `[HYPOTHESIS]`
- 清单：`MANIFEST.json`（版本与文件 SHA-256）

## cinematic-visual-director CVS 1.3.2

把已确认的故事素材、剧本、分镜转成连贯的视觉方向和可直接使用的 AI 图像/视频提示词。

核心原则：**摄影机永远服务于观众需要接收的信息**，而不是机械地优先人物或环境。

**1.3.2 的主要升级**：不新增第二套工作流，而是在原有**动态六决策**（D1–D6）中整合 6 项执行控制增强，强化「正确的摄影决策」到「可靠的视频模型执行」之间的桥接：

| 决策 | 增强内容 |
|---|---|
| D1 镜头完整性 | 单镜头连续 vs 最小必要多镜头覆盖，按观众信息决定（是覆盖决策，非强制生成格式） |
| D2 首帧与空间锚定 | 建立首可见帧、主体位置、地标、机位侧、身体朝向、视线、道具状态；用相对关系，不臆造精确尺寸 |
| D3 光学意图转译 | 把摄影意图转成可观察的透视、主体比例、景深、背景结果，再转成模型可执行措辞；镜头型号只是辅助标签 |
| D4 曝光意图与声音 | 选定主曝光目标与次要保护信息；对白/音频仅在已批准交接且模型支持时才处理 |
| D5 镜头边界交接 | 比较出点/入点状态，只保留相关空间、动作、视线、道具、车辆、灯光锚点 |
| D6 参考图权限 | 每张参考图只控制其被分配的属性；同属性真冲突要显式暴露，不静默混合 |

**保留不变**：character-first 静态方法、environment-first 工作流（refs 21–28）、balanced 双通道静态工作流（refs 29–36）、信息优先的摄影机原则、双导演职责边界、夜间车辆案例与 5 张静态示例图、动态六决策架构与复杂度门禁。

主要变更文件：`SKILL.md`、`references/37_DYNAMIC_SHOT_DECISION_ENGINE.md`（15.4→21.9 KB）、`references/09_VIDEO_PROMPT_ENGINEERING.md`、`references/12_QUALITY_ASSURANCE_AND_REPAIR.md`、`references/05/08/17/18/19`、三个提示词模板、`VERSION.md`。

## 版本状态与边界

**story-director 2.1.0** 是在 2.0.0 基础上完成的能力融合版本。已完成文件结构、引用、清单和 ZIP 完整性检查；
**跨模型盲测仍待执行**，因此不宣称不同模型已被证明能稳定复现相同质量。2.0.0 原始压缩包应作为历史基线保留。

**CVS 1.3.2** 记录了一套更完整的动态执行控制方法。这**不等于生成视频质量已通过验证**——
真实素材、重复场景可靠性、跨场景表现和跨模型迁移在实测前均属未验证。静态验收结论独立成立，不因本次发布重开。

两个包都借鉴公开创作经验与专业编剧/摄影知识整理而成，不声称复现任何创作者的未公开私人工作流或个人审美直觉。
story-director 中用户提供的补充实践材料在 `SOURCES.md` 中单独标注来源性质与验证边界，不误归因于 Foyege。

## 安装路径示例

```
C:\AI_SKILLS\cinematic-story-skills\
├── story-director\
└── cinematic-visual-director\
```

## License

各 Skill 目录内如有独立许可声明，以该声明为准。
