<div dir="rtl" style="text-align:right">

# תרגיל: פונקציות, פרמטרים וזרימה

## מטרה
לתרגל כתיבת פונקציות, העברת פרמטרים, הבחנה בין פרמטרי פונקציה למשתנים מקומיים, ושרשור של קריאות לפונקציות כדי להשלים זרימה מורכבת.

## תרחיש
אתם בונים **מתכנן אירוע בית-ספרי**. המתכנן צריך:
<ul style="list-style-position: inside; padding-right:0;">
<li>לאסוף נתונים,</li>
<li>לחשב עלויות עם הנחות,</li>
<li>ולהדפיס סיכום סופי.</li>
</ul>

תכתבו כמה פונקציות קטנות ו**תקראו להן לפי סדר** כדי להשלים את הזרימה המלאה.

---

## חלק א': כתיבת פונקציות פשוטות

<ol style="list-style-position: inside; padding-right:0;">
<li><strong>כתבו פונקציה</strong> <code class="language-csharp" dir="ltr">GreetStudent(name)</code> שמחזירה את המחרוזת:
<ul style="list-style-position: inside; padding-right:0;">
<li><code class="language-csharp" dir="ltr">"Hello, &lt;name&gt;!"</code></li>
</ul>
</li>
<li><strong>כתבו פונקציה</strong> <code class="language-csharp" dir="ltr">CalculateTicketCost(studentCount, pricePerTicket)</code> שמחזירה את העלות הכוללת.</li>
<li><strong>כתבו פונקציה</strong> <code class="language-csharp" dir="ltr">ApplyDiscount(totalCost, discountRate)</code> שמחזירה את העלות לאחר הנחה.
<ul style="list-style-position: inside; padding-right:0;">
<li><code class="language-csharp" dir="ltr">discountRate</code> הוא מספר עשרוני (למשל 0.15 עבור 15%).</li>
</ul>
</li>
</ol>

---

## חלק ב': פרמטרים מול משתנים מקומיים

צרו פונקציה <code class="language-csharp" dir="ltr">CalculateSnackCost(studentCount, snackPrice)</code> ש:
<ul style="list-style-position: inside; padding-right:0;">
<li>משתמשת ב<strong>משתנה מקומי</strong> בשם <code class="language-csharp" dir="ltr">totalSnackCost</code> בתוך הפונקציה,</li>
<li>מחזירה את עלות החטיפים.</li>
</ul>

לאחר מכן ענו:
<ul style="list-style-position: inside; padding-right:0;">
<li><strong>אילו שמות הם פרמטרים?</strong></li>
<li><strong>אילו שמות הם משתנים מקומיים?</strong></li>
</ul>

---

## חלק ג': בניית הזרימה המלאה

כתבו פונקציה <code class="language-csharp" dir="ltr">CreateEventSummary(name, studentCount, ticketPrice, snackPrice, discountRate)</code> ש:
<ol style="list-style-position: inside; padding-right:0;">
<li>קוראת ל־<code class="language-csharp" dir="ltr">GreetStudent(name)</code></li>
<li>קוראת ל־<code class="language-csharp" dir="ltr">CalculateTicketCost(...)</code></li>
<li>קוראת ל־<code class="language-csharp" dir="ltr">CalculateSnackCost(...)</code></li>
<li>מחברת עלות כרטיסים + עלות חטיפים כדי לקבל סכום ביניים</li>
<li>קוראת ל־<code class="language-csharp" dir="ltr">ApplyDiscount(...)</code> על סכום הביניים</li>
<li>מחזירה <strong>סיכום מרובה שורות</strong> בדומה ל:</li>
</ol>

<div dir="ltr" style="text-align:left">

```csharp
var summary = @"Hello, Amina!
Tickets: 20 students x $5 = $100
Snacks: 20 students x $2 = $40
Subtotal: $140
Discount: 10%
Final Total: $126";
```

</div>

---

## חלק ד': בדיקות

השתמשו בערכים האלה:
<ul style="list-style-position: inside; padding-right:0;">
<li><code class="language-csharp" dir="ltr">name = "Amina"</code></li>
<li><code class="language-csharp" dir="ltr">studentCount = 20</code></li>
<li><code class="language-csharp" dir="ltr">ticketPrice = 5</code></li>
<li><code class="language-csharp" dir="ltr">snackPrice = 2</code></li>
<li><code class="language-csharp" dir="ltr">discountRate = 0.10</code></li>
</ul>

התוכנית צריכה להדפיס את הסיכום עם המספרים הנכונים.

---

## אתגר הרחבה
הוסיפו פונקציה נוספת <code class="language-csharp" dir="ltr">CalculateTransportCost(studentCount, costPerBus, busCapacity)</code> ש:
<ul style="list-style-position: inside; padding-right:0;">
<li>משתמשת ב־<code class="language-csharp" dir="ltr">busCapacity</code> כדי לחשב כמה אוטובוסים נדרשים (עיגול כלפי מעלה),</li>
<li>מחזירה את עלות ההסעה הכוללת.</li>
</ul>

עדכנו את <code class="language-csharp" dir="ltr">CreateEventSummary(...)</code> כך שתכלול גם עלות הסעה בסכום הביניים.

</div>
