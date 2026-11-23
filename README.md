# iBM Lab · TokenWorks 插件

在词元工坊插件管理器安装母插件，重启后到 iBM Lab 的课题概览点击文献阅读的「添加」。已安装文献子包的用户可在同一处查看兼容更新。

安装包和校验文件见 [科大 GitLab 发布页](https://git.ustc.edu.cn/qbdeng2025/ibm-lab-tokenworks-plugins/-/releases) 或 [GitHub 发布页](https://github.com/cyx1874cyx/ibm-lab-tokenworks-plugins/releases)。

## 各版母插件的文献更新目录

| 母插件版本 | 固定目录 | 使用方式 |
| --- | --- | --- |
| 0.8.0-rc.19 | [查看目录](catalogs/0.8.0-rc.19.json) | 默认自动读取 |
| 0.8.0-rc.18 | [查看目录](catalogs/0.8.0-rc.18.json) | 通过 IBM_LAB_SUBPLUGIN_CATALOG 指定该文件的 HTTPS 原始地址 |
| 0.8.0-rc.17 | [查看目录](catalogs/0.8.0-rc.17.json) | 同上 |

每版母插件使用 main 分支下固定的目录地址。发布新版子包后，先上传并核验两个站点的安装包，再更新兼容母插件对应 JSON 中的 version 和 sources，并同步两个仓库。各版目录可独立选择兼容版本。用户重新打开课题概览即可检查更新。

使用自建目录时，环境变量 IBM_LAB_SUBPLUGIN_CATALOG 优先，其次为 DSH_HOME/lab-agent/subplugins.catalog.json。使用官方目录请保持这两项为空或不存在。
