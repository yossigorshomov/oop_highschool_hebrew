<div dir="rtl" style="text-align:right">

## תכנות מונחה עצמים (OOP)

<ul style="list-style-position: inside; padding-right:0;">
<li>OOP מחלקת מערכת גדולה לעצמים (Objects) קטנים ועצמאיים, כל אחד אחראי למשימה מוגדרת.</li>
<li>במקום שרשרת פקודות אחת ארוכה, אוספים עצמים שמתקשרים ופועלים יחד.</li>
<li>החלוקה לקבצי מימוש/ממשק ולפונקציות חשובה, אך OOP מקדמת זאת צעד קדימה עם עצמים.</li>
<li>יתרונות: תחזוקה קלה, שינוי ממוקד ללא פגיעה בחלקים אחרים, ועבודה מקבילית של מפתחים.</li>
<li>הגישה טבעית לחשיבה על מערכות: ישויות עם אחריות ברורה שמדברות זו עם זו.</li>
</ul>

### מהו עצם?
<ul style="list-style-position: inside; padding-right:0;">
<li>עצם (Object) הוא יחידת תוכנה סגורה עם תכונות (Attributes/State) ושיטות (Methods/Behavior); התכונות והשיטות יחד הם האיברים (Members) שלו.</li>
<li>תוכנית בנויה כאוסף עצמים שפועלים ומתקשרים כדי להשלים משימה משותפת.</li>
<li>דוגמאות מהעולם: טלפון סלולרי עם תכונות (Memory, Battery) ושיטות (בדיקת סוללה, שינוי צלצול); שמש עם תכונות (Diameter, Mass) ושיטות (פליטת קרינה, תנועה); לווייתן עם תכונות (Length, Weight) ושיטות (שחייה, צלילה); חשבון בנק עם תכונות (Account Number, Balance) ושיטות (הפקדה, משיכה); אפילו עצמים דוממים כמו שולחן אפשר לנתח כך.</li>
<li>החשיבה בעצמים טבעית ואינטואיטיבית: אנחנו מזהים ישויות לפי תכונותיהן ופעולותיהן גם מחוץ לתכנות.</li>
<li>ב-OOP נבנה "עולם פנימי" של עצמים וירטואליים עם מצב והתנהגות, מקבילה לעצמים בעולם האמיתי.</li>
</ul>

### תכונות של עצם
<ul style="list-style-position: inside; padding-right:0;">
<li>תכונות (Attributes) מתארות את מצב העצם (State); כדי לתאר עצם צריך גם את ערכי התכונות, לא רק את שמותיהן.</li>
<li>שינוי במצב העצם = שינוי בערכי התכונות (למשל העלאת מהירות במכונית משנה את ערך "מהירות").</li>
</ul>

שירטוט UML קצר (תכונות עצם):
<div dir="ltr" style="text-align:center">

```mermaid
classDiagram
	class Car {
		string model
		string color
		string licenseNumber
		int speed
	}
```

</div>

### תכונות שהן עצמים
<ul style="list-style-position: inside; padding-right:0;">
<li>כשערך מורכב מדי לטיפוס בסיסי, מייצגים תכונה כאובייקט נוסף (Composition), למשל למכונית יש עצם "מערכת סטריאו".</li>
<li>גם העצם המוכלל (כמו סטריאו) יכול להכיל עצמים נוספים (רדיו, נגן תקליטורים) לפי רמת הפירוט.</li>
</ul>

דוגמת UML לקשר הרכבה:
<div dir="ltr" style="text-align:center">

```mermaid
classDiagram
	Car *-- Stereo
	Stereo *-- Radio
	Stereo *-- CdPlayer

	class Car {
		string model
		string color
		string licenseNumber
		int speed
	}

	class Stereo {
		bool isOn
		int volume
		int cdCount
		int ampCount
	}

	class Radio {
		float frequencyMHz
		string band
	}

	class CdPlayer {
		int currentDisc
		int currentTrack
	}
```

</div>

### שיטות של עצם
<ul style="list-style-position: inside; padding-right:0;">
<li>שיטה (Method) היא פעולה שהעצם יודע לבצע; היא מקושרת לעצם ומכירה את התכונות שלו.</li>
<li>דוגמאות למכונית: עצור, הדלק-אורות, כבה-אורות, קבע-מהירות(מהירות-מבוקשת).</li>
<li>שיטות יכולות לקבל פרמטרים (Parameters) כדי לשנות מצב, למשל קבע-מהירות שמקבלת מהירות מבוקשת.</li>
<li>שיטות יכולות להחזיר ערכים (Return Values), למשל בדיקת מצב דלק או מצב סוללה בטלפון.</li>
<li>שיטות דומות לפונקציות/פרוצדורות, אך תמיד שייכות לעצם מסוים.</li>
</ul>

דוגמת UML לשיטות על מכונית:
<div dir="ltr" style="text-align:center">

```mermaid
classDiagram
	class Car {
		string model
		string color
		string licenseNumber
		int speed
		stop()
		turnLightsOn()
		turnLightsOff()
		setSpeed(targetSpeed)
		getFuelLevel(): float
	}
```

</div>

### תקשורת בין עצמים
<ul style="list-style-position: inside; padding-right:0;">
<li>עצמים לבדם אינם מועילים די; תוכניות מורכבות דורשות עצמים שמתקשרים זה עם זה.</li>
<li>דוגמה: בסופרמרקט "קופה" מדברת עם "מוצר" כדי לחייב, ומעדכנת "מחסן" שמעדכן "מדף".</li>
<li>תקשורת מתבצעת דרך איברים: תכונות (Attributes/State) או שיטות (Methods/Services).</li>
</ul>

#### ערוץ ראשון: פנייה לתכונה של עצם
<ul style="list-style-position: inside; padding-right:0;">
<li>עצם יכול לקרוא ערך תכונה של עצם אחר או להציב בה ערך חדש.</li>
<li>דוגמה: אובייקט A בודק/מעדכן מצב של אובייקט B.</li>
</ul>

<div dir="ltr" style="text-align:center">

```mermaid
sequenceDiagram
	participant A as Object A
	participant B as Object B
	A->>B: read state (attribute)
	B-->>A: attribute value
	A->>B: set attribute = new value
```

</div>

#### ערוץ שני: פנייה לשיטה של עצם
<ul style="list-style-position: inside; padding-right:0;">
<li>קריאה לשיטה היא בקשה לעצם לבצע פעולה או לספק שירות.</li>
<li>הפעולה יכולה לשנות תכונות, לאחזר מידע, או לבצע חישוב.</li>
</ul>

<div dir="ltr" style="text-align:center">

```mermaid
sequenceDiagram
	participant Caller as Object A
	participant Callee as Object B
	Caller->>Callee: invoke doSomething(param)
	Callee-->>Caller: result/ack
```

</div>

### המחלקה והמופע
<ul style="list-style-position: inside; padding-right:0;">
<li>מחלקה (Class) היא תבנית כללית שמגדירה תכונות ושיטות עבור סוג של עצם (לדוגמה: מכונית, מוצר, קופה).</li>
<li>מופע (Instance) הוא עצם שנוצר מהמחלקה; יש לו את אותם איברים שהוגדרו בתבנית, אך עם ערכי תכונות ממשיים.</li>
<li>כל המופעים של מחלקה חולקים מבנה זהה, אך ערכי התכונות יכולים להיות שונים (מספר רישוי, צבע, מהירות ועוד).</li>
<li>המחלקה היא הגדרה מופשטת; המופע הוא עצם חי עם מצב בפועל.</li>
<li>דימוי: תבנית עוגיות (Class) לעומת עוגיות שנאפו ממנה (Instances).</li>
</ul>

דוגמת UML: מחלקה אחת, מופעים שונים (ללא חץ ירושה, רק הצגה של מופעים)
<div dir="ltr" style="text-align:center">

```mermaid
classDiagram
	class Car {
		string model
		string color
		string licenseNumber
		int speed
	}

	class CarA {
		<<instance>>
		model = "Fiat Uno"
		color = "Gray"
		licenseNumber = "72-014-32"
		speed = 90
	}

	class CarB {
		<<instance>>
		model = "Toyota"
		color = "Blue"
		licenseNumber = "12-345-67"
		speed = 110
	}
	note for CarA "Instance of Car"
	note for CarB "Instance of Car"
```

</div>

דוגמה להגדרת מחלקה ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
public class Car
{
	public string Model { get; set; }
	public string Color { get; set; }
	public string LicenseNumber { get; set; }
	public int Speed { get; set; }

	public void SetSpeed(int targetSpeed)
	{
		Speed = targetSpeed;
	}
}
```

</div>

דוגמה ליצירת מופע (Instance) ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
var car = new Car();
```

</div>

דוגמה לגישה לתכונות (Attributes) ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
car.Model = "Fiat Uno";
car.Color = "Gray";
car.Speed = 90;

var currentSpeed = car.Speed;
```

</div>

דוגמה להגדרת שיטה (Method) ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
public void Stop()
{
	Speed = 0;
}
```

</div>

דוגמה לקריאה לשיטה (Method Call) ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
car.SetSpeed(100);
car.Stop();
```

</div>

### שיטה-בונה (Constructor)
<ul style="list-style-position: inside; padding-right:0;">
<li>בכל מחלקה קיימת שיטה-בונה (Constructor) שמייצרת מופע חדש ומאתחלת את תכונותיו הראשוניות.</li>
<li>השיטה-בונה היא כמו כפתור שמפעיל "פס ייצור" של המחלקה: משתמש בתבנית כדי ליצור עצם נוסף עם ערכים התחלתיים.</li>
<li>ניתן להעביר פרמטרים לשיטה-בונה כדי להגדיר ערכים שונים למופעים (למשל צבע, מספר רישוי).</li>
</ul>

דוגמה לשיטה-בונה ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
public Car(string model, string color, string licenseNumber, int speed)
{
	Model = model;
	Color = color;
	LicenseNumber = licenseNumber;
	Speed = speed;
}
```

</div>

דוגמה לשיטה-בונה ברירת מחדל (Default Constructor) ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
public Car()
{
	Model = "Unknown";
	Color = "Unpainted";
	LicenseNumber = "";
	Speed = 0;
}
```

</div>

### שיטה-בונה מעתיקה (Copy Constructor)
<ul style="list-style-position: inside; padding-right:0;">
<li>שיטה-בונה מעתיקה יוצרת מופע חדש מתוך מופע קיים מאותו טיפוס, ומעתיקה את ערכי התכונות שלו.</li>
<li>שימושי כשצריך שכפול בטוח של עצם לפני שינוי, או כשמעבירים עצמים בין שכבות.</li>
</ul>

דוגמת UML לשיטה-בונה מעתיקה:
<div dir="ltr" style="text-align:center">

```mermaid
sequenceDiagram
	participant Original as Car original
	participant Copy as Car copy
	Original->>Copy: new Car(original)
	Copy-->>Original: copied attributes
```

</div>

דוגמה לשיטה-בונה מעתיקה ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
public class Car
{
	public string Model { get; set; }
	public string Color { get; set; }
	public int Speed { get; set; }

	public Car(string model, string color, int speed)
	{
		Model = model;
		Color = color;
		Speed = speed;
	}

	public Car(Car other)
	{
		Model = other.Model;
		Color = other.Color;
		Speed = other.Speed;
	}
}

var original = new Car("Fiat Uno", "Gray", 90);
var copy = new Car(original);
copy.Color = "Blue";
```

</div>

דוגמת UML: בונה שמאתחל תכונות
<div dir="ltr" style="text-align:center">

```mermaid
classDiagram
	class Car {
		string model
		string color
		string licenseNumber
		int speed
		Car(model, color, licenseNumber, speed)
	}
```

</div>

דוגמה למחלקה עם שדה שהוא עצם (Composition) ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
public class Stereo
{
	public int Volume { get; set; }
	public bool IsOn { get; set; }
}

public class Car
{
	public string Model { get; set; }
	public Stereo AudioSystem { get; set; }

	public Car()
	{
		AudioSystem = new Stereo();
	}
}
```

</div>

### ירושה (Inheritance)
<ul style="list-style-position: inside; padding-right:0;">
<li>ירושה מייצגת יחס סיווג בין מחלקות: תת-מחלקה (Subclass) היא "סוג של" מחלקת-על (Superclass).</li>
<li>תת-מחלקה יורשת אוטומטית תכונות ושיטות של מחלקת-העל, ומוסיפה או משנה התנהגויות לפי הצורך.</li>
<li>דוגמה: "מכונית" ו"משאית" כיורשים של "כלי רכב"; כולם חולקים מאפייני רכב בסיסיים.</li>
</ul>

דוגמה לירושה ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
public class Vehicle
{
	public int Speed { get; set; }

	public void Accelerate(int delta)
	{
		Speed += delta;
	}
}

public class Car : Vehicle
{
	public int Doors { get; set; }
}
```

</div>

דוגמה לבנאים בירושה ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
public class Vehicle
{
	public string Vin { get; }

	public Vehicle(string vin)
	{
		Vin = vin;
	}
}

public class Car : Vehicle
{
	public int Doors { get; }

	public Car(string vin, int doors) : base(vin)
	{
		Doors = doors;
	}
}
```

</div>

דוגמה לשימוש ב־base בקריאה למתודה מהמחלקה העליונה:
<div dir="ltr" style="text-align:left">

```csharp
public class Vehicle
{
	public virtual string Describe()
	{
		return "Vehicle";
	}
}

public class Car : Vehicle
{
	public override string Describe()
	{
		return base.Describe() + " (Car)";
	}
}
```

</div>

דוגמת UML לירושה בכלי רכב (עם חץ ירושה ברור):
<div dir="ltr" style="text-align:center">

```mermaid
classDiagram
	class Vehicle {
		string vin
		string color
		int speed
		start()
		accelerate(delta)
		brake()
	}

	class Car {
		int doors
		setCruiseSpeed(target)
	}

	class Truck {
		float maxLoadTons
		loadCargo(weight)
	}

	Vehicle <|-- Car
	Vehicle <|-- Truck
```

</div>

### פולימורפיזם (Polymorphism)
<ul style="list-style-position: inside; padding-right:0;">
<li>פולימורפיזם מאפשר להתייחס לעצמים שונים דרך טיפוס ההורה (Parent/Base) ולקרוא לאותה שיטה, כך שכל מחלקה מממשת את ההתנהגות שלה.</li>
<li>זה שימושי כי אפשר לעבוד עם אוסף כללי (למשל מערך של מחלקת־על) מבלי לדעת מראש את הסוג המדויק של כל עצם.</li>
</ul>

#### המרה כלפי מעלה (Upcasting)
<ul style="list-style-position: inside; padding-right:0;">
<li>Upcasting הוא המרה מתת־מחלקה למחלקת־על. זה בטוח ונעשה אוטומטית.</li>
<li>השימוש העיקרי: אחסון מופעים שונים במבנה אחיד של מחלקת־על.</li>
</ul>

דוגמה ל־Upcasting ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
Vehicle v = new Car { Name = "Car" }; // upcast אוטומטי
var action = v.Move();
```

</div>

#### המרה כלפי מטה (Downcasting)
<ul style="list-style-position: inside; padding-right:0;">
<li>Downcasting הוא המרה ממחלקת־על לתת־מחלקה. זה דורש בדיקה, כי לא כל מופע הוא באמת מהסוג המבוקש.</li>
<li>השימוש העיקרי: גישה לחברים שקיימים רק בתת־מחלקה.</li>
</ul>

דוגמה ל־Downcasting ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
Vehicle v = new Car { Name = "Car" };

if (v is Car car)
{
	car.SetSpeed(100);
}
```

</div>

דוגמה מפורטת לפולימורפיזם ב־C# (מערך של מחלקת־על):
<div dir="ltr" style="text-align:left">

```csharp
public abstract class Vehicle
{
	public string Name { get; set; }
	public abstract string Move();
}

public class Car : Vehicle
{
	public override string Move() => $"{Name}: Driving";
}

public class Truck : Vehicle
{
	public override string Move() => $"{Name}: Hauling";
}

public class Motorcycle : Vehicle
{
	public override string Move() => $"{Name}: Riding";
}

Vehicle[] vehicles =
{
	new Car { Name = "Car" },
	new Truck { Name = "Truck" },
	new Motorcycle { Name = "Motorcycle" }
};

for (int i = 0; i < vehicles.Length; i++)
{
	var action = vehicles[i].Move();
	// כל עצם מחזיר התנהגות שונה
}
```

</div>

### מחלקות מופשטות (Abstract Classes)
<ul style="list-style-position: inside; padding-right:0;">
<li>מחלקה מופשטת (Abstract Class) היא מחלקת־בסיס שלא יוצרים ממנה מופעים ישירות.</li>
<li>היא מגדירה ממשק והתנהגות בסיסית למחלקות יורשות, ולעיתים כוללת מתודות מופשטות שחייבים לממש.</li>
<li>שימושי כשיש לוגיקה משותפת לצד התנהגות שחייבת להיות שונה בכל תת־מחלקה.</li>
</ul>

דוגמה למחלקה מופשטת ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
public abstract class Shape
{
	public string Name { get; set; }
	public abstract double Area();
}

public class Circle : Shape
{
	public double Radius { get; set; }

	public override double Area()
	{
		return Math.PI * Radius * Radius;
	}
}
```

</div>

### ממשקים (Interfaces)
<ul style="list-style-position: inside; padding-right:0;">
<li>ממשק (Interface) מגדיר יכולות שמחלקה מתחייבת לממש, בלי מימוש פנימי.</li>
<li>מחלקה יכולה לממש כמה ממשקים במקביל, וכך לשתף יכולות בין סוגים שונים.</li>
<li>שימושי כשצריך התנהגות משותפת בלי קשר להיררכיה של ירושה.</li>
</ul>

דוגמה לממשק ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
public interface IFlyable
{
	void Fly();
}

public class Bird : IFlyable
{
	public void Fly()
	{
		// flying logic
	}
}
```

</div>

### חריגות (Exceptions)
<ul style="list-style-position: inside; padding-right:0;">
<li>חריגה (Exception) היא מצב שגיאה בזמן ריצה שמפסיק את הזרימה הרגילה של הקוד.</li>
<li>מטפלים בחריגות באמצעות `try`/`catch` כדי למנוע קריסה ולספק תגובה מתאימה.</li>
<li>אפשר לזרוק חריגה באמצעות `throw` כשמתגלת בעיה (כמו קלט לא חוקי).</li>
</ul>

דוגמה לטיפול בחריגות ב־C#:
<div dir="ltr" style="text-align:left">

```csharp
try
{
	int result = 10 / 0;
}
catch (DivideByZeroException ex)
{
	// handle error
}
```

</div>

</div>

