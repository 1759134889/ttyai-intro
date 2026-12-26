# 一个 API Key 调多个大模型，我最近在用这个

做 AI 小工具最烦的就是每个模型一套 Key、一套账单。这个站叫蓝色大头鱼（ttyai.cc），一个接口兼容 OpenAI / Anthropic / Gemini 三种协议格式，改个模型名就能切换，按 token 用量扣费，每次调用花了多少后台能查明细。

适合：自己写脚本调模型、做 AI 小应用、想对比几个模型效果的人。
不适合：只想找个聊天网页的人，这个是给开发用的 API。

提醒一句：这类中转服务先小额充值测试稳定性，别一上来充大额，我自己也是小额在用。

注册链接：https://ttyai.cc/login?invite=KWWPJH
（这是我的邀请链接，你注册充值我有 10% 返利，不影响你的价格；不想走邀请链接也可以自己搜官网注册。）

接入教程和可运行示例（Python / Node.js / curl）在另一个仓库：https://github.com/1759134889/ttyai-api-quickstart
接口地址 `https://ttyai.cc/v1` 和模型名 `deepseek-v4.1-flash` 是我 2026-12-26 在控制台实测核对过的。
