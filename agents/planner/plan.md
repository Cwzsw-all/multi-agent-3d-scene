# pilot-001 实施方案（Planner）

> 依据：`brief.md`（2026-12-22 更新版）、`roles.json`、`shared/vendor/three.module.js`（已实测存在，1,272,972 字节，**r160**，纯核心构建）
> 状态：方案完成，`next = await_confirm`，等待总指挥/用户确认后才可启动 `coder_a`。

---

## 1. 目标理解与范围边界

**要交付的东西**：一个单文件 `index.html`，双击/通过本地静态服务器打开后，能看见一片起伏的草地、一簇房屋、树木与岩石、有太阳和雾的天空，并且能用第一人称走进去看。

**范围内的**：程序化地形、8 栋以上简易建筑、实例化树木岩石、天空/方向光/半球光/雾/阴影、第一人称漫游（鼠标视角 + WASD/方向键 + Shift + 空格 + R）、贴地、建筑 AABB 防穿墙、边界限制、HUD 操作提示、加载失败提示。

**明确不做的**：多人在线、账号、后端、真实地图数据、付费 API、物理引擎、骨骼动画、移动端适配、npm/构建工具、外部模型与贴图。

**一条硬约束（实测得出，必须写进实现）**：`shared/vendor/three.module.js` 是 **three.js r160 的核心单文件构建**，其中 `PointerLockControls`、`OrbitControls`、`BufferGeometryUtils` 的出现次数均为 **0**。也就是说 **addons 不可用**，指针锁定必须手写（约 20 行），不能 `import { PointerLockControls } from 'three/addons/...'`。任何按网上 r1xx 示例抄 `PointerLockControls` 的写法都会直接白屏。

**第二条硬约束**：ES module 在 `file://` 协议下会被浏览器 CORS 拦截，直接双击打开 `index.html` 必然白屏。必须通过 HTTP 访问（`debao` 验证阶段会起静态服务器，`coder_a` 也应在 `notes.md` 里写明"不能双击打开"）。

---

## 2. 页面结构与视觉方案

### 2.1 渲染器与全局
- `WebGLRenderer({ antialias: true })`，`setPixelRatio(Math.min(devicePixelRatio, 2))`
- `toneMapping = THREE.ACESFilmicToneMapping`，`toneMappingExposure = 1.0`
- `outputColorSpace = THREE.SRGBColorSpace`（r160 写法；**不要**用已废弃的 `outputEncoding` / `sRGBEncoding`）
- `shadowMap.enabled = true`，`shadowMap.type = THREE.PCFSoftShadowMap`
- 场景背景由天空球承担；`scene.fog = new THREE.Fog(0xbcd3e8, 60, 190)`

### 2.2 地形（关键：单一高度函数）
全局只允许有**一个**高度函数，地形网格与玩家贴地**必须共用它**，否则人一定会浮空或陷地：

```js
function terrainHeight(x, z) {
  return 2.2 * Math.sin(x * 0.045) * Math.cos(z * 0.050)
       + 1.3 * Math.sin(x * 0.110 + 1.7) * Math.sin(z * 0.090)
       + 0.45 * Math.sin(x * 0.300) * Math.cos(z * 0.270);
}
```

起伏幅度约 ±3.9 m（总落差约 7.8 m），肉眼可见但不夸张，走起来不费劲。

- 网格：`PlaneGeometry(200, 200, 128, 128)`，`rotateX(-Math.PI/2)`，逐顶点写入 `y = terrainHeight(x, z)`，`computeVertexNormals()`
- 着色：**顶点色**，不贴图。规则（按高度 h 与坡度）：
  - h < -1.2 → 偏湿的深绿 `#3f5f34`
  - -1.2 ≤ h < 1.5 → 草地绿 `#5f8a44`
  - h ≥ 1.5 → 岩石灰褐 `#8a8375`
  - 坡度大（法线 y 分量 < 0.75）→ 混入岩色，模拟陡坡露岩
  - 随机加 ±4% 亮度抖动，避免大片死平色
- 材质：`MeshStandardMaterial({ vertexColors: true, roughness: 0.95, metalness: 0 })`，`receiveShadow = true`

### 2.3 建筑（≥ 8 栋）
单一工厂函数 `makeBuilding(x, z, w, h, d, wallColor, roofColor)`，返回 group 并往 `colliders` 数组 push 一条 AABB。

- 墙体：`BoxGeometry(w, h, d)`，`MeshStandardMaterial`，`castShadow`/`receiveShadow`
- 屋顶：`ConeGeometry(max(w,d) * 0.78, h * 0.45, 4)`，`rotation.y = Math.PI/4`（四坡尖顶），或退化为略大于墙体的扁 box 做平顶——两者都算合格，尖顶优先
- 窗户：每栋 2–3 个 `PlaneGeometry(0.9, 1.1)`，`MeshBasicMaterial({ color: 0x24303c })`，沿墙面外偏 0.01 防 z-fighting；不需要真正的窗洞
- 门：一个 `PlaneGeometry(1.0, 1.9)`，贴在正面墙
- 落位：`y = terrainHeight(x, z)`，把楼底再下沉 0.3 埋进地里，避免坡地悬空
- 布局：以原点为中心沿一条 L 形土路两侧散布 8–10 栋，彼此间距 ≥ 7 m，朝向随机四向之一（`rotation.y` 取 0 / 90 / 180 / 270 度）

### 2.4 树木与岩石（InstancedMesh）
- 树 40 棵：两个 `InstancedMesh` —— 树干 `CylinderGeometry(0.18, 0.24, 1.6)`、树冠 `ConeGeometry(1.25, 3.2, 7)`，共 40 实例，每棵随机 0.7–1.4 缩放、随机 `rotation.y`
- 岩石 24 块：`InstancedMesh(IcosahedronGeometry(1, 0), ...)`，非均匀缩放 `(0.5–1.6, 0.35–0.9, 0.5–1.6)`，随机旋转
- 撒点规则：拒绝采样，落在建筑 AABB 外扩 2 m 之外、距原点出生点 4 m 之外、场景半径 85 m 内；每个实例 `matrix.setPosition(x, terrainHeight(x,z), z)`
- `castShadow = true`，`receiveShadow = true`，实例化后必须 `instanceMatrix.needsUpdate = true`

### 2.5 天空、光照、雾、阴影
- 天空：`SphereGeometry(480, 32, 16)` + `ShaderMaterial` 竖向渐变（天顶 `#3d6ea8` → 地平线 `#cfe0ee`），`side: THREE.BackSide`，`depthWrite: false`，**`fog: false`**（否则天空球会被雾染成一片灰）
- 太阳：`DirectionalLight(0xfff3e0, 2.4)`，位置 `(70, 90, 45)`，`castShadow`，`shadow.mapSize = 2048`，正交阴影相机 `left/right/top/bottom = ±70`、`near 1 / far 320`、`shadow.bias = -0.0005`
- 补光：`HemisphereLight(0xbcd8ff, 0x4a5a3a, 0.55)`，保证背光面不死黑
- 雾：线性 `Fog`，近 60 远 190，颜色取地平线色 `#bcd3e8`，与天空底部接近，远景自然消隐
- 整体基调：草地偏暖绿、屋顶用 `#8b4a3a` / `#5a6270` / `#7a6a52` 三色轮换，天空偏清冷，形成对比

---

## 3. 交互方案

### 3.1 鼠标视角（手写指针锁定，无 addons）
- 点击画布 → `renderer.domElement.requestPointerLock()`
- `document.addEventListener('pointerlockchange')` 切换 `locked` 状态；未锁定时显示"点击画面开始"遮罩
- `pointerlockerror` → 在 HUD 输出"指针锁定被拒绝，请用 http://localhost 打开"
- `mousemove`：`yaw -= movementX * 0.0022`；`pitch -= movementY * 0.0022`；`pitch` 夹在 `±(Math.PI/2 - 0.02)`
- 相机旋转：用 `camera.rotation.set(pitch, yaw, 0, 'YXZ')`，不要用 `lookAt` + 四元数累加
- `Esc` 由浏览器自动释放锁定，代码里监听 `pointerlockchange` 显示遮罩即可

### 3.2 键盘移动
- 监听 `keydown` / `keyup` 维护 `keys` 集合；按键：`W/A/S/D` 与 `ArrowUp/Left/Down/Right` 等价
- `ShiftLeft/ShiftRight` → 速度 `6.0` 变 `11.0`
- 基础速度 6 m/s，`dt` 用 `Clock` 的 `getDelta()` 并 `Math.min(dt, 0.05)` 防切页跳变
- 移动方向由 `yaw` 分解：`forward = (-sin(yaw), -cos(yaw))`，`right = (cos(yaw), -sin(yaw))`，斜向归一化
- `Space` → 仅在 `onGround` 时 `vy = 7.2`
- `R` → 回到出生点 `(0, terrainHeight(0,0)+1.7, 12)`，`vy = 0`，`yaw = 0`

### 3.3 贴地 / 跳跃 / 边界
- 每帧：`vy -= 22 * dt`；`y += vy * dt`
- 地面高度 `groundY = terrainHeight(x, z) + 1.7`（眼高 1.7 m）
- `if (y <= groundY) { y = groundY; vy = 0; onGround = true } else onGround = false`
- 上坡时不做射线检测，直接用高度函数采样，坡缓不存在踏空
- 边界：`x`、`z` 各自夹在 `[-95, 95]`，防止走出地形网格坠入虚空

### 3.4 建筑 AABB 防穿墙（分轴滑动）
- 每栋建筑记录 `{x0, x1, z0, z1}`，玩家视为半径 `r = 0.35` 的圆
- 分轴处理，天然产生"贴墙滑行"手感：
  1. 先算 `nx = x + dx`；若 `nx` 落在任一 `[x0-r, x1+r]` 且当前 `z` 落在 `[z0-r, z1+r]` → `nx = x`（挡住 X）
  2. 再算 `nz = z + dz`；用更新后的 `nx` 做同样判断 → 挡住 Z
- 8–10 栋 × 每帧 2 次判断，开销可忽略，不需要空间划分

### 3.5 HUD
- 左上角半透明黑底白字，两行：
  - `点击画面开始漫游 · WASD/方向键移动 · Shift 加速 · 空格跳跃 · R 重置 · Esc 释放鼠标`
  - 实时 `位置 (x, z) · FPS`（FPS 每秒更新一次即可，不必每帧写 DOM）
- 右下角小字：`three.js r160 · 本地模块`

---

## 4. 文件计划（给 coder_a）

| 文件 | 是否必须 | 职责 |
|---|---|---|
| `agents/coder_a/index.html` | 必须 | 唯一交付物。含 HTML 结构、内联 CSS、importmap、内联 module 脚本、加载失败兜底脚本。不引用任何外部 URL、任何图片/mp3/glb |
| `agents/coder_a/notes.md` | 必须 | 实现要点、行数统计、已知限制、启动方式（`debao` 用 `python -m http.server` 还是 `npx serve`）、为什么不能双击打开 |
| `agents/coder_a/result.json` | 必须 | 按 `brief.md` 交接格式填写，`next: "reviewer"` |

**`index.html` 内部结构（顺序不能乱）**：
1. `<head>`：`<meta charset>`、`<title>`、内联 `<style>`（`body{margin:0;overflow:hidden}`、HUD、遮罩、错误框样式）
2. `<body>`：`<div id="hud">`、`<div id="overlay">点击画面开始</div>`、`<div id="err" hidden>`、`<script type="importmap">`
3. **经典脚本（非 module）**：设 `window.__ok = false`，`setTimeout(3000)` 后若仍为 false 则显示 `#err`，并挂 `window.onerror` 收集首条错误文本
4. `<script type="module">`：全部逻辑；初始化成功后置 `window.__ok = true`
5. importmap 内容：

```html
<script type="importmap">
{ "imports": { "three": "../../shared/vendor/three.module.js" } }
</script>
```

> 路径核对：`agents/coder_a/index.html` → 上两级是 `pilot-001/`，再进 `shared/vendor/`。**必须是 `../../`，不能是 `../`**，这条会被 `debao` 用控制台 404 直接抓出来。

---

## 5. 验收标准逐条对应表

| # | 任务书标准 | 由谁验 | 具体方法（可复现的证据） |
|---|---|---|---|
| 1 | 文件存在、单文件可运行、不白屏、无未捕获 JS 错误 | `reviewer` 静态 + `debao` 实跑 | `debao`：在任务根目录起 `python -m http.server 8123`，浏览器打开 `http://localhost:8123/agents/coder_a/index.html`，截图 + 抓 `console` 的 `error`/`pageerror`，以及 Network 里 `three.module.js` 必须是 **200** 而非 404。截图见 `verify/shot-01.png` |
| 2 | 地形起伏、≥8 栋建筑、树木/岩石、天空/光照/雾/阴影 | `reviewer` 查代码 | 数 `makeBuilding(` 的调用次数或 `buildings` 数组长度 ≥ 8；查 `InstancedMesh` 出现 ≥ 2；查 `Fog`、`castShadow`、`HemisphereLight`、`ShaderMaterial` 天空球；`debao` 用截图肉眼复核 |
| 3 | 鼠标视角、WASD/方向键、Shift、空格、R、贴地、AABB | `reviewer` 查代码 + `debao` 实操 | 代码：查 `requestPointerLock`、`ArrowUp`、`Shift`、`Space`、`KeyR`、`terrainHeight(` 在移动逻辑中出现、`colliders` 遍历。实操：`debao` 按键后截图对比位置变化，并朝一栋楼直走 3 秒，确认没有穿到楼里 |
| 4 | 不依赖外部模型/贴图；本地 three 通过 importmap 引用 | `reviewer` | 全文搜索 `http://`、`https://`、`.png`、`.jpg`、`.glb`、`.gltf`，命中数应为 0（importmap 里也是相对路径）；确认 importmap 的 `three` 指向 `../../shared/vendor/three.module.js` |
| 5 | ≤ 500 行，超了要说明 | `reviewer` | `(Get-Content index.html).Count` 报实际行数；> 500 则必须在 `notes.md` 有说明，否则记 `major` |
| 6 | 每个角色输出结构化 `result.json` | `debao` | 逐角色 `Get-Content result.json \| ConvertFrom-Json`，字段齐全且 `status` 非空 |

**补充的自检硬指标（`reviewer` 必须查，否则判 `needs_fix`）**：
- `window.__ok` 兜底脚本存在，且 `#err` 有实际文案（不允许空 div 兜底）
- 天空球材质必须带 `fog: false`
- `terrainHeight` 全文件只定义 **1 次**，且地形顶点与玩家贴地都调用它
- `outputColorSpace` 与 `ACESFilmicToneMapping` 存在，且**没有** `outputEncoding`
- 没有出现字符串 `PointerLockControls`

---

## 6. 风险与回退

| 风险 | 触发条件 | 后果 | 回退/处置 |
|---|---|---|---|
| **ES module 被 `file://` 拦截** | 双击打开 html | 白屏，且控制台报 CORS | 必须走 HTTP。`notes.md` 写明启动命令；`debao` 验证时统一用 `http://localhost:8123/...`，不测 `file://` |
| **importmap 相对路径写错** | 少一层 `../` | `three` 加载 404，白屏 | 兜底脚本 3 秒后显示错误框并打印失败路径；`debao` 用 Network 200/404 判定 |
| **addons 不存在** | 抄了 `PointerLockControls` | 模块加载直接失败 | 方案已禁止；手写 `requestPointerLock` + `mousemove`（约 20 行） |
| **r160 API 差异** | 用了 `outputEncoding`、`useLegacyLights`、`sRGBEncoding` | 控制台弃用警告或颜色发灰/发白 | 统一用 `outputColorSpace = SRGBColorSpace`；不碰 `useLegacyLights` |
| **地形与贴地用两套高度算法** | 各自写了一份噪声 | 人浮空/陷地，肉眼即废 | 强制单一 `terrainHeight`，`reviewer` 检查定义次数 = 1 |
| 性能不足（掉帧 < 30） | 分段过高、阴影图过大、每帧建对象 | 卡顿 | 依次降级：地形分段 128 → 96 → 64；`mapSize` 2048 → 1024；树 40 → 24。**禁止**把每帧 `new Vector3()` 写进循环 |
| 代码超 500 行 | 功能全做 | 违反标准 5 | 优先砍顺序：岩石数量 → 窗户数量 → 树数量 → 屋顶从尖顶改平顶。`notes.md` 必须写实际行数和超限说明 |
| 阴影漏光/条纹（shadow acne） | 阴影相机范围过大 | 建筑表面出现条纹 | `shadow.bias = -0.0005`，`normalBias = 0.02`，阴影相机收到 ±70 |
| 天空球被雾污染 | 材质没关雾 | 天空一片灰白 | `fog: false` |

**另有一条流程风险（非技术）**：本方案完成后 `next = await_confirm`，**不会自动进入 `coder_a`**。若无人确认就启动实现，方案关卡等于失效。

---

## 7. 给实现代理的精简指令（20 行内）

1. 读 `brief.md`、`agents/planner/plan.md`，不要改它们。
2. 只写 `agents/coder_a/index.html`、`notes.md`、`result.json` 三个文件。
3. importmap 写 `{"three": "../../shared/vendor/three.module.js"}`，**两个 `../`**，不要 CDN。
4. 禁止 `PointerLockControls`，指针锁定自己写 `requestPointerLock` + `mousemove`。
5. 只允许一个 `terrainHeight(x,z)`，地形顶点和玩家贴地共用它。
6. 地形：`PlaneGeometry(200,200,128,128)` + 顶点色 + `computeVertexNormals`。
7. 建筑：一个 `makeBuilding()` 工厂，调用 8–10 次，每栋 push 一条 AABB。
8. 每栋楼：墙体 box + 四坡尖顶 + 2–3 个窗面片 + 1 个门面片。
9. 树 40 棵、岩石 24 块，用 `InstancedMesh`，`castShadow`，`instanceMatrix.needsUpdate = true`。
10. 天空用 `ShaderMaterial` 渐变球，`BackSide` + `depthWrite:false` + **`fog:false`**。
11. 光：`DirectionalLight` 投影 + `HemisphereLight` 补光；雾用 `Fog(0xbcd3e8, 60, 190)`。
12. 渲染器：`ACESFilmicToneMapping` + `outputColorSpace = SRGBColorSpace` + `PCFSoftShadowMap`。
13. 移动：`dt` 夹 0.05；速度 6，Shift 11；`Space` 跳 `vy=7.2`；重力 22。
14. 贴地：`y = terrainHeight(x,z) + 1.7`；边界夹 `±95`；`R` 回 `(0, h+1.7, 12)`。
15. 碰撞：分轴判断，玩家半径 0.35，先 X 后 Z，得到贴墙滑动。
16. 加经典脚本兜底：3 秒未置 `window.__ok = true` 就显示 `#err` 并给出原因。
17. HUD 写全按键提示 + 坐标/FPS。
18. 不引入任何 `http(s)://` 外链、图片、模型、字体。
19. 目标 450 行左右，硬上限 500；超了在 `notes.md` 说明并写实际行数。
20. `result.json` 用 `status:"done"`、`next:"reviewer"`；未真跑浏览器就在 `checks` 里写"待浏览器确认"，不许写"已验证通过"。
