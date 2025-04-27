<div dir="rtl">

# 📄 אפיון מערכת - SmartSilence

---

## 🛡️ מטרת האפליקציה

פיתוח אפליקציה לאנדרואיד בשם **SmartSilence**, שמטרתה להעביר את הטלפון **למצב שקט** (או חזרה למצב רגיל) **באופן אוטומטי**, לפי חוקים שנקבעים מראש:
- לפי **שעה** (לדוגמה: כל יום בין 8:00 ל-15:00).
- לפי **מיקום גיאוגרפי** (כניסה לרדיוס מוגדר, למשל בית ספר).

האפליקציה תפעל ברקע באופן חסכוני במשאבים, ללא צורך בהתערבות יומיומית מהמשתמש.

---

## 📱 מסכים באפליקציה

| מסך | תיאור |
|:---|:---|
| **SplashActivity** | מסך פתיחה עם לוגו, מעבר אוטומטי ל-HomeActivity לאחר מספר שניות. |
| **HomeActivity** | הצגת מצב הצלצול הנוכחי (שקט/רגיל) + הצגת **הכלל הבא לפי זמן** שיפעל (כללי מיקום לא יוצגו כאן). |
| **SettingsActivity** | אפשרות הפעלה/כיבוי של חוקים אוטומטיים, ואפשרות הפעלה/כיבוי של קבלת Push Notifications. |
| **RulesActivity** | ניהול חוקים: צפייה, הוספה, עריכה ומחיקה של כללים קיימים (חוקי זמן וחוקי מיקום). |
| **AddEditRuleActivity** | יצירת חוק חדש או עריכת חוק קיים (בחירת סוג: זמן/מיקום, הגדרת פרטים). |

---

## ⚙️ מבנה לוגי של חוקים

- **חוק לפי זמן**:
  - מופעל אוטומטית לפי שעה ויום בשבוע.
  - יוצג במסך הראשי כחוק הבא המיועד לביצוע.

- **חוק לפי מיקום**:
  - מופעל כאשר המשתמש נכנס לאזור מסוים לפי GPS.
  - פועל ברקע בלבד (לא מוצג כחוק הבא במסך הראשי).

---

## 🛠️ רכיבי מערכת עיקריים

| רכיב | תיאור |
|:---|:---|
| **TimeSchedulerService** | שירות רקע שבודק את הזמן ומפעיל כללים מבוססי שעה. |
| **LocationMonitorService** | שירות רקע שמנטר מיקום ומפעיל כללים מבוססי מיקום. |
| **NotificationHelper** | מחלקה לשליחת התראות כאשר מצב הצלצול משתנה. |
| **RuleDatabaseHelper** | ניהול שמירת ושליפת חוקים מבסיס נתונים (SQLite). |
| **Constants.java** | קובץ לכל הקבועים של האפליקציה (מפתחות, מזהים, פורמטים). |
| **Utils (TimeUtils, LocationUtils)** | פונקציות עזר לעבודה עם תאריכים, שעות, ומיקומים. |

---
## 📂 מבנה תיקיות בפרויקט

```
/src
│
├── /activities
│   │
│   ├── SplashActivity.java
│   ├── HomeActivity.java
│   ├── SettingsActivity.java
│   ├── RulesActivity.java
│   └── AddEditRuleActivity.java
│
├── /services
│   │
│   ├── TimeSchedulerService.java
│   └── LocationMonitorService.java
│
├── /database
│   │
│   ├── RuleDatabaseHelper.java
│   └── RuleModel.java
│
├── /utils
│   │
│   ├── NotificationHelper.java
│   ├── TimeUtils.java
│   └── LocationUtils.java
│
└── /constants
    │
    └── Constants.java
```
---

## 🗂️ בסיס נתונים (Rule Model)

| שדה | סוג | תיאור |
|:---|:---|:---|
| id | int (Primary Key) | מזהה חוק ייחודי. |
| type | String | "time" או "location". |
| active | boolean | האם החוק פעיל כרגע. |
| locationName | String (nullable) | שם מיקום לחוק מיקום. |
| latitude | double (nullable) | קו רוחב של מיקום. |
| longitude | double (nullable) | קו אורך של מיקום. |
| radius | int (nullable) | רדיוס במטרים להפעלת חוק מיקום. |
| timeStart | String (nullable) | שעת התחלה של כלל זמן (HH:mm). |
| timeEnd | String (nullable) | שעת סיום של כלל זמן (HH:mm). |
| daysOfWeek | String (nullable) | ימים בשבוע שהחוק תקף בהם (למשל: "Mon,Wed,Fri"). |

---

## 📜 דרישות טכניות

- פיתוח ב-**Java** בלבד.
- עבודה מול **Android R11 (API 30)**.
- יעד ראשי: מכשיר **Pixel 3**.
- שימוש בשירותים כ-**Foreground Service** אם יש צורך.
- עבודה עם **FusedLocationProviderClient** לעבודה חסכונית עם מיקום.
- שימוש ב-`SharedPreferences` לניהול הגדרות משתמש (הפעלת חוקים, קבלת נוטיפיקציות).

---

## 📈 זרימת עבודה עיקרית
App start ➔ SplashActivity ➔ HomeActivity ➔ SettingsActivity ➔ RulesActivity ➔ Add/Edit Rule

ברקע:
- TimeSchedulerService ➔ מפעיל חוקים לפי זמן.
- LocationMonitorService ➔ מפעיל חוקים לפי מיקום.
- NotificationHelper ➔ שולח התראות על שינויי מצב.


---

## 🔥 דגשים חשובים

- לא להפעיל שירותים מיותרים — חיסכון בחיי סוללה חובה.
- טיפול בכל תסריטי הרשאות (במיוחד למיקום ברקע).
- הפרדה מלאה בין קוד אפליקציה (UI) לקוד לוגי (Services, Utils).
- כתיבת קוד קריא ומתועד.
- ניהול קבועים בצורה מרוכזת דרך `Constants.java`.

---

</div>


