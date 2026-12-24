# ChatGPT 已扣款但网页和 App 仍显示免费版怎么排查？

> 最后核实：2026-12-24 ｜ 适用范围：ChatGPT 网页端 / iOS App Store / Google Play ｜ 完整图文指南：[已扣款仍显示免费版排查（aipayguide.com）](https://aipayguide.com/chatgpt/login-and-app-errors/)

## 一句话结论 / Quick Diagnosis

付款后账号仍显示 Free，超过八成并非“钱丢了”，而是**登录错了账号（尤其是 Apple 隐藏邮箱串号）**、**移动端订阅未同步回 OpenAI**，或**银行仅做了预授权而实际交易失败**。按“核对真实登录邮箱 → 区分扣款渠道 → 恢复购买/查收据”三步即可定位。

## 常见现象与判断 / Symptom Matrix

| 现象 | 判断依据 | 下一步处理 |
| :--- | :--- | :--- |
| 网页版正常、App 显示 Free（或相反） | 两端登录的邮箱或登录方式（邮箱密码 / Google / Apple）不同 | 在两边设置页逐字核对邮箱，特别是是否混用了 `@privaterelay.appleid.com` |
| Apple App Store 已扣款但 App 仍为 Free | iOS 订阅收据尚未同步到当前 OpenAI 账号 | 在 iOS ChatGPT 设置中点击 `Restore purchases`（恢复购买），并核对当前登录的 Apple ID |
| Google Play 已扣款但未生效 | Play 商店账号与 ChatGPT 登录邮箱未绑定或同步延迟 | 在 Play 订阅管理确认订单状态为“有效”，退出 App 重登对应账号 |
| 收到银行短信但官网账单页无记录 | 多为银行预授权冻结，实际 Stripe 扣款已被拒或取消 | 查看银行 App 是否标为“待入账/预授权”，等待银行自动解冻，勿重复下单 |
| 第三方代充订单显示待处理或失败 | 订单尚未履约或账号处于无法开通状态（如宽限期/企业号） | 凭订单号在对应服务商订单页核查状态或申请未开通退款 |

## 排查顺序 / Step-by-Step Checklist

1. **先核对唯一登录身份**：在 ChatGPT 左下角/设置页查看完整邮箱，排查是否曾经同时用“直接输邮箱”、“Continue with Google”和“Continue with Apple（隐藏我的电子邮件）”建过多个账号。
2. **核查真实扣款凭证**：到对应渠道找正式收据（Stripe 邮件收据 / Apple 购买记录 / Google Play 订单号），先排除单纯的银行预授权。
3. **强制刷新会话与恢复购买**：网页端彻底退出后用无痕窗口重登；iOS 端在 App 设置执行 `Restore purchases` 并重启应用。
4. **联系对应收款方工单**：确认属于已入账但未同步时，携带**扣款日期、交易单号/收据截图、登录邮箱**联系实际收款方（官网订阅找 OpenAI Help Center，苹果内购找 Apple Support）。

## 不要做的事（常见误判）/ Common Pitfalls

- **不要立刻重新买第二份**：在确认旧订单确实失败或取消前重复下单，极易在网页端与 App Store 产生双渠道重复扣款。
- **不要直接向银行发起拒付争议（Chargeback）**：在未先排查串号或联系官方客服前直接发起银行拒付，可能导致 OpenAI 账号被风控限制。

## 参考来源与完整指南

- 官方帮助：[OpenAI Help Center — Missing Subscription](https://help.openai.com/) · [Apple Subscriptions Support](https://support.apple.com/)
- 完整登录与串号排错指南：[https://aipayguide.com/chatgpt/login-and-app-errors/](https://aipayguide.com/chatgpt/login-and-app-errors/)
