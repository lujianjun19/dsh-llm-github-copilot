# DeepSeek Harness 0.3.0-rc.1 兼容性评估

> 「结论」至「建议的后续修改」是 2026-12-14 实施前的检查快照，插件基线为 `0.4.14`；实施结果见文末。当前发布状态以 npm 为准。

## 结论

**如果要支持 0.3.0-rc.1，需要修改兼容声明和测试；目前没有发现必须修改认证运行时代码的证据。** 原样安装会被 Harness 拒绝。隔离测试中，仅对本次精确版本组合授予风险豁免后，现有浏览器冒烟测试通过；这不等于全面兼容，也不建议用户在真实 profile 中绕过保护。

[npm 元数据](https://registry.npmjs.org/@deepseek-ai%2fdsh)显示，检查时 `next` 是 `0.3.0-rc.1`（2026-12-12 发布），`latest` 仍是 `0.2.2-rc.5`。二者都是预发布版。插件 [npm latest](https://registry.npmjs.org/@lujianjun19%2fdsh-llm-github-copilot) 是 `0.4.14`。

## 发现

1. **安装门禁：已复现。** 插件 `package.json` 的 DSH peer 范围以 `^0.2.2-rc.1` 为最高分支，不包含 `0.3.0-rc.1`。用精确版本的 DSH 和打包插件在临时 profile 执行 `dsh plugin add`，报 `installation rejected`，列出了不兼容的 DSH peer 要求并回滚安装。已有安装升级后的具体表现本次未实测。
2. **React 声明需要评估。** 插件的 React peer 是 `^18.2.0`；上游 [0.3.0-rc.1 发布说明](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.1)宣布客户端升级到 React 19，[settings-general 包](https://registry.npmjs.org/@deepseek-ai%2fdsh-client-ui-settings-general/0.3.0-rc.1)开发依赖为 `^19.3.1`。npm SemVer 确认该版本不满足插件的 React peer。豁免后的浏览器测试通过，不证明所有安装布局都不会发生重复 React 或其他问题；应验证解析及新旧 React 回归，再决定支持范围。
3. **Node 和 Cordis：** [DSH 元数据](https://registry.npmjs.org/@deepseek-ai%2fdsh/0.3.0-rc.1)要求 Node `^24.22.3 || >=26.13.1`，使用 Cordis `~4.2.0`。本机默认 Node `24.22.1` 不满足 DSH 的要求，本次在临时目录使用 `24.22.3`。npm SemVer 下 Cordis `4.2.0` 满足插件现有 `^4.0.4` peer，不需仅因该版本再加分支；仍须运行兼容测试。
4. **凭证与 Web 接口：** 上游 [llm-pi-ai 的 auth.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/llm/llm-pi-ai/src/auth.ts)仍用 `llm-pi-ai` scope、provider id 和 grant payload；[Connection](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/client/connection/src/index.ts)仍将共享 `/api` 标为需要认证；[Settings slots](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/client/ui-settings/src/client/contract/slots.ts)仍有 section 和 icon，并支持通过 `settings.section.view` 在 Plugins 页面投影。源码观察与下述冒烟测试不覆盖所有组合。
5. 上游依赖 [pi-ai `^1.9.0`](https://registry.npmjs.org/@deepseek-ai%2fdsh-llm-pi-ai/0.3.0-rc.1)；本次解析到 `1.10.0`。其 Copilot refresh 接受插件构造的 grant 并生成插件可读取的字段，已做下述 fixture 测试。这个依赖范围未来可能解析到不同版本，不能据此保证将来不变。

## 测试与边界

- 直接复用仓库 smoke 脚本的临时副本，只放行 `0.3.0-rc.1` 并将该版本识别为有 icon slot；不修改仓库脚本。使用 npm 精确安装 DSH、Node `24.22.3`、pnpm `12.16.1` 和打包插件。首次未豁免安装被拒绝。
- 在新的临时 `DSH_HOME` 对 **插件 0.4.14 + DSH 0.3.0-rc.1** 授予精确版本豁免后重试：打包安装、配置树、运行时依赖、Host 启动、未认证 API 401、英文设置页和图标、环境 token 退出提示、fixture 设备流登录/退出、聊天命令与对话框均通过；无未捕获页面异常。打包时现有 41 项单元测试通过。
- 另以 fixture HTTP 响应单独调用安装得到的 pi-ai `1.10.0` Copilot refresh：插件的初始 grant 被消费，返回的 grant 可由插件读取原 token 和模型 ID。该检查不经过 Harness route 的完整请求路径。
- 未使用真实 GitHub 凭据、真实授权或 Copilot 推理；未测中文界面、Plugins 页面投影、已安装插件的升级过程、各种包管理器布局或全部旧版回归。测试使用临时用户 HOME、工作区和 profile，不更改真实 profile。

## 建议的后续修改

1. 在验证后为相关 DSH peer 增加 `^0.3.0-rc.1`；评估 React peer 同时覆盖 18 和 19，避免仅放宽声明而忽视解析结果。保留现有版本支持和凭证写后回读。
2. 调整 `scripts/test-harness.mjs` 的版本校验与 icon slot 判断，增加 `0.3.0-rc.1` 的 CI 阻塞测试，并保留现有矩阵。加入 Plugins 页面投影与真实依赖解析检查；对旧版本运行回归。
3. 将开发依赖、lockfile 及双语 README、用户指南、`AGENTS.md` 和工作流中的支持声明按测试结果同步。明确 Node 是 DSH 自身的运行要求，不应将本次临时测试的 Node 变更误写为插件已经调整。
4. 有条件时补充真实账号授权和 consuming route 推理验证。模型发现与请求序列化仍由上游 route 负责，不应因此重新移入本插件。

## 实施结果（2026-12-14，发布前快照）

> 以下是本分支的结果，远端 CI 尚未运行；插件尚未发布。

- 所有 DSH peer 增加 `^0.3.0-rc.1`，保留旧版本分支；React peer 改为 `^18.2.0 || ^19.0.0`。Cordis peer `^4.0.4`、运行时依赖、Host/Client 代码和凭证写后回读均未改。
- 开发依赖和 lockfile 升到 `0.3.0-rc.1`、Cordis `^4.2.0`、React 19。`dsh-atomic-write` 0.3 新增 `dsh-error` peer，仓库使用 `legacy-peer-deps`，因此将其加入开发依赖。
- `test:harness` 接受 `0.3.0-rc.N` 并默认使用 `0.3.0-rc.1`；0.3 使用正式 icon slot，并新增插件管理页检查：打开本插件、进入 Configure 后显示本插件的登录页面而不是自动生成的配置表单，再返回详情页。所有版本还检查 profile 和插件目录中没有安装 `react` / `react-dom`：测试 profile 使用 `autoInstallPeers: false`，React 由 Harness 客户端外壳提供。
- CI 增加阻塞项 `0.3.0-rc.1`（最新 Node 24），并在 Node 26 上额外运行 `0.3.0-rc.1`。
- 本机安装 Node `26.15.0`（nvm）用于验证。无豁免安装后，`0.3.0-rc.1` 的完整 smoke 测试在 Node `26.15.0` 和 `24.22.3` 上通过；单元测试（41 项，含真实 credentials-local 0.3 集成测试）和 `npm run check` 在 Node 26 上通过。`0.1.7-rc.1`、`0.2.0-rc.2`、`0.2.1-rc.2`、`0.2.1-rc.3`、`0.2.1-rc.5`、`0.2.2-rc.1`、`0.2.2-rc.5` 在 Node `24.22.1` 上通过回归。
- 首轮 4 个版本并行运行时，`0.2.1-rc.5` 和 `0.3.0-rc.1` 各有一次在 `/copilot-login` 设备码弹窗关闭后立即查询到未登录状态而失败；两者单独重跑均通过，此后 13 次并发的 0.3 运行均未复现。由于已支持的 0.2.1-rc.5 也出现过，不能归因于 0.3；原因未查明，记为负载相关的测试不稳定。
- 仍未验证真实 GitHub 账号授权、Copilot 推理、中文界面和 rc 范围内的后续版本。
