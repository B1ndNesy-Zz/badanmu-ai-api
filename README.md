# 巴旦木AI中转 | 稳定低价的大模型 API 中转站（Claude Code / Codex / Cursor 均可接入）

[English](README.en.md)

> 号池溯源实时公开 + 每小时智商监控不降智 + 超低倍率，新人注册送 $1 试用金。

**👉 注册入口（新人试用金 + 邀请返利走这里）：https://bdm.gpt.mk/r/GUZC7A7P3CH4**

兼容 Cursor、Claude Code、Codex、Cherry Studio、Gemini CLI 等主流工具，替换接口地址就能用，零改造迁移。

---

## 为什么选巴旦木AI中转

用中转站最怕三件事：**掺水**（挂羊头卖狗肉）、**降智**（偷偷换弱模型）、**不透明**（充了钱不知道花在哪）。本站把底牌直接亮在明面上：

### 🔍 号池溯源，实时公开
账号池总盘、可用率、各套餐分布、剩余配额，**30 秒自动刷新**，登录即可查看。满血还是波动，一眼就能查，彻底告别开盲盒。

### 🧠 智商监控，每小时测一轮
每小时对各分组发送智商测试题，分数、缓存命中率、响应耗时**全公开**；智能巡检系统自动踢出降智账号。保证不掺水、不降智。

### 💰 超低倍率，明码标价
- 全站按 **人民币 ¥1 = $1 余额** 计费，再叠加分组倍率
- 倍率含义：0.1x = 官方价 1 折，1x = 官方原价，页面直接列官方价对照
- 最高比官方省 **97%**

| 分组 | 倍率 | 说明 |
|---|---|---|
| GPT-特价 | **0.04x** | GPT-6.3-Astra 输入 ¥0.2 / 百万 Token |
| GPT-稳定Plus | 0.10x | 降智概率低 |
| GPT-超稳Pro | 0.25x | Pro 号池 |
| GPT-官key直连 | 0.30x | 官方 Key 直连 |
| Claude-特惠 | 0.45x | 支持 Claude Code / Anthropic 格式 |
| Claude-Max | **0.80x** | Max 号池 |
| Claude-官key | 1.30x | 官方 Key |
| Gemini-官key（特价） | 0.35x | Gemini 全系 |
| 国产大模型 | 0.45x | DeepSeek / Kimi / GLM / Qwen 等 |
| GPT-特价生图 | 0.03x | gpt-image-2 |

> 倍率与价格以站内模型广场实时展示为准，新模型上线速度极快。

### 🎁 新人福利与邀请返利
- **新人注册验证邮箱，领 $1 试用金**，先免费体验，用着满意再充
- **邀请新客返利 6% 起**，累计达标阶梯升至 7% / 8% / 9%，可转余额、可提现
- 支付宝 / 微信 / USDT 充值，自动到账；大额充值另有赠送

---

## 模型覆盖（385+ 模型，一个接口全搞定）

- **OpenAI GPT**：GPT-6.6-Astra、GPT-6.3-Astra、GPT-6.1-Sol/Terra/Luna、Codex 全系、GPT-Image 生图
- **Claude**：Claude Opus、Sonnet、Haiku、Fable 全系
- **Gemini**：Gemini Pro / Flash / 生图 / Embedding
- **Grok 与视频**：Grok、Kling、Veo、Seedance、Sora、Wan
- **国产大模型**：DeepSeek、Kimi、GLM、Qwen、MiniMax、豆包、文心、混元等

## 快速接入

Base URL：`https://api-bdm.gpt.mk/v1`
一个地址兼容 **OpenAI / Anthropic / Gemini** 三种协议，换模型名即可切换。

站内提供一键配置：Claude Code、Codex、Gemini CLI、Cursor、Cherry Studio、CC Switch、Cline、Roo Code、Dify、Trae 等 20+ 工具，点选复制脚本即可连接。

### cURL 示例

```bash
curl https://api-bdm.gpt.mk/v1/chat/completions -H "Authorization: Bearer YOUR_API_KEY" -H "Content-Type: application/json" -d '{"model": "gpt-6.3-astra", "messages": [{"role": "user", "content": "你好"}]}'
```

### Python 示例

```python
from openai import OpenAI
client = OpenAI(base_url="https://api-bdm.gpt.mk/v1", api_key="YOUR_API_KEY")
resp = client.chat.completions.create(model="gpt-6.3-astra", messages=[{"role": "user", "content": "你好"}])
print(resp.choices[0].message.content)
```

### Claude Code 接入

在站内「快速接入」页选择 Claude Code，一键复制配置脚本运行即可；或手动设置环境变量指向本站 Base URL 与你的 API Key。

---

## 常见问题

**Q：试用金怎么领？**
注册后在控制台点击「领取新人测试金」，$1 直接到账，先跑通再决定充不充。

**Q：怎么保证不掺水、不降智？**
号池溯源页实时公开账号池健康度；智商监控每小时对各分组测一轮并公开分数，巡检自动踢出降智账号。你可以自己盯，不用信口头承诺。

**Q：计费怎么算？**
¥1 = $1 余额，实际扣费 = 官方价 × 分组倍率。请求级明细（Token / 耗时 / 费用）在站内实时可查。

**Q：支持哪些客户端？**
Claude Code、Codex、Cursor、Cherry Studio、Gemini CLI、Cline、CC Switch 等 20+ 工具一键配置；任何兼容 OpenAI / Anthropic / Gemini 协议的客户端都能接。

**Q：充值后不满意怎么办？**
联系客服可申请退款（规则以站内说明为准）。

---

## 联系客服

- QQ：2025410401
- QQ 群：554610578
- 微信：B1ndNesyZz
- 站内 24H 在线客服 / 工单

**注册入口：https://bdm.gpt.mk/r/GUZC7A7P3CH4**

---

*关键词：AI中转站 / API中转 / Claude Code 中转 / Codex 中转 / GPT API / Claude API / Gemini API / 低价 API / 号池溯源 / 智商监控 / 不降智 / OpenAI 兼容接口*
