# ארכיטקטורה

## עקרון מנחה
כל שכבה אחראית על דבר אחד, ותלויה רק בשכבות שמתחתיה ובהפשטות (ממשקים), לא במימושים.

```
HTTP request
   │
   ▼
api/            פרוטוקול HTTP: ניתוב, הזרקת תלויות, מיפוי שגיאות לקודי סטטוס
   │
   ▼
services/       חוקים עסקיים: הרשמה, התחברות, אימות טוקן
   │      │
   ▼      ▼
repositories/   security/       גישה לנתונים        |   hash סיסמאות, טוקנים
   │
   ▼
models/ + db/   מבנה הטבלאות וחיבור למסד
```
`core/` (קבועים, הגדרות, חריגות) משותף לכולם ואינו תלוי באף שכבה.

## אחריות כל קובץ
| קובץ | אחריות יחידה | אסור לו |
|---|---|---|
| `main.py` | נקודת כניסה | להכיל לוגיקה |
| `app.py` | חיבור כל החלקים (Composition Root), המקום היחיד שבוחר מימושים | לוגיקה עסקית |
| `core/constants.py` | כל המחרוזות והמספרים | להכיל קוד ריצה |
| `core/config.py` | טעינה ואימות של הגדרות וסודות מהסביבה | לקרוא סביבה מחוץ ל-`from_env` |
| `core/exceptions.py` | שגיאות דומיין | להכיר HTTP |
| `core/container.py` | בניית תלויות ארוכות-חיים פעם אחת | לוגיקה |
| `db/session.py` | engine ו-session | לדעת על טבלאות ספציפיות |
| `models/user.py` | מבנה טבלת המשתמשים | לוגיקה |
| `schemas/auth.py` | צורת בקשה/תשובה ואימות קלט | גישה למסד |
| `repositories/*` | שאילתות SQL בלבד | חוקים עסקיים |
| `security/*` | hash וטוקנים מאחורי ממשק | לדעת על משתמשים או DB |
| `services/auth_service.py` | חוקי ההרשמה וההתחברות | HTTP, SQL, ייבוא bcrypt/jwt |
| `api/dependencies.py` | הזרקת תלויות, `require_auth` | לוגיקה עסקית |
| `api/error_handlers.py` | חריגה ← קוד HTTP | לוגיקה עסקית |
| `api/routes/*` | מתאמי HTTP דקים | יותר מקריאה אחת ל-service |

## SOLID בפועל
- **S**: ראו טבלה. לדוגמה, `bcrypt_hasher.py` רק מצפין, ו-`user_repository.py` רק שואל את המסד.
- **O**: שגיאה חדשה = שורה אחת ב-`_HTTP_MAPPING`. אלגוריתם hash חדש = מחלקה חדשה, בלי לגעת ב-service.
- **L**: כל מימוש של `PasswordHasher`/`TokenService`/`UserRepository` ניתן להחלפה (הבדיקות משתמשות במימושים מזויפים).
- **I**: ממשקים קטנים וממוקדים (2 מתודות ב-hasher, 2 ב-repository), לא ממשק אחד ענק.
- **D**: `AuthService` מקבל הפשטות בבנאי; רק `app.py`/`container.py`/`dependencies.py` מכירים מימושים.

## איך מרחיבים
| רוצים להוסיף | עושים |
|---|---|
| הודעות (שלב הבא) | `models/message.py`, `repositories/message_repository.py`, `services/message_service.py`, `api/routes/message_routes.py` + שורת `include_router` ב-`app.py` |
| סוגי קלט/תוכן נוספים בעתיד (טקסט, קובץ, תמונה) | להגדיר ממשק משותף `ContentHandler` (`validate`, `store`) ב-`services/`, מימוש לכל סוג, ורישום ב-registry. ה-service לא משתנה כשמוסיפים סוג |
| התחברות חברתית / OAuth | מימוש חדש לצד `AuthService`, מאחורי אותו `TokenService` |
| מסד אחר | מימוש חדש של `UserRepository`; שינוי `DATABASE_URL` |
| טוקנים אחרים (Paseto, sessions) | מימוש חדש של `TokenService` וחיווט ב-`container.py` |
| Redis ל-rate limit / blacklist | ממשק חדש ב-`security/`, בלי לשנות את ה-routes |

## הרצה
```
export JWT_SECRET_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(48))')"
export PASSWORD_PEPPER="$(python -c 'import secrets; print(secrets.token_urlsafe(48))')"
uvicorn server.main:app --reload     # ואז http://localhost:8000/docs
python -m pytest -v
```
