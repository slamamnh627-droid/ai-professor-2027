# AI Professor 2027 — Autonomous Agent

مشروع جاهز للرفع على GitHub والنشر مباشرةً على **Vercel** أو **Railway** أو **Render**، بدون الحاجة لتعديل أي رابط في الكود.

كل ما تحتاجه هو إضافة متغير البيئة `GEMINI_API_KEY` فقط!

## هيكل المشروع

```text
ai-professor-2027/
├── api/
│   └── gemini/
│       └── [model].js   # دالة Serverless للنشر على Vercel
├── public/
│   └── index.html       # واجهة التطبيق الكاملة
├── server.js            # خادم Express للنشر على Railway / Render / محلياً
├── package.json         # تعريف المشروع والاعتماديات
├── vercel.json          # إعدادات التوجيه على Vercel
├── .env.example         # مثال لمتغيرات البيئة
├── .gitignore           # يمنع رفع .env و node_modules
└── README.md            # دليل التشغيل
```

## الخطوة 1: الرفع على GitHub

1. أنشئ مستودعاً (Repository) جديداً على GitHub (مثلاً: `ai-professor-2027`).
2. ارفع محتويات هذا المجلد داخل المستودع (عبر الموقع **Upload files** أو باستخدام Git):
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/USERNAME/ai-professor-2027.git
   git push -u origin main
   ```

## الخطوة 2: النشر وإضافة مفتاح API

### الخيار الأسرع: Vercel (مجاني)
1. ادخل إلى [vercel.com](https://vercel.com) وسجّل بحساب GitHub.
2. اضغط **Add New → Project** واختر المستودع `ai-professor-2027`.
3. في قسم **Environment Variables** أضف:
   - **Key:** `GEMINI_API_KEY`
   - **Value:** مفتاح Gemini API الخاص بك
4. اضغط **Deploy**.
5. افتح الرابط الذي سيظهر لك — سيعمل التطبيق مباشرةً مع الواجهة والـ API معاً!

### خيار بديل: Railway أو Render (مجاني/تجريبي)
1. اربط المستودع `ai-professor-2027` بالمنصة.
2. أمر التشغيل الافتراضي هو `npm start` (يشغّل `server.js`).
3. أضف متغير البيئة:
   - `GEMINI_API_KEY` = مفتاح Gemini API الخاص بك
4. اضغط **Deploy**.

## التشغيل المحلي (اختياري)

```bash
npm install
cp .env.example .env
# ضع مفتاحك داخل ملف .env
GEMINI_API_KEY=your_key_here npm start
```
ثم افتح المتصفح على: `http://localhost:3000`
