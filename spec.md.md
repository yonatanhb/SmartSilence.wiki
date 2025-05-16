<div dir="rtl">
  <h1>📄 אפיון מערכת – SmartSilence</h1>
  <hr/>

  <h2>🛡️ מטרת האפליקציה</h2>
  <p>פיתוח אפליקציה לאנדרואיד בשם <strong>SmartSilence</strong>, שמטרתה להעביר את הטלפון <strong>למצב שקט</strong> (או חזרה למצב רגיל) <strong>באופן אוטומטי</strong>, לפי חוקים שנקבעו מראש:</p>
  <ul>
    <li>לפי <strong>שעה</strong> (לדוגמה: כל יום בין 8:00 ל-15:00).</li>
    <li>לפי <strong>מיקום גיאוגרפי</strong> (כניסה לרדיוס מוגדר, למשל בית ספר).</li>
  </ul>
  <p>האפליקציה תפעל ברקע באופן חסכוני במשאבים, ללא צורך בהתערבות יומיומית מהמשתמש.</p>
  <hr/>

  <h2>📱 מסכים באפליקציה</h2>
  <table border="1" cellpadding="6" cellspacing="0">
    <thead>
      <tr>
        <th>מסך</th>
        <th>תיאור</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>SplashActivity</strong></td>
        <td>מסך פתיחה עם לוגו, מעבר אוטומטי ל-HomeActivity לאחר מספר שניות.</td>
      </tr>
      <tr>
        <td><strong>HomeActivity</strong></td>
        <td>הצגת מצב הצלצול הנוכחי (שקט/רגיל) + הצגת <strong>הכלל הבא לפי זמן</strong> שיפעל (כולל ימים מוצגים באמצעות WeekDaysView).</td>
      </tr>
      <tr>
        <td><strong>SettingsActivity</strong></td>
        <td>אפשרות הפעלה/כיבוי של חוקים אוטומטיים, ואפשרות הפעלה/כיבוי של קבלת Push Notifications.</td>
      </tr>
      <tr>
        <td><strong>RulesActivity</strong></td>
        <td>ניהול חוקים: צפייה, הוספה, עריכה ומחיקה של כללים קיימים (חוקי זמן וחוקי מיקום).</td>
      </tr>
      <tr>
        <td><strong>AddEditRuleActivity</strong></td>
        <td>
          יצירת חוק חדש או עריכת חוק קיים:
          <ul>
            <li>בחירת סוג כלל (זמן/מיקום)</li>
            <li>הגדרת שעות וימי שבוע באמצעות <strong>WeekDaysView</strong> (selectable)</li>
            <li>הגדרת פרטי מיקום (שם, latitude, longitude, radius)</li>
          </ul>
        </td>
      </tr>
    </tbody>
  </table>
  <hr/>

  <h2>⚙️ מבנה לוגי של חוקים</h2>
  <ul>
    <li><strong>חוק לפי זמן</strong>
      <ul>
        <li>מופעל אוטומטית לפי שעות וימי שבוע (bitmask).</li>
        <li>מוצג ב-HomeActivity כחוק הבא המיועד לביצוע.</li>
      </ul>
    </li>
    <li><strong>חוק לפי מיקום</strong>
      <ul>
        <li>מופעל בכניסה לאזור מוגדר (GPS, FusedLocationProviderClient).</li>
        <li>פועל ברקע בלבד (לא מוצג במסך הראשי).</li>
      </ul>
    </li>
  </ul>
  <hr/>

  <h2>🛠️ רכיבי מערכת עיקריים</h2>
  <table border="1" cellpadding="6" cellspacing="0">
    <thead>
      <tr>
        <th>רכיב</th>
        <th>תיאור</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>TimeSchedulerService</strong></td>
        <td>שירות רקע שבודק את הזמן ומפעיל חוקים מבוססי זמן.</td>
      </tr>
      <tr>
        <td><strong>LocationMonitorService</strong></td>
        <td>שירות רקע שמנטר מיקום ומפעיל חוקים מבוססי מיקום.</td>
      </tr>
      <tr>
        <td><strong>NotificationHelper</strong></td>
        <td>מחלקה לשליחת התראות כאשר מצב הצלצול משתנה.</td>
      </tr>
      <tr>
        <td><strong>RuleDatabaseHelper</strong></td>
        <td>SQLite OpenHelper (v2) שמנהל טבלת <code>rules</code> עם עמודה <code>daysMask</code> במקום <code>daysOfWeek</code>.</td>
      </tr>
      <tr>
        <td><strong>RuleModel</strong></td>
        <td>מודל נתונים עם שדות: id, type, active, locationName, latitude, longitude, radius, timeStart, timeEnd, <strong>daysMask</strong>.</td>
      </tr>
      <tr>
        <td><strong>TimeUtils</strong></td>
        <td>עזרי תאריך/זמן, כולל המרות בין <code>daysMask</code> ל־<code>boolean[]</code> ול־מחרוזת עברית/אנגלית.</td>
      </tr>
      <tr>
        <td><strong>WeekDaysView</strong></td>
        <td>Custom Compound View להצגת ובחירת ימי שבוע (bitmask) – במצב read-only או selectable.</td>
      </tr>
      <tr>
        <td><strong>Constants.java</strong></td>
        <td>קבועים של האפליקציה (מפתחות, פורמטים, מזהים).</td>
      </tr>
      <tr>
        <td><strong>LocationUtils, …</strong></td>
        <td>פונקציות עזר נוספות (לדוגמה חישוב מרחק, בדיקת הרשאות).</td>
      </tr>
    </tbody>
  </table>
  <hr/>

  <h2>📂 מבנה תיקיות בפרויקט</h2>
  <pre><code>
/src
│
├── /activities
│   ├── SplashActivity.java
│   ├── HomeActivity.java
│   ├── SettingsActivity.java
│   ├── RulesActivity.java
│   └── AddEditRuleActivity.java
│
├── /services
│   ├── TimeSchedulerService.java
│   └── LocationMonitorService.java
│
├── /database
│   ├── RuleDatabaseHelper.java          ← גרסה 2 עם daysMask INTEGER
│   └── RuleModel.java                   ← כולל int daysMask במקום String daysOfWeek
│
├── /utils
│   ├── TimeUtils.java                   ← המרות mask ↔ מחרוזות/boolean[]
│   ├── LocationUtils.java
│   └── NotificationHelper.java
│
├── /views
│   └── WeekDaysView.java                ← רכיב להצגת/בחירת ימים בשבוע
│
└── /constants
    └── Constants.java
  </code></pre>
  <hr/>

  <h2>🗂️ בסיס נתונים (Rule Model)</h2>
  <table border="1" cellpadding="6" cellspacing="0">
    <thead>
      <tr>
        <th>שדה</th>
        <th>סוג</th>
        <th>תיאור</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>id</strong></td>
        <td>INTEGER PRIMARY KEY</td>
        <td>מזהה חוק ייחודי.</td>
      </tr>
      <tr>
        <td><strong>type</strong></td>
        <td>TEXT NOT NULL</td>
        <td>"time" או "location".</td>
      </tr>
      <tr>
        <td><strong>active</strong></td>
        <td>INTEGER NOT NULL (0/1)</td>
        <td>האם החוק פעיל כרגע.</td>
      </tr>
      <tr>
        <td><strong>locationName</strong></td>
        <td>TEXT NULLABLE</td>
        <td>שם מיקום לחוק מיקום.</td>
      </tr>
      <tr>
        <td><strong>latitude</strong></td>
        <td>REAL NULLABLE</td>
        <td>קו רוחב לאזור.</td>
      </tr>
      <tr>
        <td><strong>longitude</strong></td>
        <td>REAL NULLABLE</td>
        <td>קו אורך לאזור.</td>
      </tr>
      <tr>
        <td><strong>radius</strong></td>
        <td>INTEGER NULLABLE</td>
        <td>רדיוס במטרים להפעלת חוק מיקום.</td>
      </tr>
      <tr>
        <td><strong>timeStart</strong></td>
        <td>TEXT NULLABLE (“HH:mm”)</td>
        <td>שעת התחלה לחוק זמן.</td>
      </tr>
      <tr>
        <td><strong>timeEnd</strong></td>
        <td>TEXT NULLABLE (“HH:mm”)</td>
        <td>שעת סיום לחוק זמן.</td>
      </tr>
      <tr>
        <td><strong>daysMask</strong></td>
        <td>INTEGER NOT NULL</td>
        <td>ביטמסק 7-ביטים: אינדקס 0=ראשון … 6=שבת. מייצג ימים פעילים.</td>
      </tr>
    </tbody>
  </table>
  <hr/>

  <h2>📜 דרישות טכניות</h2>
  <ul>
    <li>פיתוח ב-<strong>Java</strong> בלבד.</li>
    <li>Android R11 (API 30) – יעד: Pixel 3.</li>
    <li>שירותים כ-Foreground Service לפי הצורך.</li>
    <li>שימוש ב-FusedLocationProviderClient למעקב מיקום חסכוני.</li>
    <li><code>SharedPreferences</code> לניהול הגדרות (הפעלת חוקים, Notifications).</li>
    <li>טיפול מלא בהרשאות: מיקום רקע, DND access.</li>
  </ul>
  <hr/>

  <h2>📈 זרימת עבודה</h2>
  <pre><code>
App start ➔ SplashActivity ➔ HomeActivity ➔ SettingsActivity ➔ RulesActivity ➔ AddEditRuleActivity
  </code></pre>
  <p><strong>ברקע:</strong></p>
  <ul>
    <li>TimeSchedulerService ➔ מפעיל חוקים לפי <code>timeStart</code>/<code>timeEnd</code> &amp; <code>daysMask</code>.</li>
    <li>LocationMonitorService ➔ מפעיל חוקים לפי מיקום.</li>
    <li>NotificationHelper ➔ שולח התראות על שינוי מצב הצלצול.</li>
  </ul>
  <hr/>

  <h2>🔥 דגשים חשובים</h2>
  <ul>
    <li><strong>חיסכון בסוללה</strong>: המנע משירותים מיותרים, עקוב אחרי lifecycle.</li>
    <li><strong>קוד מודולרי</strong>: הפרדה מלאה בין UI ל-Services/Utils/Views.</li>
    <li><strong>Reusability</strong>: השתמש ב-WeekDaysView במצבי read-only ו-selectable.</li>
    <li><strong>ניהול קבועים</strong>: Constants.java לריכוז כל המפתחות והפורמטים.</li>
    <li><strong>תיעוד</strong>: כתוב JavaDoc ו-comments היכן שצריך.</li>
  </ul>
</div>
