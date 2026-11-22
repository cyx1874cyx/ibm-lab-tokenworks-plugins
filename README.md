# iBM Lab · TokenWorks 插件发布

本仓库发布 iBM Lab 在 TokenWorks（词元工坊）桌面端使用的插件安装包。发布物为构建产物，不包含运行时数据或账户凭据。

## 版本

- 发布标签：`v0.8.0-rc.16-tokenworks`
- 母插件：`dsh-lab-agent` 0.8.0-rc.16
- 文献阅读子插件：`@ibm-lab/literature` 0.1.3
- 文献捕获扩展：`ibm-literature-capture-edge` 0.10.6（Microsoft Edge）

## 下载

| 文件 | 用途 |
| --- | --- |
| `dist/dsh-lab-agent-0.8.0-rc.16.tgz` | iBM Lab 母插件 |
| `dist/ibm-lab-literature-0.1.3.tgz` | 文献阅读子插件 |
| `dist/ibm-literature-capture-edge-0.10.6.zip` | 文献捕获浏览器扩展 |
| `dist/SHA256SUMS.txt` | 校验值 |

下载源：

- USTC GitLab：<https://git.ustc.edu.cn/qbdeng2025/ibm-lab-tokenworks-plugins>
- GitHub 镜像：<https://github.com/cyx1874cyx/ibm-lab-tokenworks-plugins>

## 安装

1. 在 TokenWorks 的插件管理中安装母插件 `dsh-lab-agent-0.8.0-rc.16.tgz`，重启应用。
2. 打开 iBM Lab 工作台，在“课题概览”或“可选功能”中点击文献阅读的“添加”。母插件会从本仓库的 GitLab / GitHub 下载源拉取匹配版本的文献子插件，安装并启用。
3. 添加完成后按提示重启应用，使子插件生效。

已安装母插件的用户也可以把本页链接发给普通模式 Agent，由 Agent 完成对应版本的更新与适配。

## 校验

```bash
sha256sum -c SHA256SUMS.txt
```

预期校验值见 `dist/SHA256SUMS.txt`。

## 内容边界

- 发布包不含 `node_modules`、`.git`、本地缓存、登录数据或访问令牌。
- 浏览器扩展以 zip 形式发布，安装方式见扩展目录内的说明。
- 许可证与第三方声明随仓库提供，详见 `LICENSE-*` 与 `THIRD_PARTY_NOTICES-*`。