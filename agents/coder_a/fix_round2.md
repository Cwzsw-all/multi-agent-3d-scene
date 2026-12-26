# 第 1 轮返工说明（fix_round2）

对象：`agents/coder_a/index.html`（**494 行 / 18,752 字节**，返工前 463 行 / 16,769 字节）
依据：`agents/reviewer/review.md`、`agents/reviewer/result.json` 的 10 条 issues
边界：本轮只写 `index.html`、`fix_round2.md`、`result.json`，未改任务书、角色表、方案、审查报告，未碰 `shared/`。

---

## 一、逐条对应（10 条 issue）

| # | 级别 | 原问题 | 处理 | 现位置 |
|---|---|---|---|---|
| 1 | **重要** | 阴影相机改边界后未 `updateProjectionMatrix()`，视锥仍是 ±5，建筑全在阴影范围外 | **已修**。补 `sc.updateProjectionMatrix();`，并留两行注释说明为什么必须显式调用。已复核全文该调用共 2 处：L146（阴影相机）、L478（主相机 resize） | L146 |
| 2 | **重要** | `requestPointerLock()` 的 Promise 拒绝未处理，Esc 后重进会 `Uncaught (in promise)` | **已修**。改为接住返回值，`typeof req.catch === 'function'` 时挂空 catch，并在拒绝时把遮罩重新显示，用户知道要点一次 | L362–367 |
| 3 | 建议 | 兜底错误框弹出后永久覆盖且无关闭入口 | **已修**。错误框加 `cursor: pointer` + 点击任意处关闭（`el.onclick`）；同时首帧渲染成功时若错误框已显示会自动隐藏 | L25、L54、L471–472 |
| 4 | 建议 | `window.__ok = true` 在 `main()` 返回即置位，首帧还没画，着色器编译失败不触发兜底 | **已修**。改为在 `tick()` 里首帧 `renderer.render` 之后置位，用 `firstFrame` 标志控制；底部 `try` 块里那行已删除 | L412、L467–473 |
| 5 | 建议 | 建筑基座取中心高度减 0.3，坡地一侧悬空 | **已修**。改取「中心 + 四角」五个采样点的最低值再减 0.3 | L241–244 |
| 6 | 建议 | 树/岩未避开土路，会站在路上 | **已修**。新增 `onPath(x, z, pad)`，树要求离路 ≥ 4 m、岩石 ≥ 3.5 m | L272–274、L311、L327 |
| 7 | 建议 | 按住空格连跳 | **已修**。跳跃改成 keydown 边沿触发（含 `player.onGround` 判定），并从 `tick()` 里删掉电平判定那段 | L387–394 |
| 8 | 建议 | 失焦后 `keys` 不清空，按键卡住 | **已修**。加 `blur` 监听清空所有按键状态 | L398 |
| 9 | 建议 | 天空用 `ShaderMaterial`，不参与 ACES 色调映射，与地面影调略脱节 | **未修（有意保留）**，理由见下节 | — |
| 10 | 建议 | `result.json` 写"terrainHeight 调用 9 次"，实测 8 次 | **已修**。本轮 `result.json` 更正为"定义 1 次、调用 8 次"，并在 `checks` 里写明 9 次计数包含定义行 | result.json |

## 二、为什么没改第 9 条（天空色调映射）

不是漏改，是判断成本收益不划算：

1. 换成 `MeshBasicMaterial` + 顶点色要做一次球面顶点色插值，视觉上会失去现在从 `cBot` 到 `cTop` 的竖向渐变层次，等于用「影调一致」换掉「天空质感」；
2. 在片元着色器里手写 ACES 近似曲线，会让天空颜色与 fog 颜色（`0xbcd3e8`）的对应关系失准，远景地平线可能出现一条突兀的接缝；
3. 这条是「建议」级，且只有在截图肉眼复核时才看得出，不影响任何一条验收标准。

如果 `debao` 实拍后认为天空过亮、与地面不协调，再按方案改，本轮不动。

## 三、一处必须说明的文档漂移

`agents/coder_a/notes.md` 里写的「463 行 / 16,769 字节」已经过时（现在 494 行 / 18,752 字节）。本轮授权写入范围只有 `index.html`、`fix_round2.md`、`result.json`，**没有权限改 `notes.md`**，所以没有动它。以本文件与 `result.json` 的记录为准；下一轮如获得授权，应同步更新 `notes.md` 的行数。

同时确认：**494 行仍在 500 行硬上限内**，不需要触发「超限须说明」的条款。

## 四、静态检查（本轮实跑）

```
行数: 494  字节: 18752
node --check module 脚本  → 退出码 0
node --check 兜底经典脚本 → 退出码 0
标签配平: script 3/3、div 4/4
sc.updateProjectionMatrix 命中 1（另 1 处为 camera.updateProjectionMatrix）
function onPath 1 次定义、2 处调用（树 4 m / 岩 3.5 m）
const yMin 1 处，建筑落位改用 yMin
typeof req.catch 1 处
ev.repeat 1 处（keydown 顶部）
window.__ok = true 1 处，位于 tick 内首帧 render 之后
keys.Space 字面量 0 处（跳跃已改为 keydown 边沿）
https:// 命中 0；图片/模型/音频扩展名命中 0
```

**未做**：仍然没有在浏览器里运行。修复 1 之后阴影才第一次真正出现，`不白屏 / 无未捕获 JS 错误 / 阴影是否可见 / 帧率` 四项必须由 `debao` 起 HTTP 服务实跑并重新截图，本轮不作任何「已通过」的声明。

## 五、本轮引入的新风险

1. 阴影范围从 10×10 m 扩到 ±70 m，2048 阴影图的有效精度下降，可能出现轻微阴影锯齿或 acne；若 `debao` 截图看到条纹，`bias` 从 -0.0005 调到 -0.001、`normalBias` 从 0.02 调到 0.03。
2. `ev.repeat` 提前 `return` 会影响所有按键的重复事件。当前逻辑只依赖 keydown/keyup 的电平状态，不受影响，但如果后续有人加「按住连发」类功能，需要绕过这个提前返回。
3. `lock()` 的 catch 里做了 `overlay.classList.remove('hide')`，若浏览器在锁定成功同时又拒绝（极少数竞态），遮罩会闪一下；不影响功能。
