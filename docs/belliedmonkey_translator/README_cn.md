# 大肚猴翻译（BelliedMonkey Translator）接入 DeepSeek 指南

**大肚猴翻译**是一款 GPL-3.0-or-later 开源的双语对照网页翻译、YouTube 整句双语字幕与遗忘曲线复习卡工具，原生覆盖 **Safari（iPhone / iPad / Mac）**、**Chrome** 与 **Firefox**。

- **国际站（中文）**：https://belliedmonkey.cc/zh-CN/
- **沉浸式翻译开源替代对比**：https://belliedmonkey.cc/zh-CN/immersive-translate-alternative.html
- **读过即记住（自动沉淀 iPhone 复习卡）**：https://belliedmonkey.cc/zh-CN/read-it-keep-it.html
- **中国大陆版官网**：https://belliedmonkey.com/
- **开源仓库**：https://github.com/belliedmonkey/belliedmonkey-translator
- **App Store（国际版）**：https://apps.apple.com/app/belliedmonkey-translator/id6787190032
- **App Store（中国大陆版）**：https://apps.apple.com/cn/app/id6789718038
- **Chrome 网上应用店**：https://chromewebstore.google.com/detail/ilnmffeejeohomjelipejdldhkjeoinf
- **Firefox 附加组件**：https://addons.mozilla.org/en-US/firefox/addon/%E5%A4%A7%E8%82%9A%E7%8C%B4%E7%BF%BB%E8%AF%91/

## 配置步骤

1. 在 App Store / Chrome / Firefox 安装大肚猴翻译（浏览器扩展自带 Key 免登录）。
2. 打开扩展或 App 的「设置 → 翻译引擎」。
3. 在内置供应商中选择 **DeepSeek**（端点 `https://api.deepseek.com/v1/chat/completions`，默认 `deepseek-v4-flash`，也可切换 `deepseek-chat`）。
4. 前往 https://platform.deepseek.com/api_keys 获取 API Key 并粘贴填入。
5. 点击「测试连接」通过即可使用。使用自带 Key 时，Key 只留在本机，翻译请求由设备直达 DeepSeek，不经过我们的服务器。
