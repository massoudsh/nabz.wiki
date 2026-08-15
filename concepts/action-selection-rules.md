# action-selection-rules

> ۹ قانون اولویت‌دار که مرحله‌ی ۳ پایپلاین ([[concepts/nba-decision-pipeline]]) را پیاده
> می‌کنند. اولین قانونی که match شود، تعیین‌کننده‌ی نهایی است (انحصاری، نه ترکیبی).

## ترتیب قوانین
1. `opted_out == true` یا `contact_budget_remaining <= 0` → `do_not_disturb`
2. `churn_risk >= 0.7` → `win_back`
3. سبد رهاشده در `payment_page` + ارزش بالاتر از میانگین فروشگاه → `bnpl_offer`
4. سبد رهاشده در `shipping_cost_seen` + `shipping_sensitivity >= 0.5` → `free_shipping`
5. `discount_sensitivity <= 0.15` و `frequency_score >= 0.5` → `vip_no_discount`
6. سیگنال نیت مکالمه (`conversation_intent_signal > 0`) → `discount_percent`
7. `frequency_score >= 0.6` و حساسیت تخفیف متوسط (۰.۱۵ تا ۰.۶) → `cashback`
8. سبد فعال با ≥۲ دسته متفاوت → `bundle_offer`
9. پیش‌فرض (هیچ‌کدام match نشد) → `reminder`

## وابستگی‌ها
- [[entities/decision-engine]] — پیاده‌سازی این قوانین (`decide()`)
- [[entities/action-catalog]] — متادیتای هر اقدام نتیجه

## قراردادها / Edge cases
- ترتیب قوانین **معنادار** است؛ جابه‌جایی آن‌ها رفتار موتور را عوض می‌کند
  (مثلاً اگر قانون ۲ بعد از ۴ بیاید، مشتری با ریسک ریزش بالا ممکن است `free_shipping`
  بگیرد به‌جای `win_back`).
- هر قانون یک جمله فارسی به `reasoning` اضافه می‌کند تا تصمیم برای فروشنده قابل‌توضیح
  باشد (شفافیت به‌جای جعبه سیاه — طبق `docs/ARCHITECTURE.md` بخش ۵).
- تست‌های این قوانین در `tests/test_engine.py` روی fixtureهایی با تاریخ نسبی
  (نه مطلق) اجرا می‌شوند تا با گذشت زمان واقعی flaky نشوند.

## منابع کد
- `services/nba-engine/app/engine.py:131-192` — بدنه‌ی ۹ قانون
- `docs/ARCHITECTURE.md` بخش ۴
