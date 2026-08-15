# decision-engine

> قلب منطقی نبض — از داده خام مشتری، سیگنال محاسبه می‌کند و با ۹ قانون اولویت‌دار
> اقدام مناسب را انتخاب می‌کند.

## مسئولیت‌ها
- `compute_signals(customer)` → دیکشنری ۷ سیگنال نرمال‌شده (۰ تا ۱، به‌جز
  `contact_budget_remaining` که عدد صحیح خام است).
- `decide(customer)` → اجرای قوانین اولویت‌دار و بازگرداندن `Decision` نهایی
  (شامل `reasoning` قابل‌خواندن برای انسان).

## سیگنال‌ها
`frequency_score`, `discount_sensitivity`, `churn_risk`, `shipping_sensitivity`,
`cart_urgency`, `conversation_intent_signal`, `contact_budget_remaining`.
جزئیات فرمول هر سیگنال در `docs/ARCHITECTURE.md` بخش ۳.

## وابستگی‌ها
- [[entities/customer-model]] — نوع ورودی/خروجی
- [[entities/action-catalog]] — متادیتای هر اقدام (`urgency`, `label_fa`)
- [[entities/channels]] — رندر پیام فارسی نهایی
- [[concepts/action-selection-rules]] — لیست کامل و ترتیب قوانین

## قراردادها / Edge cases
- **`churn_risk`** حساس به زمان است: بر پایه‌ی `date.today()` واقعی محاسبه می‌شود، نه
  یک تاریخ ثابت. این یعنی fixtureهای تست با تاریخ مطلق، با گذشت زمان واقعی رفتار متفاوتی
  می‌گیرند (باگی که کشف و در تست رفع شد — بنگرید منابع کد پایین).
- قانون‌ها **اولویت‌دار و انحصاری‌اند**: اولین قانونی که match شود نتیجه نهایی است
  (نه ترکیب امتیازی چند قانون).
- مشتری بدون هیچ سفارشی: `discount_sensitivity=0.5` (خنثی)، `churn_risk=0.4` (نامشخص).

## منابع کد
- `services/nba-engine/app/engine.py` — `compute_signals()` خط ۳۳، `decide()` خط ۱۱۱
- `services/nba-engine/tests/test_engine.py` — تست هر پرسونا + `_shift()` برای پایدارسازی
  تاریخ‌های fixture نسبت به «امروز واقعی» (خط ~۱۵)
