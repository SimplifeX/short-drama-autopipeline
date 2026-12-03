---
name: short-drama-autopipeline
description: 端到端全自动 AI 短剧制作流水线：从参考片或剧本出发，经角色资产表、moss 资产（三视图/场景）、qwen-image 参考分镜、选帧、H3 视频（原生音画）、到 ffmpeg/PIL 装配出带字幕的成片。适用于用户要求「复刻某条视频」「全自动做一条短剧」「出成片」等从零到 mp4 的完整任务。含无限画布 MCP 操作规范、收片判真规则、断点续跑与全部实测结论。
version: 1.1.1
updated: 2026-12-03
agent_created: true
dependencies:
  required: []
  optional:
    - name: baige-duanju-juese
      purpose: 角色八项规范与硬校验
      fallback: scripts/character_check.py
---

# 全自动短剧流水线（参考片/剧本 → 成片 mp4）

七段式流水线（含 Stage 5.5 逐镜视听严审门），每段有验收门，验收不过不进下一段。所有结论来自已交付片子（《做梦都在学408》30s 监控体、《三国共享网约车》128s 竖屏多角色、《巨物美学_藕花深处》47s 横屏国风纯配乐、《漫威一家中国餐桌礼仪》58s 漫威日常反差、《漫威天台哲学》25s 漫威反转短剧）的实测。

## 开工前自检（必做）

1. **本地环境自检**：运行 `python3 scripts/preflight.py [--config config.json] [--origin <域名>]`，一次性验证 MCP 配置、blob 目录、ffmpeg 滤镜（判定字幕走 libass 还是 PIL）、Python 依赖（`requirements.txt`）与中文字体。首次部署可参考 `config.example.json` 创建项目 `config.json`。
2. **画布连接态实测**：工具出现在列表里 ≠ 已连通网页画布。必须先实测调用一次 `canvas_get_state`（能返回节点列表才算连上），再调用 `workbench_image_get_config` / `workbench_video_get_config` 读取当前可用模型 ID；若未挂载或不通，按 `references/canvas-ops.md` 顶部的「MCP 安装与画布连接」完成配置和重连。

## 总流程

```
Stage 0 拆解对齐  参考片结构/台词/切点 + 四项开关确认（选角/风格/字幕特效/音色）→ spec.md + 空间轴线锁定
Stage 1 资产表    角色八项 + 结构化声线锚 → characters.json（硬校验）
Stage 2 资产出图  moss：角色三视图 + 分区域场景图（如前排/纯后排分开建）
Stage 3 参考分镜  qwen-image-2.1 挂参考出每镜首帧（每镜 2 张）  ┐
Stage 4 选帧      验收一致性与空间几何，弱镜重出，固化选帧字节     ├─ 支持图/视双线并行
Stage 5 H3 视频   首帧 i2v / 音色克隆（按需加载 references/h3/）  ┘  分批补位提交
Stage 5.5 双重严审 逐镜三帧 + 关键人脸 1:1 放大 + 音轨实听/转写（防崩脸/抢词/原生字幕/空间穿帮）
Stage 6 收片装配  blob 收片 → 归一化与尺寸校验/音频与纯净画面装配 → 交付至 ~/Movies/AIGC/
```

各段细则按需加载：
- `references/storyboard.md`（Stage 0–4、四项开工确认、空间轴线与防崩构图铁律）
- `references/h3-video.md`（Stage 5 提交参数、720p/768p 实测边界、`videoPreset`、17k+5 帧网格表与双引擎音色克隆）
- `references/h3/00-index.md`（H3 官方提示词工程手册路由索引，按任务加载对应分章）
- `references/assembly.md`（Stage 5.5 逐镜视听严审、Stage 6 收片装配、纯净画面原则与交付验收清单）
- `references/canvas-ops.md`（MCP 安装配置、三区泳道矩阵排版、图视双线并行、防空副本与收片兜底）
- `references/resume.md`（长耗时任务 `state.json` 断点续跑规范）

## 硬规则（全程生效，违反即返工）

1. **模型 ID 不写死**：提交任何生成前，先用 `workbench_image_get_config` / `workbench_video_get_config` 读当前渠道与模型 ID。渠道会换，写死旧值会静默不启动。
2. **生成成败只看节点 bytes**：避免依赖 UI 主观状态，判定唯一依据是 `canvas_get_state` 返回的 image 节点 `metadata.images[].bytes > 0` 或 video 节点 `metadata.bytes > 0`（页面刷新或中断恢复后重跑前先查 bytes）。
3. **生成阶段零文字**：视频不烧字幕、不加水印、不出标题，**不生成 BGM**（`generateAudio: true` 只指台词）。每条运动提示词末尾统一带 `No on-screen text, no subtitles, no captions, no watermark.`（若偶发否定词反噬烧出原生字幕，改用纯正面干净画面描述重出）。
4. **画布连线扇出上限 ≈4（副本禁空节点）**：同一 image 节点连到第 5 个 config 时静默拒绝。解法：`add_node` 建副本 image 节点时必须完整复制原节点的 **`storageKey` + `content`（blob URL）+ `images` 元数据**（只填 `storageKey` 会被识别为空节点）；上传本地图片统一走 `canvas_create_attachment_nodes`。
5. **画布三区泳道与双线并行**：开工即按「顶部基准资产区 + 中部每镜一行 7 列主流程泳道 + 右侧旧版归档区」落位（行距 ≥ 520px，零重叠、随时清理报错废节点）；首帧验收完首批即推入 H3 视频队列，与后续出图并行推进（视频完成 1 条立刻补位 1 条）。
6. **纯净画面与交付双审门**：成片是否加底部字幕、后期花字或 AI 角标须在 Stage 0 先与用户确认，电影写实画面默认保持纯净（不擅自叠廉价感叹号/浮字/角标）；交付前必须通过 Stage 5.5 逐镜三帧（含人脸 1:1 放大）与音轨实听严审，不把用户当第一道质检员。

> **关于动态标识与能力上限的区分**：第 1 条针对渠道动态标识（模型 ID、渠道 ID），必须每次开工实测读取；文中出现的 `vquality: "720"`（实测上限仅 768p 级）、视频并发 `3`、连线扇出 `4`、单镜上限 `15s` 属于模型/服务端能力上限的实测默认值，统一收敛至 `config.json` 的 `limits` 段——渠道升级后需重测并更新配置，不要把旧值当永恒常量。

## 关键决策规则

- **角色资产校验降级路径**：若环境已安装 `baige-duanju-juese`，优先用其规范与 `character_check.py`；否则使用本技能内置 `scripts/character_check.py` 执行最小硬校验（接受字段颗粒度略降，但不跳过验收门）。
- **角色提示词风格与辨识度**：知名 IP 角色（灭霸/钢铁侠/蜘蛛侠级认知度）**直呼其名**，模型会给出电影级长相；日常换装时仍须保留电影标志性面部与视觉特征，避免过度路人化。知名度不足或自创角色必须「参考图 + 一致性锁定项文字」。反例：直写 "Hulk" 会被拉去真人班纳，加 green-skinned 锚也救不回——绿巨人这类中间态用参考图路线。
- **moss vs qwen 分工**：moss 出资产（结构遵从强，但不支持 references）；qwen-image-2.1 出分镜（支持多参考，角色一致性高）。同场景不同区域（如前排驾驶区 vs 纯后排座椅）须分开建资产防穿帮。参考图自带场景光会被后续每帧继承，三视图**不注入**颗粒/电影色调/体积光。
- **声音克隆双引擎与纯配乐原则**：有参考音色时，先用 ffmpeg 切 3–10s 纯净干声并抹除 ID3 头——**Qwen3-TTS（`canvas_generate_audio`, `audioTtsMode: "base"`）**10–15s 极速出音、1:1 贴脸，适合平稳/冷面旁白；**H3 Ref2VA（`videoMode: "reference"` 挂 `<Audio 1>`）**情绪起伏与爆发力更强，适合反转咆哮戏。**无对白纯配乐复刻片**直接丢弃 H3 音轨、纯净直通原片配乐（防 H3 渗入杂音钢琴）。
- **首尾帧（fl2va）现状**：网关支持且 mp4 自带 aac；画布 MCP 建不出（第二张图连不进）；内容必须同源否则中途变形。**单镜内动作用提示词写，跨镜衔接才考虑截上一镜尾帧当下一镜首帧**（或在上一镜尾段提前完成转身/扭头衔接动作）。
- **视频分辨率、预设与时长**：日常统一用 `vquality: "720"`（`704×1248` / `1248×704`）。**同首帧 A/B 实测证实**：画布参数 `vquality: "1080"` **并非真 1080p，本质仅 768p 级**（`736×1344` / `1344×736`，总像素仅 +12.6%，锐度方差与肉眼清晰度几乎持平），不建议为防崩脸盲目升档；防崩脸核心靠**构图避小正面脸 + 收敛运镜 + 按需用 `videoPreset: "final"`（20 步精修）**（其余预设：`default` 文戏 12 步 / `action` 武打 14 步）；官方单次视频时长硬上限 **4–15s**（见 `references/h3-video.md`）。

## 常用脚本（本技能自带）

- `scripts/preflight.py`——开工前六项环境自检（MCP 配置、画布快照、blob 目录、ffmpeg 滤镜与字幕路线、Python 依赖、中文字体）。
- `scripts/character_check.py`——Stage 1 角色资产表 `characters.json` 最小硬校验（含八项字段与结构化声线锚校验）。
- `scripts/collect_blobs.py`——跨平台从 Edge/Chrome IndexedDB blob 目录按字节消费式收图/收片，防同字节串图并输出 `manifest.json`。
- `scripts/contact_sheet.py`——拼验收联系表（自动中文字体探测、实测宽截断、按扩展名保存）。
- `scripts/f0_check.py`——人声基频检测（60–1000Hz、半频错判修正、支持对照 `characters.json` 的 `voice_ref_hz` 验收）。

## 交付形态

- 最终成片统一同步输出至 **`用户可见的统一成片目录（如 `~/Movies/AIGC/<清晰中文项目名>.mp4`）`**（画幅跟参考片：竖屏 9:16 / 横屏 16:9，工程 `<项目>/out/` 可保留副本）+ 咬合参考片的逐镜时长
- `spec.md`（分镜表、空间轴线锁定、选帧字节、复用链）、`characters.json` 与 `state.json` 随片归档
- 时长压回参考片 ±0.5s；响度对齐参考片（`volumedetect` 对照）；视觉纯净度符合 Stage 0 约定
