# CodexToken · Windows 公开发行

此仓库只分发 Windows x64 安装包和 SHA-256 校验值。开发仓库保持私有。第三方工具，与 OpenAI 无隶属关系。

[下载最新试用版](https://github.com/poloLau18/CodexToken-Releases/releases/latest)

## 运行条件

Windows 10/11 x64、Microsoft Store 版 Codex 桌面应用。安装包内置 Node.js。本机测试客户端版本 26.1212.5555.0。其他版本的界面结构、调试选项或日志格式有可能不同。

## 安装与使用

1. 下载 Release 中的 Setup EXE。安装包未做商业代码签名，可用 Get-FileHash 核对 SHA-256。请勿关闭安全软件。
2. 确认安装到当前用户目录，已有同名桌面快捷方式会更新。
3. 保存任务并从托盘退出 Codex，从桌面 CodexToken 快捷方式启动。若 Codex 尚在运行，启动器会等待退出，最长 30 分钟。
4. 在输入框旁悬停单圈查看详情，点击固定。圈内数字优先显示 5 小时剩余，只有每周额度时显示周剩余。低于 20% 为红色，20%–50% 为黄色，高于 50% 为绿色。Plus 和 Pro 均按实际周期识别。过期额度等待新快照，灰色圈也可能表示没有有效数据。
5. 完成回答后可查看本轮新增输入、输出、缓存和命中率，点击可查各次请求。需要客户端提供能匹配的会话 ID、轮次 ID 和完成记录。

## 数据与权限

专用入口会开启仅监听本机回环地址的 Chromium 调试端口。本机其他进程可能通过此接口控制窗口或读取内容，请仅在可信电脑使用。程序通过调试接口在应用窗口挂载界面，不改写客户端安装包。退出 Codex 后端口关闭，使用原版入口可暂时停用。

读取本机 Codex 的 sessions 和 archived_sessions 中的 JSONL 文件。日志可能包含对话内容，统计只使用本地运行元数据，不上传日志或账号信息。当前不解析压缩文件。累计值按本机可用记录汇总，可能包括其他账号的历史。估算速度包含等待、推理和工具执行，不能代表纯文本生成速度。配额来自最近的本地快照，可能落后于跨设备使用情况。统计不能用于结算。

本版没有自动更新。后续版本从 Releases 获取。卸载时请先退出 Codex，移除桌面快捷方式和 %LOCALAPPDATA% 下的 CodexToken 目录。

## 0.1.5 更新

底部单圈显示实际周期百分比，优先 5 小时，缺失时显示周剩余。支持 Pro 单周期记录。详情面板最大 404 × 580，隐藏滚动条，保留滚轮滚动。新增上下文趋势、活动柱状图、会话耗时、Token 构成与工具排行。

[下载 0.1.5 安装包](https://github.com/poloLau18/CodexToken-Releases/releases/download/v0.1.5/CodexToken-Setup-0.1.5-x64.exe)

下载后在下载目录的 PowerShell 运行以下命令，确认哈希与下方一致后双击安装包。

```powershell
node --version
Get-FileHash .\CodexToken-Setup-0.1.5-x64.exe -Algorithm SHA256
```

SHA-256  782A694DFAA345D2D122BEAA109EAD7FC39596F51927968A21B84E5C40EA8952

新增「全部」会话总览，读取本机 session_index.jsonl 的标题和日志中的项目文件夹名，只在本机展示。会话支持搜索、排序与下钻。热力图、会话卡片、回答下方指标支持悬停查看明细。模型页面支持 7/30 天、含缓存或不含缓存、按模型或档位展示。

API 参考费用使用 [OpenAI API 标准文本价格](https://developers.openai.com/api/docs/pricing)（2026-12-18），仅对 GPT-6.3 Astra 和 GPT-6.2 Sol 的已匹配请求按 272K 分界逐次计价，不含加速档、工具费或缓存写入附加费用。人民币仅为参考，汇率默认 7.10，可在面板调整。未匹配记录标为未定价。



