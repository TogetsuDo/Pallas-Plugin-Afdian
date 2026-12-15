# Afdian community plugin (`Pallas-Plugin-Afdian`)

- 保持 L1：仅导入 `pallas.api.*`、NoneBot、FastAPI 与 Pydantic。
- 所有持久化数据使用 `plugin_data_dir("afdian")`。
- 安装目录名必须是 `afdian/`；本仓 clone / rsync 到 `local/plugins/afdian`。
- **版本与更新日志**：遵循[语义化版本](https://semver.org/lang/zh-CN/)；维护 `CHANGELOG.md`（[Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)），日常改动记入 `## [Unreleased]`，发版时归档到 `## [X.Y.Z]` 并随本次功能/修复提交（不单独创建 `chore(release)` 提交）；同步 `__init__.py` 的 `extra["version"]`、`community-index.entry.json` 的 `version` 与 CHANGELOG 顶部版本。
- **发版**：无 PyPI；在 `main` 上打签名 annotated tag `vX.Y.Z`（message 用提交标题）并 push `main` + tag。商店展示版本由官方版本快照（`results/latest-releases.json`）自动发现，无需为版本展示逐次提交索引 PR；仅快照未通过/不可用、私有索引或修改条目元数据时，才手工更新 [community-plugin-index](https://github.com/PallasBot/community-plugin-index) 并提 PR。
- 本地手动副本（`local/plugins/afdian/`）发版后用 `git archive --format=tar HEAD | tar -x -C local/plugins/afdian/` 覆盖源码，确认 diff 后重启 Bot；改源码不重启不生效。
