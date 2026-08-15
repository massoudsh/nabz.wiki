# action-catalog

> متادیتای ثابت ۹ اقدام ممکن که موتور تصمیم می‌تواند پیشنهاد دهد.

## مسئولیت‌ها
نگه‌داشتن `label_fa`, `cost_tier`, `urgency` برای هر مقدار enum `Action`، مطابق
`docs/PRD.md` بخش ۵.۴.

## اقدام‌ها
| Action | برچسب فارسی | هزینه | فوریت |
|---|---|---|---|
| `reminder` | یادآوری ساده | صفر | low |
| `free_shipping` | ارسال رایگان | کم | medium |
| `discount_percent` | تخفیف هدفمند | متوسط | medium |
| `cashback` | بازگشت وجه | متوسط | medium |
| `bnpl_offer` | خرید اقساطی/اعتباری | صفر (کارمزد پرداخت) | high |
| `bundle_offer` | پیشنهاد بسته‌ای | کم | medium |
| `vip_no_discount` | مشتری ویژه بدون تخفیف | صفر | low |
| `win_back` | بازگرداندن مشتری در ریسک ریزش | بالا | high |
| `do_not_disturb` | عدم تماس | صفر | low |

## وابستگی‌ها
- [[entities/decision-engine]] — مصرف‌کننده (`ACTION_METADATA[action]`)
- [[entities/channels]] — از `Action` برای انتخاب قالب پیام استفاده می‌کند

## قراردادها / Edge cases
- افزودن اقدام جدید نیازمند sync سه فایل است: `models.py` (enum)، `catalog.py`
  (متادیتا)، `channels.py` (قالب پیام) — در غیر این صورت `KeyError` در runtime.

## منابع کد
- `services/nba-engine/app/catalog.py`
