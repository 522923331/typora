校验余额，路由查询，缓存key：user_channel_product_list

页面币对展示：wallet/quickWithdrawal/channels

要让 routeAllChannel() 页面列表能查出来，核心至少看 3 张业务配置表，如果 CIRCLE 通道本身已存在则不用改 tbl_channel。

必须满足这条链路：

tbl_channel_currency 增加 CIRCLE 的币对配置，例如：

channel_code = CIRCLE
currency_code = USDT_USDC
base_currency = USDT
offer_currency = USDC
is_delete = NO
tbl_channel_product_trade 确认 CIRCLE + QUICK_WITHDRAWAL 下有对应交易方式配置。 如果已有 CIRCLE + QUICK_WITHDRAWAL + 某 trade_code，页面会按这些 tradeCode 去组装币对；但为了 chargeType 显示完整，通常也要有对应 currency_code = USDT_USDC 的记录，配置 fee_method_mask。

tbl_channel_route_rule 增加对应路由规则，否则币对会被过滤掉。 对 CIRCLE 这类非自营通道，代码查规则时用的是 baseCurrency，所以新增 USDT -> USDC 时规则里的 channel_currency 应该是：

channel_code = CIRCLE
rule_type = QUICK_WITHDRAWAL_{tradeCode}
channel_currency = USDT
status = ENABLE
配好 min_limit_amount / max_limit_amount
如果 CIRCLE 这个通道基础配置已经存在且 is_delete = NO，tbl_channel 不需要新增。tbl_user_channel_product 如果用户已经开通了 CIRCLE + QUICK_WITHDRAWAL，也不一定要改；但如果用户产品是精确到 currency_code/trade_code 配置的，那也要补一条 USDT_USDC 对应记录。

所以实际最小改动通常是：

必改：tbl_channel_currency
必改：tbl_channel_route_rule
大概率要改：tbl_channel_product_trade
视用户开通粒度决定：tbl_user_channel_product
一般不用改：tbl_channel







processFundCheck (FUND_CHECK 状态进入)
  │
  ├─ 1. 状态: FUND_CHECK → FUND_PROCESS
  ├─ 2. 调用通道 createChannelTransaction
  │     ├─ 失败 ──→ FUND_PROCESS → FUND_FAIL （直接在 processFundCheck 内完成）
  │     └─ 成功 ──→ 调用 doWeb3Sign 发起异步签名
  │                  │
  │                  ▼
  │         【等待 WaaS 异步回调】状态停留在 FUND_PROCESS
  │                  │
  │                  ▼
  │         signSuccessNotify (WaaS 回调入口)
  │           ├─ 把签名写入 tradeExt2
  │           └─ 发送 MQ ──→ processQuickWithdrawalOrder
  │                            │
  │                            ▼
  │                   doQuickWithdrawalStatus (case FUND_PROCESS)
  │                            │
  │                            ▼
  │                   processFundProcess
  │                     ├─ 查询签名 + 冻结通道余额
  │                     ├─ 成功 → FUND_PROCESS → FUND_SUBMIT → 提交链上广播
  │                     │    ├─ 广播成功 → 发 MQ 继续
  │                     │    └─ 广播 SUBMIT_FAIL → FUND_SUBMIT → FUND_FAIL
  │                     └─ 冻结失败 → return（不变状态，等补偿任务重试）

  五、兜底补偿
除了 WaaS 回调驱动外，JobBizImpl 中有定时补偿任务会扫描 FUND_PROCESS 等非终态的订单，重新发起 processQuickWithdrawalOrderStatus，防止因为回调丢失而导致订单卡住。