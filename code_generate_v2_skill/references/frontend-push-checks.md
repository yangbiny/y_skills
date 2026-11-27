# dtw-guide / hasaki 代码预览与提交推送

适用于这两个前台项目的开发与交付。用户最新约定：默认通过代码预览和静态阅读检查，允许本地单元测试和提交钩子，但不允许启动项目。此约定替代此前要求提交前单独执行单测、类型检查和构建的规则。脚本会变化，每次以当前分支文件和有效 Git 配置为准。

## 授权与执行边界

- `dtw-guide`：用户已于 2026-11-11 授权完成已批准修改和适用检查后自动提交、推送，无需重复请求批准；主分支写入确认、任务范围与工具权限仍遵循入口规则。
- `hasaki`：提交推送仍需当前会话明确授权。允许执行单测和钩子不等于授权提交推送。
- 默认只阅读源码、配置、测试代码与 Git diff，不主动单独运行 tsc、ESLint、Prettier 检查、编译、构建、物化产物或浏览器验收，也不为这些检查安装依赖或启动服务。允许的本地单测可按任务需要执行；正常提交钩子内的格式、lint、类型或构建步骤允许执行，但必须满足不启动项目和既有写入授权边界。
- 禁止启动应用、开发服务器或预览服务，包括 dev/start/preview、后台启动、测试 setup、hooks、E2E 或截图脚本间接启动；不能因进程是临时的或测试结束会关闭就视为允许。隔离的单测 mock/jsdom 环境不等于启动项目，但需检查实际 setup 调用链。
- 提交前只读检查有效 hooks 及被调用脚本。若钩子会启动项目、触发后台单测或执行未授权部署，停止该步骤并说明具体冲突；不擅自使用 `HUSKY=0`、`--no-verify`、改 hooksPath 或修改脚本绕过检查。
- 代码预览发现的缺陷、实际单测或钩子失败必须处理；按约定未独立运行类型检查、构建等不构成提交阻塞，也不额外要求用户接受这些既定验证边界。缺少执行证据时只能说未验证，不能声称通过。
- 提交只包含本次授权改动；不混入人工修改、无关暂存内容或无关未推提交。禁止强推、删除远端分支、重写历史、合并 PR 或擅自部署。推送可能触发已有远端 CI，这不等于本地启动项目；可读取已有结果，不擅自手动追加流水线或发布。

## 代码预览检查

1. 核对 cwd、分支、HEAD、工作区及暂存 diff、remote、upstream 和待推提交；只读 Git 查询与文件检索属于代码预览。真实目标明确后才组成提交推送命令，不猜测 origin 或目标分支。
2. 阅读适用 `AGENTS.md`、相关同类实现、入口、字段传递、状态变化和下游消费，检查空值、异常分支、旧数据兼容和用户交互。
3. 按影响阅读 `package.json`、锁文件、`tsconfig*.json`、Vite/Jest 配置、`.husky`、lint-staged、commitlint、CI 入口和被调用脚本。读取 `core.hooksPath` 确定实际钩子；配置存在不等于运行成功。
4. 阅读相关测试的场景、断言、mock、setup 及配置覆盖，识别缺失场景。按批准范围补充必要测试代码；不为满足形式化要求机械增加测试。
5. 从源码检查类型使用、import、转换链和构建模式；从配置判断测试是否可能被纳入检查，不能把阅读配置称为“类型检查通过”或“测试编译通过”。
6. 如执行本地单测，先确认入口不启动项目，使用项目现有工具和真实参数，记录命令、用例范围、数量和结果；缺依赖时按既有授权处理，并核验安装脚本副作用。零用例成功退出不能称单测通过。Jest 转译不等于完整 TypeScript 类型检查。

## dtw-guide 证据入口

以下是历史静态核验线索，仅供阅读当前配置时定位，不是要求执行的命令清单：

- `.husky/pre-commit` → `npm run test` → `jest -o --passWithNoTests`；该单测钩子允许正常执行，但先检查当前调用链是否会启动项目。历史上没有有效的项目 pre-push 检查。
- `package.json`：`build` 顺序调用 `build:compile` 与 `build:materialize`；`vite.config.ts` 中 vite-plugin-checker 的 import 和调用曾被注释，不能假定 Vite 包含完整类型检查。
- `tsconfig.json` 历史包含 `src/**/*.ts`，未主动覆盖 `lib/dual-public-path/plugin.test.js`；普通 tsc 不证明 Vue 模板或完整 Jest 转换链正确。
- `lib/dual-public-path/materialize.js` 的 `materializeTarget()` 会删除重建 `dist/`、`dist_online/`，替换 public-path sentinel 并检查残留；双包、manifest/资源映射相关改动通过阅读这些链路检查，不主动生成产物。
- `jenkinsfile` 的 Testing stage 历史只输出文字；Makefile 和部署脚本另有清依赖、安装、上传及写构建历史的操作，不执行整个 CI/Makefile 作为本地检查。
- 提交信息沿用用户约定 `[it reboot]变更内容[from codex]` 并核对当前规则；安装了 commitlint 依赖不等于存在有效 commit-msg 钩子。

## hasaki 证据入口

- `.husky/pre-commit` → `npx --no-install lint-staged`；历史上 JS/JSX/TS/TSX/MTS 依次执行 `prettier --write`、`pnpm test:staged`、`pnpm lint:staged`，部分文档/样式仅格式化。这些正常钩子允许执行；先检查实际匹配任务和不启动项目的边界，执行后重新阅读最终 diff。
- `test:staged` 使用 Jest `--findRelatedTests`；`jest.config.ts` 的 `createJestConfig()` 使用 babel-jest。相关测试选择和转译不等于完整类型检查，不能仅看退出码报告所有测试通过。
- `.husky/pre-push` 历史为空；`.husky/commit-msg` 调用 commitlint，遵循 Conventional Commits，不套用 dtw-guide 的消息格式。
- `tsconfig.json` 历史包含 src、shared 中测试，未主动覆盖 `jenkinsScripts/*.test.ts`；`typecheck:node` 涉及 Vite/Jest 配置与 bin/dev.ts。仅按影响阅读这些配置，不单独运行类型检查。
- `jenkinsfile` → `jenkinsScripts/pipeline.js` → SW 构建及 `jenkinsScripts/build.js`；历史 feature 分支构建 test，master 构建 production/test，Testing stage 被注释。涉及构建链时阅读 SW、模式选择和产物消费，不主动运行 `build:test`、`build:production` 或 `build:sw`。
- `vite.config.mts` 与 `jenkinsScripts/buildCompileSemantics.js` 的 `getSentryPluginSemantics()` 控制上传；生产环境、master release 且配置齐全时可能上传 sourcemap/release 信息。即使在钩子内，也需遵守外部写入授权，不输出密钥。
- `@duitang/dt-base` 使用方式变化时，阅读 **vite.config.mts 中真实生产 Babel 配置**和深层 import 转换链，检查是否可能残留未绑定原始标识符；不自动运行转换验证，不把源码推断写成编译证明。
- CI/CD 变化涉及 `jenkinsfile`、`jenkinsScripts/`、`vite.config.mts` 时，按批准范围同步检查和更新 `jenkinsScripts/cicd-guide.html`。
- `test:build` 的 `bin/verifyBuild.js` 会启动服务/浏览器并截图，`test:main` 涉及 Playwright/E2E，不属于本次允许的本地单测，不执行这些入口。业务路由、移动设备和保存行为只给出待人工验收建议，不自动启动项目做页面验证。

## 提交、推送和交付

1. 对最终改动完成代码预览；如运行单测则记录真实结果。实际失败或已发现缺陷需处理，不把“未发现明显问题”表述为运行验收通过。
2. 按授权仅暂存本次文件/变更块，阅读暂存 diff 和提交信息；确认正常 hooks 不违反禁止启动项目等边界后提交，无需为了已允许的钩子重复请求批准。
3. 检查提交退出状态、SHA 和文件清单；钩子改写文件后重新预览最终内容，必要时按相同边界补充相关单测。提交失败停止，不继续 push，不自动 amend/rebase 他人提交。
4. 核对待推提交均获授权后向确认的远端同名目标推送；非快进、认证或其他拒绝时报告原因，不强推或擅改目标。
5. 推送后只读核对远端包含本次提交；并发提交可通过祖先关系确认。无法核实则说明，不声称远端确认成功。
6. 交付说明代码预览范围、结论、实际单测/钩子结果，以及未启动项目、未进行浏览器运行验收；未独立执行的类型检查和构建写明未执行。报告 commit、push 与已知 CI 状态，未读取对应 CI 结果不得声称 CI 通过。

## 核验快照

脚本事实静态核验于 2026-11-11：dtw-guide `feature/impassive/custom_editor_v6` / `734e7802`；hasaki `master` / `46a6734f0`。历史 Node 要求均为 `>=24.11.0`，hasaki 声明 pnpm `10.22.0`；需要运行允许的单测或钩子时核对当前配置和环境，不将快照当永久事实。本次更新 skill 未运行这些仓库的类型检查、构建、单测或推送，快照不代表检查通过。
