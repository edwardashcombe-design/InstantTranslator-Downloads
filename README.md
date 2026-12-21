# 即时翻译 · Instant Translator

在 Windows 上按 **Alt + S** 框选屏幕文字，就能在原文旁边看到译文。点击中文词，还能回到对应的英文单词，查看音标、收藏到词库。

**[下载 Windows x64 便携版 · 2.0 预览版 4（约 337 MB）](https://github.com/edwardashcombe-design/InstantTranslator-Downloads/releases/download/v2.0.0-preview4/InstantTranslator-v2.0.0-preview4-Windows-x64.zip)**

[版本说明与所有下载文件](https://github.com/edwardashcombe-design/InstantTranslator-Downloads/releases/tag/v2.0.0-preview4) · [SHA-256 校验文件](https://github.com/edwardashcombe-design/InstantTranslator-Downloads/releases/download/v2.0.0-preview4/InstantTranslator-v2.0.0-preview4-Windows-x64.zip.sha256) · [纯文字使用说明](使用说明.txt)

自带中英双向翻译模型、截图识别和英语音标词典。完整解压后即可离线使用，无需注册、API Key、Python 或 Agent。当前提供 Windows x64 版本，在 Windows 11 x64 上测试。

![点一下中文「审查」，左侧英文 Review 同时高亮，下方可查看音标并加入词库](reading.png)

## 第一次使用

1. 点击上方下载链接，获取 `InstantTranslator-v2.0.0-preview4-Windows-x64.zip`。如果从 Releases 页面下载，请展开 **Assets**，选文件名含 `Windows-x64` 的 ZIP。GitHub 自动生成的 `Source code` 只包含本页资料。
2. 预留 2 GB 空间，右键 ZIP 选择「全部解压」，放到一个自己可写的新文件夹。双击里面的 **InstantTranslator.exe**，保留同目录的 `_internal` 和 `notices`。
3. 在主窗口输入 `The meeting was called off.`，按回车。看到「会议被取消。」就可以开始使用。第一次加载模型需要稍等片刻。
4. 打开任意英文网页，按 **Alt + S**，拖动鼠标框选文字，松开查看译文。经常翻译英文界面时，可以把主窗口的「译文语言」固定为「简体中文」。

最小化主窗口后快捷键仍然生效。关闭翻译浮窗只会隐藏本次结果，关闭主窗口或从托盘选择「退出」会结束程序。

## 常用操作

| 你想做什么 | 操作 |
| --- | --- |
| 翻译图片、软件界面或字幕 | `Alt + S` 框选，右键或 `Esc` 取消 |
| 翻译能复制的文字 | 先选中文字，再按 `Alt + Q`。程序会临时使用剪贴板并尝试恢复 |
| 修正识别错误或翻译方向 | 在浮窗点「编辑原文」重新翻译，或点「改译中文 / 改译英文」仅切换本次方向 |
| 查看对应的英文或中文 | 开启「点词」，单击任意一侧的词。金色是当前词，蓝色是对应词。再点一次取消 |
| 调整阅读方式 | `Ctrl + L` 切换左右和上下排列，用「A−」「A+」调节字号。偏好自动保存 |
| 保持浮窗可见 | 点「常驻」，按 `Esc` 隐藏 |
| 收藏并复习单词 | 点词后核对释义，点「确认加入」。在「我的词库」中搜索、复习或导出 CSV |

离线翻译适合日常中英文。短词、专业术语和点词对应可能有误，重要内容请结合原文核对。

## 可选的大模型

主窗口点「模型设置」，选择服务后先点「测试翻译」，确认成功再点「保存并使用」。随时可切回「内置中英互译」。

- **Ollama**　自行安装并启动 Ollama，下载所选模型，填写服务地址及实际模型名。默认地址为 `http://localhost:11434`。
- **自定义 API**　可用 DeepSeek、OpenAI 或兼容 Chat Completions 的服务。填写服务商提供的地址、模型名和自己的密钥。远程服务使用 HTTPS，本机服务可用 HTTP。按地址将密钥保存在 Windows 凭据管理器。

截图识别在本机完成。内置引擎不需要网络。选择外部服务后，翻译、点词或音标补全可能将文字发送到所选服务并产生费用。请勿用不信任的服务处理敏感内容。

## 升级和排查

- **更新版本**　从托盘退出旧版，将新包解压到独立目录。新目录默认使用内置引擎，请按需重设模型和桌面快捷方式。默认词库保存在 `%APPDATA%\InstantTranslator\vocabulary.db`，建议先导出 CSV 备份。
- **双击没有反应**　先检查托盘中是否已有实例，确认已完整解压，应用旁边有 `_internal` 文件夹。
- **划词无反应**　部分程序不允许复制。改用截图翻译，遇到热键冲突时可直接点击主窗口的截图按钮。
- **核对下载文件**　在 ZIP 所在目录打开 PowerShell 执行下方命令。结果应与 [校验文件](https://github.com/edwardashcombe-design/InstantTranslator-Downloads/releases/download/v2.0.0-preview4/InstantTranslator-v2.0.0-preview4-Windows-x64.zip.sha256) 中的第一串字符一致，大小写不限。若不一致，请勿运行。

```powershell
Get-FileHash .\InstantTranslator-v2.0.0-preview4-Windows-x64.zip -Algorithm SHA256
```

本仓库仅提供客户端发布包、说明和界面示例。第三方组件与模型署名见包内 `notices` 目录。
