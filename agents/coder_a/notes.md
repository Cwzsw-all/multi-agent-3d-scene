# coder_a 实现说明（notes）

产物：`agents/coder_a/index.html`，单文件，**463 行 / 16,769 字节**，未超 500 行上限。

## 1. 怎么打开（重要）

**不能双击 `index.html`。** 页面用的是 ES module + importmap，`file://` 协议下浏览器会以 CORS 拦截模块加载，必然白屏。必须走 HTTP：

```
cd /d <task-root>
python -m http.server 8123
```

然后浏览器打开：`http://localhost:8123/agents/coder_a/index.html`

若 3 秒内没起来，页面会自动弹出红色错误框，列出三条常见原因和浏览器原始错误文本，不会白屏无提示。

## 2. 实现要点（对应方案）

| 方案条目 | 实现位置 |
|---|---|
| importmap 指向本地 three（`../../`） | `<script type="importmap">`，已实测解析到 `pilot-001\shared\vendor\three.module.js`（1,272,972 字节） |
| 唯一 `terrainHeight(x,z)` | 全文件定义 1 次，地道形顶点赋值、建筑落位、树石落位、玩家贴地、reset 全都调它 |
| 地形 | `PlaneGeometry(200,200,128,128)` + `rotateX(-90°)`，逐顶点写高度与顶点色，`computeVertexNormals()` |
| 地形配色 | 按高度分湿绿/草绿/岩灰三档，按有限差分坡度混岩色，再叠 L 形土路（两段折线距离 < 3.2 m） |
| 建筑 | `makeBuilding()` 工厂，`LAYOUT` 9 栋，墙体 box + 四坡尖顶 Cone(4 段) + 2 前窗 + 1 侧窗 + 1 门，楼底下沉 0.3 m |
| 建筑碰撞 | 每栋 push `{x0,x1,z0,z1}`，旋转 90°/270° 时长宽互换 |
| 树 / 岩 | `InstancedMesh` ×3（树干 40 / 树冠 40 / 岩石 24），拒绝采样避开建筑与出生点 |
| 天空 | `SphereGeometry(480)` + `ShaderMaterial` 竖向渐变，`BackSide` + `depthWrite:false` + **`fog:false`** |
| 光照 | `DirectionalLight` 2048 阴影图、正交范围 ±70、`bias -0.0005`、`normalBias 0.02`；`HemisphereLight` 补光 |
| 雾 | `Fog(0xbcd3e8, 60, 190)` |
| 色调 | `ACESFilmicToneMapping` + `toneMappingExposure 1.0` + `outputColorSpace = SRGBColorSpace`（无 `outputEncoding`） |
| 鼠标视角 | 手写：`requestPointerLock` + `pointerlockchange` + `mousemove`，`camera.rotation.order='YXZ'`，pitch 夹 ±1.55 |
| 键盘 | `keydown/keyup` 维护 `keys`；WASD 与方向键等价；Shift 6→11 m/s；Space `vy=7.2`；R 回 (0, h+1.7, 12) |
| 贴地/跳跃 | `vy -= 22*dt`，`y <= terrainHeight+1.7` 时落地归零 |
| 碰撞 | 分轴判定，玩家半径 0.35，先 X 后 Z，得到贴墙滑动 |
| 边界 | x/z 各夹 ±95 |
| HUD | 左上按键提示 + 实时坐标与 FPS（每 0.5 s 刷新一次，不每帧写 DOM） |
| 确定性 | `mulberry32` 固定种子 `20240707`，每次刷新布局完全一致 |

## 3. 已知限制

1. **阴影只覆盖 ±70 m 区域**（阴影相机范围），更远的树/楼不投影。这是为 2048 阴影图保精度做的取舍。
2. **建筑只有外观，不可进入**（已按总指挥确认执行）：门与窗是贴在墙面上的面片，没有门洞，也没有内墙碰撞。
3. 地形网格 200×200 与活动边界 ±95 之间留了 5 m 余量，走到边界会顶住，看不到网格边缘。
4. 移动是"直接采样高度"，没有做斜坡防滑/惯性，陡坡上仍可直上。
5. 未做移动端适配（任务书非目标）。
6. 帧率取决于显卡；若明显掉帧，可按方案回退顺序降地形分段 128→96、阴影图 2048→1024。

## 4. 需要 reviewer 特别注意的一处

全文 `http://` 出现 **2 次，都在兜底错误提示的中文文案里**（"请用 http://localhost:8123/… 打开"），是给用户看的启动指引，**不是资源引用**。真正的资源引用只有 importmap 里一条相对路径 `../../shared/vendor/three.module.js`。文件里没有任何 `https://`、图片、模型、字体外链。

## 5. 自检到什么程度（如实说明）

- 已做：`node --check` 分别校验 module 脚本（402 行）与兜底经典脚本，两者退出码均为 0；标签配平（script 3/3、div 4/4、style 1/1）；importmap 路径用文件系统解析确认存在。
- **未做**：没有在浏览器里实际运行过。**"不白屏、无未捕获 JS 错误"这两条必须由 `debao` 起 HTTP 服务实跑确认**，本文件不作"已通过"的声明。

