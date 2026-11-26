# iBM Lab · TokenWorks 插件

当前版本：母插件 `dsh-lab-agent` 0.8.0-rc.21、文献阅读子插件 `@ibm-lab/literature` 0.2.5、文献捕获扩展 `ibm-literature-capture-edge` 0.11.0。

在词元工坊插件管理器安装母插件，重启后到 iBM Lab 的课题概览点击文献阅读的「添加」。已安装文献子包的用户可在同一处查看兼容更新。浏览器扩展以 `ibm-literature-capture-edge-0.11.0.zip` 在 Edge/Chrome 开发者模式加载或更新。

安装包和校验文件见 [科大 GitLab 发布页](https://git.ustc.edu.cn/qbdeng2025/ibm-lab-tokenworks-plugins/-/releases) 或 [GitHub 发布页](https://github.com/cyx1874cyx/ibm-lab-tokenworks-plugins/releases)。

## 母插件与扩展更新目录

母插件 OTA 使用 main 分支下的固定目录，默认先查科大 GitLab，访问失败时尝试 GitHub：

| 地址 | 科大 GitLab | GitHub |
| --- | --- | --- |
| 母插件与扩展 | [mother/rc.json](https://git.ustc.edu.cn/qbdeng2025/ibm-lab-tokenworks-plugins/-/blob/main/mother/rc.json) | [mother/rc.json](https://github.com/cyx1874cyx/ibm-lab-tokenworks-plugins/blob/main/mother/rc.json) |

当前目录提供母插件 0.8.0-rc.21（回滚目标 rc.20）与浏览器扩展 0.11.0。

## 各版母插件的文献更新目录

| 母插件版本 | 固定目录 | 使用方式 |
| --- | --- | --- |
| 0.8.0-rc.21 | [查看目录](catalogs/0.8.0-rc.21.json) | 默认自动读取，提供文献 0.2.5 |
| 0.8.0-rc.20 | [查看目录](catalogs/0.8.0-rc.20.json) | 默认自动读取，提供文献 0.2.5 |
| 0.8.0-rc.19 | [查看目录](catalogs/0.8.0-rc.19.json) | 默认自动读取，提供文献 0.2.3 |
| 0.8.0-rc.18 | [查看目录](catalogs/0.8.0-rc.18.json) | 通过 IBM_LAB_SUBPLUGIN_CATALOG 指定该文件的 HTTPS 原始地址 |
| 0.8.0-rc.17 | [查看目录](catalogs/0.8.0-rc.17.json) | 同上 |

每版母插件使用 main 分支下固定的目录地址。发布新版子包后，先上传并核验两个站点的安装包，再更新兼容母插件对应 JSON 中的 version 和 sources，并同步两个仓库。各版目录可独立选择兼容版本。用户重新打开课题概览即可检查更新。

文献 0.2.4 起的主动捕获依赖母插件 rc.20 起的捕获任务模型；rc.19 及更早请继续使用文献 0.2.3。

使用自建目录时，环境变量 IBM_LAB_SUBPLUGIN_CATALOG 优先，其次为 DSH_HOME/lab-agent/subplugins.catalog.json。使用官方目录请保持这两项为空或不存在。