# MagicDrCOM · 校园网客户端存档

读研时我在 Mac 上使用校园网，为此接手了 [@Everyb0dyLies](https://github.com/Everyb0dyLies) 的工作。MagicDrCOM 用 Python 3 提供命令行与 PySide2 图形界面，保留了当时跨平台桌面客户端的实现。

## 从界面读到程序入口

| 目录或文件 | 维护时关注的内容 |
| --- | --- |
| [MagicDrCOM.py](MagicDrCOM.py) · [模块入口](drcom/__main__.py) | 应用从脚本和 Python 包启动时的差别 |
| [drcom/gui](drcom/gui/) | 窗口、交互和状态提示 |
| [drcom/main](drcom/main/) · [drcom/configs](drcom/configs/) | 核心逻辑与配置的分工 |
| [resources](resources/) · [setup.py](setup.py) | 图标、资源路径与包元数据 |

## 兼容性与隐私

历史构建使用 Python 3.7 和 PySide2。新版本 macOS、Apple Silicon 与当前校园网络的兼容性尚待验证。若只检查界面，优先使用虚构数据核对中文字符、窗口布局与异常提示。不要把账号、口令、网络标识或带有个人信息的截图提交到仓库。

本项目为第三方客户端，仅限获得授权的账户和网络环境。实际接入请遵循校园网管理方公布的方式。

[历史版本](https://github.com/Ryuchen/MagicDrCOM/tree/legacy) · [平台打包流程](.github/workflows/platform-build.yml) · [GNU GPL v3](LICENSE)
