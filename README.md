# 123Jalali Date Dim for PowerBI

نسخه: `v1.0.0`  
نویسنده: **Mohammad Ghaheri**  
مجوز: MIT

این پروژه یک Date Dimension شمسی آماده برای Power BI است. هدف آن این است که کاربران فارسی‌زبان بتوانند بدون ساخت دستی تقویم شمسی، مدل‌های تحلیلی خود را با سال، فصل، ماه، هفته، روز هفته، تعطیلی‌ها و مناسبت‌های ایران تحلیل کنند.

بازه تقویم: از `1320/01/01` تا `1450/12/29`، شامل `47,847` ردیف تاریخ.

## ساختار پکیج

```text
/excel
  Dim_jDate_Light_v1.0.0.xlsx
  Dim_jDate_Full_v1.0.0.xlsx
/csv
  Dim_jDate_Light.csv
  Dim_jDate_Full.csv
  Dim_Event.csv
  Bridge_DateEvent.csv
  Field_Dictionary.csv
/docs
  README.md
  CHANGELOG.md
/metadata
  metadata.json
/license
  LICENSE
```

## تفاوت نسخه Light و Full

نسخه Light برای مدل‌های سریع و سبک مناسب است. این نسخه مناسبت‌ها را شامل نمی‌شود و `IsHoliday` فقط بر اساس جمعه/Weekend محاسبه شده است.

نسخه Full شامل مناسبت‌ها، تعطیلات رسمی، جدول `Dim_Event`، جدول `Bridge_DateEvent` و ستون‌های خلاصه مناسبتی در جدول تاریخ است.

## ستون Date و Mark as Date Table

ستون `Date` یک تاریخ واقعی میلادی است. در Power BI برای **Mark as Date Table** از همین ستون استفاده کنید:

```text
Table tools > Mark as Date Table > Date
```

## کلیدهای مهم

| ستون | توضیح |
|---|---|
| `JalaliDateKey` | کلید تاریخ شمسی به فرمت `yyyymmdd` |
| `GregorianDateKey` | کلید تاریخ میلادی به فرمت `yyyymmdd` |
| `Date` | تاریخ واقعی میلادی برای Mark as Date Table |
| `JalaliYearMonthKey` | کلید سال-ماه شمسی به فرمت `yyyymm` |
| `JalaliYearQuarterKey` | کلید سال-فصل شمسی |

## Sort by Column در Power BI

| ستون نمایشی | Sort by Column |
|---|---|
| `JalaliMonthName` | `JalaliMonthNumber` |
| `DayOfWeekName` | `DayOfWeekNumber` |
| `SeasonName` | `SeasonNumber` |
| `HalfYearName` | `HalfYearNumber` |
| `JalaliYearMonthName` | `JalaliYearMonthKey` |
| `JalaliYearQuarterName` | `JalaliYearQuarterKey` |

در این نسخه ستون‌های تکراری مثل `JalaliMonthSort` یا `SeasonSort` اضافه نشده‌اند، چون همان نقش را ستون‌های عددی موجود انجام می‌دهند.

## رابطه با Fact Table

```text
Fact[Date] -> Dim_jDate_Full[Date]
Fact[JalaliDateKey] -> Dim_jDate_Full[JalaliDateKey]
Fact[GregorianDateKey] -> Dim_jDate_Full[GregorianDateKey]
```

## مدل مناسبت‌ها

```text
Dim_jDate_Full[JalaliDateKey] 1 --- * Bridge_DateEvent[JalaliDateKey]
Dim_Event[EventID]            1 --- * Bridge_DateEvent[EventID]
```

کاربر ساده می‌تواند فقط از `HasOccasion`, `HasOfficialHoliday`, `OccasionNames`, `HolidayNames`, `OccasionCategories` در جدول Full استفاده کند.

## هشدار مهم درباره تقویم قمری

تاریخ‌ها و تعطیلات وابسته به تقویم قمری ممکن است به تقویم رسمی سالانه کشور و رؤیت هلال وابسته باشند. بنابراین این فایل نباید بدون کنترل انسانی برای کاربردهای رسمی مانند حقوق و دستمزد، حضور و غیاب، امور مالی، قراردادها یا گزارش‌های قانونی استفاده شود.

## نکته CSV و صفر اول

کلیدهای مناسبت به‌صورت متنی و با Prefix ذخیره شده‌اند؛ مانند `S_0101`، `G_0101` و `H_0101`. هنگام Import در Power BI ستون‌های `EventID`, `EventKey`, `EventMMDD`, `SolarEventKey`, `GregorianEventKey`, `HijriEventKey` را Text نگه دارید.

## نمونه DAX

```DAX
Total Sales = SUM ( Sales[Amount] )
```

```DAX
Sales Current Jalali Year =
VAR CurrentJalaliYear = MAX ( Dim_jDate_Full[JalaliYear] )
RETURN
CALCULATE ( [Total Sales], Dim_jDate_Full[JalaliYear] = CurrentJalaliYear )
```

```DAX
Sales Current Jalali Month =
VAR CurrentYearMonth = MAX ( Dim_jDate_Full[JalaliYearMonthKey] )
RETURN
CALCULATE ( [Total Sales], Dim_jDate_Full[JalaliYearMonthKey] = CurrentYearMonth )
```

```DAX
Working Days =
CALCULATE ( COUNTROWS ( Dim_jDate_Full ), Dim_jDate_Full[IsHoliday] = FALSE () )
```

```DAX
Holiday Days =
CALCULATE ( COUNTROWS ( Dim_jDate_Full ), Dim_jDate_Full[IsHoliday] = TRUE () )
```

## محدودیت‌ها

- تعطیلات قمری برای استفاده رسمی نیازمند کنترل تقویم رسمی سالانه است.
- نسخه Light شامل مناسبت‌ها نیست.
- این پروژه جایگزین تقویم رسمی کشور برای کاربردهای حقوقی و قانونی نیست.
