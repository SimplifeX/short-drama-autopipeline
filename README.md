# short-drama-autopipeline

端到端 AI 短剧制作流水线。从一条参考片或一份剧本出发，自动走完「角色资产 → 场景/三视图 → 参考分镜 → 选帧 → H3 视频（原生台词）→ 装配成片 mp4」。

- **版本**：1.2.0（2026-12-17）
- **适用**：竖屏/横屏短剧、复刻某条视频的结构与画质、同 IP 多集量产、音色克隆、动作迁移与焦段运镜教学 Demo
- **不适用**：单镜头试片（直接用 H3 单技能更快）、需要精确帧级剪辑控制

---

## 一、先看你能不能满足前置条件

这套流水线不是纯本地工具，它依赖三样东西，缺一样就跑不通：

| 依赖 | 用途 | 怎么检查 |
|---|---|---|
| **无限画布 + 平台网关** | 出图、出视频的全部算力都走这里 | 能打开画布网页并登录 |
| **Node.js 18+** | 挂载画布 MCP（`npx`） | `node -v` |
| **ffmpeg / ffprobe** | 量参数、抽音轨、拼片、加字幕 | `ffmpeg -version` |
| **Python 3.9+** | 五个辅助脚本 | `python -V` |

> **ffmpeg 没有的话**：Windows 用 `winget install Gyan.FFmpeg`，macOS 用 `brew install ffmpeg`。
> 装完必须新开一个终端，`ffmpeg -version` 能出东西才算成功。

---

## 二、三步装好

### 1. 放到技能目录

**WorkBuddy / Cursor / Claude Code 用户**，解压到用户级技能目录：

```
Windows:  %USERPROFILE%\.workbuddy\skills\short-drama-autopipeline\
macOS:    ~/.workbuddy/skills/short-drama-autopipeline/
```

解压后确认这个路径下能直接看到 `SKILL.md`（不要再套一层文件夹）。

**其他 Agent 客户端**：放到它约定的 skill / rules 目录即可，本技能不依赖特定宿主。

### 2. 装 Python 依赖

```bash
cd <技能目录>
pip install -r requirements.txt
```

### 3. 建配置文件

```bash
cd <技能目录>
cp config.example.json config.json
```

`config.json` 已经预置了画布域名（`canvas.simplife.icu`），**一般不用改**。只有在你访问的是其它实例时，才需要改 `canvas.origin`。

---

## 三、装完必须做一次自检

```bash
cd <技能目录>
python scripts/preflight.py --config config.json
```

六项全绿（`OK` / `INFO` / `SKIP`）才算装好。看到 `FAIL` 先修，不要带着问题开工。

想更彻底一点，跑一遍脚本回归测试（9 项，约 10 秒）：

```bash
python -m unittest discover -s tests -v
```

---

## 四、连上画布（最容易漏的一步）

**MCP 工具出现在列表里 ≠ 已经连上网页画布。** 这两步都要做：

1. **挂载 MCP**（在 Agent 的 MCP 配置里加）：

```json
{
  "mcpServers": {
    "infinite-canvas": {
      "command": "npx",
      "args": ["-y", "@basketikun/canvas-agent@latest", "mcp"]
    }
  }
}
```

Claude Code / Codex 用户可以直接：

```bash
claude mcp add --scope user --transport stdio infinite-canvas -- npx -y @basketikun/canvas-agent@latest mcp
codex mcp add infinite-canvas -- npx -y @basketikun/canvas-agent@latest mcp
```

2. **连本地桥**：终端跑 `npx -y @basketikun/canvas-agent@latest`，记下输出的 `Local URL` 和 `Connect token`，然后在**画布网页右上角点 Agent**，填进去。

3. **验证**：让 Agent 调一次 `canvas_get_state`，能返回节点列表才算真连上。

---

## 五、怎么用

装好之后不需要记命令，直接用自然语言提需求，例如：

- 「照着这条视频做一版，30 秒，竖屏」+ 参考片
- 「用这个剧本出一集，10 个镜头」
- 「把上次的《XXX》第 3 集做出来」

Agent 会自己按七段流程推进。你需要在几个验收点做判断：角色资产表、选帧、成片验收。

**完整的流程、判真规则和踩坑结论都在 `SKILL.md` 与 `references/` 里，Agent 会自己读，你不用先背。**

---

## 六、开始前必须知道的十件事

1. **开工前先对齐四项开关与台词脱敏（默认纯净画面）。** 拆解完参考片后，先确认选角映射、喜剧/情绪风格、**是否加字幕/后期花字/AI 角标**、音频路线以及粗口/敏感词谐音替换；电影写实画风默认纯净，不擅自叠多余贴纸或角标。

2. **生成阶段零文字、零 BGM；纯配乐与舞蹈动作迁移片直通原音轨。** 视频里不会烧字幕，也不会配乐；因 H3 `BasicGuider (cfg=1)` 无负面分支，定机位优先用正面锁定句勿堆长串否定清单；无对白纯配乐片与舞蹈动作迁移片在后期直接丢弃 H3 音轨、无损直通原片音轨。

3. **真实地标先实证、固定场景定锚锁位、因果链不割裂。** 现实城市地标严禁纯文字盲生（必出建筑幻觉），先拉真实高清实拍图再用 `qwen-image-2.1` 挂参考重绘；同一室内/吧台多镜以 1 张定锚成帧作底图防角色站坐/左右瞬移；喜剧动作桥段按 0.5s 密抽帧拆清因果链，强因果优先用 6–8s 单镜拍完。

4. **时长拿不到整秒，`seconds: 15` 不可直接用。** H3 按 `17k+5` 帧走（4s→4.458s，5s→5.167s，14s→14.375s，15s 溢出至 15.083s 越上限），**每镜会多出 0.2–0.5 秒**，靠后期裁剪气口或轻微提速压回来。

5. **声音克隆双引擎：≥24kHz 全频干声 + 禁写冲突声线词。** 参考音色须切 3–10s ≥24kHz 无 ID3 头的纯净干声（勿压 16kHz 丢高频）；**Qwen3-TTS（`base`）**10–15s 极速 1:1 贴脸适合平稳/冷面旁白，**H3 Ref2VA（`<Audio 1>`）**情绪起伏与爆发力更强（提示词严禁叠加与原声矛盾的音色形容词）。

6. **画布按三区泳道排版，图/视双线并行 + 阶段预览。** 开工即按「顶部资产区 + 中部每镜一行主泳道 + 右侧归档区」落位，零重叠、随手清废节点；首批首帧验收完立刻入队 H3 视频与后续生图并行，≥10 镜项目边跑边出阶段预览版。

7. **判定成败只看 bytes；连线扇出最多 4 个且副本禁空节点。** 页面提示「生成已中断」多数是假报警，**重推前先查 `bytes > 0`**；建扇出副本必须完整复制 `storageKey + content + images` 元数据；大视频/4K 原图若 `filePath` 建空节点则人工拖入网页画布；`qwen` 改图宕机时可由 `moss` 资产直挂 H3 Ref2VA 降级出片。

8. **防崩脸、运镜词典与 Ref2VA 超时边界。** 实测画布 `vquality: "1080"` 本质仅 768p 级（`736×1344` / `1344×736`，比 720p 仅多 12.6% 像素，锐度几乎持平），日常统一用 `"720"`；防崩脸靠构图避小正面脸 + 收敛运镜 + `videoPreset: "final"`（20 步）；焦段与 11 种运镜见 `references/camera-lexicon.md`；10s 720p 参考视频动作迁移逼近 30 分钟超时线，须先 4s 验脸再单条独享队列。

9. **双人对话优先拆正反打防抢词。** 前景角色占画幅过大时极易把他人台词安到自己嘴上，重要对白拆单人正反打；画外音须显式锁画面人物全程紧闭双唇静音。

10. **交付前必过 Stage 5.5 导演级主动自审。** 复刻片必做 **0.5s 步长原片 vs 成片同屏对照** + 逐镜三帧 & 人脸 1:1 放大 + 切点前后 0.3s 微修（切净起手闷响、防尾字截断）+ 音轨实听，成片同步交付至用户可见目录（如 `~/Movies/AIGC/`）。

---

## 七、出问题怎么办

| 现象 | 先查什么 |
|---|---|
| 提交后什么都没发生 | 模型 ID 是不是写死了 → 用 `workbench_*_get_config` 读当前值 |
| 画布工具调用成功但没反应 | MCP 挂了但网页没连 → 回到第四节第 2 步 |
| 收片收到错图 | `state.json` 里节点有没有 `storageKey`；跑 `collect_blobs.py` 看 stderr 告警 |
| 字幕是方块/乱码 | 中文字体没探到 → `preflight.py` 第 6 项 |
| 成片比参考片长 | 每镜的帧网格多出 0.2–0.5 秒 → Stage 6 用 `setpts` 压缩，同时**字幕时间轴要重排** |

先跑 `preflight.py`，它通常能直接指出问题在哪。搞不定找维护者，附上 `preflight.py` 的完整输出。

---

## 八、目录说明

```
SKILL.md              七段流程 + 硬规则（Agent 主入口）
config.example.json   配置模板（复制成 config.json 使用）
requirements.txt      Python 依赖
references/           各段细则：分镜、H3 参数、焦段与 11 种运镜词典、装配自审、画布操作、断点续跑
references/h3/        H3 提示词工程手册（按任务分章加载）
scripts/              五个辅助脚本
tests/                9 项回归测试
```

---

## 九、已知限制

- **手册基于 2026-08-31 的官方文档快照**。官方字段/参数更新后需要重新核对 `references/h3/90-official.md`。
- **帧网格表 11–14 秒档为推算值**，首次跑到这些档位请核对返回的 `durationMs`。
- **清晰度实测上限约 768p（非真 1080p）**：同首帧 A/B 实测表明，传 `vquality: "1080"` 实际仅输出 `736×1344`（横 `1344×736`），比 `"720"`（`704×1248` / `1248×704`）仅多 12.6% 像素且锐度几乎持平；日常推荐全片统一使用 `"720"`。
- **手册里的并发/扇出数字是某一时刻的观测值**，渠道升级后要重测，不要当常量。

---

## 十、致谢与开源项目

本技能的完整流水线基于以下优秀的开源项目与社区生态构建，特此致谢：

- **[@basketikun/infinite-canvas](https://github.com/basketikun/infinite-canvas)**（by @basketikun）— 提供开源无限画布工作台与 `@basketikun/canvas-agent` MCP 桥接能力，是本流水线的画布编排与资产交互底座。
- **[@MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3)** — 提供 MiniMax H3 开源音画视频生成模型及官方提示词规范（`references/h3/` 基于其官方文档整理）。
- **[ComfyUI](https://github.com/comfyanonymous/ComfyUI)** / **[Comfy-Org](https://github.com/Comfy-Org)** — 提供底层工作流推理引擎与官方模型模板生态。
- **[FFmpeg](https://github.com/FFmpeg/FFmpeg)** & **[Pillow](https://github.com/python-pillow/Pillow)** — 提供音视频分析、字幕压制、联系表生成与后期成片装配能力。

