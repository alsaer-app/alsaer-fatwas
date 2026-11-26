# alsaer-fatwas

بيانات فتاوى الشيخ عبد العزيز بن باز رحمه الله التي يحمّلها تطبيق «السائر إلى الله» (Alsaer) عند الحاجة: https://github.com/alsaer-app/alsaer

Data files that the Alsaer Android app downloads on demand. This repository holds data only, no app code.

## المحتوى / Contents
- `index.json`: الفئات وبصمة sha256 لكل ملف (الحقل `h`) وإصدار البيانات (`v`).
- `search.json`: فهرس البحث.
- `f000.json` ... `f131.json`: نصوص الفتاوى (19,727 فتوى).

التطبيق يرفض أي ملف لا تطابق بصمته القيمة الموجودة في `index.json`. لا تعدّل الملفات يدويًا.
The app rejects any file whose sha256 does not match `index.json`. Do not edit files by hand.

## المصدر والحقوق / Source and rights
- النصوص من الموقع الرسمي https://binbaz.org.sa لمؤسسة الشيخ عبد العزيز بن باز الخيرية، والحقوق لأصحابها. قائمة الفتاوى مأخوذة من بيانات تطبيق التقوى https://github.com/rn0x/altaqwaa-android.
- لم نحصل على إذن مكتوب بإعادة النشر ولا ترخيص موثّق للبيانات. لذلك لا يحمل هذا المستودع ملف ترخيص.
- نحذف المحتوى فورًا بطلب من أصحاب الحقوق: cvgj62240@gmail.com
- الصوت لا يُستضاف هنا؛ يُبثّ من خوادم خارجية مصدرها binbaz.org.sa.

Texts come from https://binbaz.org.sa (Sheikh Abdulaziz ibn Baz Charitable Foundation). No written permission to redistribute and no documented data licence is held, so this repository ships no licence file. Rights holders can request removal at cvgj62240@gmail.com and the content will be removed promptly.

## التوليد / Generation
`tools/build_fatwas.py` و`tools/pin_fatwas.py` في مستودع التطبيق.
