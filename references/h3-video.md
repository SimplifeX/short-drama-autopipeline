# Stage 5：H3 视频生成（原生音画）

> **提示词编写规范（按需加载）**：编写 H3 提示词前，先打开本技能内置路由索引 [`references/h3/00-index.md`](./h3/00-index.md)（普通 I2VA 读 `10-structure.md` + `20-dialogue.md`，多参考读 `30-ref2va.md`，排查返工读 `50-qa.md`，官方边界查 `90-official.md`）；涉及**焦段控制（20/50/85mm）与 11 种专业运镜写法**请加载 [`references/camera-lexicon.md`](./camera-lexicon.md)，再结合本页画布 MCP 参数与实测结论执行。

## 提交模式与首帧挂载校验

用 `canvas_generate_video`，首帧挂载两件事同时做：

1. `referenceNodeIds: [<首帧图片节点ID>, <提示词文本节点ID>]`（**图片在前**）；
2. `prompt` 传 composerContent 的 token 串（`@[node:<图片ID>]\n@[node:<文本ID>]`）。

**可执行三步首帧挂载校验**（任一不满足即判定“未挂上”，撤销重提）：

1. 提交参数中 `prompt` 字段以 `@[node:<首帧图片节点ID>]` 开头，与 `referenceNodeIds[0]` 一致；
2. 调一次 `canvas_get_state`，确认新建 video 节点的 `metadata.references` 非空且包含首帧图片节点的 `image:<storageKey>`；
3. 调 `generation_get_status`（或核查节点 `metadata.prompt`），确认任务提示词中出现 `图片1` 字样（只提文本会被上游当纯 T2V）。

## 参数基准

```
model: <渠道>::minimax-h3（从 workbench_video_get_config 实时读取）
seconds: 4–15s（官方硬上限；默认值见 config.limits.max_seconds=15）
vquality: "720"（默认主力，1248×704 / 704×1248；注：填 "1080" 并非真 1080p，实测本质仅 768p 级 1344×736 / 736×1344）
videoMode: "frames"（首尾帧模式）或 "reference"（全能参考模式，支持挂 <Audio 1> 克隆音色）
videoPreset: "default"（文戏/常规默认，12步基础LoRA）/ "action"（武打/高动态，14步武打LoRA）/ "final"（定稿精修，20步）
generateAudio: true, watermark: false
```

- **分辨率实测真相（720p vs 所谓 1080p = 768p）**：同首帧、同提示词单变量 A/B 实测表明，画布 `vquality: "720"` 输出 **`704×1248`（横 `1248×704`）**，而填 `vquality: "1080"` 实际仅输出 **`736×1344`（横 `1344×736`）**——本质只是 H3 原生约 **768p 上限档**（总像素仅比 720p 多 **+12.6%**，距离真 1080p 差一半以上，中后段 Laplacian 锐度方差 `1.00x–1.02x` 肉眼几乎无代差）。因此**全片默认统一使用 `vquality: "720"`**（稳快且尺寸统一、免去混剪缩放损耗）；解决崩脸应优先靠**极小远景改背影构图 + 去遮嘴/收敛转头 + 按需使用 `videoPreset: "final"`（20 步精修）**，不要寄希望于“假 1080p”。
- **时长上限说明**：官方 H3 手册（`references/h3/90-official.md`）明确单次输出硬上限为 **4–15 秒**。尽管部分渠道/工作台 UI 开放到 `4–30s`，但 `15–30s` 属渠道扩展且未经官方承诺，**默认禁用**（除非用户显式要求并先单镜实测）。
- **并发与双线并行**：默认并发上限 `config.limits.video_concurrency = 3`，第 4 条可能直接报「请求失败」；实行**「完成 1 条立即补位 1 条」**滚动推进，且与 Stage 3/4 后续首帧生成并行，每次收片立刻更新 `state.json`。

## 17k+5 帧网格换算表（24 FPS）

H3 输出帧数遵循 `frames = 17k + 5`（24 FPS）；整数入参秒数按 `ceil(24t)` 换算后向上落至最近的 `17k + 5` 网格。以下列出 4–15s 范围内的全部网格与入参映射（标 ✅ 为实测画布 `durationMs` 精确命中的档位，11–14 为按实测规则推算值）：

| k | frames | 实际秒数 | 整数 `seconds` 入参 | 状态 |
|---|---|---|---|---|
| 6 | 107 | **4.458s** | `4`（96 帧）→ 4458ms | ✅ 已实测 |
| 7 | 124 | **5.167s** | `5`（120 帧）→ 5167ms | ✅ 已实测 |
| 8 | 141 | 5.875s | —（入参 `6` 落至 k=9） | 整数秒不可达 |
| 9 | 158 | **6.583s** | `6`（144 帧）→ 6583ms | ✅ 已实测 |
| 10 | 175 | **7.292s** | `7`（168 帧）→ 7292ms | ✅ 已实测 |
| 11 | 192 | **8.000s** | `8`（192 帧）→ 8000ms | ✅ 已实测 |
| 12 | 209 | 8.708s | —（入参 `9` 落至 k=13） | 整数秒不可达 |
| 13 | 226 | **9.417s** | `9`（216 帧）→ 9417ms | ✅ 已实测 |
| 14 | 243 | **10.125s** | `10`（240 帧）→ 10125ms | ✅ 已实测 |
| 15 | 260 | 10.833s | —（入参 `11` 落至 k=16） | 整数秒不可达（推算） |
| 16 | 277 | **11.542s** | `11`（264 帧） | 推算（首跑需核对 `durationMs`） |
| 17 | 294 | **12.250s** | `12`（288 帧） | 推算 |
| 18 | 311 | 12.958s | —（入参 `13` 落至 k=19） | 整数秒不可达（推算） |
| 19 | 328 | **13.667s** | `13`（312 帧） | 推算 |
| 20 | 345 | **14.375s** | `14`（336 帧） | 推算（官方 ≤15s 最大可用档） |
| 21 | 362 | **15.083s** | `15`（360 帧） | ⚠️ **超 15s 硬上限，禁用** |

**三条关键结论**：
- **拿不到 4.0 秒整**：最短合法档为 `4.458s`（k=6），按 4s 切分镜必然多出约 `0.46s`，需在 Stage 6 裁剪气口或提速消化。
- **`seconds: 15` 不可用**：360 帧向上落到 k=21 = 362 帧 = `15.083s`，越过官方 15s 硬上限（可能导致提交被拒或超限）。贴近上限请传 **`seconds: 14`**（→ `14.375s`）。
- **k=8 / 12 / 15 / 18 整数秒不可达**：对应帧数会被向上顶至下一档网格，排分镜时长时直接按可达档估算。

## 提示词结构（结构化模板）

从 `characters.json` 程序化读取 `{voice_anchor}` 填入模板，**禁止靠记忆手写或改写声线描述**：

```
For the target video, at 0.00 seconds into the target video <Picture 1> is fully referenced as the FIRST frame.

integrated_multimodal_description: [Shot 1] <画面+动作+台词时序描述>。
The voice comes from <说话人位置描述>, <角色身份描述>, {voice_anchor} (S1): <d>[Chinese] 台词原文。</d>
<S2>: <d>[Chinese] 第二句。</d>
<动作收尾描述>。Locked-off camera with only a very slight handheld breath, no zoom, no dolly, no cut.

overall_soundscape: <环境声描述>

non_diegetic_music: N/A

No on-screen text, no subtitles, no captions, no watermark.
```

## 声线锚（音色控制的全部实测结论）

- **结构化存储 + 脚本填充**：在 Stage 1 把每个角色的 `voice_anchor` 和 `voice_ref_hz` 写入 `characters.json`，Stage 5 从 JSON 填充，Stage 6 用 `f0_check.py --characters characters.json --role <角色名>` 闭环验收。
- **声线锚写在 `<d>` 标签外**：如 `a man in his late forties with a short black beard and a deep, resonant, heavy chest voice, low-pitched and unhurried`；`<d>` 内只放语言标签与台词原文。
- **同一角色跨镜必须逐字相同**：实测同一角色写 `A young man's voice` → 254Hz；改写 `late forties, deep resonant heavy chest voice` → 120–158Hz。换词等于换人。
- **H3 音高跟台词表演能量走，不由首帧嘴型决定**（实测改嘴微张首帧后音高不变）：惊叹句（「快看啊！」）必然偏高。参考片原声本就高时，高音是忠实复刻不是 bug——**改音色前先量参考片**（`scripts/f0_check.py`）。
- 群像合呼（山呼万岁类）写 `dozens of voices in unison, deep and powerful, drawn out, echoing`。

## 声音克隆双路线（已实测）

当用户提供了目标角色参考音色（视频或音频）时，优先走音色克隆而非纯文字声线描述：

1. **纯净参考样本预处理（必做，严禁压成 16kHz）**：用 ffmpeg 截取 **3–10 秒**无明显背景乐的纯净干声，**采样率至少保留 `24000 Hz`（24kHz 全频段）**以保住脆亮高频与鼻音特征（实测 16kHz 电话音质会导致小浣熊等特色音色严重失真），并**彻底剥离 ID3 元数据头**防解析异常：
   ```bash
   ffmpeg -y -i ref_source.mp4 -ss <start> -t <dur> -vn -ac 1 -ar 24000 \
     -map_metadata -1 -write_id3v1 0 -id3v2_version 0 -b:a 128k ref_clean.mp3
   ```
2. **挂 `<Audio 1>` 严禁叠加冲突声线形容词**：走 H3 Ref2VA 克隆时，提示词中只锁死 `<Audio 1>` 并描述情绪、语速、咬字与停顿，**绝不可同时写与原样本打架的音色词**（反例：给脆亮带鼻音的小浣熊原声写了 `"raspy, gravelly"` 沙哑大叔词，直接把克隆音色拉跑偏！）。
3. **按喜剧/演出风格选择克隆引擎**：

| 引擎与调用方式 | 速度与音色特征 | 最佳适用场景 | 注意事项 |
| :--- | :--- | :--- | :--- |
| **路线 A：Qwen3-TTS 克隆**<br>`canvas_generate_audio`：`audioProvider="qwen3tts"`, `audioTtsMode="base"`, 传 `audioRefFilePath`（自动导入建节点并连线）或 `referenceNodeIds` + 可选 `audioRefText` | **10–15 秒**极速出音；音色颗粒感与语速与原样本 **1:1 极度贴脸** | 冷面笑匠、一本正经科普旁白、低成本快速全片换轨 | 会忠实继承参考音频底色（参考样本含钢琴/底噪会被带入），切样本务必选纯干声；复用节点可先用 `canvas_create_node(nodeType="audio", filePath="...")` 导入 |
| **路线 B：H3 Ref2VA 克隆**<br>`canvas_generate_video`：`videoMode="reference"`，挂载参考音频节点并在提示词中以 `<Audio 1>` 绑定说话人 | 与画面同步渲染；**情绪起伏、高低音反转与破音咆哮张力极强** | 强情绪爆发流（前深沉 emo → 后骤然激昂咆哮）、需要画内精准口型同步的关键镜 | 偶发单段漂移偏轻（如长批合成中某一段失真），直接新建独立参考音频节点单段重出即可；也可仅拿 Ref2VA 合成纯净分句干声再剪辑对轨；禁止写冲突声线形容词 |

## Ref2VA 视频动作迁移与改图故障降级

- **参考视频动作迁移（如手势舞换人 / 换背景）**：
  - `videoMode: "reference"` 同时挂目标人物图 + 跳舞参考视频可实现极高还原度换人与换景；
  - **30 分钟超时陷阱**：输入 `1080p ~10s` 参考视频（或叠加 4K 原图）跑 `10s 720p` 全能参考时，全注意力算力开销逼近 **25–35 分钟超时线**，多条并发极易排队超时。**稳妥策略**：先跑 `4s` 快速验脸/动作 → 确认满意后 `10s` **单条独享队列**（若算力紧张改 `9s 720p`、`10s 480p` 或分段 `5s+5s` 拼接）；
  - **伴奏处理**：H3 会生成随机欢快 BGM 而非 1:1 复刻原曲，Stage 6 直接将**原跳舞视频的无损原声伴奏**压回成片即可。
- **生图改图通道故障时的 Ref2VA 直出降级**：当画布 `qwen-image-2.1` 多参考改图接口报错而 `minimax-h3` 正常时，可直接将 Stage 2 的 `moss` 角色三视图 + 场景图挂载至 H3 `videoMode: "reference"` 跳过静态首帧直出视频（已在《猫和老鼠·漫威复古版》全 9 镜验证通过）。

## 生成阶段红线与防穿帮规范

- **零文字与 `BasicGuider (cfg=1)` 负面词避坑**：不烧字幕、不加水印、不出标题。注意 H3 无传统负面提示词分支，定机位与画面描述优先用正面锁定句（如 `Static locked-off tripod camera`），勿堆砌长串 `no pan, no tilt, no zoom...`；若末尾 `No on-screen text...` 偶发反噬烧出原生中文字幕或乱码，**改用纯正面干净画面描述**（如 `clean uncropped cinematic cinema frame`）重出，并在 Stage 5.5 三帧核验清零。
- **不出 BGM 与纯配乐片原则**：声音后期制作；`generateAudio: true` 只指台词原生音频。**重要实测**：在无对白唯美画面下，即使写了 `non_diegetic_music: N/A`，H3 仍可能自动渗入微弱钢琴/古筝旋律导致与原片配乐调式冲突——因此**无对白纯配乐复刻片与舞蹈动作迁移片在 Stage 6 直接丢弃 H3 音轨，纯净直通原片无损音轨（或独立 BGM）**。
- **物理因果链单镜连贯与道具常驻**：强因果喜剧/动作桥段（如踹飞撑窗木棍 → 提拉窗砸落夹颈 → 吐长舌）用 **1 条 6–8s 单镜**连贯拍完，避免切镜割裂因果；被隐藏/露出的道具（如浸在水底的盘子）须写死从首帧即存在，防止模型凭空刷道具或反重力倒吸。
- **说话人防抢词（高频返工点）**：
  - 双人同框且前景角色占画幅过大时，H3 极易把画外或另一人的台词安到前景角色嘴上；**重要对白优先拆成正反打单人镜**（A 镜单人说上句 → B 镜单人回下句）。
  - 开场第一句主角说话必须给主角正脸镜头建立身份。
  - 必须使用画外音/旁白时，在提示词中**显式约束画面内所有人物全程紧闭双唇、静音纯表情表演**（`mouth tightly closed, silent, not speaking`）。
- **防崩脸运镜、幅度词表与物理光源起点**：
  - 中近景人物**避免遮嘴动作**（如咬食物遮挡嘴唇）并**收敛大幅快速转头**，保持眉眼鼻唇稳定；运镜幅度/速度只用 `small`/`large` 与 `slow`/`fast`，中档直接省略（详见 `references/camera-lexicon.md`）。
  - 涉及发光流、水流、能量射线等特效时，**写死起点为角色身体具体部位**并强调背景天体/月亮保持静止无光束，防止模型误将满月或背景灯当发射源（如“月亮发激光”穿帮）。
- 监控体裁的 OSD 时间戳、机位名、字幕卡、档案卡全部**后期叠加**，不算违规。

## 收片

- 画布前端轮询/拉取超时问题已解决，生成完成后节点会自动更新为 `status: success` 并写入 `metadata.bytes > 0` 与 `durationMs`；切勿在生成中删节点重推。
- 判定只看视频节点 `metadata.bytes > 0`；收片用 `scripts/collect_blobs.py`（默认 `--minutes 0`）或按 `config.gateway` 走网关兜底通道（见 `references/canvas-ops.md`）。
- 收片后立刻将 `video_bytes`、`duration_ms` 回写 `state.json`，并立即进入 Stage 5.5 逐镜三帧 + 音轨实听严审。

## 已验证的能力边界

| 能力 | 状态 |
|---|---|
| i2v 首帧驱动（720p / 768p） | ✅ 主力通道，按首帧比例自动定画布；默认统一用 `720`（`704×1248` / `1248×704`）；传 `1080` 本质仅 768p 级（`736×1344` / `1344×736`，仅 +12.6% 像素，非真 1080p）；支持 `default`/`action`/`final` 预设 |
| 原生台词+音轨 | ✅ mp4 自带 aac 32kHz；双人镜易抢词需拆正反打或锁闭嘴 |
| Qwen3-TTS 音色克隆 | ✅ `canvas_generate_audio`（`audioProvider="qwen3tts"`, `audioTtsMode="base"`, `audioRefFilePath` 或 `referenceNodeIds` + `audioRefText`），10–15s 极速 1:1 贴脸，适合平稳/冷面旁白 |
| H3 Ref2VA 音色克隆 | ✅ `canvas_generate_video`（`videoMode="reference"` 挂 `<Audio 1>`），强情绪起伏与爆发力，适合反转咆哮戏 |
| 多人大场面 | ⚠️ 人群规模控制不住，只会往「更多更密」走；同一首帧两次生成的人群密度都不同 |
| fl2va 首尾帧 | ⚠️ 网关通、画布 MCP 建不出、内容必须同源（两次独立出图布局必不一致，中途穿帮）。用途限于跨镜衔接（截上一镜尾帧当下一镜首帧），**不要用于单镜内动作控制** |
