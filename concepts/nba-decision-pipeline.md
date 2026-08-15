# nba-decision-pipeline

> جریان کامل از داده خام مشتری تا پیام خروجی — پیاده‌سازی‌شده در `POST /decide`.

## مراحل (۷ گام، طبق docs/PRD.md بخش ۵.۲)

```
داده خام مشتری
  → [۱] استخراج سیگنال     (compute_signals در decision-engine)
  → [۲] امتیازدهی           (نرمال‌سازی هر سیگنال بین ۰-۱، داخل همان تابع)
  → [۳] انتخاب از کاتالوگ    (اجرای قوانین اولویت‌دار — بنگرید action-selection-rules)
  → [۴] انتخاب کانال        (customer.preferred_channel)
  → [۵] اعمال محدودیت فرکانس (opted_out / contact_budget_remaining → do_not_disturb)
  → [۶] تولید پیام فارسی    (render_message در channels)
  → [۷] ثبت بازخورد          (POST /feedback → CampaignFeedback، فاز ۲: امتیازدهی تطبیقی)
```

در MVP فعلی مراحل ۱ تا ۶ همگام و درون یک request واحد (`POST /decide`) اجرا می‌شوند؛
مرحله‌ی ۷ یک endpoint جداست (`POST /feedback`) که فروشنده بعداً نتیجه واقعی را ثبت می‌کند.

## وابستگی‌ها
- [[entities/decision-engine]] — پیاده‌ساز مراحل ۱-۵
- [[entities/channels]] — پیاده‌ساز مرحله ۶
- [[entities/nba-engine]] — لایه API که کل پایپلاین + مرحله ۷ را expose می‌کند
- [[concepts/action-selection-rules]] — جزئیات مرحله ۳

## Edge cases
- مرحله ۵ (محدودیت فرکانس) بالاترین اولویت را دارد و می‌تواند نتیجه هر مرحله دیگر را
  override کند (چک `opted_out` و `contact_budget_remaining` قبل از هر قانون دیگر در engine.py).

## منابع کد
- `services/nba-engine/app/engine.py:111` — تابع `decide()`
- `docs/ARCHITECTURE.md` بخش ۳ و ۴ — طراحی اصلی پایپلاین
