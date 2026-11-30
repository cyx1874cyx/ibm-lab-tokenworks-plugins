# iBM Lab · TokenWorks 插件

当前版本：母插件 `dsh-lab-agent` 0.8.0-rc.27、文献阅读子插件 `@ibm-lab/literature` 0.2.7、文献捕获扩展 `ibm-literature-capture-edge` 0.11.0。

在词元工坊插件管理器安装母插件，重启后到 iBM Lab 的课题概览点击文献阅读的「添加」。已安装文献子包的用户可在同一处查看兼容更新。浏览器扩展以 `ibm-literature-capture-edge-0.11.0.zip` 在 Edge/Chrome 开发者模式加载或更新。

安装包和校验文件见 [科大 GitLab 发布页](https://git.ustc.edu.cn/qbdeng2025/ibm-lab-tokenworks-plugins/-/releases) 或 [GitHub 发布页](https://github.com/cyx1874cyx/ibm-lab-tokenworks-plugins/releases)。

## 怎么使用

1. **安装母插件**：从发布页下载 `dsh-lab-agent-0.8.0-rc.27.tgz`，在词元工坊插件管理器安装并重启宿主。
2. **安装文献子包**：打开任一课题的「课题概览」，在文献阅读卡片点击「添加」；已装旧版的用户会在同一处看到兼容更新，当前提供 0.2.7。
3. **安装浏览器扩展（可选）**：在 Edge/Chrome 扩展页开启开发者模式，加载 `ibm-literature-capture-edge-0.11.0.zip` 后重启浏览器。扩展负责出版社页面捕获与主动捕获，只在桌面内阅读时可以不装。
4. **阅读与批注**：在文献精读中打开 PDF，框选正文或图表即可提问，也可直接高亮；批注卡片默认收起，只显示编号、回答状态、页码与问题，点击卡片、图钉或右侧编号展开答案、来源与追问。
5. **校验与更新**：安装包摘要见发布页的 `SHA256SUMS.txt`；重新打开课题概览即可检查文献子包更新，母插件与扩展更新在课题概览的「诊断与更新」中查看下载、安装与重启进度。

仍在 rc.19 或更早母包的用户请先升级母包，或继续使用文献 0.2.3：文献 0.2.4 起的主动捕获依赖 rc.20 起的捕获任务模型。

## 母插件与扩展更新目录

母插件 OTA 使用 main 分支下的固定目录，默认先查科大 GitLab，访问失败时尝试 GitHub：

| 地址 | 科大 GitLab | GitHub |
| --- | --- | --- |
| 母插件与扩展 | [mother/rc.json](https://git.ustc.edu.cn/qbdeng2025/ibm-lab-tokenworks-plugins/-/blob/main/mother/rc.json) | [mother/rc.json](https://github.com/cyx1874cyx/ibm-lab-tokenworks-plugins/blob/main/mother/rc.json) |

当前目录提供母插件 0.8.0-rc.27（回滚目标 rc.26）与浏览器扩展 0.11.0。

## 各版母插件的文献更新目录

| 母插件版本 | 固定目录 | 使用方式 |
| --- | --- | --- |
| 0.8.0-rc.27 | [查看目录](catalogs/0.8.0-rc.27.json) | 默认自动读取，提供文献 0.2.7 |
| 0.8.0-rc.26 | [查看目录](catalogs/0.8.0-rc.26.json) | 默认自动读取，提供文献 0.2.7 |
| 0.8.0-rc.25 | [查看目录](catalogs/0.8.0-rc.25.json) | 默认自动读取，提供文献 0.2.7 |
| 0.8.0-rc.24 | [查看目录](catalogs/0.8.0-rc.24.json) | 默认自动读取，提供文献 0.2.7 |
| 0.8.0-rc.23 | [查看目录](catalogs/0.8.0-rc.23.json) | 默认自动读取，提供文献 0.2.7 |
| 0.8.0-rc.22 | [查看目录](catalogs/0.8.0-rc.22.json) | 默认自动读取，提供文献 0.2.7 |
| 0.8.0-rc.21 | [查看目录](catalogs/0.8.0-rc.21.json) | 默认自动读取，提供文献 0.2.7 |
| 0.8.0-rc.20 | [查看目录](catalogs/0.8.0-rc.20.json) | 默认自动读取，提供文献 0.2.7 |
| 0.8.0-rc.19 | [查看目录](catalogs/0.8.0-rc.19.json) | 默认自动读取，提供文献 0.2.3 |
| 0.8.0-rc.18 | [查看目录](catalogs/0.8.0-rc.18.json) | 通过 IBM_LAB_SUBPLUGIN_CATALOG 指定该文件的 HTTPS 原始地址 |
| 0.8.0-rc.17 | [查看目录](catalogs/0.8.0-rc.17.json) | 同上 |

每版母插件使用 main 分支下固定的目录地址。发布新版子包后，先上传并核验两个站点的安装包，再更新兼容母插件对应 JSON 中的 version 和 sources，并同步两个仓库。各版目录可独立选择兼容版本。用户重新打开课题概览即可检查更新。

文献 0.2.4 起的主动捕获依赖母插件 rc.20 起的捕获任务模型；rc.19 及更早请继续使用文献 0.2.3。

使用自建目录时，环境变量 IBM_LAB_SUBPLUGIN_CATALOG 优先，其次为 DSH_HOME/lab-agent/subplugins.catalog.json。使用官方目录请保持这两项为空或不存在。