# AI修图工具箱

[下载 v0.2.4 内测版](https://github.com/zj13758188995-svg/ai-retouch-toolbox/releases/tag/v0.2.4) · [查看全部版本](https://github.com/zj13758188995-svg/ai-retouch-toolbox/releases)

适用于 macOS 14 及以上。请在苹果菜单的“关于本机”里确认芯片，再选择对应的 DMG。

| Mac 芯片 | 安装包 |
| --- | --- |
| Apple M 系列 | [AppleSilicon.dmg](https://github.com/zj13758188995-svg/ai-retouch-toolbox/releases/download/v0.2.4/AI-RetouchBox-0.2.4-AppleSilicon.dmg) |
| Intel | [Intel.dmg](https://github.com/zj13758188995-svg/ai-retouch-toolbox/releases/download/v0.2.4/AI-RetouchBox-0.2.4-Intel.dmg) |

## 本版更新

GPT 生图和 Banana 生图共用技能库，支持主技能与辅助技能组合。Banana 新增 Nano Banana 3。六个创作模块改用一屏布局，修复生成后卡顿、预览打不开和 Dock、访达图标异常的问题。

## 安装和使用

1. 下载对应的 DMG，并用 [SHA256SUMS.txt](https://github.com/zj13758188995-svg/ai-retouch-toolbox/releases/download/v0.2.4/SHA256SUMS.txt) 核对文件。更新前建议备份个人数据。
2. 退出旧版，打开 DMG，将 AI修图工具箱拖入“应用程序”，再弹出磁盘映像。
3. 从“应用程序”启动，在 API 设置中填写自己的 Lovart 密钥。云端生成可能消耗账号额度。其他 API 配置目前仅供保存。

个人密钥、历史记录和模板保存在使用者本机。当前版本不含统一账号、云端积分和支付功能。

本版采用临时签名，未经 Apple 公证。首次打开时 macOS 可能提示无法验证开发者，请先确认下载来源及校验结果。发布页附[安装说明](https://github.com/zj13758188995-svg/ai-retouch-toolbox/releases/download/v0.2.4/Installation-Guide.txt)与通用启动助手。助手本身也可能被系统拦截。

## 验证范围

38 项 Python 测试、两种架构的 Swift 回归、六个模块的离线模拟测试、签名与 DMG 挂载校验均通过。Intel 版通过 Rosetta 验证，尚未在 Intel 真机上验收。未执行真实付费生图测试。

本仓库公开分发 macOS 内测安装包及配套说明，不托管项目源码、个人密钥、用户图片或备份。
