# memo-apps

كود التطبيقات اللي بنيناها، كل تطبيق في فولدر لوحده. المستودع خاص (private).

| الفولدر | التطبيق | اللي جوّه |
|---|---|---|
| [`hato-post/`](https://github.com/hishoalsiregy-stack/memo-apps/tree/main/hato-post) | هتو بوست — برنامج نشر على كل صفحات الفيسبوك، ويندوز + أندرويد | سورس ويندوز ٣.٣.١ + سورس أندرويد ٢.١ |
| [`company-app/`](https://github.com/hishoalsiregy-stack/memo-apps/tree/main/company-app) | شركة ميمو — برنامج المكتب متعدد الوكلاء (Electron) | سورس ٣.٢.٠ (نسخة تجربة) |
| [`memo-store/`](https://github.com/hishoalsiregy-stack/memo-apps/tree/main/memo-store) | ميمو استور — تطبيق المحل (أندرويد) | APK الإصدار ٩ — التفاصيل جوّه |
| [`app-factory/`](https://github.com/hishoalsiregy-stack/memo-apps/tree/main/app-factory) | مصنع التطبيقات — بناء APK من قالب | مفيش سورس — التفاصيل جوّه |

## ملاحظات

- كل الأرشيفات هنا منقولة من Google Drive (حساب hisho.alsir.egy@gmail.com) بتاريخ ١٤ ديسمبر ٢٠٢٦.
- كل فولدر فيه `README.md` بيقول إيه اللي جوّه، وإزاي تتبني، ومنين جت.
- اللي سورسه مش موجود، مكتوب في الـREADME بتاعه إنه مش موجود ومكانه فين — مفيش حاجة اتألّفت.
- الكود ده ملكي وخاص. مفيش ترخيص مفتوح.

## النشر

المستودع ده عام (public) من ١٤ ديسمبر ٢٠٢٦.

اللي جوّه فيه مفاتيح client بطبيعتها — مفتاح Firebase web في هتو بوست وتطبيق المحل، ومفتاح Supabase anon في شركة ميمو. دي مش أسرار: بتتبعت مع أي نسخة من التطبيقات، والحماية بتيجي من قواعد السيرفر (Firestore rules / RLS)، مش من المفتاح.

مفيش في المستودع باسوردات، ولا مفاتيح توقيع، ولا توكنات، ولا بيانات عملاء. الإيميل الشخصي اللي كان جوّه سورس شركة ميمو اتحوّل لـ`<REDACTED-EMAIL>` قبل النشر.
