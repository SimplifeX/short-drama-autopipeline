# Stage 0–4：拆解、资产表、资产出图、参考分镜、选帧

## Stage 0 拆解参考片与开工确认

拿到参考片先量四个维度，完成开工确认并产出分镜表（`spec.md`）与 `state.json`（见 `references/resume.md`）：

1. **基本参数**：`ffprobe` 取 duration / 分辨率 / 帧率 / 音轨。竖片 9:16、横片 16:9，成片画幅跟参考片。
2. **切点与物理因果链（0.5s 密抽帧核清机关）**：`ffmpeg -i ref.mp4 -vf "select='gt(scene,0.25)',showinfo" -f null -` 提取切点，并按 **`0.5s` 步长抽帧**核对关键喜剧/动作桥段（切忌靠稀疏抽帧脑补机关——曾把“提拉窗陷阱”误看成“宠物门板”）。逐镜写明**「物理因果链：初始状态 → 触发动作 → 物理结果 → 表情反应」**，强因果桥段优先规划为 **1 条 6–8s 单镜连贯演完**，严禁只照搬结果表情而漏掉起因。
3. **台词与合规脱敏前置**：`ffmpeg -i ref.mp4 -vn -ac 1 -ar 16000 ref.wav` → 语音转写全量校对，按角色归档台词（一字不差）；同时**主动筛查粗口、攻击词、荒诞金额与潜在平台敏感词**，开工前与用户一次性定死谐音替换（如「他妈→特么」「混蛋→扎啤」），避免全片出完再返工 4–5 镜视频。无对白纯配乐片则标注配乐高潮切点与原片响度。
4. **笑点/美学配方与在地文化核验**：一句话总结这条片的机制（如「身份错位连击」「反转戳破体面」「微观少女 × 巨物奇观」）。若涉及**城市文旅/真实地域复刻**，严禁“套原片皮”敷衍，须逐镜替换为纯血本地文化意象与真实地标。
5. **开工前四项确认**（二创换角/改编必问，避免闷头跑完大返工）：
   - **角色选角与映射**：沿用原角还是换 IP/换载体；
   - **情绪与喜剧风格**：平稳冷面吐槽 vs 强情绪爆发反转；
   - **画面纯净度与台词脱敏开关**：是否加底部中文字幕/后期花字/AI 角标（电影写实风默认纯净），以及敏感词谐音改法；
   - **音频路线**：用户提供参考音频克隆（Qwen3-TTS 还是 H3 Ref2VA）、H3 声线描述原生音画，还是纯配乐直通。
6. **空间/轴线/道具与地标实证锁定表**：在 `spec.md` 中提前写死全片方向轴线（如车辆统一车头朝左）、多区域空间划分（前排 vs 后排）、固定座次（谁坐左谁坐右）、核心道具初始状态（如浸在水底的盘子从第 0 帧即在场），以及待实证的**真实地标清单**。

**验收门**：分镜表每镜有「时长 / 画面内容与因果链 / 台词（已脱敏） / 机位」四项，四项开关已与用户确认，角色清单、空间轴线与真实地标参考图齐备。

## Stage 1 角色资产表

落盘 `characters.json`，每个角色需包含八项必填字段（`name` 姓名 / `identity` 身份 / `appearance` 外貌 / `costume` 服装 / `signature_items` 标志性物品 / `personality` 性格 / `variants` 变体 / `consistency_locks` 一致性锁定项），并建议同步结构化声线字段供 Stage 5 自动填充与 Stage 6 验收：

```json
{
  "characters": [
    {
      "name": "老周",
      "identity": "中年网约车司机",
      "appearance": "...",
      "costume": "...",
      "signature_items": ["黑色对讲机"],
      "personality": "嘴碎但讲义气",
      "variants": [],
      "consistency_locks": [
        "四十岁出头偏瘦脸型，蓄短黑胡茬。",
        "身穿褪色深蓝工装夹克，左胸带反光条。"
      ],
      "voice_anchor": "a man in his late forties with a short black beard and a deep, resonant, heavy chest voice, low-pitched and unhurried",
      "voice_ref_hz": [120, 158]
    }
  ]
}
```

- **硬校验（双轨）**：若环境已安装 `baige-duanju-juese`，优先使用其规范与 `character_check.py`；否则执行本技能内置的 `python3 scripts/character_check.py characters.json [--require-voice]`，校验八项字段齐全、姓名唯一、`consistency_locks` 为 2–4 条且独立成句。
- **双通道一致性**：锁定项只写**肉眼可辨、跨分镜不变**的特征，后续直接拼进生图提示词复用——AI 生图不会自动保持一致，一致性靠「参考图 + 锁定项文字」双通道。
- **结构化声线锚**：有台词的角色把 `voice_anchor` 与参考音高区间 `voice_ref_hz` 固化在 `characters.json`，禁止 Stage 5 靠记忆手抄改写。

## Stage 2 资产出图（moss）

**先验证画幅**：用一张测试图确认目标比例（moss 直接支持 9:16 出 864×1536）。

资产清单 = 每角色一张三视图 + 每场景一张设定图：

- **三视图提示词模板**（16:9 横版）：
  - `Character turnaround reference sheet, three full-body views of the SAME character side by side on one plain light-grey studio background: front view, side view, back view`
  - 风格段：`photorealistic character design sheet, neutral even studio lighting, soft and flat, no cast shadows, no film grain, no cinematic colour grade, no volume light`（**例外规则**：参考图不注入颗粒/电影色调/体积光，否则后续每帧继承同一束场景光）
  - 角色段：外貌 + 服装的绝对描述（从锁定项展开），末尾 `Same face, same costume in all three views. Full body head to toe.`
- **场景资产（分区域独立建图）**：与成片同比例（竖片 9:16 / 横片 16:9）；`No people anywhere in the frame`；中性日光不加色调。**同一载具或建筑的不同空间区域必须分开出资产图**（例如车内「前排驾驶区」与「纯深灰后排座椅」拆成两张独立资产），严禁把带方向盘的前排图挂给后排镜头，否则必然触发方向盘乱入后排。
- **真实地标/文物“先实证、再参考重绘”铁律**：涉及真实城市地标、历史建筑或标志塑像（如嵩岳寺塔、二七纪念塔、郑州东站、炎黄二帝等），**严禁用 `moss-image` 纯文字盲生**（必然触发严重建筑幻觉）。必须先拉取真实高清实拍图（如 Wikimedia Commons）做真图核验，上传画布后用 **`qwen-image-2.1` 挂载真图参考**逐镜重绘。
- **IP 角色便服换装辨识度**：知名 IP 角色换穿生活便服（如漫威角色穿家居毛衣）时，必须保留其最具辨识度的电影级面相、标志发型与服饰主色调（如古一光头特征与明黄/素雅道韵、绯红女巫标志棕红卷发与红调），避免过度路人化导致“不像本人”。
- 每资产 `count: 2` 出两张备选，拼表人工选优。

**验收门**：每角色/场景有一张三视图可用（同一角色三个视图同脸同装、无畸变），选定 `storageKey` 与 `bytes` 记录进 `spec.md` 与 `state.json`。

## Stage 3 参考分镜（qwen-image-2.1）

每镜一个 text 节点 + 一个 config 节点：

```
config: model=<渠道>::qwen-image-2.1, size=<成片比例>, count=2,
        references=[角色三视图 storageKey, 场景 storageKey],  # 车内镜挂内饰、车外镜挂外观
        composerContent="@[node:tqN]"
```

同时从 image 资产节点 `connect_nodes` 连到 config（扇出超 `config.limits.fanout`（默认 4）时建副本节点分担，见 `references/canvas-ops.md`）。

**提示词模板**（两种风格按角色选）：

- **知名 IP 角色 → 直呼其名**（实测灭霸/钢铁侠/蜘蛛侠直写可得电影级长相）：
  `Thanos (reference image 1) squeezed into the back seat of the yellow taxi (reference image 2), one huge hand raised in a stopping gesture, ...`
- **自创/低认知度角色 → 锁定项绑定**：
  `Keep the raccoon in reference image 1 exactly as designed: same <锁定项1>, same <锁定项2>. Use reference image 2 as the taxi interior. New shot: <姿态/表情/机位>`
- 通用尾段：`Photorealistic cinematic film still, vertical 9:16, handheld stabilizer look, natural daylight, mild warm colour grade. No text overlay, no subtitles, no watermark.`
- 双人镜挂三参考（角色A + 角色B + 场景），文字里写明 `reference image 1/2/3` 各是谁。

**已知反例**：直写 "Hulk" 会被拉去真人班纳（人类脸），加 `green-skinned giant` 锚也救不回；此类角色一律走锁定项路线。

### 构图防崩与几何连续性铁律（Stage 3/4 必查）

1. **极小远景防崩脸构图**：人物在画面占比很小的超广角/巨物大远景，**不要硬画正面小人脸**（视频渲染时极易糊脸崩坏），优先设计为**纯背影、侧背影或逆光剪影**。
2. **关键方向性道具 1:1 复刻原片机位几何**：涉及明确指向关系的道具（如“鱼头对准长辈、鱼肚对着自己”），切忌凭空改侧拍横放造成方向歧义——直接 1:1 复刻原片机位（如**高角度俯拍**），并用**时钟方位**写死（如「长椭圆鱼盘垂直竖放 6 点→12 点方向，鱼头在 12 点正对长辈饭碗」）。
3. **定锚成帧锁位 + 同空间在场连续性**：
   - 同一固定室内/吧台场景连续多镜，若每镜用「三视图 + 空场景」独立构图，角色极易在站/坐、左/右之间来回瞬移。**解法**：先定稿 1 张**核心定锚成帧**（角色已落座、墙面挂画/门帘/桌面道具就位），其余同空间镜头直接以**该定锚成帧作为空间底图参考**生首帧，把椅子、背景锚点与座次像素级钉死；仅在剧情明确需要起身的那一镜当场原地起身衔接下镜。
   - 同一空间内已登场的角色不可在下一镜凭空消失（例如张飞挤进后座后，后排连续镜头必须保持「曹操左座 + 张飞右座」同框，切忌切成单人镜）。
4. **方向轴线与人车透视锁定**：全片车辆/街道朝向统一（如车头一律朝左、乘客探窗一律在 B 柱后方后排窗）；人物走向车辆/互动的镜头，首帧即锁定 **1:1 真实人车比例与合理步距**（如距后排车窗仅两步），防视频走位跑过头穿帮。
5. **跨镜动作与精准侧颜视线锁定**：下一镜若要切背身仰拍或转向新目标，在上一镜尾段（最后 1s）提前安排角色转身/扭头望向目标方位；所有侧向递物/对话镜在首帧即锁定 **90° 纯侧颜直视对手**，严禁角色直勾勾瞪镜头。
6. **道具初始状态与台词 100% 匹配**：送外卖/闪送用外卖箱而非行李箱；物理机关道具从首帧即处于合理初始状态（如盘子一开始就浸在蓝水底，排水自然露出，禁止空盆凭空刷出）。

**验收门**：全部分镜出图（每镜 2 张），拼联系表 + 逐镜核对角色一致性、定锚空间座次、物理因果、轴线朝向与道具准确性。

## Stage 4 选帧与重出

- 逐镜对比 a/b 两张，按「角色一致性 > 空间几何与定锚锁位 > 构图防崩 > 表情到位」排序选帧。
- 弱镜单独 `run_generation` 重出（改提示词风格往往比改细节词有效——形容词版不行换直呼其名，反之亦然），重出只影响该镜不动画布其他节点；首批（≥3 镜）选帧固化后即可直接启动 Stage 5 视频并行渲染，不必等全片首帧全部出完；**超过 10 镜的多镜头项目，出完首批核心镜头后可顺手压一条阶段预览版**供用户尽早把关方向。
- 重跑后**先查 bytes 再判断**（页面刷新会造成假失败，见 `references/canvas-ops.md`）。
- 选帧结果（`storageKey` 与 `bytes`）写进 `spec.md` 与 `state.json` 固化，后续 H3 视频直接按选定首帧提交。
