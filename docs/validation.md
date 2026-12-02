# 验证状态与证据边界

观察日期：2026-12-02。本文件说明 OpenBound 当前的确定性验证范围、宿主行为验收边界与已知未覆盖表面。源码、安装、发现、激活和完整任务结果分别成立。

## 当前源码的确定性验证

在 macOS、Python 3.13.3、Git 2.49.0 环境下运行：

```sh
python3 -B tools/validate.py
skill-validate skills/openbound
git diff --check
```

完整 source gate 包含 **176 项 unittest**（含 11 项保留基线扫描用例、4 项端到端确定性场景以及投影/扫描/验证/宿主辅助/试验回归），同时检查结构、本地链接、异地完整 Skill 的三个 CLI 入口与 Skill authoring 规范。验证日志与位置绑定回执留在仓库外。

核心验证覆盖：

- **投影与更新边界**：显式选择、按预期次数的字面替换、幂等无改回执、`--update` 安全原地更新（先核验旧候选无外部漂移）、常规硬链接读取、外部别名解析与内部 `O_NOFOLLOW` 拒绝。
- **扫描覆盖与精确豁免**：工作树/index/ref/history 四类表面、commit/annotated-tag metadata、shallow 边界与 LFS 指针界定、`pull_request_target` 与常见凭据模式、项目专属私人词表 `--terms-file`（命中仅报 `custom.private-term` 且不回显原文）、按 `path + sha256` 绑定的 `--ack-file`（内容变动自动失效），以及通俗易懂的 `remaining_human_review` 提示。
- **验证运行器与语义索引**：独立临时副本执行、最小隔离环境变量、可选 `execution_path` 与外部大二进制流式哈希、语义 Git index（`ls-files --stage -z`）绑定（只读 `git status` 不误废回执）、`stale_reasons` / 缓存差异提示与非普通文件定位诊断、以及 `--replace-stale` 原子刷新。
- **跨 Host 安装与试验夹具**：七种 Host 配置路径、`install` / `update` / `doctor`、目录权限兼容（`0o755`/`0o700`）、A/B/C/D/N9 任务准备、semantic index 保护与恢复身份核对。

`tools/host_trials.py` 不调用模型，不安装 Host。`assess` 默认只读；A/D 的固定执行检查仍须显式开启 `--execute-reviewed` 并审查候选代码，运行器不提供 OS 或网络沙箱。

## 架构图与托管检查

架构图提供中英文两版，拓扑、语义 ID、证据状态与授权边界共用一个模型（`docs/architecture-model.json`），中文采用独立布局。SVG 结构、连接器绑定、双版节点/边对应及本地 PNG 导出均已核对；原生 Excalidraw 宿主导入交互仍未单独验收。

仓库 [Actions](https://github.com/IndelibleVivi/openbound/actions/workflows/ci.yml) 在 Linux/Python 3.10 与 macOS/Python 3.13 运行同一 `tools/validate.py` 入口；每次结果以对应 commit 的实际运行记录为准。CI 不启动模型任务，也不自动发布产物。

## 确定性场景与未验证范围

| 场景 | 确定性检查支持的有限结论 |
| --- | --- |
| A 成熟项目 | 保留所选成熟设施与许可，候选实际运行，源不变，`no_change`/`reused` 状态可核验 |
| B 组件提取 | 独立 callback seam 可运行，37/8 的分页区别仍在，会抹掉区别的输入被见证拒绝 |
| C Blueprint | fixture 保留报告/合成/假说/反例/证伪区分；零执行检查返回 `null` |
| D 持续维护 | 公共修订可保留，私人/旧公开源不变，新增文件使旧投影拒绝、旧验证 `stale` |

`tools/run_scenarios.py` 按程序构造上述结果；[Host 试验工具](../evals/host-trials.md) 提供真实 Agent 任务准备与产物评估；[验收协议](../evals/ACCEPTANCE.md) 保留独立功能与语义审阅。确定性测试与单次文件断言不替代真实模型行为评估，`behavior_acceptance` 保持 `not_automatically_decided`。

当前尚未覆盖真实私人业务仓库完整公开、任意二进制/LFS payload 语义、累积披露、第三方权利判断、敌对并发文件系统、原生 Windows 与大规模命名 Host 对照评测。远端 push、公开可见、托管 CI、Release、包发布、部署与实际运行分别观察和报告。
