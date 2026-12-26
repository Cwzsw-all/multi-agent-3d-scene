# pilot-001 · debao 本地验证报告

**结论：status = done。** 在只监听 `127.0.0.1` 的本地静态服务器上实际打开 `agents/coder_a/index.html`，页面正常渲染（无白屏）、无未捕获 JS 错误、本地 three.js 200；brief 的 6 条验收标准与全部交互项均有实测数据或截图支撑。发现 4 项 minor（图标 404、阴影边缘锯齿、背光面偏暗、notes.md 文档漂移）与 1 项本轮未验证的路径（兜底错误框），均列在文末「风险」中；未发现需要返工的功能缺陷。

- 验证对象：`agents/coder_a/index.html`，494 行 / 18,752 字节，MD5 `5503B0BDDDCC298277FB060013A0E5B3`（mtime 2026-12-22 05:36:13，本轮未改动 `agents/`）
- 验证时间：2026-12-22 05:42–06:05（UTC+8）

---

## 0. 验证环境

| 项 | 值 |
|---|---|
| 系统 / Shell | Windows，PowerShell 7.6.4 |
| Python | 3.13.16（`python -m http.server`） |
| 浏览器 | Microsoft Edge 159.0.4402.55（`C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`） |
| 自动化 | Edge 远程调试（CDP，端口 9222）+ Node v22.23.2 内置 WebSocket，脚本 `%TEMP%\pilot001-verify*.js` |
| 视口 / 像素比 | 1417 × 811 CSS px，devicePixelRatio 1.8 → 截图 2551 × 1460 |
| GPU | ANGLE (AMD, AMD Radeon 780M, D3D11) |

## 1. 启动与访问

启动方式（工作目录 = 任务根目录，只绑回环地址）：

```
python -m http.server 8099 --bind 127.0.0.1
```

- 端口核验：`Get-NetTCPConnection -State Listen -LocalPort 8099` → `LocalAddress = 127.0.0.1`，未监听 0.0.0.0，未对外暴露。
- 访问地址：`http://127.0.0.1:8099/agents/coder_a/index.html`

| 资源 | HTTP | 字节 | 说明 |
|---|---|---|---|
| `/agents/coder_a/index.html` | **200** | 18,752 | 两次独立冷加载均为 200 |
| `/shared/vendor/three.module.js` | **200** | 1,272,972 | 两次独立冷加载均为 200，`mime = application/javascript` |
| `/agents/coder_a/notes.md` | **200** | 4,262 | 静态文本 |
| `/favicon.ico` | 404 | — | 浏览器自动请求，页面未声明图标；非代码缺陷（见风险 R1） |

进程收尾：验证结束后 `9222` 与 `8099` 均无监听（`Get-NetTCPConnection` 复查 False，`Invoke-WebRequest` 连不上），未驻留。

> 过程说明：验证中途宿主清理了后台进程（首个 `http.server` PID 37716 与调试 Edge 一起退出），随后以 PID 30920 / 43548 / 38048 重启服务并重跑了受影响的采集；上表 HTTP 与第 5 节数据全部来自重启后的重跑。

## 2. 逐条验收（对照 brief.md 验收标准）

| # | 验收项 | 结果 | 证据 |
|---|---|---|---|
| 1 | 单文件可运行、不白屏、无未捕获 JS 错误 | **pass** | 22 张截图全部有完整场景；`window.__ok === true`；3 轮采集 `exceptions = 0`、`console error = 0` |
| 2a | 程序化起伏地形 | **pass** | 地形高度采样随位置变化：`(0,12)` 处地面 2.837 m、`(-12.06,12)` 处 0.974 m；截图中可见起伏与坡面明暗 |
| 2b | ≥ 8 栋建筑 | **pass** | `LAYOUT` 9 条，截图 shot-07/12/13 中至少 5 栋同屏可见（红/灰锥顶 + 门窗） |
| 2c | 树木 / 岩石 | **pass** | 固定种子复算得 40 棵树、24 块岩石；shot-07 中针叶树成片、地面有小石块 |
| 2d | 天空 / 光照 / 雾 / 阴影 | **pass** | 渐变天空（顶部深蓝→地平线浅）；远景树与建筑被雾泛白；建筑、树、岩石在地面均有清晰投影（shot-07/12/13）；屋檐在墙面投下阴影（放大 shot-12 可见） |
| 3a | 鼠标看方向 | **pass** | 指针锁定后派发 12 次 `mouseMoved`（每次 +30 px），画面由正对 -Z 转到另一片建筑，位置读数不变（0.0,12.0）→ 纯转向。对比 shot-12 → shot-13 |
| 3b | WASD 移动 | **pass** | 按住 W 1500 ms：z 12.0 → 3.0，位移 9.0 m = **6.0 m/s**，与 `SPEED_WALK=6` 一致 |
| 3c | 方向键移动 | **pass** | 按住 ↑ 1500 ms：z 12.0 → 3.0，位移 9.0 m，与 W 完全一致 |
| 3d | Shift 加速 | **pass** | 按住 W+Shift 1500 ms：z 12.0 → -4.7，位移 16.7 m = **11.1 m/s** ≈ `SPEED_RUN=11`，为走速 1.86 倍 |
| 3e | 空格跳跃 | **pass** | 跳跃后 170 ms 断点采样：`player.y - 地面 = +0.9317 m`，`onGround=false`，`vy=+3.11`；落地后回到 -0.4 cm 且 `onGround=true` |
| 3f | R 重置 | **pass** | 3 次重置均精确回到 `位置 0.0, 12.0` |
| 3g | 贴地（不悬空 / 不穿地） | **pass** | 断点读取 `player.y` 与 `terrainHeight(x,z)+EYE`：`(0,12)` 差 **-1.4 cm**、`(-12.06,12)` 差 **-0.4 cm**、落地后 **-0.4 cm**。偏差为负且约等于单帧重力位移（22 m/s² × 13–20 ms），说明采样点在钳位判断之前、每帧都被钳回地面 |
| 3h | 建筑 AABB 防穿墙 | **pass** | 向左平移时 HUD 的 x 停在 **-7.6**，与建筑 `[-12, 8]`（占地 x∈[-16,-8]）东墙 -8 加玩家半径 0.35 后的边界 -7.65 吻合；shot-11 在 `(-15.1, 12.0)` 只是贴在建筑北墙外 1 m **看墙**（z=12 在建筑 z1=11 之外），不是穿模 |
| 4 | 本地 three.js + importmap、不依赖 CDN | **pass** | importmap 指向 `../../shared/vendor/three.module.js`；网络记录里除本机两个 200 外**无任何外部域名请求**；页面右下角固定标注 `three.js r160 · 本地模块 · 固定种子` |
| 5 | 代码 ≤ 500 行 | **pass** | 494 行（`(Get-Content index.html).Count`），18,752 字节，无需在 notes.md 说明超限 |
| 6 | 各角色 result.json | **pass（本轮只核对 debao）** | `planner` / `coder_a` / `reviewer` 的 result.json 均存在且结构完整；本报告与 `verify/result.json` 补齐 debao 一环 |
| — | 空格不连跳（reviewer N 项加测） | **pass** | 按住空格 1.7 s（含 `autoRepeat` 事件）后采样：`onGround=true`、离地 **-0.5 cm**；同时段 6 张连续截图中落地后两帧 MD5 完全相同 |
| — | Esc 后立即重进不产生未捕获错误 | **pass** | Esc → `pointerLockElement = null`，遮罩 className 由 `hide` 恢复为空（重新显示）；100 ms 内立刻点画布，锁定被浏览器冷却期拒绝（未建立），但 `exceptions = 0`、`console error = 0`、错误框仍为 `display:none` → `requestPointerLock` 的 Promise 拒绝已被捕获 |
| — | 固定种子：每次刷新场景一致 | **pass** | 两次独立 `Page.reload` 后截图 **MD5 完全相同**（`374f8ad2969a560c3a13fe57992bd123`，428,201 字节）→ 布局逐像素可复现。对比 shot-17-reload1 / shot-17-reload2 |

## 3. 性能

| 指标 | 值 | 取法 |
|---|---|---|
| 帧率 | **75.0 FPS** | 页面内 `requestAnimationFrame` 计数：151 帧 / 2012 ms（1417×811，dpr 1.8） |
| HUD 读数区间 | 55–76 FPS | 多次采样中户外面向建筑群/树时的最低值 55，空地 68–76 |
| 结论 | 远高于验收所需的 30 FPS | 未出现掉帧到个位数、未出现卡死后画面停滞 |

## 4. 控制台与异常

- **未捕获异常 `exceptions` = 0**（`Runtime.exceptionThrown`，覆盖 8 轮独立采集，含 Esc→快速重进定向测试）。
- **`console.error` = 0**（`Runtime.consoleAPICalled` 且 `type=error`）。
- **资源失败 = 0**（`Network.loadingFailed` 无记录）。
- 唯一一条 error 级日志：`favicon.ico 404`，来自浏览器自动请求，页面本身没有 `<link rel="icon">`（风险 R1）。
- `window.__ok === true`，兜底错误框 `#err` 的 `display` 始终为 `none`（首帧渲染成功后才置位，符合 round2 的时序修正）。

## 5. 关键数据的取法与可复现性

1. **贴地 / 跳高度**：在 `index.html` 第 443 行（`const groundY = terrainHeight(player.x, player.z) + EYE;`）用 CDP `Debugger.setBreakpointByUrl` 下断点，暂停后 `Debugger.evaluateOnCallFrame` 读取 `player.x / player.z / player.y / terrainHeight(...)+EYE / player.onGround / player.vy`。这是运行时真实值，不是推算。每次采样后立即移除断点并恢复执行，保证两次采样之间页面可自由运动（否则会出现"按键无效"的假象）。
2. **帧率**：页面内 rAF 计数 2 s，带 `setTimeout` 兜底避免后台节流导致永不 resolve。
3. **树不在土路**：无法从运行时读取 `InstancedMesh` 的实例矩阵（模块作用域未暴露调试钩子），改为**同代码同种子复算**：mulberry32(`SEED=20240707`)、先消耗地形顶点循环的 16,641 次 `rnd()`（129×129 顶点），再按原顺序重放树木/岩石循环。复算结果：
   - 树 40 棵、岩石 24 块（与画面数量级一致）；
   - 树到土路（(-40,-8)→(0,-6)→(0,30) 两段折线）**最小距离 11.82 m**，阈值 4 m，越界 0 棵；
   - 岩石到土路最小距离 6.87 m，阈值 3.5 m，越界 0 块；
   - 树到建筑占地最小退让 3.45 m，阈值 2.5 m，越界 0 棵。
   并把复算坐标投影回出生点视角与 shot-12 目视比对，树丛分布吻合（±30 px 量级）。**这条属于"复算 + 目视"，不是运行时直读**，如需硬保证可后续加一个 `window.__debug` 钩子。
4. **移动速度**：用 HUD 位置读数（0.5 s 刷新一次）反推，按住 1500 ms 后等 650 ms 再读，保证读到末态。

## 6. 截图清单（`verify/`）

| 文件 | 内容 | 用途 |
|---|---|---|
| `shot-01-spawn.png` | 出生点，开始遮罩压暗，HUD 0.0,12.0 FPS 55 | 首屏有内容 |
| `shot-02-near-building.png` | 走到建筑东侧后的视角 | 建筑近观、贴合地面 |
| `shot-03-before-jump.png` / `shot-04-mid-jump.png` | 第一轮跳跃前后 | 跳跃（早期证据，画面带遮罩） |
| `shot-06-final.png` | 第一轮收尾 | 状态收束 |
| `shot-07-scene-clear.png` | **隐藏遮罩后的干净全景**：起伏地形 + 草/岩/土路色块、红顶与灰顶建筑、针叶树、石块、渐变天空、远景雾化、各物体投影清晰，FPS 68 | 场景完整性与阴影的主证据 |
| `shot-08-ground.png` / `shot-09-airborne.png` / `shot-10-landed.png` | 起跳前 / 空中 / 落地后 | 跳跃视觉证据；08 与 10 逐像素相同 → 落地精确复位 |
| `shot-11-path-view.png` | `(-15.1, 12.0)` 贴建筑北墙 1 m 的视角（大片灰蓝色块即受光背面的墙） | 说明"贴墙看墙"，非穿模 |
| `shot-12-path-corridor.png` | 出生点沿土路看：土路中央无树干，两侧树丛 | 树不压路 + 阴影 + 整体画面 |
| `shot-13-after-mouse-look.png` | 鼠标转向后的另一片建筑 | 鼠标看方向 |
| `shot-14-after-esc-reclick.png` | Esc 后立即重进失败的画面（遮罩重新显示、无错误框） | pointer lock 拒绝被兜住 |
| `shot-15-hold-00…05.png` | 长按空格期间每 ~250 ms 一帧 | 落地后帧完全一致 → 不连跳 |
| `shot-16-after-hold.png` | 松开空格后 | 收束 |
| `shot-17-reload1.png` / `shot-17-reload2.png` | 两次独立刷新的同一视角，MD5 相同 | 固定种子可复现 |

（编号 05 未生成，采集顺序中间断了一次，非文件丢失。）

## 7. 未覆盖项与风险

| 编号 | 级别 | 内容 |
|---|---|---|
| R1 | minor | `favicon.ico` 404，会在控制台留一条 error 级日志。不影响功能；如要消掉，加一个内联 `data:` 图标即可。 |
| R2 | minor（画面） | 屋檐投影边缘有锯齿：沿 shot-12 屋檐阴影边缘逐像素扫描，650 px 宽的一行内亮度跳变(>18) 出现 7–13 次，行内亮度区间 10–161。源于 2048 阴影贴图铺满 ±70 m 的量化误差，观感上是一条"抖动黑边"，不影响阴影是否成立。 |
| R3 | minor（画面） | 背光面偏暗：半球光强度 0.55，墙面背光侧接近黑灰，红/灰屋顶与墙的明暗对比偏硬。属风格取向，非缺陷。 |
| R4 | minor（文档） | `agents/coder_a/notes.md` 仍写 463 行 / 16,769 字节，实际为 494 行 / 18,752 字节（round2 无写权限未更新，`fix_round2.md` 已如实记录）。 |
| R5 | unverified | **兜底错误框路径未验证**：reviewer 复审提的 N1（3 秒兜底定时器会把 catch 写入的具体错误覆盖成通用文案；catch 分支的错误框未绑点击关闭）需要人为制造初始化失败才能触发。debao 不改代码、不注入破坏性脚本，故本轮**没有**验证这条路径，如实标记未验证，不宣称通过。 |
| R6 | 方法局限 | 交互全部通过 CDP 合成事件驱动（键盘 keydown/keyup、`autoRepeat`、鼠标 `mouseMoved`、`requestPointerLock` 需窗口聚焦）。真实人类操作与合成事件存在差异，例如锁定需要点击且受浏览器冷却期限制；"不连跳"用 `autoRepeat` 模拟长按。 |
| R7 | 范围局限 | 只验证了 Edge 159 + AMD Radeon 780M + 1417×811 一种组合；未测其他浏览器、其他 GPU、窗口缩放（`resize` 分支只有代码复核，未实跑）、移动端。 |
| R8 | 观察时长 | 连续运行约 3–4 分钟未出现内存或帧率劣化，但没有做长时间（>10 分钟）压测。 |
| R9 | 结论边界 | 第 5 节的"树不压路/岩石退让"来自同种子复算而非运行时直读（见第 5 节第 3 点）。 |

## 8. 结论与下一步

- 验收标准 1–6 全部通过，且每条都有可复查的证据（HTTP 码、运行时数值、截图、控制台计数）。
- 无阻塞问题，不建议再开返工轮；R1/R2/R3/R4 属画质与文档层面的打磨项，可留到有美化需求时一并处理；R5 建议在后续版本里由 coder 补一条"错误框可关闭 + 保留具体错误文案"的自测说明。
- `next = await_confirm`：请总指挥/用户确认后，再决定是否把 `agents/coder_a/index.html` 与 `shared/vendor/three.module.js` 复制到 `deliverables/`。本角色未写入 `deliverables/`、未修改 `agents/`。
