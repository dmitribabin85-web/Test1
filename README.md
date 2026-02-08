# Quiz (GitHub Pages)

אתר סטטי לתרגול שאלות אמריקאיות (ברירת מחדל: 10 שאלות אקראיות בכל סט).

## קבצים
- `index.html` – עמוד האתר
- `questions.json` – מאגר השאלות (כולל תשובה נכונה לכל שאלה)

## פריסה ב‑GitHub Pages
1. צור Repository חדש ב‑GitHub (Public).
2. העלה את שני הקבצים `index.html` ו‑`questions.json` (וגם README אם תרצה).
3. כנס ל‑Settings → Pages.
4. Source: Deploy from a branch
5. Branch: main, Folder: /(root)
6. שמור והמתן דקה‑שתיים ל‑URL.

## שינוי מספר השאלות בכל סט
ב־`index.html` חפש:
```js
const DEFAULT_SET_SIZE = 10;
```
ותשנה את המספר.
