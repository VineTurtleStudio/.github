# 贡献指南 · Contributing

藤栖龟舍（VineTurtleStudio）欢迎 issue、文档修正与小改动。仓库里的 README 写明了依赖、构建和运行方式，动手前先照着跑一遍。

## 开始之前

- 想改哪个项目，就在对应仓库开 issue，说明使用场景与期望结果。
- 小修小补可以直接发 PR；较大的改动请先开 issue 对齐方案，避免白做。
- 参与讨论请友善、对事不对人；行为准则见 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 提交代码

1. fork 或从 `main`（个别老仓库是 `master`）切出分支，不要直接推默认分支。
2. 提交前跑通该仓库 README 里的构建 / 测试命令，并在 PR 里写清跑了什么、结果如何。
3. **不要**把本机数据、令牌、证书、`local.properties`、`.venv`、`node_modules`、`target`、`dist` 等带进提交。
4. 提交信息用一句话讲清「改了什么、为什么」即可，中英文皆可。
5. PR 标题和描述写清关联的 issue、改动范围与验证结果；不相关的小改动请拆开提。

## 许可

除仓库内另有 LICENSE 文件说明外，工作室公开仓库采用 MIT License；提交贡献即视为同意按对应仓库的许可发布。