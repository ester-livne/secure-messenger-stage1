# אבטחה

## מה מוגן ואיך
| איום | הגנה | איפה |
|---|---|---|
| דליפת מסד נתונים | HMAC-SHA256 עם pepper מהסביבה ← bcrypt עם salt אקראי לכל סיסמה וקוסט 12; אין סיסמה גולמית | `security/bcrypt_hasher.py` |
| טבלאות rainbow / זיהוי סיסמאות זהות | salt ייחודי לכל משתמש | `security/bcrypt_hasher.py` |
| קיצוץ שקט של סיסמה אחרי 72 בייט | pre-hash קבוע-אורך לפני bcrypt | `security/bcrypt_hasher.py` |
| hash ישן וחלש | `needs_rehash` ושדרוג בהתחברות | `auth_service.py` |
| ניחוש סיסמאות מהיר | קוסט איטרטיבי; מינימום 8 תווים | config + schema |
| זיוף טוקן | חתימת HS256, סוד ≥32 תווים מ-env | `jwt_token_service.py`, `config.py` |
| `alg: none` / החלפת אלגוריתם | `algorithms=[HS256]` קבוע | `jwt_token_service.py` |
| טוקן ישן | `exp` חובה; `iss` מאומת; claims חובה | `jwt_token_service.py` |
| מניית משתמשים בהתחברות | אותה שגיאה והודעה לשם לא קיים וסיסמה שגויה | `auth_service.py` |
| מניית משתמשים לפי זמן תגובה | בדיקת hash על "decoy" גם כשאין משתמש | `auth_service.py` |
| הרשמה כפולה במקביל | UNIQUE במסד + תפיסת `IntegrityError` | `user_repository.py` |
| SQL injection | ORM עם פרמטרים, אין SQL בנוי ממחרוזות | `user_repository.py` |
| בקשות עם סיסמה ענקית (DoS) | מקסימום 128 תווים | `schemas/auth.py` |
| סודות בקוד / בלוגים | env בלבד, `repr=False`, `.env` ב-`.gitignore` | `config.py` |
| הפעלה עם הגדרות חלשות | fail-fast בעליית השרת | `config.py` |
| טוקן של משתמש שנמחק | `authenticate` בודק קיום משתמש | `auth_service.py` |

## ידוע ועדיין לא מטופל
- **הרשמה כפולה מחזירה 400 עם "שם תפוס"**, לפי ההוראות. זה מאפשר לבדוק אם שם קיים. הפחתה בהמשך: rate limiting.
- **אין rate limiting / נעילת חשבון** על `/login`. להוסיף לפני פרודקשן (למשל `slowapi` או שכבת שער).
- **אין refresh tokens ואין ביטול טוקן** (logout) לפני תפוגה. טוקן חי עד `JWT_EXPIRE_MINUTES`.
- **HTTPS** חובה בפרודקשן (מחוץ לאפליקציה, ב-reverse proxy).
- **סיבוב סוד JWT**: החלפת הסוד מבטלת את כל הטוקנים. אין תמיכה בשני מפתחות במקביל.
- **bcrypt ו-CPU**: הקוסט 12 איטי בכוונה, ושולח בקשות התחברות רבות יכול להכביד על השרת (עוד סיבה ל-rate limiting).

- **ה-pepper חייב להישמר ולגובות.** אובדן = כל המשתמשים צריכים איפוס סיסמה. אין סיבוב pepper.

## לפני עלייה לאוויר
1. `JWT_SECRET_KEY` ו-`PASSWORD_PEPPER` אקראיים וארוכים (ושונים זה מזה), שמורים ב-secret manager ומגובים.
2. HTTPS בלבד.
3. rate limiting על `/login` ו-`/register`.
4. לוודא `BCRYPT_ROUNDS >= 12`.
