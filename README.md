# CART3R AI Voice — Android PWA + Python API

## ما الذي يقدمه؟
- محادثة نصية مع OpenAI Responses API.
- إدخال صوتي من متصفح الهاتف عبر Web Speech API.
- قراءة الرد بصوت الجهاز عبر SpeechSynthesis.
- واجهة عربية داكنة قابلة للإضافة إلى الشاشة الرئيسية كتطبيق PWA.
- مفتاح API يبقى على الخادم ولا يُرسل إلى المتصفح.

## مهم قبل البدء
الميكروفون في المتصفحات يحتاج إلى HTTPS (أو localhost). لذلك للوصول من هاتف Android، انشر الخادم على استضافة تدعم HTTPS. لا تفتح عنوان LAN عادي مثل `http://192.168...` وتتوقع أن يعمل الميكروفون.

## النشر السهل على Render
1. أنشئ حساباً في Render وارفع هذا المجلد إلى مستودع GitHub خاص.
2. في Render اختر **New > Blueprint** واربط المستودع. سيقرأ `render.yaml`.
3. في إعدادات الخدمة أضف قيمة `OPENAI_API_KEY` من صفحة مفاتيح API في OpenAI Platform.
4. انتظر اكتمال النشر وافتح رابط HTTPS الذي يعطيك Render.
5. افتح الرابط في Google Chrome على Android.
6. اسمح للمتصفح باستخدام الميكروفون عند الطلب.
7. من قائمة Chrome اختر **Add to Home screen** أو **Install app**.

يمكنك بدلاً من Blueprint إنشاء Web Service يدوياً:
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
- Environment variables: `OPENAI_API_KEY` و `OPENAI_MODEL`

## تشغيل محلي على الكمبيوتر
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
source .venv/bin/activate
pip install -r requirements.txt
```
انسخ `.env.example` إلى `.env` وأضف مفتاح API، ثم:
```bash
uvicorn main:app --reload
```
افتح http://127.0.0.1:8000 على الكمبيوتر. هذا العنوان localhost مناسب لاختبار الميكروفون على نفس الجهاز إذا كان المتصفح يدعم Web Speech API.

## الصوت على Android
- يفضل Google Chrome المحدث.
- يجب أن يكون رابط التطبيق HTTPS.
- امنح إذن الميكروفون.
- تعرف الكلام يعتمد على دعم المتصفح وخدمات التعرف الصوتي في الجهاز/الشبكة؛ إذا لم يدعم المتصفح الميزة يبقى إرسال النص متاحاً.
- نطق الرد يعتمد على الأصوات العربية المثبتة على Android. قد تختلف جودة/لهجة الصوت حسب الجهاز.
- زر الصوت يشغل أو يوقف قراءة الردود.

## الأمان
- لا تضع مفتاح API داخل `index.html` أو JavaScript.
- لا ترفع `.env` إلى GitHub.
- لا تشارك مفتاح API مع أحد.
- راقب استخدام API والإنفاق من لوحة OpenAI.
- هذا نموذج أولي؛ قبل نشره للجمهور أضف تسجيل دخول، تحديد معدل الطلبات، وحدود استخدام لكل مستخدم.

## الملفات
- `main.py`: خادم FastAPI ونقطة API.
- `static/index.html`: واجهة المحادثة والصوت.
- `static/manifest.json`: تعريف تطبيق PWA.
- `static/sw.js`: Service Worker أساسي.
- `static/icon.svg`: أيقونة التطبيق.
- `render.yaml`: إعداد نشر Render.
