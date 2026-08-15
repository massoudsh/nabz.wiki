# nba-engine

> سرویس API که تصمیم می‌گیرد برای هر مشتری چه اقدامی، از چه کانالی، با چه متنی مناسب است.

## مسئولیت‌ها
- دریافت پروفایل کامل یک مشتری (JSON) و بازگرداندن یک `Decision`.
- ثبت و بازخوانی بازخورد واقعی روی اقدام‌های پیشنهادی (برای فاز ۲).
- بدون دیتابیس، بدون ML — کاملاً stateless به‌جز فروشگاه بازخورد درون‌حافظه‌ای.

## Endpointها
| Method | مسیر | ورودی | خروجی |
|---|---|---|---|
| GET | `/health` | - | `{"status": "ok"}` |
| POST | `/decide` | `Customer` | `Decision` |
| POST | `/feedback` | `CampaignFeedback` | `CampaignFeedback` (ثبت‌شده) |
| GET | `/feedback/{customer_id}` | - | `list[CampaignFeedback]` (۴۰۴ اگر خالی) |

## وابستگی‌ها
- [[entities/customer-model]] — اسکیمای ورودی/خروجی
- [[entities/decision-engine]] — منطق واقعی تصمیم (`decide()`)
- [[concepts/nba-decision-pipeline]] — جریان کلی که این سرویس پیاده می‌کند

## قراردادها / Edge cases
- فروشگاه بازخورد (`feedback_store.py`) درون‌حافظه است و با ری‌استارت سرویس پاک می‌شود؛
  در فاز ۱ باید با جدول `CampaignHistory` در Postgres جایگزین شود
  (`docs/ARCHITECTURE.md` بخش ۲ و ۶).
- `GET /feedback/{customer_id}` برای مشتری بدون سابقه، ۴۰۴ برمی‌گرداند (نه لیست خالی).

## منابع کد
- `services/nba-engine/app/main.py` — تعریف FastAPI app و همه‌ی routeها
- `services/nba-engine/app/feedback_store.py` — ذخیره‌ی درون‌حافظه‌ای بازخورد
- `services/nba-engine/tests/test_engine.py`, `tests/test_feedback.py` — تست‌ها
