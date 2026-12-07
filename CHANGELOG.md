# Changelog / 变更日志

All notable changes to this repository are documented here. 本仓库的重要变更记录于此。

## [0.1.0] - 2026-12-07

### Added / 新增

- Chinese and English READMEs for the EPU (Economic Policy Uncertainty) measurement topic and its macro and firm-level consequences; sections aligned across the two languages.
  经济政策不确定性（EPU）测度及其宏观与企业后果课题的中英文 README，两版章节逐条对齐。
- Lean 4 open-proposition stub `Topic.lean` under namespace NobelDaily, with an open `sorry` goal (not a completed proof).
  命名空间 NobelDaily 下的 Lean 4 开放命题占位文件 `Topic.lean`，`sorry` 为开放目标，并非完成证明。
- Lake configuration `lakefile.toml` and toolchain pin `lean-toolchain` (leanprover/lean4:v4.37.0-rc1), with defaultTargets and lean_lib named NobelDaily.
  Lake 配置 `lakefile.toml` 与工具链固定文件 `lean-toolchain`（leanprover/lean4:v4.37.0-rc1），defaultTargets 与 lean_lib 名为 NobelDaily。
- `.gitignore` for build artifacts; bilingual changelog entry.
  构建产物忽略规则 `.gitignore`；本中英双语变更条目。
