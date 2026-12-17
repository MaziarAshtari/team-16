طرح پیاده‌سازی، مدل داده و آزمون‌های پذیرش با حذف کامل Outbox و اضافه کردن **جدول ممیزی (Audit Log)** و **جدول آمار تجمیعی پخت روزانه (تراکنشی مستقیم)** متناسب با مقیاس حدود **۱٬۵۰۰ وعده در روز** و نیاز گزارش‌گیری دقیق مدیر تغذیه بازطراحی شد.

---

## ۱. رویکرد معماری متناسب با مقیاس (~۱٬۵۰۰ وعده/روز)

در مقیاس ۱٬۵۰۰ وعده در روز، یک معماری **یکپارچه (Modular Monolith)** با یک پایگاه‌داده رابطه‌ای (مانند PostgreSQL) کاملاً پاسخ‌گو، کم‌ریسک و به‌سادگی قابل ممیزی است:
- حذف صف پیام و الگوی Outbox باعث حذف تأخیر همگام‌سازی (Eventual Consistency) می‌شود؛ یعنی در هر لحظه، آمار پخت پیمانکار آشپزخانه دقیقاً با رزروهای ثبت‌شده برابر است.
- ثبت لاگ ممیزی به‌صورت **فقط-افزودنی (Append-Only)** به مدیر تغذیه اجازه می‌دهد هر تغییر در سهمیه و آمار پخت را با مستندات دقیق ردیابی و گزارش‌گیری کند.

---

## ۲. مدل داده اصلاح‌شده (Data Model)

| جدول | فیلدهای کلیدی | قیود، ایندکس‌ها و توضیح |
| :--- | :--- | :--- |
| `meal_offerings` (منوی وعده‌های قابل رزرو) | `id`, `cafeteria_id`, `meal_date`, `meal_type`, `food_item_id`, `status` (`OPEN`, `CLOSED`) | `UNIQUE (cafeteria_id, meal_date, meal_type, food_item_id)` — منبع وضعیت باز یا بسته بودن وعده برای رزرو و لغو |
| `student_monthly_quotas` (سهمیه ماهانه دانشجو) | `id`, `student_id`, `year_month`, `monthly_limit`, `used_count` | `UNIQUE (student_id, year_month)`، `CHECK (used_count >= 0 AND used_count <= monthly_limit)` |
| `reservations` (رزروها) | `id`, `student_id`, `meal_offering_id`, `meal_date`, `meal_type`, `status` (`CONFIRMED`, `CANCELLED`), `idempotency_key`, `created_at`, `cancelled_at` | `UNIQUE (student_id, meal_date, meal_type) WHERE status = 'CONFIRMED'`، `UNIQUE (student_id, idempotency_key)` |
| `daily_kitchen_summaries` (آمار تجمیعی پخت روزانه برای پیمانکار) | `id`, `meal_offering_id`, `cafeteria_id`, `meal_date`, `meal_type`, `food_item_id`, `confirmed_count`, `cancelled_count`, `updated_at` | `UNIQUE (meal_offering_id)`، `CHECK (confirmed_count >= 0 AND cancelled_count >= 0)`، ایندکس روی `(meal_date, cafeteria_id, meal_type)` — **تنها مرجع شمارش پخت** (بدون تکرار شمارنده در `meal_offerings`) |
| `reservation_audit_logs` (گزارش ممیزی مدیر تغذیه) | `id`, `student_id`, `reservation_id` (nullable), `meal_offering_id` (nullable), `event_type` (`RESERVATION_CONFIRMED`, `RESERVATION_REJECTED`, `RESERVATION_CANCELLED`), `reason_code` (nullable), `remaining_monthly_quota` (nullable), `occurred_at` (TIMESTAMPTZ با دقت میلی‌ثانیه), `idempotency_key` (nullable) | فقط-افزودنی (`INSERT` و `SELECT`؛ بدون `UPDATE`/`DELETE`). ایندکس‌ها: `(occurred_at DESC)`، `(student_id, occurred_at DESC)`، `(event_type, occurred_at DESC)` |

> **نکته کلیدی درباره `remaining_monthly_quota` در لاگ ممیزی:** در رویدادهای موفق (ثبت یا لغو)، مقدار سهمیه باقی‌مانده **پس از اعمال تغییر** ثبت می‌شود؛ در رویدادهای ردشده، مقدار سهمیه باقی‌مانده **فعلی** دانشجو در لحظه رد ثبت می‌شود (و صرفاً در خطایی مانند `OFFERING_NOT_FOUND` که ماه وعده قابل تشخیص نیست می‌تواند `NULL` باشد).

---

## ۳. قرارداد API

### ۳.۱. ثبت رزرو غذا
- **Endpoint:** `POST /api/v1/reservations`
- **Headers:** `Authorization: Bearer <JWT>`, `Idempotency-Key: <UUID>`
- **Request:**
```json
{
  "mealOfferingId": "off_982341"
}
```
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
- **کدهای خطا:** `400` (ورودی نامعتبر / نبود کلید Idempotency)، `403 STUDENT_INELIGIBLE`، `404 OFFERING_NOT_FOUND`، `409 DUPLICATE_MEAL_RESERVATION`، `422 MONTHLY_QUOTA_EXHAUSTED`، `422 OFFERING_CLOSED`.

### ۳.۲. لغو رزرو معتبر (برای تکمیل چرخه به‌روزرسانی آمار پخت و ممیزی)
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
- **کدهای خطا:** `404 RESERVATION_NOT_FOUND`، `409 ALREADY_CANCELLED`، `422 OFFERING_CLOSED` (وعده برای لغو بسته شده است).

### ۳.۳. گزارش‌های خواندنی برای مدیر تغذیه و پیمانکار
- `GET /api/v1/kitchen/daily-summary?date=YYYY-MM-DD&cafeteriaId=...`: خواندن مستقیم از `daily_kitchen_summaries` (تعداد پرس قطعی هر غذا برای پیمانکار آشپزخانه).
- `GET /api/v1/admin/audit-logs?from=...&to=...&studentId=...&eventType=...`: جستجو و خروجی گزارش ممیزی برای مدیر تغذیه.

---

## ۴. جریان اجرای تراکنشی و ثبت مطمئن Audit Log

### ۴.۱. جریان ثبت رزرو (`POST /api/v1/reservations`)
برای جلوگیری از Deadlock و کمینه کردن زمان قفل روی ردیف مشترک آمار آشپزخانه، ترتیب عملیات درون **یک تراکنش ACID** به‌شکل زیر است:

1. **بررسی تکرارپذیری (Idempotency):** اگر رزروی با `(student_id, idempotency_key)` قبلاً ثبت شده باشد، همان پاسخ قبلی برگردانده می‌شود و **رکورد جدیدی در `reservation_audit_logs` یا `daily_kitchen_summaries` ثبت نمی‌شود**.
2. **اعتبارسنجی دانشجو و وعده:** بررسی واجد شرایط بودن دانشجو، وجود `meal_offering` و باز بودن آن (`status == OPEN`).
3. **قفل ردیف سهمیه دانشجو:** قفل کردن ردیف `(student_id, year_month_of_meal_date)` در `student_monthly_quotas` با `SELECT ... FOR UPDATE`.
4. **بررسی یکتایی و سهمیه:**
   - بررسی نبود رزرو `CONFIRMED` برای `(student_id, meal_date, meal_type)`.
   - بررسی `used_count < monthly_limit`.
5. **به‌روزرسانی اتمیک (مسیر موفق):**
   - افزایش `used_count = used_count + 1` در `student_monthly_quotas`.
   - درج رکورد در `reservations` با وضعیت `CONFIRMED`.
   - به‌روزرسانی مستقیم و تراکنشی آمار پخت در `daily_kitchen_summaries` (`INSERT ... ON CONFLICT (meal_offering_id) DO UPDATE SET confirmed_count = confirmed_count + 1, updated_at = NOW()`).
   - درج رویداد `RESERVATION_CONFIRMED` در `reservation_audit_logs` با `remaining_monthly_quota = monthly_limit - used_count`.
   - **Commit تراکنش.**
6. **ثبت ممیزی در مسیر رد شدن (نکته حیاتی تراکنشی):**
   - در صورت بروز هر خطای کسب‌وکاری در گام‌های ۲ تا ۴ (مانند `MONTHLY_QUOTA_EXHAUSTED`، `DUPLICATE_MEAL_RESERVATION`، `OFFERING_CLOSED`، `STUDENT_INELIGIBLE`)، تراکنش اصلی **Rollback** می‌شود تا هیچ تغییری در سهمیه، رزرو و آمار پخت اعمال نشود.
   - بلافاصله پس از Rollback، یک **تراکنش کوتاه مستقل (`REQUIRES_NEW`)** رویداد `RESERVATION_REJECTED` را همراه با `reason_code`، `student_id`، `occurred_at` و مقدار فعلی `remaining_monthly_quota` در `reservation_audit_logs` درج و Commit می‌کند تا رویدادهای ردشده بر اثر Rollback از بین نروند.

### ۴.۲. جریان لغو معتبر (`POST /api/v1/reservations/{id}/cancel`)
درون **یک تراکنش ACID**:
1. قفل ردیف رزرو در `reservations` (`SELECT ... FOR UPDATE`) و بررسی تعلق به دانشجو و `status == CONFIRMED`.
2. بررسی باز بودن وعده مرتبط در `meal_offerings` (`status == OPEN`)؛ در غیر این صورت Rollback و خطای `422 OFFERING_CLOSED`.
3. قفل ردیف سهمیه ماهانه دانشجو (`SELECT ... FOR UPDATE`) و بازگرداندن ۱ واحد سهمیه (`used_count = used_count - 1`) *(نیازمند تأیید نهایی سیاست بازگشت سهمیه در سوالات باز)*.
4. تغییر وضعیت رزرو به `CANCELLED` و ثبت `cancelled_at = NOW()`.
5. کاهش مستقیم و تراکنشی آمار پخت در `daily_kitchen_summaries`:

   `UPDATE daily_kitchen_summaries SET confirmed_count = confirmed_count - 1, cancelled_count = cancelled_count + 1, updated_at = NOW() WHERE meal_offering_id = :id AND confirmed_count > 0`
6. درج رویداد `RESERVATION_CANCELLED` در `reservation_audit_logs` همراه با `remaining_monthly_quota` جدید.
7. **Commit تراکنش.**

> **مزیت ممیزی برای مدیر تغذیه:** در هر لحظه می‌توان با یک کوئری تطبیق (Reconciliation Check) اثبات کرد که مقدار `daily_kitchen_summaries.confirmed_count` دقیقاً برابر `COUNT(*) FROM reservations WHERE status = 'CONFIRMED'` و همچنین برابر `(تعداد رویدادهای RESERVATION_CONFIRMED منهای تعداد RESERVATION_CANCELLED)` است.

---

## ۵. فازبندی پیاده‌سازی

1. **فاز ۱ (پایگاه‌داده و هسته تراکنشی):** ایجاد جداول شامل `daily_kitchen_summaries` و `reservation_audit_logs` (با دسترسی فقط-افزودنی برای لاگ)، و پیاده‌سازی سرویس تراکنشی ثبت و لغو رزرو به همراه مکانیزم ثبت مستقل لاگ برای درخواست‌های ردشده.
2. **فاز ۲ (APIها و کنترل تکرارپذیری):** پیاده‌سازی Endpointهای ثبت، لغو، آمار روزانه پیمانکار و گزارش ممیزی مدیر تغذیه.
3. **فاز ۳ (آزمون هم‌زمانی و تطبیق حسابرسی):** اجرای آزمون‌های هم‌زمانی برای ترافیک پیک (حتی فراتر از ۱٬۵۰۰ وعده/روز) و کوئری تطبیق خودکار بین `reservations`، `daily_kitchen_summaries` و `reservation_audit_logs`.

---

## ۶. آزمون‌های پذیرش اصلاح‌شده (Acceptance Tests)

### سناریو ۱: ثبت موفق رزرو، به‌روزرسانی مستقیم آمار پخت و ثبت لاگ ممیزی
- **فرض:** دانشجو واجد شرایط است، `۵` سهمیه باقی‌مانده در ماه وعده دارد و `confirmed_count` وعده `OPEN` در `daily_kitchen_summaries` برابر `۱۰` است.
- **هنگامی که:** دانشجو درخواست ثبت رزرو ارسال می‌کند.
- **آنگاه:**
  - پاسخ `201 Created` با `remainingMonthlyQuota = 4` برگردانده می‌شود.
  - در همان لحظه، `confirmed_count` در `daily_kitchen_summaries` برابر `۱۱` است.
  - یک رکورد در `reservation_audit_logs` با `event_type = RESERVATION_CONFIRMED`، `student_id`، `reservation_id`، زمان دقیق سرور و `remaining_monthly_quota = 4` ثبت شده است.

### سناریو ۲: رد رزرو به دلیل اتمام سهمیه و ثبت ماندگار آن در Audit Log
- **فرض:** سهمیه ماهانه دانشجو تمام شده (`remaining = 0`) و `confirmed_count` وعده برابر `۲۰` است.
- **هنگامی که:** دانشجو درخواست ثبت رزرو برای وعده‌ای در همان ماه ارسال می‌کند.
- **آنگاه:**
  - پاسخ `422 MONTHLY_QUOTA_EXHAUSTED` برگردانده می‌شود.
  - رکوردی در `reservations` درج نمی‌شود و `confirmed_count` همچنان `۲۰` می‌ماند.
  - علی‌رغم Rollback تراکنش رزرو، یک رکورد در `reservation_audit_logs` با `event_type = RESERVATION_REJECTED`، `reason_code = MONTHLY_QUOTA_EXHAUSTED`، `student_id`، زمان دقیق و `remaining_monthly_quota = 0` ثبت شده است.

### سناریو ۳: رد رزرو تکراری در یک وعده و ثبت در Audit Log
- **فرض:** دانشجو دارای رزرو `CONFIRMED` برای ناهار تاریخ `X` و `۴` سهمیه باقی‌مانده است.
- **هنگامی که:** درخواست رزرو دیگری برای ناهار تاریخ `X` ارسال می‌کند.
- **آنگاه:**
  - پاسخ `409 DUPLICATE_MEAL_RESERVATION` برگردانده می‌شود.
  - سهمیه و آمار پخت `daily_kitchen_summaries` بدون تغییر باقی می‌مانند.
  - یک رکورد در `reservation_audit_logs` با `event_type = RESERVATION_REJECTED`، `reason_code = DUPLICATE_MEAL_RESERVATION` و `remaining_monthly_quota = 4` ثبت شده است.

### سناریو ۴: لغو معتبر رزرو، کاهش تراکنشی آمار پخت و ثبت در Audit Log
- **فرض:** دانشجو رزرو `CONFIRMED` روی وعده‌ای دارد که همچنان `OPEN` است؛ سهمیه باقی‌مانده او `۴` است و آمار آن وعده `confirmed_count = 11` و `cancelled_count = 0` است.
- **هنگامی که:** دانشجو درخواست لغو آن رزرو را ارسال می‌کند.
- **آنگاه:**
  - وضعیت رزرو به `CANCELLED` تغییر می‌کند و پاسخ `200 OK` با `remainingMonthlyQuota = 5` برگردانده می‌شود.
  - به‌صورت هم‌زمان و تراکنشی، `daily_kitchen_summaries` به `confirmed_count = 10` و `cancelled_count = 1` به‌روزرسانی می‌شود.
  - یک رکورد در `reservation_audit_logs` با `event_type = RESERVATION_CANCELLED`، `student_id`، `reservation_id`، زمان دقیق و `remaining_monthly_quota = 5` ثبت شده است.

### سناریو ۵: رد لغو پس از بسته شدن وعده (حفظ پایداری آمار پخت)
- **فرض:** وضعیت وعده به `CLOSED` تغییر کرده و `confirmed_count = 50` است.
- **هنگامی که:** دانشجو درخواست لغو رزرو خود را ارسال می‌کند.
- **آنگاه:**
  - درخواست با `422 OFFERING_CLOSED` رد می‌شود.
  - وضعیت رزرو همچنان `CONFIRMED` می‌ماند و `confirmed_count` آمار پخت (`۵۰`) و سهمیه دانشجو تغییر نمی‌کنند.

### سناریو ۶: محاسبه سهمیه بر اساس ماهِ تاریخ وعده در مرز تغییر ماه
- **فرض:** سهمیه ماه جاری دانشجو `۰` و سهمیه ماه آینده `۲۰` است.
- **هنگامی که:** دانشجو امروز رزروی برای وعده ماه آینده ثبت می‌کند.
- **آنگاه:**
  - رزرو با `201 Created` ثبت می‌شود، `confirmed_count` آن وعده `+1` می‌شود، و در `reservation_audit_logs` مقدار `remaining_monthly_quota = 19` ثبت می‌شود.

### سناریو ۷: کنترل هم‌زمانی روی آخرین ۱ سهمیه باقی‌مانده
- **فرض:** دانشجو دقیقاً `۱` سهمیه باقی‌مانده دارد و دو وعده مختلف در همان ماه `OPEN` هستند.
- **هنگامی که:** دو درخواست هم‌زمان با دو `Idempotency-Key` متفاوت ارسال می‌شود.
- **آنگاه:**
  - دقیقاً یکی `201` و دیگری `422 MONTHLY_QUOTA_EXHAUSTED` دریافت می‌کند.
  - `used_count == monthly_limit` است، مجموع افزایش `confirmed_count` در `daily_kitchen_summaries` برابر `۱` است، و در `reservation_audit_logs` دقیقاً یک رکورد `RESERVATION_CONFIRMED` (با باقی‌مانده `0`) و یک رکورد `RESERVATION_REJECTED` (با باقی‌مانده `0`) ثبت شده است.

### سناریو ۸: تکرارپذیری درخواست (Idempotency) بدون آلوده کردن آمار پخت یا Audit Log
- **فرض:** درخواست رزرو با `Idempotency-Key = "req-123"` قبلاً با موفقیت ثبت شده است.
- **هنگامی که:** همان درخواست با همان کلید مجدداً ارسال می‌شود.
- **آنگاه:**
  - همان پاسخ قبلی برگردانده می‌شود.
  - سهمیه دانشجو، `daily_kitchen_summaries.confirmed_count` و تعداد رکوردهای `RESERVATION_CONFIRMED` در `reservation_audit_logs` هیچ‌کدام دوباره افزایش نمی‌یابند.

### سناریو ۹: رد رزرو برای وعده بسته یا دانشجوی غیرواجد شرایط با ثبت ممیزی
- **فرض:** وعده در وضعیت `CLOSED` است یا دانشجو `INACTIVE` است.
- **هنگامی که:** درخواست ثبت رزرو ارسال می‌شود.
- **آنگاه:**
  - پاسخ متناسب (`422 OFFERING_CLOSED` یا `403 STUDENT_INELIGIBLE`) برگردانده می‌شود، `daily_kitchen_summaries` تغییر نمی‌کند و رویداد `RESERVATION_REJECTED` با `reason_code` دقیق در `reservation_audit_logs` ثبت می‌شود.

### سناریو ۱۰: تطابق حسابرسی سرتاسری (End-to-End Reconciliation)
- **فرض:** برای یک وعده `OPEN`، مقدار اولیه `confirmed_count = 0` و `cancelled_count = 0` است.
- **هنگامی که:** $N$ ثبت موفق، $K$ لغو معتبر و $M$ درخواست ردشده اجرا می‌شوند.
- **آنگاه:**
  - در `daily_kitchen_summaries` دقیقاً `confirmed_count == N - K` و `cancelled_count == K` است.
  - تعداد رزروهای `CONFIRMED` در جدول `reservations` دقیقاً برابر `N - K` است.
  - جدول `reservation_audit_logs` دقیقاً شامل $N$ رکورد `RESERVATION_CONFIRMED`، $K$ رکورد `RESERVATION_CANCELLED` و $M$ رکورد `RESERVATION_REJECTED` است.

---

## ۷. سوالات باز برای ذی‌نفعان (Open Questions)

1. **سیاست مالی و پرداخت:** آیا ثبت رزرو مستلزم پرداخت یا کسر از کیف پول است، یا فرآیند مالی خارج از این ویژگی/به‌صورت یارانه کامل است؟
2. **رفتار پس از اتمام سهمیه:** آیا پس از پایان سهمیه یارانه‌ای ماه، دانشجو هیچ امکانی برای رزرو ندارد یا گزینه رزرو با تعرفه آزاد مد نظر است؟
3. **پنجره زمانی باز و بسته شدن رزرو و لغو (Cutoff):** مبنای تغییر وضعیت وعده از `OPEN` به `CLOSED` چیست (مثلاً چند ساعت قبل از سرو، ساعت مشخص روز قبل یا برنامه هفتگی)؟ آیا مهلت بستن «ثبت رزرو» و مهلت بستن «لغو رزرو» یکسان است یا متفاوت؟
4. **بازگشت سهمیه در لغو معتبر:** آیا در صورت لغو معتبر رزرو (پیش از بسته شدن وعده)، سهمیه ماهانه دانشجو به حساب او بازگردانده می‌شود؟
5. **واگذاری رزرو (ژتون) و عدم حضور (No-Show):** آیا امکان واگذاری غذا پس از بسته شدن وعده یا اعمال سیاست/یادآور برای عدم حضور در فازهای بعدی مد نظر است؟
6. **قواعد دقیق سهمیه ماهانه:** مبنای ماه (شمسی/میلادی/۳۰ روزه)، تأیید محاسبه بر اساس تاریخ وعده، یکسان یا متفاوت بودن سقف سهمیه دانشجویان، و مشترک یا مجزا بودن سهمیه برای صبحانه/ناهار/شام.
7. **سقف ظرفیت سلف/غذا:** آیا برای هر غذا سقف ظرفیت ثابت وجود دارد یا پیمانکار دقیقاً بر مبنای `confirmed_count` نهایی پخت انجام می‌دهد؟
8. **نگهداری و دسترسی گزارش ممیزی:** مدت نگهداری رکوردهای `reservation_audit_logs` چقدر باید باشد و آیا نیاز به خروجی رسمی (مانند Excel/PDF) و ثبت لغوهای ناموفق (`CANCELLATION_REJECTED`) نیز در این جدول وجود دارد؟
