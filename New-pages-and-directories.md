# 📁 מבנה קבצים ועדכונים – SmartSilence

להלן רשימת הקבצים והתיקיות שנוספו או שונו במסגרת הוספת התמיכה ב"חוקי זמן" ומעבר אוטומטי למצב שקט:

---

## ✅ קבצים חדשים

### 🔧 שירותים (`services`)

```plaintext
app/java/com/yet/smartsilence/services/TimeSchedulerService.java
```

* שירות רקע שבודק כל דקה אם יש חוק זמן פעיל ומעדכן את מצב הצלצול בהתאם.

---

### 🔧 פונקציות עזר (`utils`)

```plaintext
app/java/com/yet/smartsilence/utils/TimeUtils.java
```

* מכיל:

  * `findNextTimeRule()`
  * `isRuleActiveNow()`
  * `getDayName()`
* משמש לחישוב חוק הזמן הבא והתאמה לשעה נוכחית.

---

### 🧩 מודלים (`models`)

```plaintext
app/java/com/yet/smartsilence/database/models/RuleModel.java
```

* מייצג חוק מהמסד (`time` או `location`) כולל מזהה, שעות, מיקום, ימים וכו'.

---

## 📝 קבצים ששונו

### 🏠 `HomeActivity.java`

* תוספות שבוצעו:

  * הצגת מצב הצלצול הנוכחי בטקסט.
  * הצגת החוק הבא שצפוי להתבצע.
  * הפעלת שירות רקע `TimeSchedulerService`.
  * בדיקה אם קיימת הרשאה ל־Do Not Disturb (`NotificationPolicyAccess`).
  * פתיחת דיאלוג שמפנה להגדרות במידת הצורך.
  * הוספת `BroadcastReceiver` שמתעדכן בזמן אמת כאשר משתנה מצב הצלצול.

---

### 🛠 `RuleDatabaseHelper.java`

* פונקציות חדשות:

  * `insertTestTimeRule()` – הוספת חוק זמן לבדיקה (למשל 2 דקות קדימה).
  * `deleteAllRules()` – מחיקת כל החוקים מהמסד.
  * `printAllRules()` – הדפסת כל החוקים ללוג.

---

### 📜 `AndroidManifest.xml`

* נוספה הרשאה:

```xml
<uses-permission android:name="android.permission.ACCESS_NOTIFICATION_POLICY" />
```

* נוסף שירות:

```xml
<service
    android:name=".services.TimeSchedulerService"
    android:exported="false" />
```

---

## 🖼️ קבצי תצוגה (UI)

### 🧾 `activity_home.xml`

* ודא כי הקובץ כולל:

  * `TextView` למצב הצלצול (`ringerStatusTextView`)
  * `TextView` להצגת החוק הבא (`nextRuleTextView`)

---

## 🛠️ תלויות והרשאות

* השירות לא יעבוד אם לא אושרה גישת Do Not Disturb – יש לפתוח את ההרשאה ידנית דרך:

  ```java
  Intent intent = new Intent(Settings.ACTION_NOTIFICATION_POLICY_ACCESS_SETTINGS);
  startActivity(intent);
  ```

---

## 🔁 סטטוס בזמן אמת

האפליקציה מאזינה בזמן אמת לשינויים במצב הצלצול:

```java
IntentFilter filter = new IntentFilter(AudioManager.RINGER_MODE_CHANGED_ACTION);
registerReceiver(ringerModeReceiver, filter);
```

* נרשמת ב־`onResume`, מוסרת ב־`onPause`.

---

לכל שאלה נוספת, ניתן לעיין במחלקות `TimeSchedulerService`, `TimeUtils`, ו־`HomeActivity`.

---

