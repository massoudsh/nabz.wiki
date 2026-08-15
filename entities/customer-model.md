# customer-model

> اسکیمای Pydantic که ورودی و خروجی سرویس `nba-engine` را تعریف می‌کند.

## مسئولیت‌ها
- مدل کردن پروفایل مشتری، تاریخچه سفارش، سبد فعلی/رهاشده، مکالمات اخیر.
- اعتبارسنجی داده ورودی API (`POST /decide`, `POST /feedback`).
- تعریف خروجی استاندارد تصمیم (`Decision`) و بازخورد (`CampaignFeedback`).

## Enumها
- `Channel`: `instagram_dm` | `whatsapp` | `sms`
- `AbandonStage`: `none` | `shipping_cost_seen` | `payment_page`
- `CartStatus`: `abandoned` | `active` | `completed` | `none`
- `ConversationIntent`: `price_question` | `complaint` | `interest` | `none`
- `Action`: ۹ مقدار — بنگرید [[entities/action-catalog]]

## مدل‌های کلیدی
- **Customer** — `customer_id`, `preferred_channel`, `opted_out`, `max_messages_per_week`,
  `messages_sent_last_7_days`, `orders: list[Order]`, `cart: CartEvent`,
  `recent_conversations: list[ConversationEvent]`, `store_avg_cart_value`.
- **Order** — `order_id`, `amount`, `used_discount_code`, `ordered_at`.
- **CartEvent** — `status`, `items_value`, `abandon_stage`, `updated_at`, `distinct_categories`.
- **ConversationEvent** — `channel`, `text`, `intent`, `occurred_at`.
- **Decision** (خروجی `/decide`) — `recommended_action`, `channel`, `urgency`, `message_fa`,
  `reasoning: list[str]`, `confidence` (۰ تا ۱), `do_not_disturb`, `signals: dict[str, float]`.
- **CampaignFeedback** (ورودی/خروجی `/feedback`) — `customer_id`, `action`, `channel`,
  `opened`, `purchased`, `sent_at` (پیش‌فرض: اکنون UTC).

## وابستگی‌ها
- [[entities/decision-engine]] — مصرف‌کننده‌ی اصلی این مدل‌ها
- [[entities/nba-engine]] — لایه‌ی API که این اسکیما را expose می‌کند

## قراردادها / Edge cases
- تمام تاریخ‌ها ISO 8601 (date یا datetime با timezone).
- `store_avg_cart_value` پیش‌فرض ۳۰۰٬۰۰۰ تومان — اگر فروشگاه مقدار واقعی نفرستد،
  این پیش‌فرض معیار مقایسه ارزش سبد می‌شود.

## منابع کد
- `services/nba-engine/app/models.py`
