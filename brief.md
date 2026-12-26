# 任务书：pilot-001 最小 3D 建筑地形场景网页

## 基本信息
- 任务 ID：pilot-001
- 任务根目录：`<task-root>`
- 总指挥：外部指挥官（用户/审核者）
- 项目管家：de宝
- 执行 Worker：豆包工作（本地电脑 + 项目模式），三个逻辑子代理依次协作

## 目标
在任务根目录内完成一个**单文件、可运行、尽量简单**的 3D 网页场景：
- 展示程序化地形、建筑、树木/岩石、天空、太阳光、雾和阴影；
- 用户可以用第一人称在场景里四处移动看风景；
- 不依赖付费服务、不下载大型在线素材，Three.js 可以使用 CDN importmap；
- 先保证能运行，再谈细节美化。

## 非目标
- 不做多人在线、账号系统、后端数据库；
- 不做真实地图/真实建筑数据；
- 不接入付费 API、不要求登录任何外部平台；
- 不做复杂物理引擎、角色骨骼动画、移动端适配；
- 不安装 npm 依赖、不使用打包构建工具。

## 目录与文件所有权（只允许写自己负责的目录）
```text
pilot-001\
  brief.md                         # 任务书，只读，不要改
  roles.json                       # 角色表，只读，不要改
  prompts\                         # 角色提示词，只读
  agents\
    planner\
      plan.md                      # 规划代理写
      result.json                  # 规划代理写
    coder_a\
      index.html                   # 实现代理写（核心交付物）
      notes.md                     # 实现代理写（可选）
      result.json                  # 实现代理写
    reviewer\
      review.md                    # 审查代理写
      result.json                  # 审查代理写
  shared\
    vendor\
      three.module.js              # 已由项目管家准备好的本地 Three.js（只读，不要改）
  verify\                          # 验证区，由 debao 验证角色写
  deliverables\                    # 最终交付区，由 de宝/集成层写入，子代理不要写
```

## 子代理顺序与关卡
1. `planner`：只出方案，不写代码；完成后 `next` 必须是 `await_confirm`，不能直接进入实现；
2. **方案关卡**：总指挥/用户确认方案后，才允许启动 `coder_a`；
3. `coder_a`：读取方案，实现 `agents/coder_a/index.html`；
4. `reviewer`：只审查和写报告，不修改代码；
   - `verdict=pass` → `next=debao`；
   - `verdict=needs_fix` → `next=coder_a_round2`；
   - `verdict=blocked` → `next=await_confirm`；
5. `coder_a_round2`（只在 reviewer 判 `needs_fix` 时启用）：只针对 `review.md` 的问题清单修改 `agents/coder_a/index.html`，最多 2 轮，第三轮转人工；完成后回到 `reviewer` 复查；
6. `debao`：本地验证角色，启动静态服务器并做浏览器/控制台/截图检查，写 `verify/report.md` 和 `verify/result.json`；
7. 总指挥/用户：最终验收，决定是否复制到 `deliverables/`。

每个角色完成后必须写自己的 `result.json`，没有产物不算完成。

## 验收标准
1. `agents/coder_a/index.html` 存在，单文件可运行，浏览器打开不白屏，无未捕获 JS 错误（由 `debao` 验证角色实际打开页面并检查控制台/截图）；
2. 场景包含：程序化起伏地形、至少 8 栋建筑、树木/岩石、天空/光照/雾/阴影；
3. 交互包含：鼠标看方向、WASD/方向键移动、Shift 加速、空格跳跃、R 重置；人物贴地，建筑有简单 AABB 防穿墙；
4. 不依赖外部模型/贴图；Three.js 使用本地 `shared/vendor/three.module.js`，通过 importmap 引用（相对路径 `../../shared/vendor/three.module.js`），不依赖 CDN；
5. 代码控制在 500 行以内，超过需在 `notes.md` 说明；避免过度设计；
6. 每个角色都输出结构化 `result.json`，说明产物、检查结果、风险和待决问题。

## 关卡规则
- **方案关卡**：规划代理完成后，`next` 设为 `await_confirm`，由总指挥/用户确认方案后才能启动实现代理；
- **实现关卡**：实现代理只能改 `agents/coder_a/`，不能改任务书、方案、审查目录和任务目录外文件；
- **审查关卡**：审查代理只能读代码和写 `agents/reviewer/`，不能直接修代码；
- **返工关卡**：`needs_fix` 时由 `coder_a_round2` 只按问题清单修复，最多 2 轮，第三轮转人工；
- **验证关卡**：`debao` 在任务根目录启动静态服务器，实际打开页面检查控制台错误和截图，写 `verify/report.md` 与 `verify/result.json`；未通过不能宣布完成；
- 任何角色都不能说“我检查过了”代替证据；必须给出文件、命令输出或具体行号。

## 安全与限制
- 只操作任务根目录，不碰 `<workspace>` 下的其他项目；
- 不读取/发送 API Key、QQ 配置、gateway.json、聊天记录、角色卡；
- 不安装依赖、不运行长期驻留服务、不删除任务目录外文件；
- 不创建额外子代理，不修改任务书和角色提示词；
- 需要写入/执行命令时使用“按需确认”；
- 遇到信息不足或阻塞，写入 `result.json` 的 `questions`，不要猜测或编造完成。

## 交接格式
每个角色的 `result.json` 至少包含：
```json
{
  "role": "planner | coder_a | reviewer",
  "status": "done | needs_fix | blocked",
  "summary": "一句话结果",
  "artifacts": ["相对路径"],
  "checks": [],
  "risks": [],
  "questions": [],
  "next": "coder_a | reviewer | debao"
}
```

