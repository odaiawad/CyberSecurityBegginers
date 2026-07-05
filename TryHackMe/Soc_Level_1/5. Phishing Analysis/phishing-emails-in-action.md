# Phishing Emails in Action

> 🔗 **مصدر الغرفة (TryHackMe Room):** [Phishing Emails in Action](https://tryhackme.com/room/phishingemails2rytmuv)
> 📚 **الجزء من:** [Phishing Analysis Module](https://tryhackme.com/module/phishing) — ضمن [SOC Level 1 Path](https://tryhackme.com/path/outline/soclevel1)
> ⬅️ **الغرفة السابقة (متطلب أساسي):** [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe)
> ➡️ **الغرف التالية الموصى بها:**
> - [Phishing Analysis Tools](https://tryhackme.com/room/phishingemails3tryoe)
> - [Phishing Prevention](https://tryhackme.com/room/phishingemails4gkxh)
> - [The Greenholt Phish](https://tryhackme.com/room/phishingemails5fgjlzxc)
> - [Snapped Phish-ing Line](https://tryhackme.com/room/snappedphishingline)

---

## Overview

هذه الغرفة هي المرحلة التطبيقية بعد تعلم أساسيات تحليل رسائل التصيد الاحتيالي (Phishing). بدلاً من شرح النظرية فقط، يتم هنا تحليل **6 عينات حقيقية** من رسائل تصيد استُخدمت فعليًا لخداع المستخدمين وانتحال شخصية شركات معروفة مثل PayPal، DHL، Netflix، Apple، وMicrosoft/Adobe/OneDrive.

الهدف هو تدريب العين على اكتشاف التفاصيل الدقيقة التي تفرّق بين إشعار رسمي حقيقي ومحاولة سرقة بيانات (Credential Harvesting) محترفة.

⚠️ **تنبيه أمني:** العينات المستخدمة في هذه الغرفة مأخوذة من رسائل تصيد حقيقية. لا يجب التفاعل مع أي رابط (IP/Domain) أو مرفق فيها خارج بيئة معزولة (Sandbox).

---

## Why It Matters

- أغلب الاختراقات الأمنية (Breaches) تبدأ برسالة تصيد ناجحة واحدة فقط.
- محللو الأمن (SOC Analysts) يحتاجون لفحص الرسائل المشبوهة يوميًا واتخاذ قرار سريع: خبيثة أم آمنة؟
- مع دخول الذكاء الاصطناعي، أصبحت رسائل التصيد أكثر إتقانًا لغويًا، مما يجعل الاعتماد على "الأخطاء الإملائية" وحدها غير كافٍ.
- فهم آلية عمل هذه الهجمات يساعد في بناء دفاعات أفضل (فلاتر بريد، توعية موظفين، قواعد كشف).

---

## Key Concepts

1. **انتحال عنوان المرسل (Email Spoofing):** اسم العرض (Display Name) يبدو موثوقًا، لكن العنوان الفعلي خلفه مختلف تمامًا.
2. **اختصار الروابط (URL Shortening):** إخفاء الوجهة الحقيقية للرابط خلف خدمة اختصار لتفادي الشك.
3. **بكسل التتبع (Tracking Pixel):** صورة صغيرة جدًا (غالبًا غير مرئية) تُستخدم لإعلام المهاجم بأن الضحية فتح الرسالة.
4. **سلاسل إعادة التوجيه (Redirection Chains):** الانتقال عبر عدة صفحات وسيطة (تنتحل OneDrive، Adobe...) للوصول أخيرًا لصفحة تسجيل دخول مزيفة.
5. **حصاد بيانات الاعتماد (Credential Harvesting):** صفحة تسجيل دخول وهمية تُرسل أي بيانات يدخلها الضحية مباشرة للمهاجم، بغض النظر عن صحتها.
6. **استغلال المرفقات (Malicious Attachments):** استخدام ملفات PDF، Word Template (.dot)، أو Excel (.xlsx) كبديل عن الروابط المباشرة للتحايل على فلاتر البريد.
7. **الإخفاء عبر BCC:** إرسال الرسالة بنسخة مخفية (Blind Carbon Copy) لإخفاء قائمة المستلمين الحقيقيين.
8. **استغلال الاستعجال (Urgency):** عبارات مثل "الحساب موقوف" أو "الرابط ينتهي اليوم" تدفع الضحية لاتخاذ قرار متسرع دون تفكير.
9. **تحميل وتنفيذ حمولة خبيثة (Payload Execution):** رابط داخل ملف Excel يحاول تنزيل وتشغيل ملف تنفيذي (.exe) على جهاز الضحية.

---

## Important Terms

| Term | Definition |
|--------|--------|
| Phishing | هجوم هندسة اجتماعية يهدف لخداع الضحية للكشف عن بيانات حساسة أو تنفيذ إجراء ضار |
| Email Spoofing | تزييف عنوان أو اسم المرسل ليبدو وكأنه من جهة موثوقة |
| URL Shortening | خدمة تحوّل رابطًا طويلًا إلى رابط قصير، تُستغل لإخفاء الوجهة الحقيقية |
| Tracking Pixel | صورة صغيرة جدًا مخفية داخل الرسالة تُبلّغ المهاجم عند فتح البريد |
| Credential Harvesting | إنشاء صفحة تسجيل دخول مزيفة لسرقة اسم المستخدم وكلمة المرور |
| BCC (Blind Carbon Copy) | نسخة مخفية من المستلمين لا تظهر لباقي الأطراف في الرسالة |
| Payload | الكود أو الملف الخبيث الذي ينفذ الهجوم الفعلي بعد اختراق الهدف |
| Defanging a URL | تحويل الرابط لصيغة غير قابلة للنقر (مثل `hxxp://example[.]com`) لمنع تفعيله بالخطأ أثناء التوثيق |
| Brand Impersonation | انتحال شعارات وتصميم HTML لشركة معروفة لخداع الضحية |
| .dot File | امتداد قالب Microsoft Word، غير شائع الاستخدام في الفواتير أو الإيصالات الرسمية |

---

## Process / Methodology

خطوات تحليل أي رسالة تصيد مشتبه بها (كما طُبّقت في العينات الست):

```
1. فحص السطر الموضوعي (Subject Line)
   → هل يحمل استعجالًا مصطنعًا أو مكافأة غير متوقعة؟

2. فحص عنوان المرسل (From Address)
   → هل يتطابق اسم العرض مع الدومين الفعلي؟

3. فحص عنوان المستلم (To/BCC)
   → هل الإرسال مباشر أم عبر BCC مشبوه؟

4. فحص محتوى الرسالة (Body)
   → هل هناك أخطاء لغوية، تصميم HTML منتحل، عبارات ضغط نفسي؟

5. فحص الروابط دون النقر عليها
   → استخدم أدوات مثل WhereGoes لكشف الوجهة الحقيقية
   → تحقق من الروابط المختصرة والمعاد توجيهها

6. فحص الـ Raw Source / Headers
   → ابحث عن صور مخفية (Tracking Pixels)
   → تحقق من الدومين الحقيقي للمرسل

7. فحص المرفقات (بحذر شديد وفي بيئة معزولة)
   → نوع الملف غير معتاد؟ (.dot بدل .docx مثلاً)
   → هل يحتوي على روابط أو أكواد تنفيذية؟

8. التوثيق (Defang كل رابط/دومين مشبوه قبل كتابته في التقرير)
```

---

## Real-World Examples

| العينة | الجهة المنتحلة | الأسلوب الرئيسي | الأداة/المرفق |
|---|---|---|---|
| Cancel Your Order | PayPal | انتحال + رابط مختصر | زر "Cancel the order" |
| Track Your Package | شركة شحن | بكسل تتبع + رابط مقنّع | صورة `Tracking.png` |
| Download Document Here | OneDrive → Adobe → صفحة تسجيل دخول | سلسلة إعادة توجيه متعددة المراحل | صفحة Login مزيفة |
| Your Account Is on Hold | Netflix ("Netllx") | استعجال + مرفق PDF | رابط داخل PDF |
| Your Recent Purchase | Apple Support | BCC + مرفق غير معتاد | ملف `.dot` |
| Scheduled Shipment | DHL Express | تناقض جغرافي/لغوي + حمولة تنفيذية | ملف Excel يشغّل `regasms.exe` |

🔗 عينة تحليل تفاعلي للحملة الرابعة عبر ANY.RUN: [عرض التحليل](https://app.any.run/tasks/12dcbc54-be0f-4250-b6c1-94d548816e5c/)

---

## Practical Notes

- **لا تنقر أبدًا على رابط قبل التحقق من وجهته.** استخدم أدوات فحص الروابط المختصرة مثل:
  🔗 [WhereGoes.com](https://wheregoes.com/)
- إذا رأيت أن مزود البريد (Yahoo/Gmail/Outlook) منع تحميل الصور تلقائيًا، فهذا غالبًا لأنه اكتشف بكسل تتبع محتمل.
  📖 مرجع عن تتبع البكسل في البريد: [The Verge – Email Pixel Trackers](https://www.theverge.com/22288190/email-pixel-trackers-how-to-stop-images-automatic-download)
- افحص المرفقات دائمًا داخل بيئة معزولة (Sandbox) مثل ANY.RUN أو VM معزولة، لا على جهازك الشخصي.
- تحقق دائمًا من امتداد الملف الحقيقي، فبعض الامتدادات (مثل `.dot`) غير معتادة في سياقات الفواتير أو الإيصالات:
  📖 [مرجع عن امتداد .dot](https://www.reviversoft.com/en/file-extensions/dot)
- تعرف على تعريف BCC وكيف يُستغل لإخفاء المستلمين:
  📖 [University of Pittsburgh – BCC Explanation](https://services.pitt.edu/TDClient/33/Portal/KB/ArticleDet?ID=2057)
- عند كتابة أي تقرير أمني، **افصل الروابط (Defang)** دائمًا؛ مثال: `paypal.com` → `paypal[.]com`.
- عدم وجود أخطاء إملائية لا يعني أن الرسالة آمنة — أدوات الذكاء الاصطناعي جعلت رسائل التصيد أكثر احترافية.

---

## Interview Notes

أسئلة شائعة قد تُطرح في مقابلات SOC Analyst / Security Analyst:

- **س: كيف تفرّق بين اسم العرض (Display Name) والعنوان الفعلي للمرسل؟**
  ج: اسم العرض نص حر يمكن لأي شخص كتابته، بينما العنوان الفعلي (في حقل From الحقيقي بالـ Header) هو ما يحدد المرسل الحقيقي.

- **س: لماذا تستخدم بعض هجمات التصيد مرفقات بدلاً من روابط مباشرة؟**
  ج: لتفادي فلاتر البريد التي تفحص الروابط مباشرة، ولأن بعض المرفقات (مثل PDF أو Excel) تُعتبر أقل شبهة للمستخدم العادي.

- **س: ما هي بكسل التتبع، ولماذا يهتم المهاجم بمعرفة أن الرسالة فُتحت؟**
  ج: صورة صغيرة جدًا لا تظهر للمستخدم، تُستخدم للتأكد من أن عنوان البريد نشط ومفتوح فعليًا، مما يجعله هدفًا أقيَم لهجمات مستقبلية.

- **س: ما الفرق بين Spoofing و Phishing؟**
  ج: Spoofing هي التقنية (تزييف الهوية)، بينما Phishing هو الهجوم الكامل الذي غالبًا يستخدم Spoofing كأحد أدواته.

---

## Exam Notes

- تذكر دائمًا الفرق بين:
  - **اسم العرض (Display Name)** ≠ **العنوان الفعلي (Actual Email Address)**
- عند سؤالك عن دومين رابط، تأكد من كتابته بصيغة **Defanged** إن طُلب ذلك (`hxxps://domain[.]com`).
- BCC = **Blind Carbon Copy**.
- امتداد الملف في عينة "Your Recent Purchase" هو **.dot** (Microsoft Word Template)، وليس `.docx`.
- اسم الملف التنفيذي في عينة "Scheduled Shipment" هو **regasms.exe**.
- نوع الهجوم في "Download Document Here" (صفحة تسجيل دخول مزيفة) يُسمى: **Credential Harvesting**.

---

## Mind Map

```
                      PHISHING EMAILS IN ACTION
                               |
        ---------------------------------------------------
        |             |               |                   |
   Sender Tricks   Link Tricks   Attachment Tricks    Psychological
        |             |               |                   |
  - Spoofed From   - URL Shortener  - PDF w/ link      - Urgency
  - Fake Display   - Redirect Chain - .dot file        - Fake deadline
    Name           - Tracking Pixel - .xlsx + payload  - Account hold
  - BCC hiding                        (regasms.exe)    - Brand trust
        |             |               |                   |
        -------------------------------------------------- 
                               |
                        Credential Harvesting
                         (Fake Login Portal)
                               |
                     Data Sent to Attacker Server
```

---

## Cheat Sheet

| ✅ افعل | ❌ لا تفعل |
|---|---|
| تحقق من الدومين الفعلي وراء اسم العرض | لا تثق باسم العرض فقط |
| استخدم WhereGoes لفحص الروابط المختصرة | لا تنقر على رابط مختصر مباشرة |
| افتح المرفقات في بيئة معزولة فقط | لا تفتح مرفقات غير متوقعة على جهازك |
| افحص الـ Raw Headers للرسالة | لا تعتمد على شكل الرسالة الظاهري فقط |
| لاحظ التناقضات الجغرافية/اللغوية في المستند | لا تتجاهل تفاصيل صغيرة تبدو غير مهمة |
| افصل الروابط (Defang) عند التوثيق | لا تكتب روابط فعالة في التقارير |

---

## Key Takeaways

1. كل رسالة تصيد تعتمد على مزيج من: **الثقة المزيفة + الاستعجال + إخفاء الوجهة الحقيقية**.
2. اسم العرض ليس دليلًا على الهوية — تحقق دائمًا من العنوان الفعلي.
3. الروابط المختصرة وبكسلات التتبع أدوات شائعة لإخفاء النية الحقيقية للرابط.
4. المرفقات غير المعتادة (مثل .dot) أو الملفات التنفيذية المخفية داخل Excel قد تكون حاملة لحمولات خبيثة.
5. صفحات تسجيل الدخول المزيفة تسرق البيانات بغض النظر عن صحتها.
6. الذكاء الاصطناعي جعل رسائل التصيد أكثر إتقانًا — لا تعتمد فقط على الأخطاء الإملائية.

---

## Related Topics

- [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe)
- [Phishing Analysis Tools](https://tryhackme.com/room/phishingemails3tryoe)
- [Phishing Prevention](https://tryhackme.com/room/phishingemails4gkxh)
- [The Greenholt Phish](https://tryhackme.com/room/phishingemails5fgjlzxc)
- [Snapped Phish-ing Line](https://tryhackme.com/room/snappedphishingline)
- [SOC Level 1 Path](https://tryhackme.com/path/outline/soclevel1)
- Email Header Analysis
- Social Engineering Tactics
- Malware Sandboxing (ANY.RUN, Hybrid Analysis)

---

## What I Learned

من خلال تحليل هذه العينات الست، تعلمت أن التصيد الاحتيالي ليس مجرد "رسالة بها خطأ إملائي" كما كنت أظن سابقًا، بل هو منظومة متكاملة من الخداع النفسي والتقني: بدءًا من انتحال هوية المرسل، مرورًا بإخفاء الروابط عبر خدمات الاختصار وسلاسل إعادة التوجيه، وصولًا إلى استغلال المرفقات كوسيلة لتفادي فلاتر الأمان. الأهم أنني أدركت أن **الفحص لا يجب أن يعتمد على "الشكل الظاهري" للرسالة أبدًا**، بل على تحليل تقني حقيقي (Headers, Raw Source, Link Destinations) قبل اتخاذ أي قرار بشأنها — وهذه هي بالضبط عقلية محلل الأمن (SOC Analyst) الذي يجب أن أتحلى بها.
