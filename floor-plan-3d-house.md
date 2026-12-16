# הופך תוכנית דירה לבית תלת-ממדי שהולכים בו

מתוכנית דירה שטוחה (צילום, PDF או סריקה) Claude בונה קובץ HTML אחד: בית בתלת-ממד, שהולכים בו בטלפון, עם שמות החדרים בעברית.

## מה צריך

- חשבון Claude. אצלנו זה רץ על חשבון בתשלום. בחשבון החינמי לא בדקנו.
- תמונה של תוכנית הדירה: מהאתר של הקבלן, PDF, או צילום של דף.
- בלי התקנה ובלי Blender. לא צריך לכתוב שורת קוד.

## צעד אחר צעד

1. מורידים או מצלמים את תוכנית הדירה.
2. פותחים צ׳אט חדש ב-Claude, מעלים את התמונה, ומדביקים את הפרומפט הבא:

```
Build this floor plan as a 3D apartment I can walk through on a phone, in one self-contained HTML file using three.js.
- Read the room names and dimensions from the plan. If a room has no dimensions, scale it from the overall measurements.
- Keep every wall, door and window where the plan puts them, with doors opening the way they're drawn.
- Open in a top view that fits the whole apartment on a phone screen, with large room names. Tapping a room starts a first-person walk inside it.
- While walking, show a small map of the whole apartment in the corner, with the current room highlighted and my position and direction. Tapping the map goes back to the top view.
- On a phone: one on-screen joystick to walk and dragging to look around. Room names in Hebrew, right to left.
- Before you finish, check that every room can be reached from the entrance.
```

3. Claude מחזיר קובץ HTML. פותחים אותו בדפדפן, בודקים, ומבקשים תיקונים במילים, למשל: «הדלת של המטבח בצד הלא נכון», או «תוסיף ריהוט בסלון».
4. כשזה נראה טוב, מעלים את הקובץ לאחסון סטטי כדי לפתוח אותו מהטלפון. למשל Netlify Drop או GitHub Pages. את זה לא בדקנו אצלנו.

## מה לצפות ממנו

- **מידות קרובות, לא מדויקות לסנטימטר.** על תוכנית נקייה עם מידות לכל חדר, הקירות היו בסטייה של עד 2 ס״מ מהתוכנית. על צילום של תוכנית בלי מידות לחדרים, עד 10 ס״מ. תוכנית סרוקה של קבלן אמיתי לא נבדקה. זה כלי להמחשה, לא תוכנית עבודה.
- **Claude ממציא פרטים שלא בתוכנית:** גובה תקרה, גובה דלתות, צבעים, ריצוף, ופירוש של סמלים. אם זה חשוב, כותבים לו.
- **בלי ריהוט מתמונות של הבית ובלי שמש אמיתית.** הדף בדפדפן הוא מה שיש.
- **לא מחליף אדריכל או הדמיה מקצועית.** זה ויזואל למכירה, לא שרטוט מאושר.

## מה בדקנו

על שתי תוכניות שציירנו: הבית נטען בלי שגיאות, כל החדרים נגישים מהכניסה, הדלתות והחלונות במקום, והדף נפתח בטלפון אמיתי אחד במבט-על ובהליכה.

את הפרומפט המלא שלמעלה הרצנו פעם אחת על צילום של תוכנית, בבנייה אחת בלי שום תיקון: כל 10 החדרים, 6 הדלתות (כולל הצד שעליו הן נפתחות) ו-6 החלונות יצאו במקום, בסטייה של עד 10 ס״מ.

## מה לא בדקנו

- תוכניות סרוקות של קבלנים אמיתיים.
- צ׳אט רגיל של Claude. הבנייות שלנו רצו בסביבה שבה Claude עובד עם קבצים.
- חשבון Claude חינמי.
- אחסון סטטי מסוים (Netlify Drop, GitHub Pages).
- טלפונים אחרים. בדקנו על טלפון אחד.
