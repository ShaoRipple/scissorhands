<div align="center">

# ✂️ better-prompt

地址：https://better-prompt-mq8x.onrender.com/

**剪掉废话，Token 省下。**

把你写给 AI 的 prompt 粘进来，老默儿一剪刀，换回一段更短、AI 更容易理解的版本。

[关注公众号「老默儿」](https://mp.weixin.qq.com/s/zx6THuoYPuydmXS8_uupQA)

</div>

---

## 为什么做这个

大多数人写给 AI 的 prompt 又长又散：客套、重复、绕弯子。

但 **重要的不是「压缩」，「提高 prompt 质量」才是省 Token 的关键**。

更短不是目的——更准、AI 更听得懂，才是。

## 特性

- ✂️ **流式输出**：快速响应
- 📋 **一键复制**：结果直接进剪贴板
- ⌨️ **快捷键**：`⌘/Ctrl + ↵` 一键咔嚓
- 📱 **响应式**：桌面 / 平板 / 手机都好用

## 🔒 隐私声明

**剪刀手不会存储你的输入内容。**

- ❌ 服务器不写入文件、不写入数据库
- ❌ 不打印含用户内容的日志
- ❌ 浏览器端不缓存输入内容（关掉页面就没了）

**会做的事，对你坦白**：
- 用 Google Analytics 做**匿名访问统计**（PV/UV/来源），用来了解有多少人在用——会种 GA 的 cookie，但不读取你输入框里的内容
- 你的输入会通过 HTTPS 发送给 LLM 完成压缩

## 技术栈

- **后端**：Express.js + OpenAI SDK（兼容 DeepSeek API）
- **流式**：Server-Sent Events (SSE)
- **前端**：原生 HTML / CSS / JS，无构建步骤
- **字体**：Fraunces · Inter · JetBrains Mono

## 协议

[MIT](./LICENSE) — 随便用，背后烧的是作者自己的Token，请给个 ⭐️ 支持～

## 作者

**老默儿** · 同名微信公众号 · 这把剪刀的命名来自我家边牧「老默儿」🐶

> 想看这把剪刀的设计思路：[阅读公众号原文](https://mp.weixin.qq.com/s/zx6THuoYPuydmXS8_uupQA)
