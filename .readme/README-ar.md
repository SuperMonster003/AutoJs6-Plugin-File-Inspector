<div align="center">
  <p>
    <source srcset="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/app/src/main/res/mipmap-night/ic_launcher.png?raw=true" media="(prefers-color-scheme: dark)" />
    <img src="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/app/src/main/res/mipmap/ic_launcher.png?raw=true" alt="File Inspector" width="128" />
  </p>

  <h1>File Inspector</h1>

  <p>فحص بيانات الملفات والتحقق من المجاميع الاختبارية</p>

  <p>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/actions/workflows/ci.yml/badge.svg"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/releases"><img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/SuperMonster003/AutoJs6-Plugin-File-Inspector?label=Release"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/issues"><img alt="GitHub closed issues" src="https://img.shields.io/github/issues/SuperMonster003/AutoJs6-Plugin-File-Inspector?color=A24232&label=Issues"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/SuperMonster003/AutoJs6-Plugin-File-Inspector?color=534BAE&label=License"/></a>
  </p>
</div>

### اللغات (Languages)

يتوفر هذا الملف التمهيدي باللغات التالية:

- [简体中文 [zh-Hans]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-zh-Hans.md)
- [繁體中文 (香港) [zh-Hant-HK]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-zh-Hant-HK.md)
- [繁體中文 (台灣) [zh-Hant-TW]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-zh-Hant-TW.md)
- [English [en]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-en.md)
- [Français [fr]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-fr.md)
- [Español [es]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-es.md)
- [日本語 [ja]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-ja.md)
- [한국어 [ko]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-ko.md)
- [Русский [ru]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-ru.md)
- العربية [ar] # الحالي

### نبذة عن المشروع

فاحص الملفات (File Inspector) هو إضافة مرافقة لمدير ملفات AutoJs6. اختر «فحص الملف» لأي ملف في مدير الملفات، فتقرأ الإضافة الملف مرة واحدة فقط وتحسب في الوقت نفسه بصمات التحقق CRC32 وMD5 وSHA-1 وSHA-224 وSHA-256 وSHA-384 وSHA-512، وتعرض أيضًا توقيع التنسيق الحقيقي للملف وحجمه وبايتاته الأولى في شاشة واحدة. كل شيء يجري للقراءة فقط: لا تطلب الإضافة أذونات التخزين أو الشبكة، ولا تعدّل الملف الأصلي أبدًا.

تتضمن صفحة التقرير خانة «فحص التكامل»: الصق بصمة التحقق التي نشرها مصدر الملف، فتتعرف الإضافة على الخوارزمية تلقائيًا وتعطي حكمًا واضحًا بالتطابق أو عدمه، فلا حاجة بعد اليوم لمقارنة السلاسل السداسية الطويلة بالعين. ويمكن نسخ كل بصمة ولقطة رأس الملف على حدة؛ اختر Markdown أو JSON قبل نسخ التقرير كاملًا أو إرساله عبر لوحة المشاركة في النظام.

### أبرز الميزات

- قراءة واحدة تكفي: يُقرأ الملف تسلسليًا مرة واحدة فقط بينما تُحسب البصمات السبع معًا، فلا تنتظر الملفات الكبيرة عدة جولات.
- الصق وتحقق: يدعم القيم السداسية والبصمات وBase64 وSRI وأسطر `md5sum` / `sha256sum` الكاملة؛ ويحدد الخوارزمية تلقائيًا ويحذر عند اختلاف اسم الملف الملصق.
- كشف التنسيق الحقيقي: يتعرف على 26 توقيعًا شائعًا ضمن مقدمة محدودة أو عند إزاحات ثابتة، ويضيف تلميحًا لغرض مستندات APK/JAR/Office المبنية على ZIP، ويقدّر النص مقابل البيانات الثنائية من نسبة المحارف القابلة للطباعة والإنتروبيا.
- الترويسة بنظرة: يعرض أول 64 بايتًا من الملف في عرض متقابل «سداسي + ASCII»، ويكشف علامات ترتيب البايتات (BOM) لتنسيقات UTF-8 / UTF-16 / UTF-32.
- تدقيق مزدوج للحجم: يعرض الحجم المعلن من مدير الملفات والحجم المقروء فعليًا معًا؛ وإذا تغيّر الملف أثناء القراءة يفشل الفحص فورًا، فينكشف التنزيل الناقص أو الملف الجاري كتابته.
- تقدم تحت السيطرة: تعرض الملفات الكبيرة عدد البايتات المقروءة وسرعة القراءة والوقت المتبقي التقديري؛ ويمكن الإلغاء في أي لحظة وإعادة الفحص الفاشل بلمسة واحدة.
- نتائج جاهزة للاستخدام: انسخ أي بصمة أو لقطة رأس الملف بصورة مستقلة، ثم صدّر النتيجة الكاملة الظاهرة بصيغة Markdown أو JSON إلى الحافظة أو لوحة المشاركة من دون إنشاء ملف.
- تمييز الخوارزميات القديمة: تحمل MD5 وSHA-1 شارة Legacy تذكيرًا بأنهما لم تعودا صالحتين كدليل أمان.

### طريقة الاستخدام

1. نزّل ملف APK وملف التحقق الذي يحمل الاسم نفسه وينتهي بـ `.apk.sha256` من الإصدار الرسمي ذاته، وثبّت APK ثم فعّله من مركز الإضافات في AutoJs6 (يتطلب AutoJs6 برمز إصدار 5268 أو أحدث).
2. قبل الترقية افحص ملف APK الجديد بفاحص الملفات المثبّت مسبقًا؛ وعند التثبيت لأول مرة احتفظ بملف APK وافحصه بعد تفعيل الإضافة. الصق قيمة SHA-256 ذات 64 محرفًا من ملف التحقق ولا تعتمد الملف إلا عند ظهور تطابق أخضر؛ ويجب تنزيل الملفين من صفحة Release موثوقة واحدة عبر HTTPS.
3. افتح مدير ملفات AutoJs6 وحدد الملف الذي تريد فحصه؛ يصلح أي ملف عادي.
4. اختر "فحص الملف" من قائمة الملف (ضمن القائمة من المستوى الأول "File Inspector" بدءا من AutoJs6 6.8.1); تبدأ القراءة فورًا مع عرض التقدم, وعند الانتهاء تظهر البصمات وتوقيع التنسيق وبايتات الترويسة.
5. للتحقق من السلامة، الصق البصمة المنشورة في خانة «فحص التكامل» وانقر «تحقق»: الأخضر يعني التطابق والأحمر يعني الاختلاف.
6. انقر زر النسخ بجوار أي بصمة أو أسفل لقطة الرأس للحصول على قيمة منفردة؛ اختر Markdown أو JSON لنسخ التقرير الكامل أو مشاركته، ثم اضغط زر الرجوع إلى مدير الملفات.

> يقبل الإدخال السداسي الخام، وبادئات مثل `sha256: <القيمة>` أو `MD5=<القيمة>`، وبصمات `AB:CD:EF`، وCRC32 مع `0x`، وBase64 القياسي، وSRI مثل `sha256-<base64>`، وأسطر coreutils الكاملة `<hex>  <file>` أو `<hex> *<file>`. تُتجاهل حالة الأحرف والمسافات المحيطة؛ وتُستنتج الخوارزمية حين يكون طولها فريدًا، ويظهر تحذير عند اختلاف اسم الملف.

### توقيعات التنسيقات المعروفة

يعمل حساب البصمات مع أي ملف عادي قابل للقراءة؛ وإضافة إلى ذلك يتعرف الإصدار الحالي على التوقيعات التالية ضمن مقدمة محدودة أو عند إزاحات ثابتة:

```text
ZIP, 7z, RAR 4, RAR 5, GZIP, XZ, BZIP2, Zstandard, LZ4, TAR, PDF, PNG, JPEG, GIF87a, GIF89a, WebP, MP4 / ISO-BMFF, EBML / Matroska, ELF, DEX, Java Class, Mach-O, PE, SQLite 3, WOFF, WOFF2
```

يستخدم الكشف عينة محدودة وحقولًا بنيوية، مثل علامة TAR عند الإزاحة 257 و`ftyp` لـ ISO-BMFF عند الإزاحة 4 ومؤشر ترويسة PE. وهو تلميح سريع لا تحقق كامل من التنسيق؛ كما أن نسبة المحارف القابلة للطباعة والإنتروبيا تقديران استدلاليان. وتظهر الملفات بلا توقيع مطابق بوصف «غير معروف»، وتُحسب بصماتها كالمعتاد.

### الأسئلة الشائعة

#### متى تكون هذه الإضافة مفيدة؟

السيناريو الأشهر هو التحقق من التنزيلات: بعد الحصول على مثبّت أو برنامج ثابت أو مستند، الصق بصمة SHA-256 (أو غيرها) التي نشرها المصدر لتعرف فورًا إن كان الملف كاملًا وغير معدّل. كما تفيد في كشف التنسيق الحقيقي للملفات ذات الامتدادات المضللة، أو لإنتاج بصمات سريعة لأي ملف بغرض الأرشفة والمقارنة.

#### هل يعني «التطابق» أن الملف آمن؟

التطابق يثبت فقط أن الملف مطابق بايتًا ببايت للملف الذي نُشرت البصمة له؛ أما الثقة فتعتمد على مصدر تلك البصمة. فضّل قيم SHA-256 أو SHA-512 المنشورة عبر HTTPS من المصدر الرسمي. ويمكن اصطناع تصادمات MD5 وSHA-1 عمدًا، ولهذا تميزهما الإضافة بشارة Legacy: لا تعاملهما كدليل أمان.

#### لماذا يتعذر فحص بعض الملفات؟

الأسباب الشائعة: تجاوز الملف حد 8 TiB؛ أو تعديل تطبيق آخر للملف أثناء القراءة بحيث لم يعد الحجم الفعلي مطابقًا للحجم المعلن؛ أو انتهاء صلاحية إذن القراءة فقط الممنوح من المضيف. وتوضح رسالة الخطأ السبب المحدد، ويعيد زر «إعادة المحاولة» الفحص من جديد.

#### هل فحص الملفات الكبيرة بطيء؟

تقرأ الإضافة الملف تسلسليًا مرة واحدة وتحسب البصمات السبع كلها في تلك الجولة الوحيدة، فيتحدد الوقت بسرعة قراءة وحدة التخزين لا بعدد الخوارزميات. ويظهر التقدم باستمرار، ويمكن إلغاء الفحص في أي لحظة.

### الأذونات والأمان

لا تطلب الإضافة أذونات التخزين أو الشبكة، ولا تصل إلا إلى الملف الوحيد الذي اختاره المستخدم، عبر عنوان content مؤقت للقراءة فقط يمنحه المضيف؛ وتنتهي صلاحية المنحة بانتهاء الفحص، فلا سبيل إلى أي ملف آخر. وتُدقَّق طلبات مدير الملفات حقلًا حقلًا: معرف الإجراء، وإصدار البروتوكول، وبنية عنوان content، واسم الملف، ونوع MIME، والحجم المعلن، وأذونات القراءة فقط، ويُرفض فورًا أي طلب يحمل منح كتابة أو منحًا دائمة. ويُعالج الملف كدفق للقراءة فقط؛ ولا تحتفظ الذاكرة إلا بمخازن محدودة وأول 4096 بايت للتحليل وأول 64 بايت للعرض ونافذة توقيع PE من أربعة بايتات، ولا يُعدَّل الأصل أبدًا.

لإبقاء كل فحص متوقع النتائج، تلتزم الإضافة بالحدود التالية:

- الحد الأقصى للملف الواحد 8 TiB؛ ويعالج كل إجراء ملفًا هدفًا واحدًا فقط.
- يأخذ التحليل أول 4096 بايت على الأكثر مع نافذة توقيع PE من أربعة بايتات، بينما تبقى الترويسة المعروضة 64 بايت؛ ويقتصر الإدخال على 512 حرفًا، ولا تُقبل الأحرف غير ASCII إلا في اسم ملف coreutils.
- إذا اختلف الحجم المقروء فعليًا عن الحجم المعلن، يُعد الملف متغيرًا ويفشل الفحص مع رسالة توضيحية.
- تجري مقارنة البصمات بزمن ثابت بين قيم متساوية الطول؛ وتقتصر MD5 وSHA-1 على مطابقة البيانات القديمة ولا تُعدان مقاومتين للتصادم.

### واجهة الإضافة

يكتشف المضيف (AutoJs6) الإضافة ويستدعيها عبر المعرفات التالية، وهي مذكورة هنا لمطوري الإضافات والمضيفين:

```text
service action: org.autojs.plugin.EXPLORER_ACTION
execute action: org.autojs.plugin.EXPLORER_ACTION_EXECUTE
plugin id: file-inspector
engine: explorer-action
variant: default
Explorer action id: inspect-file
MIME type: */*
required host build: 5268
```

يضيف الإصدار الحالي إلى مدير ملفات المضيف إجراء قائمة للقراءة فقط يعمل على ملف واحد؛ ولا يعدّل الملف الأصلي ولا يعدّد المجلدات. وإذا كانت الإضافة غير مثبتة أو معطلة، يعود المضيف تلقائيًا إلى سلوكه الافتراضي.

### Roadmap

القدرات المنفذة هي ما ورد أعلاه والبنود المؤشرة في خارطة الطريق؛ أما الأعمال المستقبلية مثل خوارزميات الملخص التي تتطلب provider إضافيًا والتحقق الدفعي وتوسعات بروتوكول المضيف فتُدار فيها، والبنود غير المؤشرة ليست قدرات حالية.

- [ROADMAP.md](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/ROADMAP.md)

### سجل الإصدارات

#### v1.1.5

###### 2026/11/20

* `تحسين` أصبح سجل الإصدارات صفحة مستقلة بدلا من مربع حوار يعرض النص الخام, ويُطوى ويُوسَّع حسب الإصدار: يعرض الإصدار المطوي تاريخه وعدد العناصر في كل فئة, ويذكر الإصدار الموسَّع كل فئة مرة واحدة; يمكن توسيع جميع الإصدارات أو طيها دفعة واحدة, ويُفتح أحدث إصدار موسَّعا, ويعرض العنوان الفرعي اسم الملحق
* `تحسين` إعادة كتابة تعليمات الاستخدام في مركز الإضافات في أربعة أقسام: البدء, والميزات الرئيسية, والمتطلبات, والأسئلة الشائعة
* `تبعية` إضافة Jetpack Compose BOM 2026.09.00 (صفحة سجل الإصدارات)
* `تبعية` ترقية إضافات البناء المشتركة الإصدار 1.9.0 -> 1.9.1

#### v1.1.4

###### 2026/11/18

* `تحسين` أُعيد تصميم أيقونة الملحق كرسم بلون واحد على خلفية شفافة يظهر بوضوح في السمتين الفاتحة والداكنة

#### v1.1.3

###### 2026/11/07

* `تحسين` في قائمة الملف في AutoJs6 6.8.1 والإصدارات الأحدث, يقع "فحص الملف" ضمن القائمة من المستوى الأول "File Inspector" (دون تغيير في إصدارات AutoJs6 الأقدم)

##### السجل الكامل

- [CHANGELOG-ar.md](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/app/src/main/assets/doc/CHANGELOG-ar.md)

### البناء

```powershell
.\gradlew.bat :app:assembleDebug
```

بناء Release:

```powershell
.\gradlew.bat :app:appendDigestToReleasedFiles
.\gradlew.bat :app:verifyReleaseChecksums
```

تُضبط معاملات البناء والتوقيع في version.properties وsign.properties؛ والحد الأدنى الحالي هو Android 7.0 (SDK 24) مع SDK مستهدف 37.

تُولَّد ملفات README وCHANGELOG والتعليمات المدمجة في res/raw*/plugin_instruction.md بواسطة .python/generate_markdown.py من مصادر JSON والقوالب في .readme/ و.changelog/ (بعشر لغات). لتعديل الوثائق، حرر مصادر JSON ثم أعد تشغيل السكربت بدلًا من تعديل Markdown المولد.

### روابط

- وثائق AutoJs6: https://supermonster003.github.io/AutoJs6-Documentation
- المشاركة الآمنة للملفات في Android: https://developer.android.com/training/secure-file-sharing


[16 KB page alignment and build verification](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/docs/16kb.md)
