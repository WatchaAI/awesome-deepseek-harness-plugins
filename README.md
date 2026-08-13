# Awesome DeepSeek Harness Plugins

> 中文优先、人工精选的 DeepSeek Harness（DSH）插件目录，关注可安装性、兼容性和运行风险。

English summary: a human-curated, Chinese-first directory of installable DeepSeek Harness plugins, with explicit compatibility and security notes.

> [!IMPORTANT]
> 本仓库是 WatchaAI 维护的社区项目，不隶属于 DeepSeek。DeepSeek Harness 仍处于开发者预览阶段，插件接口可能发生破坏性变化；安装第三方插件前请审阅源码并固定版本。

## 插件在 DSH 中是什么

DSH 基于 Cordis，运行中的应用是一棵插件树。运行时插件通常是一个导出 `apply(ctx, config)` 的 ESM 模块，通过 `ctx` 注册服务、工具、事件监听器或其他可逆副作用。

供用户安装的插件通常还需要包装成 **bundle**：npm 包在 `package.json` 中声明 `dsh.bundle.patch`，由 patch 把运行时插件行插入某个 **profile**。因此：

- Cordis plugin 回答“运行时贡献什么行为”；
- bundle 回答“安装后向配置树加入哪些插件行”；
- profile 回答“这次启动组合了哪些 bundle 和用户 patch”。

## 快速开始

运行 DSH：

```sh
npx @deepseek-ai/dsh web
```

从 GitHub 安装第三方 bundle 时，建议固定经过审阅的 commit：

```sh
dsh plugin --profile web add "github:owner/repository#commit-sha"
dsh --profile web --dump-config
```

`prepare` 等安装脚本会在 agent 沙箱之外执行。只为可信源码授权构建，并优先使用已发布的 npm 包或 tarball。

## 精选目录

本目录只收录公开、可说明安装方式并披露运行权限的项目。首批条目将按以下分类接受提交：

- 工具与能力
- UI 与交互
- 模型与推理适配
- 上下文、记忆与检索
- 自动化、工作流与多 Agent
- 外部服务集成
- 开发、测试与诊断工具

提交插件请阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 或使用 [插件推荐表单](https://github.com/WatchaAI/awesome-deepseek-harness-plugins/issues/new?template=plugin-submission.yml)。

## 官方入口

- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
- [第一个插件教程](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/index.zh.md)
- [插件配置教程](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/config.zh.md)
- [打包与安装插件](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/publish.zh.md)
- [Cordis 入门](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cordis-primer.zh.md)
- [GitHub `dsh-plugin` topic](https://github.com/topics/dsh-plugin)

## 许可证

目录内容采用 [CC0 1.0 Universal](LICENSE) 许可。各插件仍使用其各自仓库声明的许可证。
