# pandas — 协作规范

Go 版本的 pandas：`DataFrame` / `Series` / `Vector` 的主实现，并向通达信公式族扩展出 Go / C++ / Rust / Zig
四语言对齐的 `formula/`。依赖 `quant1x/num` 提供数值与向量内核。

## 目录

| 节 | 内容 |
| --- | --- |
| [1](#1-项目定位) | 项目定位 |
| [2](#2-环境与版本基线) | 环境与版本基线 |
| [3](#3-目录与多语言布局) | 目录与多语言布局 |
| [4](#4-测试与夹具) | 测试与夹具 |
| [5](#5-代码规范) | 代码规范 |
| [6](#6-文档规范) | 文档规范 |
| [7](#7-工单与台账) | 工单与台账 |
| [8](#8-编码与提交) | 编码与提交 |
| [9](#9-版本与发布) | 版本与发布 |

## 1. 项目定位

- **Go 是主实现**：`dataframe*.go`、`series*.go`、`vector*.go`、`ndframe.go` 构成数据帧语义。
- **`formula/` 是四语言对齐层**：同一公式在 Go / C++ / Rust / Zig 各一份，语义、误差与边界一致。
- **数值内核不在这里**：精度、归约、SIMD 分派由 `quant1x/num` 承担，本仓只调用，不复制实现。

## 2. 环境与版本基线

| 项 | 基线 |
| --- | --- |
| Go | `go.mod`（`go 1.27.3`） |
| Rust | `rust-toolchain.toml`（1.100.1，edition 2024） |
| C++ | `cpp/CMakeLists.txt` 的 C++ 标准；依赖走 conan |
| Zig | `build.zig.zon` 的 `minimum_zig_version` |
| Python | 仅测试与脚本（`tests/run_all.py` 等），不参与库实现 |

## 3. 目录与多语言布局

### 3.1 根包按「类型_功能」切分

| 前缀 | 内容 |
| --- | --- |
| `dataframe.go` + `dataframe_*.go` | 数据帧本体与 csv / group / join / select / strings / struct / type / fillna / indexes / options / records / remove / subset / map |
| `series.go` + `series_*.go` | 序列本体与 convert / ewm / functions / rolling / utils |
| `vector*.go` | 向量容器与追加、排序、区间、滚动、EWM、逻辑、类型 |
| `ndframe.go` | 上述两类共享的框架层 |

新增能力优先落到对应前缀的文件；一个文件超过几百行再拆，拆出的名字仍带前缀。

### 3.2 `formula/` 的语言目录规则（本文件被 `Cargo.toml` 引用的一节）

- **一条公式一组同基名文件**，平铺在 `formula/`：`abs.go`、`abs.h`、`abs.rs`、`abs.zig`，测试是 `abs_test.go`。
- **聚合文件只做声明与重导出**：`lib.rs`、`formula.h`、`formula.zig` 不含业务逻辑；新增公式必须同时在这三个
  聚合文件里登记，否则对应语言侧用不到。
- **C++ 的构建入口在 `cpp/`**（`cpp/CMakeLists.txt`、`cpp/README.md`），源码仍读 `formula/` 下的 `*.h`；
  不要在 `cpp/` 里复制一份公式实现。
- **某语言暂缺一条公式**：在该公式的 Issue 里登记「未落地」与原因，并在 `formula/README*.md` 写明；
  不留空实现——空实现会被读成「这里已经支持」。

### 3.3 `tests/`

- `tests/README.md` 是测试的唯一说明：分语言命令、`--only` 用法、夹具位置。
- `tests/fixtures/` 存跨语言对拍的输入与期望值；`tests/formula/`、`tests/features/` 是场景用例。
- 夹具口径**不许为了迁就某语言实现而改**：先记 Issue，定案后再动夹具。

### 3.4 `temp/` 是垃圾站

临时脚本、探针、`issue.md` 草稿这类一次性产物落 `temp/`，不入库、不进提交。

## 4. 测试与夹具

| 语言 | 命令 |
| --- | --- |
| Go | `go test ./...`；竞态与覆盖率用 `./go.test.sh` |
| 公式（Go） | `go test ./formula/` |
| Rust | `cargo test`（`Cargo.toml` 声明了 fixtures / features / onnx 三组 `[[test]]`） |
| C++ | `cmake -S cpp -B cpp/build` → `cmake --build cpp/build` → `ctest --test-dir cpp/build -C Debug --output-on-failure` |
| Zig | 见 `tests/README.md`（`zig test`） |
| 全语言 | `python tests/run_all.py`（`--only go` 只跑 Go） |

- 新增能力必须带用例：Go 侧与被测文件同前缀（`dataframe_group_test.go`），公式侧 `*_test.go`。
- 边界优先：空输入、全 NaN、单元素、索引重复、类型混杂各至少一条。

## 5. 代码规范

- 注释回答「这是什么、怎么做」；不写变更叙事。
- 公开 API 只暴露必要能力；调试开关一律 `debug_` 前缀，默认即生产行为。
- 与 `quant1x/num` 的边界要清晰：本仓不做数值精度兜底，缺能力去 num 提需求。
- 错误一律返回而不是 panic；`nil` 与空集要分开表达。

## 6. 文档规范

- `README.md`：定位、环境要求、分语言测试入口。
- `tests/README.md`：测试命令与夹具说明（唯一来源，别处只引用）。
- `formula/README.md`、`formula/README-rust.md`、`formula/README-zig.md`、`cpp/README.md`：各语言侧的取舍与现状。
- 文档里的字母与数字一律半角，全角只留给汉字与中文标点。

## 7. 工单与台账

每项任务先在 Codeberg（`quant1x/pandas`）建一张 Issue，再动代码。

- **标题模板** `type[scope]:一句话`（半角冒号）：`type` 取 `特性` / `缺陷` / `任务` / `文档`；`scope` 取
  `dataframe` / `series` / `vector` / `formula` / `cpp` / `docs` / `ci`。
- **正文四段**：背景 / 需求 / 不在本次范围 / 验收（跑哪些命令、期望结果）。
- **`docs/issues/<工单号>-<标题>.md` 是本地台账**（首次建单时创建该目录）：本地是源，平台上的 issue 是
  它的镜像。
  - 命名：编号原样放最前、不补零（编号由建单接口返回，本地不预分配、不猜）；其后接标题原文，非法字符
    `\ / : * ? " < > |` 与半角括号换成 `-`，连续 `-` 合并。
  - 结构：标题 → 属性表 → `## 正文` → `## 评论（N）`，评论按时间追加、不删旧条。

五步，多轮调整重复 3→4→5：

| 步 | 做什么 | 落点 |
| --- | --- | --- |
| 1 | 建本地台账：正文四段起草 | `docs/issues/draft-<slug>.md` |
| 2 | 建 issue：拿返回值把草稿改名为 `<工单号>-<标题>.md`，属性表与索引补全 | 平台 + 台账 |
| 3 | 实现 | 代码 |
| 4 | 补台账：改正文、追加评论 | 台账 |
| 5 | 同步平台：`edit --body-file`、`comment --body` | 平台 |

**台账是源**：改口径先改台账再同步。**不从平台导入**：导出会整份覆盖台账，只在补回从未手改的历史单时用。

## 8. 编码与提交

- 源码 UTF-8 无 BOM、LF；`.bat` / `.cmd` 例外（GBK + CRLF，禁 BOM）。
- 提交信息中文，主题 `type[language]:summary`（`language` 取 `go` / `cpp` / `rust` / `zig` / `multi`），
  正文 `- ` 分条，**首条写工单号**。
- 不得含版本号、tag、发布信息，不得带 `Co-authored-by` 或 AI 署名。
- Windows 下中文提交信息写 `.git/commit-msg.tmp` 后 `git commit -F`。

## 9. 版本与发布

- 版本由 tag 与 auto-changelog 决定，清单文件里的版本号不手工维护。
- `CHANGELOG.md` 由 auto-changelog 生成，不手工编辑。
