# DSH 后台语音输入 · Background dictation

在 DeepSeek Harness 中点击麦克风，切到其他窗口继续说话，再回到原会话点击停止。切换窗口不再清空这段录音，转写结果仍进入可编辑的草稿。

**兼容版本：DSH 0.4.0-rc.2**。已在 Windows 桌面版实测切换窗口。非官方插件，依赖 DSH 内置语音服务，不需要额外配置识别模型。

## 安装

1. 确认 DSH 内置语音输入已启用并能正常转写。
2. 从 GitHub 的 Code → Download ZIP 下载并解压到固定目录，也可以克隆仓库。
3. 在 DSH 的「插件 → 添加插件」中选择本地目录，指向包含 `package.json` 的文件夹。安装后不要移动或删除该目录。
4. 继续使用输入框原来的麦克风按钮。如果未更新，先保存草稿再刷新界面。

## 录音与隐私

录音仍需手动开始。**切换窗口或最小化后麦克风可能仍在采集声音**，说完请回到原窗口点击停止；按 Esc 会丢弃录音。仍沿用原录音时限，不保证切换会话、刷新、退出或系统休眠时保留录音。转写沿用现有服务及其数据处理设置，插件没有新增上传服务。

卸载「后台语音输入」即可移除对内置录音界面的替换。升级 DSH 前建议先卸载此版本。

## 实现与许可

基于 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的 `@deepseek-ai/dsh-experimental-client-ui-voice-input` 0.4.0-rc.2（MIT）。`client.js` 是修改后的分发产物：更换模块 ID，移除录音组件因 `blur` 和 `visibilitychange` 取消录音的处理及其注册、清理逻辑。保留设备选择器的清理逻辑、超时、Esc 和组件卸载清理。补丁只替换客户端入口，不覆盖安装文件。版权声明见 [LICENSE](LICENSE)。
