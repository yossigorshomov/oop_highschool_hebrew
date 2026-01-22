<div dir="rtl" style="text-align:right">

# תרגיל: בנאים (Constructors) ותכונות במחלקה

## מטרה
לתרגל הגדרת תכונות ושיטות במחלקה, כתיבת בנאים ללא פרמטרים ועם פרמטרים, יצירת מופעים בעזרת בנאים, ושימוש בבנאי מעתיק (Copy Constructor).

---

## חלק א': הגדרת מחלקה בסיסית

צרו מחלקה בשם <code class="language-csharp" dir="ltr">Student</code> עם:
<ul style="list-style-position: inside; padding-right:0;">
<li>תכונות: <code class="language-csharp" dir="ltr">Name</code> (מחרוזת), <code class="language-csharp" dir="ltr">Grade</code> (מספר שלם), <code class="language-csharp" dir="ltr">Id</code> (מחרוזת).</li>
<li>שיטה בשם <code class="language-csharp" dir="ltr">Describe()</code> שמחזירה מחרוזת עם פרטי התלמיד.</li>
</ul>

דוגמת פלט רצוי (רק דוגמה):
<div dir="ltr" style="text-align:left">

```csharp
"Student: Noa, Grade: 10, Id: 12345"
```

</div>

---

## חלק ב': בנאי ללא פרמטרים

הוסיפו למחלקה <code class="language-csharp" dir="ltr">Student</code> בנאי ללא פרמטרים:
<ul style="list-style-position: inside; padding-right:0;">
<li>קובע ערכי ברירת־מחדל, למשל: <code class="language-csharp" dir="ltr">Name = "Unknown"</code>, <code class="language-csharp" dir="ltr">Grade = 0</code>, <code class="language-csharp" dir="ltr">Id = ""</code>.</li>
</ul>

כתבו קוד שיוצר מופע חדש בעזרת הבנאי ללא פרמטרים ומדפיס את <code class="language-csharp" dir="ltr">Describe()</code>.

---

## חלק ג': בנאי עם פרמטרים

הוסיפו בנאי נוסף עם פרמטרים:
<ul style="list-style-position: inside; padding-right:0;">
<li><code class="language-csharp" dir="ltr">Student(string name, int grade, string id)</code></li>
<li>הבנאי צריך לאתחל את התכונות בעזרת הפרמטרים.</li>
</ul>

כתבו קוד שיוצר שני מופעים שונים בעזרת הבנאי עם פרמטרים ומדפיס את <code class="language-csharp" dir="ltr">Describe()</code> לכל אחד.

---

## חלק ד': יצירת מופעים (Instantiation)

כתבו קטע קוד קצר שמדגים יצירת אובייקטים בשתי הדרכים:
<ul style="list-style-position: inside; padding-right:0;">
<li>יצירה עם בנאי ללא פרמטרים</li>
<li>יצירה עם בנאי עם פרמטרים</li>
</ul>

ודאו שבכל מקרה אתם משתמשים ב־<code class="language-csharp" dir="ltr">new</code> כדי ליצור מופע.

---

## חלק ה': בנאי מעתיק (Copy Constructor)

הוסיפו למחלקה <code class="language-csharp" dir="ltr">Student</code> בנאי מעתיק:
<ul style="list-style-position: inside; padding-right:0;">
<li><code class="language-csharp" dir="ltr">Student(Student other)</code></li>
<li>הבנאי צריך להעתיק את ערכי התכונות מהמופע <code class="language-csharp" dir="ltr">other</code>.</li>
</ul>

כתבו קוד שמדגים:
<ul style="list-style-position: inside; padding-right:0;">
<li>יצירת מופע מקור בעזרת הבנאי עם פרמטרים.</li>
<li>יצירת מופע חדש בעזרת הבנאי המעתיק.</li>
<li>שינוי תכונה אחת במופע החדש בלבד.</li>
<li>הדפסה של <code class="language-csharp" dir="ltr">Describe()</code> לשני המופעים כדי להראות שהמקור לא השתנה.</li>
</ul>

---

## אתגר הרחבה

הוסיפו למחלקה <code class="language-csharp" dir="ltr">Student</code> שיטה:
<ul style="list-style-position: inside; padding-right:0;">
<li><code class="language-csharp" dir="ltr">Promote()</code> שמעלה את <code class="language-csharp" dir="ltr">Grade</code> ב־1.</li>
</ul>

הדגימו שימוש בשיטה על מופע שנוצר בעזרת אחד הבנאים.

</div>
