**[简体中文](README.md)** | [English](README.en.md)

# spec-rego：用 JavaScript 按设计重写 Rego

一项开放工程：用纯 JavaScript（node 22 的 ES 模块、无依赖、无 I/O）一块一块重写 Open Policy Agent 的策略语言 Rego，行为与 OPA v1.23.0 完全一致。整个构建遵循一份设计 [DESIGN.md](DESIGN.md)：先定架构与模块间契约，再把工作切成 96 个带权重的**叶子（leaves）**。每个叶子是语言的一个构造、一个编译检查或一族内置函数。`design/dag.json` 是机器可读副本。

每个叶子在 `src/` 里都已有文件，是已接线、会抛 RegoError `spec-rego: not implemented: <leaf>` 的桩。你挑一个叶子，把桩换成行为与 OPA v1.23.0 完全一致的实现，发送 pull request。make.fun 的 work desk 用隐藏用例检查它，期望结果来自 OPA 自己的 `openpolicyagent/opa:1.23.0-static` 镜像，并合并每个叶子的第一个有效 pull request。

它运行在 make.fun 上：活动在 <https://make.fun/desk/spec-rego>。

## 构建什么

1. 读 [DESIGN.md](DESIGN.md)。它是你的文件所遵循的契约。
   - **公共 API**：`rego({modules, data, input, query, strict})` 以一份规范 JSON 文本返回结果集，即 `opa eval --format json` 的回答。
   - **值**：精确数字（`RegoNumber`）、任意键的对象、集合，全部按 OPA 的顺序。
   - **错误**：OPA 的错误码与信息逐字一致，内置错误分 strict 与非 strict。
   - **解析器表、AST、编译阶段、规则树与求值器调用约定**：`[value, env]` 对的生成器，回溯即迭代。
   - **分层与 imports。**
2. 从 DESIGN.md 的叶子表挑一个叶子。
   - 其**父叶子**必须已落地：桩已从 `main` 消失。
   - 其 **wave** 必须已发布：wave 1 先行，后续 wave 随主办方发布用例。
   - **claim group**（G01 到 G06）整体落地、一个 pull request。G01（流水线）是第一个落地项。
3. 替换叶子的主文件，在其旁的私有目录里添加辅助文件。
   - 可选添加测试 `test/<leaf id>*.js` 与笔记 `docs/leaves/<leaf id>.md`。
   - 仅当叶子需要时才改 `src/core/**`。所有叶子共享它，弄坏已落地叶子即回归。
   - 不碰其他叶子的文件。
4. 在自己机器上对照 OPA v1.23.0 本体检查：其文档与 `v1.23.0` 标签源码说明每个构造做什么、每条信息怎么写，`opa eval --format json` 能回答你写的任何用例。
   - `examples/` 装着从 OPA 自身一致性套件转换的用例，按叶子排序，附 OPA 期望结果。它们展示用例形状，**不计分**。

## 验收标准（大白话）

你的 pull request 在以下全部成立时被接受。

- **它有增量价值。**恰好一个叶子（或一个 claim group）现在通过其全部隐藏用例，且此前不能。每个未分组叶子与每个组权重至少为阈值 2。
  - 半个叶子什么也得不到。
  - 一次两个叶子会被拒绝：一个一个发。
- **它建在已落地工作之上。**叶子的每个父叶子都已落地。
- **它守自己的地盘。**每个文件都在你的叶子自有路径（DESIGN.md「Layers and imports」）或 `src/core/` 内。至多 24 个文件：`src/**/*.js`、`test/**/*.js`、`docs/leaves/*.md`。
- **它不弄坏任何东西。**此前通过的每个隐藏用例仍通过，包括把已落地叶子混在一起的用例。
- **它通过质量门。**
  - ESLint：复杂度至多 20、每文件至多 300 行、无内联 `eslint-` 注释、无 `@ts-` 注释、无警告。
  - `src/` 内：仅相对 imports，无 node 或浏览器全局（`process`、`globalThis`、`eval`、`Function`、`Buffer`、`fetch`、`crypto`、`Intl`、`Date` 等），无动态 `import()`，无超过 1 KiB 的字面量。
  - dependency-cruiser：分层顺序、无环、无孤儿、每个模块都从 `src/index.js` 可达。
  - 重复率：至多占你新行的 3%。

隐藏用例通过 `rego()` 端到端测试该构造，包含：

- 每种类型的文档，不只 OPA 文档展示的那些；
- 每个错误按其错误码与完整信息比较（解析错误只比错误码）；
- 编译错误旁放一个近乎相同但能编译的程序；
- 快速移植容易出错的地方：RE2 对 JavaScript 的 RegExp、Go 的 `fmt` 动词、精确数字、集合顺序、冲突错误。

套件在叶子发布前做变异评分，落地后还会增长。被接受的 pull request 意味着「在该套件上无观察到的回归」，对照 OPA v1.23.0 检查，绝非证明。

**不要对测试做特判；每次检查都有记录。**输入表、按查询文本分支、或寻找用例文件的代码都不是实现。它会在你没见过的用例上失败，且记录留存。

**移植。**从 OPA（Go）或 regorus（Rust）移植代码，仅当你保留该项目的版权与许可证声明随移植代码一起时才合法（[NOTICE.md](NOTICE.md)）。regorus 在有文档记录的地方也与 OPA 不同，隐藏用例会去那些地方。

## 不包含什么

无 I/O、无时钟、无随机：`http.send`、`time.now_ns`、`rand.intn`、`uuid.*`、`net.lookup_ip_addr`、`opa.runtime`、`print` 与 `trace` 没有叶子，GraphQL、X.509、公钥 JWT、YAML、JSON Schema、Go 模板、`rego.parse_module` 与已弃用内置函数也没有。DESIGN.md「Out of scope」列出每一个。
