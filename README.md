# Multi-Agent 3D Scene

> 由「多代理角色关卡」真实产出的最小可运行 3D 建筑地形场景：planner → coder → reviewer → fix → verifier。

![Three.js](https://img.shields.io/badge/Three.js-r160-000000?logo=three.js&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-1.0-990000)
![License](https://img.shields.io/badge/License-MIT-green)

![场景截图](verify/screenshots/scene-clear.png)

## 这是什么

这是一个最小但完整的 3D 场景网页，也是多代理工作流的真实产物：

- **planner**：输出场景方案（地形、建筑、树石、天空、光照、雾、阴影、第一人称控制、碰撞、HUD）。
- **coder_a**：实现单文件 `index.html`（463 行）。
- **reviewer**：第 1 轮判 `needs_fix`，发现阴影相机缺少 `updateProjectionMatrix()`、指针锁定 Promise 拒绝未捕获等问题。
- **coder_a_round2**：修复 2 条重要问题 + 6 条建议，代码收敛到 494 行。
- **reviewer 复审**：`pass`。
- **debao**：真实浏览器验收（本地 HTTP 服务、HTTP 状态、控制台错误、22 张过程截图、帧率、移动/跳跃/碰撞/贴地/重载；仓库保留 2 张关键截图）。
- **await_confirm**：人工确认后交付。

## 运行

> ES Module 在 `file://` 下会被 CORS 拦截，必须通过本地 HTTP 服务访问。

```bash
# 在仓库根目录执行
python -m http.server 8100 --bind 127.0.0.1
```

然后打开：

```text
http://127.0.0.1:8100/agents/coder_a/index.html
```

## 操作

- 点击画面进入第一人称视角（指针锁定）
- `W/A/S/D` 或方向键移动
- `Shift` 加速
- `空格` 跳跃
- `R` 回到出生点
- `Esc` 释放鼠标

建筑只有外观，不可进入；碰撞使用 AABB 分轴检测。

## 验收结果

| 项目 | 结果 |
|---|---|
| 页面 | 正常渲染，不白屏 |
| 资源 | `index.html` 与 `three.module.js` 均 HTTP 200，无外部 CDN |
| 异常 | 未捕获异常 0，`console.error` 0 |
| 截图 | 验收过程共 22 张，仓库保留 2 张关键截图，见 `verify/screenshots/` 与 `verify/report.md` |
| 帧率 | 约 75 FPS（HUD 读数 55~76 FPS） |
| 移动 | W/方向键约 6.0 m/s，Shift 约 11.1 m/s |
| 跳跃 | 约 +0.93 m，长按不会连跳 |
| 贴地 | 误差 ≤1.5 cm |
| 碰撞 | AABB 在 `x=-7.6` 处挡住建筑 |
| 重载 | 两次刷新截图 MD5 一致（固定随机种子 20240707） |
| 代码量 | 494 行（上限 500 行） |

详细报告见 [verify/report.md](verify/report.md)。

## 目录

```text
.
├─ README.md
├─ brief.md                      # 任务书
├─ roles.json                    # 角色与关卡定义
├─ prompts/                      # 各角色提示词
├─ agents/
│  ├─ planner/plan.md            # 方案
│  ├─ coder_a/index.html         # 最终交付页面
│  ├─ coder_a/notes.md           # 实现说明
│  ├─ coder_a/fix_round2.md      # 返工记录
│  └─ reviewer/review.md         # 审查结论
├─ shared/vendor/three.module.js # Three.js r160 本地副本
└─ verify/
   ├─ report.md                  # 真实验证报告
   ├─ result.json                # 验证结果
   └─ screenshots/               # 关键截图
```

## 技术点

- Three.js r160 单文件本地化，不依赖 CDN；
- 固定随机种子 `20240707`，布局可复现；
- `PlaneGeometry(200,200,128,128)` + 单一 `terrainHeight(x,z)` 地形；
- 9 栋 `makeBuilding()` 建筑；
- 40 棵树 + 24 块岩石，使用 `InstancedMesh`；
- 渐变天空球（`fog:false`）+ 方向光 2048 阴影 + 半球光 + 线性雾；
- 手写指针锁定（不依赖 `PointerLockControls`）；
- AABB 分轴碰撞与贴地移动；
- HUD 与加载失败兜底。

## 说明

- 这是个人作品集项目，用于展示多代理协作、代码审查与真实验证流程；
- `shared/vendor/three.module.js` 为 Three.js r160（MIT），版权归 Three.js 作者所有；
- 完整调度器与架构文档见 [debao-ai-workbench](https://github.com/Cwzsw-all/debao-ai-workbench)。

## License

本项目代码采用 MIT License；Three.js 遵循其自身 MIT 许可证。
