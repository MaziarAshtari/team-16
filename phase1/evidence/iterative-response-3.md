اصلاحات درخواستی روی مدل داده، API، منطق تراکنشی و آزمون‌های پذیرش اعمال شد. در ادامه **نسخه نهایی و یکپارچه** طرح و آزمون‌ها ارائه شده است.

---

## ۱. رویکرد معماری (~۱٬۵۰۰ وعده در روز)

- **معماری یکپارچه (Modular Monolith) + پایگاه‌داده رابطه‌ای (مانند PostgreSQL):** بدون پیچیدگی Outbox و صف پیام؛ آمار پخت آشپزخانه و لاگ ممیزی به‌صورت مستقیم و هم‌گام مدیریت می‌شوند.
- **تنظیمات متمرکز و نسخه‌بندی‌شده (Append-Only):** تغییر سقف سهمیه ماهانه توسط مدیر تغذیه از یک جدول مرکزی با ثبت نام تغییر‌دهنده، زمان و مستند/علت تغییر انجام می‌شود.
- **ممیزی کامل (Append-Only Audit Log):** تمام رویدادهای ثبت موفق، رد ثبت، لغو موفق و رد لغو با دقت زمانی کامل و سهمیه باقی‌مانده ثبت می‌شوند.

---

## ۲. مدل داده نهایی (Data Model)

| جدول | فیلدهای کلیدی | قیود، ایندکس‌ها و توضیح |
| :--- | :--- | :--- |
| `monthly_quota_settings` (تنظیمات مرکزی سقف سهمیه) | `id`, `monthly_limit`, `effective_from_month` (مثلاً `1405-08`), `changed_by` (شناسه مدیر تغذیه), `change_reason` (علت/شماره مستند تغییر), `created_at` | `CHECK (monthly_limit >= 0)`، فقط-افزودنی (نگهداری تاریخچه کامل تغییرات). ایندکس: `(effective_from_month DESC, created_at DESC)`. سقف مؤثر هر ماه برابر جدیدترین رکورد با `effective_from_month <= year_month` است. |
| `meal_offerings` (منوی وعده‌های قابل رزرو) | `id`, `cafeteria_id`, `meal_date`, `meal_type`, `food_item_id`, `status` (`OPEN`, `CLOSED`) | `UNIQUE (cafeteria_id, meal_date, meal_type, food_item_id)` |
| `student_monthly_quotas` (مصرف سهمیه ماهانه دانشجو) | `id`, `student_id`, `year_month`, `used_count` | `UNIQUE (student_id, year_month)`، `CHECK (used_count >= 0)`. **بدون تکرار `monthly_limit` در ردیف دانشجو**؛ سقف همواره از `monthly_quota_settings` خوانده می‌شود. |
| `reservations` (رزروها) | `id`, `student_id`, `meal_offering_id`, `meal_date`, `meal_type`, `status` (`CONFIRMED`, `CANCELLED`), `idempotency_key`, `created_at`, `cancelled_at` | `UNIQUE (student_id, meal_date, meal_type) WHERE status = 'CONFIRMED'`، `UNIQUE (student_id, idempotency_key)` |
| `daily_kitchen_summaries` (آمار تجمیعی پخت روزانه پیمانکار) | `id`, `meal_offering_id`, `cafeteria_id`, `meal_date`, `meal_type`, `food_item_id`, `confirmed_count`, `cancelled_count`, `updated_at` | `UNIQUE (meal_offering_id)`، `CHECK (confirmed_count >= 0 AND cancelled_count >= 0)`، ایندکس: `(meal_date, cafeteria_id, meal_type)` — **تنها مرجع شمارش پخت** |
| `reservation_audit_logs` (گزارش ممیزی مدیر تغذیه) | `id`, `student_id`, `reservation_id` (nullable), `meal_offering_id` (nullable), `event_type` (`RESERVATION_CONFIRMED`, `RESERVATION_REJECTED`, `RESERVATION_CANCELLED`, `CANCELLATION_REJECTED`), `reason_code` (nullable), `remaining_monthly_quota` (nullable), `occurred_at` (`TIMESTAMPTZ`), `idempotency_key` (nullable) | فقط-افزودنی (`INSERT`/`SELECT`؛ بدون `UPDATE`/`DELETE`). ایندکس‌ها: `(occurred_at DESC)`، `(student_id, occurred_at DESC)`، `(event_type, occurred_at DESC)` |

> **نکته محاسبه سهمیه باقی‌مانده:** با توجه به امکان کاهش سقف مرکزی در میانه ماه، سهمیه باقی‌مانده همواره با فرمول $\max(0,\ \text{active\_monthly\_limit} - \text{used\_count})$ محاسبه می‌شود تا رزروهای قطعی قبلی دچار مغایرت نشوند و مقدار منفی ثبت نگردد.

---

## ۳. قرارداد API

### ۳.۱. ثبت رزرو غذا
- **Endpoint:** `POST /api/v1/reservations`
- **Headers:** `Authorization: Bearer <JWT>`, `Idempotency-Key: <UUID>`
- **Request:** `{ "mealOfferingId": "off_982341" }`
- **Response (`201 Created`):**
```json
{
  "reservationId": "res_551029",
  "status": "CONFIRMED",
  "mealOfferingId": "off_982341",
  "mealDate": "2026-12-22",
  "mealType": "LUNCH",
  "remainingMonthlyQuota": 11
}
```
- **خطاها:** `400`، `403 STUDENT_INELIGIBLE`، `404 OFFERING_NOT_FOUND`، `409 DUPLICATE_MEAL_RESERVATION`، `422 MONTHLY_QUOTA_EXHAUSTED`، `422 OFFERING_CLOSED`.

### ۳.۲. لغو رزرو غذا
- **Endpoint:** `POST /api/v1/reservations/{reservationId}/cancel`
- **Headers:** `Authorization: Bearer <JWT>`
- **Response (`200 OK`):**
```json
{
  "reservationId": "res_551029",
  "status": "CANCELLED",
  "remainingMonthlyQuota": 12
}
```
- **خطاها:** `403 FORBIDDEN` (عدم تعلق رزرو به دانشجو)، `404 RESERVATION_NOT_FOUND`، `409 ALREADY_CANCELLED`، `422 OFFERING_CLOSED`.

### ۳.۳. مدیریت تنظیمات مرکزی سقف سهمیه (مدیر تغذیه)
- **Endpoint:** `POST /api/v1/admin/settings/monthly-quota`
- **Headers:** `Authorization: Bearer <Admin-JWT>`
- **Request:**
```json
{
  "monthlyLimit": 22,
  "effectiveFromMonth": "1405-08",
  "changeReason": "مصوبه شماره ۱۲۴ شورای رفاهی دانشگاه"
}
```
- **Response (`201 Created`):** برگرداندن نسخه جدید ثبت‌شده در `monthly_quota_settings` به همراه `changedBy` و `createdAt`.

### ۳.۴. گزارش‌های خواندنی
- `GET /api/v1/kitchen/daily-summary?date=YYYY-MM-DD&cafeteriaId=...` (آمار تجمیعی پخت پیمانکار از `daily_kitchen_summaries`)
- `GET /api/v1/admin/audit-logs?from=...&to=...&studentId=...&eventType=...` (گزارش ممیزی مدیر تغذیه از `reservation_audit_logs`)
- `GET /api/v1/admin/settings/monthly-quota/history` (تاریخچه مستند تغییرات سقف سهمیه ماهانه)

---

## ۴. جریان اجرای تراکنشی

### ۴.۱. ثبت رزرو (`POST /api/v1/reservations`)
درون **یک تراکنش ACID**:
1. **بررسی Idempotency:** در صورت وجود `(student_id, idempotency_key)`، بازگرداندن پاسخ قبلی بدون ثبت رکورد تکراری در آمار پخت یا Audit Log.
2. **اعتبارسنجی دانشجو و وعده:** بررسی واجد شرایط بودن دانشجو، وجود `meal_offering` و `status == OPEN`.
3. **خواندن سقف مرکزی مؤثر:** واکشی آخرین `monthly_limit` از `monthly_quota_settings` برای ماهِ `meal_date` (`effective_from_month <= year_month`).
4. **قفل ردیف مصرف دانشجو:** ایجاد (در صورت نبود) و قفل کردن ردیف `(student_id, year_month)` در `student_monthly_quotas` با `SELECT ... FOR UPDATE`.
5. **بررسی یکتایی و سقف سهمیه:**
   - نبود رزرو `CONFIRMED` برای `(student_id, meal_date, meal_type)`.
   - بررسی `used_count < active_monthly_limit`.
6. **مسیر موفق:**
   - افزایش `used_count = used_count + 1` در `student_monthly_quotas`.
   - درج در `reservations` با وضعیت `CONFIRMED`.
   - به‌روزرسانی مستقیم و تراکنشی `daily_kitchen_summaries` (`confirmed_count = confirmed_count + 1`).
   - درج `RESERVATION_CONFIRMED` در `reservation_audit_logs` با `remaining_monthly_quota = max(0, active_monthly_limit - used_count)`.
   - **Commit.**
7. **مسیر رد شدن:**
   - **Rollback** تراکنش اصلی.
   - اجرای تراکنش کوتاه مستقل (`REQUIRES_NEW`) برای درج `RESERVATION_REJECTED` در `reservation_audit_logs` با `reason_code`، `student_id`، `occurred_at` و `remaining_monthly_quota` فعلی.

### ۴.۲. لغو رزرو (`POST /api/v1/reservations/{id}/cancel`)
درون **یک تراکنش ACID**:
1. **قفل و بررسی رزرو:** قفل ردیف در `reservations` (`SELECT ... FOR UPDATE`)؛ بررسی وجود رزرو (`404`)، تعلق به دانشجو (`403`) و `status == CONFIRMED` (در غیر این صورت `409 ALREADY_CANCELLED`).
2. **بررسی وضعیت وعده:** بررسی `status == OPEN` روی `meal_offerings` مرتبط؛ در غیر این صورت رد با `422 OFFERING_CLOSED`.
3. **خواندن سقف مرکزی و قفل مصرف دانشجو:** خواندن `active_monthly_limit` از `monthly_quota_settings`، قفل ردیف `student_monthly_quotas` و کاهش `used_count = used_count - 1` *(با شرط `used_count > 0`)*.
4. **مسیر موفق:**
   - تغییر وضعیت رزرو به `CANCELLED` و ثبت `cancelled_at = NOW()`.
   - به‌روزرسانی مستقیم و تراکنشی `daily_kitchen_summaries` (`confirmed_count = confirmed_count - 1`, `cancelled_count = cancelled_count + 1`).
   - درج `RESERVATION_CANCELLED` در `reservation_audit_logs` با `remaining_monthly_quota = max(0, active_monthly_limit - used_count)`.
   - **Commit.**
5. **مسیر رد شدن لغو (مثلاً `OFFERING_CLOSED` یا `ALREADY_CANCELLED`):**
   - **Rollback** تراکنش اصلی (حفظ وضعیت `CONFIRMED`، سهمیه و آمار پخت).
   - اجرای تراکنش کوتاه مستقل (`REQUIRES_NEW`) برای درج `CANCELLATION_REJECTED` در `reservation_audit_logs` با `student_id`، `reservation_id`، `meal_offering_id`، `reason_code`، زمان دقیق و `remaining_monthly_quota` فعلی (یا `NULL` در صورت `RESERVATION_NOT_FOUND`).

---

## ۵. فازبندی پیاده‌سازی

1. **فاز ۱ (مدل داده و هسته تراکنشی):** ایجاد جداول شامل `monthly_quota_settings`، `daily_kitchen_summaries` و `reservation_audit_logs` (فقط-افزودنی) و پیاده‌سازی سرویس تراکنشی ثبت، لغو و ثبت مستقل لاگ خطاها (`RESERVATION_REJECTED` و `CANCELLATION_REJECTED`).
2. **فاز ۲ (APIها و تنظیمات مدیریتی):** پیاده‌سازی Endpointهای دانشجویی (ثبت/لغو)، مدیریتی (تغییر سقف سهمیه و گزارش ممیزی) و گزارش پیمانکار آشپزخانه.
3. **فاز ۳ (آزمون هم‌زمانی و تطبیق حسابرسی):** اجرای آزمون‌های هم‌زمانی و کوئری تطبیق خودکار میان `reservations`، `daily_kitchen_summaries` و `reservation_audit_logs`.

---

## ۶. آزمون‌های پذیرش نهایی (Acceptance Tests)

### سناریو ۱: ثبت موفق رزرو، به‌روزرسانی مستقیم آمار پخت و ثبت لاگ ممیزی
- **فرض:** سقف مؤثر در `monthly_quota_settings` برابر `۲۰` است، `used_count` دانشجو `۱۵` است و `confirmed_count` وعده `OPEN` در `daily_kitchen_summaries` برابر `۱۰` است.
- **هنگامی که:** دانشجو درخواست ثبت رزرو ارسال می‌کند.
- **آنگاه:**
  - پاسخ `201 Created` با `remainingMonthlyQuota = 4` برگردانده می‌شود.
  - `daily_kitchen_summaries.confirmed_count` بلافاصله برابر `۱۱` می‌شود.
  - در `reservation_audit_logs` رکورد `RESERVATION_CONFIRMED` با `student_id`، زمان دقیق و `remaining_monthly_quota = 4` ثبت شده است.

### سناریو ۲: رد رزرو به دلیل اتمام سهمیه و ثبت ماندگار در Audit Log
- **فرض:** سقف مؤثر `۲۰` و `used_count` دانشجو `۲۰` است (`remaining = 0`).
- **هنگامی که:** دانشجو درخواست ثبت رزرو برای همان ماه ارسال می‌کند.
- **آنگاه:**
  - پاسخ `422 MONTHLY_QUOTA_EXHAUSTED` برگردانده می‌شود و `daily_kitchen_summaries` تغییر نمی‌کند.
  - رکورد `RESERVATION_REJECTED` با `reason_code = MONTHLY_QUOTA_EXHAUSTED` و `remaining_monthly_quota = 0` در `reservation_audit_logs` ماندگار شده است.

### سناریو ۳: رد رزرو تکراری در یک وعده و ثبت در Audit Log
- **فرض:** دانشجو رزرو `CONFIRMED` برای ناهار تاریخ `X` دارد و `remaining = 4` است.
- **هنگامی که:** درخواست رزرو دیگری برای ناهار تاریخ `X` ارسال می‌کند.
- **آنگاه:**
  - پاسخ `409 DUPLICATE_MEAL_RESERVATION` برگردانده می‌شود، سهمیه و آمار پخت تغییر نمی‌کنند، و رکورد `RESERVATION_REJECTED` با `reason_code = DUPLICATE_MEAL_RESERVATION` و `remaining_monthly_quota = 4` در `reservation_audit_logs` ثبت می‌شود.

### سناریو ۴: لغو معتبر رزرو، کاهش تراکنشی آمار پخت و ثبت در Audit Log
- **فرض:** دانشجو رزرو `CONFIRMED` روی وعده `OPEN` دارد، `remaining = 4` است و آمار وعده `confirmed_count = 11` و `cancelled_count = 0` است.
- **هنگامی که:** دانشجو درخواست لغو رزرو ارسال می‌کند.
- **آنگاه:**
  - پاسخ `200 OK` با `remainingMonthlyQuota = 5` برگردانده می‌شود و وضعیت رزرو `CANCELLED` می‌شود.
  - `daily_kitchen_summaries` به‌صورت تراکنشی به `confirmed_count = 10` و `cancelled_count = 1` به‌روزرسانی می‌شود.
  - رکورد `RESERVATION_CANCELLED` با `student_id`، `reservation_id`، زمان دقیق و `remaining_monthly_quota = 5` در `reservation_audit_logs` ثبت می‌شود.

### سناریو ۵: رد درخواست لغو (پس از بسته شدن وعده یا لغو تکراری) و ثبت در Audit Log
- **فرض:** وعده مرتبط با رزرو دانشجو در وضعیت `CLOSED` است، `remaining = 4` و آمار وعده `confirmed_count = 50` و `cancelled_count = 2` است.
- **هنگامی که:** دانشجو درخواست لغو آن رزرو را ارسال می‌کند.
- **آنگاه:**
  - درخواست با `422 OFFERING_CLOSED` رد می‌شود.
  - وضعیت رزرو همچنان `CONFIRMED` می‌ماند و `student_monthly_quotas` و `daily_kitchen_summaries` (`50` و `2`) بدون تغییر باقی می‌مانند.
  - علی‌رغم Rollback تراکنش لغو، یک رکورد در `reservation_audit_logs` با `event_type = CANCELLATION_REJECTED`، `reason_code = OFFERING_CLOSED`، `student_id`، `reservation_id`، زمان دقیق و `remaining_monthly_quota = 4` ثبت شده است.
- *(حالت دوم همین سناریو: در صورت ارسال درخواست لغو برای رزروی که قبلاً `CANCELLED` شده، پاسخ `409 ALREADY_CANCELLED` برگردانده شده و رویداد `CANCELLATION_REJECTED` با `reason_code = ALREADY_CANCELLED` در `reservation_audit_logs` ثبت می‌شود.)*

### سناریو ۶: تغییر رسمی پارامتر مرکزی سقف سهمیه ماهانه توسط مدیر تغذیه (افزایش و کاهش)
- **فرض (بخش الف - افزایش سقف):** سقف مؤثر ماه `۱۴۰۵-۰۸` برابر `۲۰` است و دانشجو `used_count = 20` دارد.
- **هنگامی که:** مدیر تغذیه از طریق تنظیمات مرکزی سقف ماه `۱۴۰۵-۰۸` را به `۲۲` با `changeReason = "مصوبه ۱۲۴"` تغییر می‌دهد و سپس دانشجو درخواست رزرو جدید در همان ماه ارسال می‌کند.
- **آنگاه:**
  - نسخه جدید در `monthly_quota_settings` با `changed_by`، `change_reason` و `created_at` ذخیره می‌شود (بدون حذف نسخه قبلی `۲۰` و بدون نیاز به به‌روزرسانی ردیف‌های دانشجویان).
  - رزرو جدید دانشجو با `201 Created` و `remainingMonthlyQuota = 1` موفق می‌شود و در `reservation_audit_logs` مقدار `remaining_monthly_quota = 1` ثبت می‌گردد.
- **فرض و نتیجه (بخش ب - کاهش سقف در میانه ماه):** اگر مدیر تغذیه سقف همان ماه را به `۱۸` کاهش دهد در حالی که دانشجو قبلاً `۲۱` رزرو قطعی دارد، رزروهای قبلی حفظ می‌شوند؛ درخواست رزرو جدید با `422 MONTHLY_QUOTA_EXHAUSTED` رد می‌شود و در `reservation_audit_logs` رویداد `RESERVATION_REJECTED` با `remaining_monthly_quota = 0` (و نه عدد منفی) ثبت می‌شود.

### سناریو ۷: محاسبه سهمیه بر اساس ماهِ تاریخ وعده و سقف مؤثر همان ماه
- **فرض:** سقف مؤثر ماه `۱۴۰۵-۰۸` برابر `۲۰` (کاملاً مصرف‌شده) و سقف مؤثر ماه `۱۴۰۵-۰۹` برابر `۱۸` (`used_count = 0`) است.
- **هنگامی که:** دانشجو در ماه `۰۸` رزروی برای وعده‌ای در تاریخ ماه `۰۹` ثبت می‌کند.
- **آنگاه:**
  - رزرو با `201 Created` و `remainingMonthlyQuota = 17` ثبت می‌شود و `used_count` ماه `۰۸` بدون تغییر باقی می‌ماند.

### سناریو ۸: کنترل هم‌زمانی روی آخرین ۱ سهمیه باقی‌مانده
- **فرض:** سقف مؤثر `۲۰` و `used_count` دانشجو `۱۹` است (`۱` سهمیه باقی‌مانده) و دو وعده مختلف در همان ماه `OPEN` هستند.
- **هنگامی که:** دو درخواست هم‌زمان با دو `Idempotency-Key` متفاوت ارسال می‌شود.
- **آنگاه:**
  - دقیقاً یکی `201` و دیگری `422 MONTHLY_QUOTA_EXHAUSTED` دریافت می‌کند.
  - `used_count` برابر `۲۰` است، مجموع افزایش `confirmed_count` در `daily_kitchen_summaries` برابر `۱` است، و در `reservation_audit_logs` دقیقاً یک `RESERVATION_CONFIRMED` و یک `RESERVATION_REJECTED` (هر دو با `remaining_monthly_quota = 0`) ثبت شده است.

### سناریو ۹: تکرارپذیری درخواست (Idempotency) بدون تکرار در آمار پخت یا Audit Log
- **فرض:** درخواست رزرو با `Idempotency-Key = "req-123"` قبلاً با موفقیت ثبت شده است.
- **هنگامی که:** همان درخواست با همان کلید مجدداً ارسال می‌شود.
- **آنگاه:**
  - همان پاسخ قبلی برگردانده می‌شود و هیچ افزایش مجددی در `used_count`، `daily_kitchen_summaries.confirmed_count` و تعداد رکوردهای `reservation_audit_logs` رخ نمی‌دهد.

### سناریو ۱۰: تطابق حسابرسی سرتاسری (End-to-End Reconciliation)
- **فرض:** برای یک وعده `OPEN`، مقدار اولیه `confirmed_count = 0` و `cancelled_count = 0` است.
- **هنگامی که:** $N$ ثبت موفق، $K$ لغو معتبر، $M$ ثبت ردشده و $J$ لغو ردشده اجرا می‌شوند.
- **آنگاه:**
  - در `daily_kitchen_summaries` دقیقاً `confirmed_count == N - K` و `cancelled_count == K` است.
  - تعداد رکوردهای `CONFIRMED` در `reservations` دقیقاً برابر `N - K` است.
  - در `reservation_audit_logs` دقیقاً $N$ رکورد `RESERVATION_CONFIRMED`، $K$ رکورد `RESERVATION_CANCELLED`، $M$ رکورد `RESERVATION_REJECTED` و $J$ رکورد `CANCELLATION_REJECTED` وجود دارد.

---

## ۷. سوالات باز برای ذی‌نفعان (Open Questions)

1. **سیاست مالی و پرداخت:** آیا ثبت رزرو نیازمند پرداخت یا کسر از کیف پول است، یا فرآیند مالی خارج از این ویژگی است؟
2. **رفتار پس از اتمام سهمیه:** آیا پس از اتمام سهمیه ماهانه، امکان رزرو غیر‌یارانه‌ای (تعرفه آزاد) وجود دارد یا رزرو کاملاً متوقف می‌شود؟
3. **پنجره زمانی باز و بسته شدن ثبت و لغو (Cutoff):** مبنای تغییر وضعیت وعده از `OPEN` به `CLOSED` چیست و آیا مهلت ثبت رزرو با مهلت لغو رزرو متفاوت است؟
4. **بازگشت سهمیه در لغو معتبر:** آیا بازگرداندن سهمیه به دانشجو در صورت لغو معتبر (پیش از بسته شدن وعده) مورد تأیید است؟
5. **واگذاری رزرو (ژتون) و عدم حضور (No-Show):** آیا واگذاری غذا به دانشجوی دیگر یا اعمال سیاست برای عدم حضور در فازهای بعدی مد نظر است؟
6. **جزئیات تعریف سهمیه ماهانه:** مبنای ماه (شمسی/میلادی/۳۰ روزه)، تأیید محاسبه بر اساس تاریخ وعده، یکسان بودن سقف برای همه دانشجویان (در برابر سهمیه مجزا بر اساس مقطع یا خوابگاهی بودن)، و مشترک یا تفکیک‌شده بودن سهمیه برای صبحانه/ناهار/شام.
7. **سقف ظرفیت سلف/غذا:** آیا سقف ظرفیت ثابت برای هر غذا وجود دارد یا پیمانکار دقیقاً به تعداد `confirmed_count` نهایی پخت انجام می‌دهد؟
8. **نگهداری و خروجی رسمی گزارش ممیزی:** مدت نگهداری رکوردهای `reservation_audit_logs` و `monthly_quota_settings` چقدر است و آیا خروجی رسمی (Excel/PDF) برای بایگانی مدیر تغذیه نیاز است؟
