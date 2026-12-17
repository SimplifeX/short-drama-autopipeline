# 画布与网关操作规范（MCP 通道）

适用于无限画布（目标域名通过 `config.json` 的 `canvas.origin` 配置）的全部 MCP 调用。所有结论均为实测。

## MCP 安装与画布连接（若当前环境未接入 MCP）

如果当前会话没有 `canvas_*` / `workbench_*` 工具，先按以下方式安装并连接 `infinite-canvas` MCP（依赖 Node.js / `npx`）：

1. **配置 MCP 服务**（Stdio 模式，命令：`npx -y @basketikun/canvas-agent@latest mcp`）：
   - **Antigravity**（`~/.gemini/config/mcp_config.json`）或通用 MCP JSON 配置：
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
   - **Claude Code**：`claude mcp add --scope user --transport stdio infinite-canvas -- npx -y @basketikun/canvas-agent@latest mcp`
   - **Codex**：`codex mcp add infinite-canvas -- npx -y @basketikun/canvas-agent@latest mcp`
   配置后刷新 MCP 服务或新开对话即可加载全部画布工具。
2. **连接本地画布网页**：
   - 在终端运行 `npx -y @basketikun/canvas-agent@latest`，记录输出的 `Local URL`（如 `http://127.0.0.1:17371`）与 `Connect token`。
   - 在画布网页右上角点击 **Agent**，填入上述地址与 token 完成连接。
3. **验证连通态**：MCP 工具出现在列表里 ≠ 已连上网页。必须实测调用一次 `canvas_get_state` 成功返回节点列表，才算真正连通。

## 提交前必做

- **先读配置再提交**：`workbench_image_get_config` / `workbench_video_get_config` 拿当前模型 ID（形如 `<渠道ID>::moss-image`、`<渠道ID>::qwen-image-2.1`、`<渠道ID>::minimax-h3`）。渠道会换，写死旧值会静默不启动。
- **查队列空闲**：`generation_get_status`（scope=canvas）确认 running 数量；默认视频并发上限 `config.limits.video_concurrency = 3`，第 4 条可能直接报「请求失败」。

## 节点操作模式（`canvas_apply_ops`）

一条 `apply_ops` 携带多组操作，标准三件套：

```
1. add_node  text   → 提示词正文（metadata.content）
2. add_node  config → 生成配置（model / size / count / references / composerContent="@[node:<文本节点ID>]"）
3. connect_nodes + run_generation(mode, nodeId, prompt="@[node:<文本节点ID>]")
```

- config 的 `references` 传 storageKey 数组（`image:<key>`），同时从 image 节点 `connect_nodes` 连到 config，双保险。
- 修改节点用 `update_node` 的 **`metadata` 字段**（`patch` 实测不生效）。
- 一批 `apply_ops` 的返回 JSON 是全画布状态（很大，会落盘到客户端 tool-results 文件），用 `jq` 或 Python 按需查，校验连线数与 references 数量是否与预期一致。

## 画布三区泳道矩阵规范（易读性硬要求）

开工建节点即按固定坐标落位，**不要先乱堆最后再收拾**，确保用户打开网页画布即可从上到下、从左到右看懂全部依赖关系：

1. **区域一｜顶部基准资产区（如 `y = 0 ~ 880`）**
   - 每项角色/场景资产占一行，左侧放行标签卡；从左到右：`提示词 → moss 配置 → 资产原图(2张) → 供下方分镜复用的扇出副本`。
2. **区域二｜中部主流程泳道矩阵（每镜一行，行距 ≥ `520px`）**
   - 顶部放列步骤表头，每行左侧放镜号标签卡（标注镜号与状态）；每行严格从左到右对齐 7 列：`① 分镜词 → ② 分镜配置 → ③ 首帧备选 → ④ 选定首帧 → ⑤ 视频词 → ⑥ 视频配置 → ⑦ 当前成片视频`（若为复用首帧的返工镜，仍对齐落在对应镜号行）。
3. **区域三｜右侧旧版归档区（或即时清理废节点）**
   - 被优化首帧或重出精修版替换的初版节点**同行靠右收纳**保留追溯，或按用户偏好直接删除；**报错废节点与空节点必须随手清理**，保证全画布零重叠、零报错残渣。

## 图/视双线并行与阶段预览调度

生图与视频推理不共享阻塞队列，**严禁干等全部首帧出完才提交第一条视频**：
- Stage 3/4 首批（≥3 镜）首帧验收固化后，立即按并发上限（默认 3）推入 Stage 5 H3 视频队列，同时继续生成剩余分镜首帧；
- 视频队列采用**「完成 1 条 → 立刻收片校验 → 立即补位 1 条」**滚动推进，缩短整体交付耗时 40% 以上；
- **长片阶段预览**：超过 10 镜的多镜头项目，首批核心镜头（如前 8–10 镜）落盘后即顺手合成一版**抢先预览版**发给用户把关方向，同时继续跑余下镜头。

## 已知坑与判真规则

1. **连线扇出上限（`config.limits.fanout`，默认 4）与防空副本铁律**：同一 image 节点连到第 5 个 config 时静默拒绝（返回 200 但连线不存在）。解法：`add_node` 建副本 image 节点分担连线时，**必须完整复制原资产节点的 `storageKey`、`content`（当前有效 blob URL）与 `images` 完整元数据**（只填 `storageKey` 会被画布识别为空节点导致后续分镜彻底丢失参考！），建完立即查节点确保 0 空节点。
   - 上传本地图片附件作参考图时，统一用 `canvas_create_attachment_nodes`，严禁自建空图片占位节点；
   - 导入本地参考音频时，用 `canvas_create_node(nodeType="audio", filePath="<绝对路径>")`，或在 `canvas_generate_audio` 中直接传 `audioRefFilePath` 自动导入并连线；
   - **大体积本地视频 / 4K 原图导入兜底**：若 `canvas_create_node(filePath=...)` 导入 MB 级参考视频或 4K 原图时生成空节点，不要反复空撞，直接请用户将文件拖入已打开的网页画布，再由 Agent 接管读取节点 ID 并连线。
2. **改图通道异常时的降级路径**：若 `qwen-image-2.1` 多参考改图（`n_refs > 0`）持续报 `改图失败：` 而同渠道 `minimax-h3` 视频健康，可绕开静态首帧改图，直接将 Stage 2 的 `moss` 资产挂入 H3 `videoMode: "reference"` 直出视频（并控制并发防上游 OOM）。
3. **页面刷新中断生成**：任务报「页面刷新后生成已中断，请重新生成」——多数时候服务端已完成或正在跑。**重新提交前先查节点 bytes**：`canvas_get_state` 查 image 节点 `.metadata.images[].bytes` 或 video 节点 `.metadata.bytes`，`bytes > 0` 就直接收片，不要重跑（曾误删过两条已成功的视频）。
4. **视频轮询与拉取**：画布前端轮询/拉取超时问题已解决，生成完成后节点会自动同步为 `status: success` 并写入 `bytes`、`durationMs` 等字段；判定收片仍以 `bytes > 0` 为准。
5. **succeeded / 失败误报**：网关已受理但画布标失败、或前端标成功但字节为 0 的情况仍需防备。判定只看 `bytes > 0` / 网关日志。
6. **视频挂首帧三步校验**：只 `connect_nodes` 不计入 references。`canvas_generate_video` 提交时 `referenceNodeIds` 必须图片在前、文本在后，且 `prompt` 以 `@[node:<图片ID>]` 开头；提交后必须用 `canvas_get_state` 校验 video 节点的 `metadata.references` 包含 `image:<storageKey>`，并确认任务 prompt 出现 `图片1`（见 `references/h3-video.md`）。
7. **返回体超大**：`canvas_get_state` / `apply_ops` 常超 100KB，客户端会自动落盘到工具结果目录（具体路径由宿主客户端决定，可在 `config.tools.tool_results_dir` 记录），用 `jq` / Python 按需查询，不要整读。

## 收片（跨平台浏览器 IndexedDB blob）

画布生成产物缓存在浏览器 IndexedDB blob 目录中。不要在脚本或命令里写死本机路径，统一用 `scripts/collect_blobs.py` 自动探测或通过配置指定：

```bash
python3 scripts/collect_blobs.py \
  --state <canvas_get_state落盘JSON> \
  --out build/shots \
  [--config config.json] \
  [--origin <canvas.origin>] \
  [--blob-dir <显式路径>] \
  [--minutes 0]
```

- **路径解析优先级**：`--blob-dir` > 环境变量 `CANVAS_BLOB_DIR` > `config.json`（`canvas.blob_dir`）> 跨平台自动探测 macOS / Windows / Linux 的 Edge & Chrome IndexedDB 目录（可自动从 `state.json` 的 blob URL 提取域名；未指定 `--origin` 且命中多个站点目录时会打印提示）。
- **防串图与副本兼容**：脚本递归扫描目录（不依赖固定 `1/*/*` 层级），先按 `storageKey` 复用已认领的 blob（兼容画布扇出副本共享同一 `storageKey`），不同 `storageKey` 但同字节数时再按 `size -> 文件列表`（mtime 降序）消费式弹出；默认 `--minutes 0` 不限时间窗，`--min-bytes` 过滤项会显式打印提示，真缺片则返回非零退出码并输出诊断信息。
- **`storageKey` 口径**：实测画布 `state.json` 中节点 `storageKey` 原值已带 `image:` / `video:` 前缀，manifest 与提交 `references` 直接原样复用，勿重复拼接前缀。

## 直连网关（可选兜底通道）

若部署了自建网关，请在项目 `config.json` 中配置 `gateway.host`、`gateway.port`、`gateway.token_file`、`ssh_alias`、`tools.comfyui_output`（模板见 `config.example.json`）：

- 查任务：`curl -H "Authorization: Bearer $(cat <config.gateway.token_file>)" http://<config.gateway.host>:<config.gateway.port>/v1/videos/<gid>`
- 查日志：通过 `ssh <config.ssh_alias>` 检查网关日志中的 `VIDEO` 受理/排队/失败记录
- ComfyUI 产物目录：见 `config.tools.comfyui_output`
- **分辨率坑**：`fl2va` 直连不传 size 时默认 **1344×768**，与画布出片常见 `1248×704` 不一致；调用时须显式传 size，且 Stage 6 装配脚本入口已强制校验全部分镜尺寸一致。

## 模型能力速查

| 模型 | 能力 | 挂参考 | 特点 |
|---|---|---|---|
| moss-image | 出图 9:16 / 16:9（864×1536 / 1536×864） | ❌ 带 references 直接失败 | 结构遵从强、织物/面部好，适合资产三视图与分区域场景图 |
| qwen-image-2.1 | 出图 | ✅ 多参考 | 角色一致性高，分镜首帧主力 |
| minimax-h3（视频） | 视频 + 原生音画 | ✅ `frames`（首尾帧）/ `reference`（全能参考，支持 `<Audio 1>` 克隆） | 官方单次上限 4–15s；默认统一用 `vquality: "720"`（`704×1248`/`1248×704`），传 `"1080"` 本质仅 768p 级（`736×1344`/`1344×736`，仅 +12.6% 像素，非真 1080p）；支持 `videoPreset: default/action/final`；默认并发 3 |
| qwen3-tts-1.7b-base（音频） | TTS 与声音克隆 | ✅ `audioRefFilePath` 或 `referenceNodeIds` + 可选 `audioRefText` | `canvas_generate_audio`（`audioProvider: "qwen3tts"`, `audioTtsMode: "base"`），10–15s 极速 1:1 贴脸克隆，适合平稳/冷面旁白 |
