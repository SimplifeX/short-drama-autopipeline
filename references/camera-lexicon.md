# 焦段控制与 H3 专业运镜词典（实测版）

所有结论均来自《古镇茶馆·焦段与运镜教学演示合集》（同角色同场景控制变量 17 镜 16:9 实测）与 ComfyUI MiniMax H3 官方提示词指南对齐结果。

## 一、官方运镜语法与负面词避坑（必读）

1. **幅度与速度默认省略规则**：
   - 官方幅度词表只有 `small` / `large`，速度词表只有 `slow` / `fast`；
   - **需要中等幅度或常规速度时直接省略修饰短语**，严禁自造词表外表达（如 `with moderate amplitude`、`at medium speed`）。
2. **`BasicGuider (cfg=1)` 无负面分支提醒**：
   - H3 推理阶段没有传统负面提示词分支；在提示词中堆砌一长串禁止清单（如 `no push-in, no pull-out, no pan, no truck, no tilt, no zoom, no handheld shake`）反而容易把这些运动概念引入画面。
   - **正确写法**：定机位直接用正面锁定句（如 `Static locked-off tripod camera, rock-steady framing from start to finish`），只在片尾保留必要的简洁去字声明即可。
3. **写进自然动作句**：运镜词直接融入 `[Shot 1]` 的自然英文叙事句，不堆砌逗号标签。

---

## 二、三焦段控制变量范式（20mm / 50mm / 85mm）

同一角色 + 同一场景复用完全相同的三张首帧，可严格做「三焦段横向对比 × 定机位/运镜纵向对比」：

| 焦段 | 光学特征与首帧写法 | 定机位版（Tripod） | 运镜版（Movement） |
| :--- | :--- | :--- | :--- |
| **20mm 超广角** | 强建筑透视汇聚线、大景深（前/中/后景全部清晰锐利）、交代环境纵深：`20mm wide-angle lens, deep depth of field, strong architectural perspective lines` | 三脚架锁死，靠窗外树影、升腾水汽与人物动作展现空间纵深 | 低机位缓推过渡平滑右移（`Push In at slow speed transitioning smoothly into Truck Right`），最大化前景与背景的空间视差 |
| **50mm 标准定焦** | 人眼自然比例无畸变、f/2.8 适度自然景深过渡：`50mm standard prime lens, natural human-eye perspective, realistic proportions, f/2.8 natural depth of field` | 平拍中景锁死，专注记录完整人物动作链与手部工艺细节 | 平拍缓速小弧线绕拍（`Arc Shot right at slow speed`），自然跟拍人物核心动作并保持稳定叙事感 |
| **85mm 长焦特写** | 强背景压缩、f/1.8 极浅景深奶油焦外、暖逆光轮廓：`85mm telephoto portrait lens, f/1.8 shallow depth of field, strong background compression, creamy bokeh, warm rim light` | 锁死焦平面在眉眼与核心道具（如茶杯白汽），突出微表情 | 极缓克制推镜（`Push In with small amplitude at slow speed`），将情绪张力稳稳收束至人物神态 |

---

## 三、11 种已实测过关的 H3 运镜词典

以下 11 种运镜均在 `1248×704 @ 24fps`（`6.583s`, `default` 档）实测通过三帧与几何核验，建议成对设计教学或分镜对照：

| 编号 | 运镜类型 | 推荐英文表述（融入动作句） | 实测关键坑与成功要点 |
| :--- | :--- | :--- | :--- |
| **01** | **希区柯克变焦（Dolly Zoom）** | `Dolly Zoom (vertigo effect): the camera physically tracks backward while simultaneously zooming in optically so the centered subject maintains a constant frame size while the symmetrical corridor walls and background lanterns dramatically expand and rush closer` | **极易退化成纯 Pull Out！** 必须同时满足：① 对称纵深走廊/背景构图；② 显式写死“主体在画面中保持恒定大小/占比，仅背景急剧压缩逼近” |
| **02** | **纯变焦·机位不动（Zoom In）** | `Static tripod position performing a smooth optical Zoom In toward the subject, framing tightens evenly with zero spatial parallax` | 强调机位不动、边缘物体顺画框裁出、无空间视差，与 01 形成直观对照 |
| **03** | **水平摇镜·机位不动（Pan Right）** | `Locked-off tripod camera smoothly performs Pan Right at slow speed, sweeping from the window view across the table to settle on the subject` | 起幅首帧须给足起始景物（如窗景），留出清晰扫入主体的摇镜路径 |
| **04** | **机位横向平移（Truck Right）** | `Camera performs Truck Right smoothly on a dolly track, Foreground pillars slide rapidly leftward while mid-ground and background shift at different speeds, creating strong parallax` | 必须安排**近景前景遮挡物**（木柱/桌角）与中远景拉开层次，才能显出与 03（Pan）的视差本质区别 |
| **05** | **垂直摇镜·机位不动（Tilt Up）** | `Locked-off tripod camera smoothly performs Tilt Up at slow speed from the tabletop teapot up across the subject's face to the ceiling beams and lanterns` | 起幅聚焦低处道具，由下至上交代人物与顶部空间 |
| **06** | **机位垂直上升（Pedestal Up）** | `Camera physically rises straight upward in a smooth Pedestal Up movement, shifting eye-level view into a higher downward angle overlooking the entire tabletop` | 可与 05 复用**同一张首帧**：05 仰看屋顶，06 整机升空转为高角俯拍桌面，反差极具说服力 |
| **07** | **大弧线环绕（Arc Shot）** | `Camera performs a sweeping Arc Shot with large amplitude around the seated subject along a curved dolly track, revealing the room from front-left through profile to side-right` | H3 可稳定完成近 180° 轨道环绕，三维左右手与道具几何保持良好 |
| **08** | **跟随运动主体（Tracking Shot）** | `Camera performs a smooth Tracking Shot moving at matching pace alongside the walking subject down the corridor, keeping the subject centered while columns and lanterns pass behind` | 首帧即锁定主体处于迈步行进姿态，并给足纵深通道 |
| **09** | **主体第一人称视角（POV）** | `First-person POV camera looking down through the subject's own eyes as both hands reach into the lower frame to lift the teapot and pour steaming tea into the cup` | 明确写清双手从画面下方入画执行具体操作，手部关节最自然 |
| **10** | **光轴旋转（Roll）** | `Camera performs a smooth clockwise Roll along the optical axis, tilting the horizon dramatically while the subject and architectural lines remain geometrically solid` | H3 对大角度《盗梦空间》式滚转几何保持度极佳 |
| **11** | **镜头抖动（Shake）** | `Handheld camera undergoes Shake with large amplitude as a sudden gust of wind rattles the windows and lanterns, causing visible frame vibration` | 给抖动一个**画面内的物理动机**（如骤风吹窗/震动），画面自然度远高于无缘无故乱晃；注意后期响度均衡防风声炸耳 |
