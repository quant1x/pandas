# AGENTS.md — 智能体入口

本文件是 AI 编码助手在本仓库工作时的入口；规范全集在 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 1. 开工前必读

| 顺序 | 文件 | 作用 |
| --- | --- | --- |
| 1 | 本文件 | 硬约束与常用命令 |
| 2 | [CONTRIBUTING.md](CONTRIBUTING.md) | 布局、命名、测试、工单、提交 |
| 3 | [README.md](README.md) 与 `tests/README.md` | 分语言测试命令与夹具说明 |

## 2. 硬约束

| # | 规则 | 细则 |
| --- | --- | --- |
| 1 | **Go 是 DataFrame / Series 的主实现**；`formula/` 里的公式按「一公式四文件」对齐 Go / C++ / Rust / Zig | §3.1、§3.2 |
| 2 | **文件按「类型_功能」切分**（`dataframe_csv.go`、`series_rolling.go`、`vector_sort.go`），测试与被测文件同前缀 | §3.1 |
| 3 | **夹具口径不许迁就实现**：与某端口径不一致时先记 Issue，不直接改 fixture | §4 |
| 4 | **注释只说实现**；变更叙事写进提交信息 | §5 |
| 5 | **先建单再动手**，工单台账在 `docs/issues/`，本地是源、平台是镜像 | §7 |
| 6 | 源码 UTF-8 无 BOM、LF；`.githooks/` 已提供 `pre-commit` / `commit-msg`，首次 clone 后 `git config core.hooksPath .githooks` | §8 |
| 7 | 版本号与 `CHANGELOG.md` 由 auto-changelog 生成，不手工改 | §9 |

## 3. 常用命令

| 目的 | 命令 |
| --- | --- |
| Go 全量测试 | `go test ./...` |
| Go 竞态 + 覆盖率 | `./go.test.sh` |
| 跨语言一键对拍 | `python tests/run_all.py`（`--only go` 只跑 Go） |
| 公式单测（Go） | `go test ./formula/` |
| Rust | `cargo test` |
| C++ | `cmake -S cpp -B cpp/build` → `cmake --build cpp/build` → `ctest --test-dir cpp/build -C Debug --output-on-failure` |
| Zig | `zig test`（入口与参数见 `tests/README.md`） |

## 4. 交付前自检

1. **四语言对齐**：本次涉及的公式在 Go / C++ / Rust / Zig 里都已改，或明确记录「未落地」及原因。
2. **测试**：受影响语言的用例已补；`python tests/run_all.py` 或对应单语言命令实跑过。
3. **夹具**：`tests/fixtures/` 未为了迁就实现而改；确需改口径先有 Issue 记录。
4. **文档**：`README.md`、`tests/README.md`、`formula/README.md` 与实际一致。
5. **台账**：对应 Issue 的台账文件已补落地说明、同步评论并关单。
6. **编码**：无 BOM、LF；提交信息中文、主题 `type[language]:summary`、正文首条写工单号。
