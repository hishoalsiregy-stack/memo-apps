# شركة ميمو (company-app)

برنامج المكتب متعدد الوكلاء — نافذة فيها أقسام ووكلاء، شغّال على ويندوز (Electron) وفي نسخة أندرويد.

## اللي في الفولدر

| الملف | إيه هو |
|---|---|
| `source-memo-company-3.2-test.zip` | سورس الإصدار ٣.٢.٠ (نسخة تجربة)، ١٤ ديسمبر ٢٠٢٦ |

## جوّه الأرشيف

- `main.js` / `preload.js` — نواة Electron.
- `renderer/` — الواجهة: `index.html`، `app.js`، `styles.css`، `data.js` (بيانات الأقسام والوكلاء)، `auth.js` + `auth.html` (دخول محلي)، وخطوط IBM Plex Sans Arabic.
- `ai.js` — طبقة الذكاء الاصطناعي.
- `package.json` — الاسم `memo-company`، النسخة `3.2.0`، `productName`: «شركة ميمو».
- `electron-builder.yml` — إعداد البناء.
- `extra/` — «تشغيل البرنامج.bat»، «فحص ذاتي.bat»، و«اقرأني-تجربة.txt».

**التشغيل:** `npm install` وبعدها `npm start`. **البناء:** `electron-builder` حسب `electron-builder.yml`.

## المصدر

منقول من Google Drive بتاريخ ١٤ ديسمبر ٢٠٢٦. نسخة ٣.٠ موجودة في الدرايف ومش متنزّلة هنا.
