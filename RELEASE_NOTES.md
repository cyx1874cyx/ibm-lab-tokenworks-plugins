# v0.8.0-rc.16-tokenworks

首个面向 TokenWorks（词元工坊）的 iBM Lab 插件发布。

## 包含

- iBM Lab 母插件 `dsh-lab-agent` 0.8.0-rc.16
- 文献阅读子插件 `@ibm-lab/literature` 0.1.3
- 文献捕获 Edge 扩展 `ibm-literature-capture-edge` 0.10.6
- SHA256 校验文件

## 子插件点击安装

母插件在 TokenWorks 工作台内复用原有“添加”按钮：

- 首次点击：从 USTC GitLab 下载源获取文献子插件，失败时回退 GitHub，安装并启用后提示重启。
- 已安装未启用：直接启用并提示重启。
- 已启用：显示“已添加”。

安装过程调用 TokenWorks 宿主已有的插件管理能力，不修改宿主本体。

## 校验

使用 `dist/SHA256SUMS.txt` 校验下载文件。发布包不含账户凭据、运行时数据或本地缓存。