# 合并 `f-deslop` 和 `f-review`

一次调用 `$f-review` 完成审查和清理。让 Ponytail 从已选定的 diff 中找出可清理项，复用 `f-review` 的消融验证。只审查时报告候选项，需要确认计划时等确认后再改。

- [x] 将注释、冗余防御代码、`any` 断言和嵌套检查合并到 `f-review`。保留手动调用策略、Cursor 的署名和 MIT 许可。
- [x] 从技能目录、README 和 Claude 插件清单移除独立的 `f-deslop` 入口。已有安装需要单独更新。
- [x] 核对审查范围、仅审查模式和候选修改的验收条件，验证技能元数据和本地安装。

`npx --offline --yes skills add . --list` 列出 11 个技能，包含 `f-review`。另在临时项目中安装到 Codex 和 Claude Code，并逐文件比对技能正文、元数据和许可。原始元数据单独解析校验，兼容副本通过 `quick_validate.py`。
