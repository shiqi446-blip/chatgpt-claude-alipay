> 📚 本文精简版与其他 AI 订阅付款教程见合集站 [AI 订阅海外付款教程](https://shiqi446-blip.github.io/)（本篇：[网页版](https://shiqi446-blip.github.io/chatgpt-claude-alipay/)）

# ChatGPT、Claude 能用支付宝付款吗？支付宝能放在哪一步

> **不能直接付。** 两家网页订阅只收银行卡，支付宝只能用在「中间那一步」：买礼品卡、付给代充或车主，或者买一张能在官网结账的美元卡。

在 chatgpt.com 点「升级」、或在 claude.ai 打开 Billing，弹出来的结算框只有卡号、有效期、CVV 三栏。习惯了扫码付款的人翻遍页面也找不到别的入口，于是去搜「ChatGPT 支付宝」，结果搜到一堆代充、拼车和教程。下面按官方原文把这件事拆开：哪条路支付宝真能用上，每条路要付出什么。

## 官方原文怎么写

| 服务 | 网页订阅收什么 | 出处 |
| --- | --- | --- |
| ChatGPT | 信用卡、借记卡；少数国家另有本地方式 | [OpenAI 帮助中心](https://help.openai.com/en/articles/10421635-multicurrency-billing) |
| Claude | 只收信用卡或借记卡 | [Claude 帮助中心](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) |

OpenAI 列出的本地付款方式是按国家开的：英国和欧洲经济区的 Link 银行扣款、印度 UPI、印尼 GoPay、巴西 Pix、韩国 Kakao Pay / Naver Pay、菲律宾 GCash、越南 MoMo，中国不在其中。Claude 那边更简单，原文是 "For subscriptions purchased on the web, we only accept credit or debit cards."

## 在 iPhone 里订，为什么也绕不开

两家都写明：在 App 里订阅，付款方式由 App Store 或 Google Play 决定。国区 Apple 账户确实能绑支付宝，但 OpenAI 和 Anthropic 的支持地区名单都不包括中国大陆（Anthropic 2026-11-12 起生效的名单里也没有香港、澳门），国区商店里一般订不到这两家的会员。网上说的「App 内购用支付宝」，实际是**外区** Apple 账户加同地区的礼品卡。

## 支付宝能放在哪一步

![支付宝在四条路里各付给谁：礼品卡、代充、车主、美元预付卡](./images/alipay-where.png)

有本人名下海外信用卡的，直接在官网订，不用往下看。没有的，常见四条路里支付宝付的对象不一样，代价也不一样：

### 买外区礼品卡，在 App 里内购
- 支付宝付给卖礼品卡的人，之后扣款的是 Apple。
- Apple 礼品卡条款写明：卡只能充进同一国家或地区的账户；来源不正当的卡 Apple 可以作废、不退款。
- 只能在 iPhone / iPad 的 App 里订；API 额度付不了。余额不够时续费直接失败，要每月记得补。

### 代订阅、代充
- 支付宝付给代充方，订阅挂在你的账号上，但要把登录信息交给对方。
- 对方用什么钱付的你看不到；那笔钱事后被追回，订阅会被取消，退款要找对方。

### 拼车
- 支付宝付给车主，账号归车主。对话记录同车人都看得到，什么时候能用、用多少也由车主说了算。

### 买一张美元预付卡，回官网自己绑
- 支付宝只付买卡这一次，之后 OpenAI、Anthropic 从卡里按美元扣。
- 订阅在你自己的账号上，换卡、看发票、取消都在官网 Billing 页自己操作；OpenAI、Anthropic 的 API 充值页同样是填卡结账。
- 代价是开卡费和月费，余额要自己盯，不够当月就扣不上。

## 拿到卡后在官网订的顺序

![ChatGPT 和 Claude 网页结算页要填的四处](./images/checkout-fields.png)

1. 用电脑浏览器打开：ChatGPT 在 chatgpt.com 左下角头像 → 升级套餐；Claude 在 claude.ai 的 Settings → Billing。
2. 持卡人姓名填本人拼音，账单地址填和网络出口地区一致的地址，到城市即可；网上流传的「免税州公共地址」不要用。
3. 核对结算页含税合计，确认卡里余额够，再点**一次**订阅。
4. 被拒先看提示原文，别连着重试；常见提示和对应原因见 [ChatGPT Plus 付款被拒怎么办](https://github.com/shiqi446-blip/chatgpt-plus-card-declined)。
5. 订完在手机 App 登录同一个账号，会员自动同步。

## 用 Pink Card 付款

Pink Card 是 PinkWallet 旗下专为 AI 订阅设计的海外礼品卡（美元预付虚拟卡），运营方 Pink Wallet Technology Inc.。在 [pinkcard.cc](https://pinkcard.cc/?s=github&c=gh07) 选面值，支付宝扫码付款，不用注册，约 1–2 分钟卡号、有效期和 CVV 发到邮箱。费用：开卡 $10 + 3% 服务费（面值 $50 起，支付宝付人民币另加 3%），月费 $2.50，每笔扣款 $1；续充 $5 + 5%、最低 $25、5–10 分钟到卡，卡号不变。它只用于官网网页结账、绑不了 Apple ID；只订 ChatGPT Plus 或 Claude Pro（标价各 $20/月）的话，$50 面值就够第一个月。

## 常见问题

**ChatGPT Pro、Claude Max / Ultra 这种高档位能用预付卡付吗？**
网页结算页收卡就能付。Pink Card 单笔消费上限 $500：Claude Max（$100）、Ultra（$200）都在上限内；ChatGPT Pro 分 100 / 200 / 500 三档，最高那档含税超过 $500，一笔付不过去，要选低一档。

**已经在 App Store 订了，想改成网页订，怎么切？**
先在 iPhone「设置 → 你的名字 → 订阅」里取消，等当期到期，再去网页订；两边同时开着会各扣一次。

**外区 App Store 余额能付 API 吗？**
不能。App Store 余额只付 App 内购，OpenAI 和 Anthropic 的 API 都在各自控制台网页充值，只收卡。

**ChatGPT 和 Claude 能绑同一张卡吗？**
能，一张卡可以同时付几家订阅，两家扣款日不同就分别扣；余额要够当月几笔加起来的含税总额。

价格和规则按 2026-12-23 的官方页面（OpenAI 帮助中心、Claude 帮助中心、Anthropic 支持地区页、claude.com/pricing）；之后可能调整，以结账页为准。Pink Card 和 OpenAI、Anthropic 没有官方关系。

---
<sub>利益相关：本文由 PinkWallet 旗下 Pink Card 团队整理维护，欢迎提 issue 纠错。</sub>
