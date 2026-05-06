# 🌸 RORO HAND MED - دليل الرفع على السيرفر

## هيكل المشروع
```
roro-handmade/
├── backend/          ← الباك اند (Node.js + MongoDB)
│   ├── server.js
│   ├── .env
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── uploads/      ← صور المنتجات
└── frontend/         ← الفرونت اند
    ├── index.html    ← الموقع الرئيسي
    └── admin.html    ← لوحة الأدمن
```

---

## 🚀 الرفع على Render.com (مجاني 100%)

### الخطوة 1 - رفع الكود على GitHub
```bash
cd roro-handmade
git init
git add .
git commit -m "first commit"
# افتحي GitHub وعملي repo جديد اسمه roro-handmade
git remote add origin https://github.com/اسمك/roro-handmade.git
git push -u origin main
```

### الخطوة 2 - MongoDB Atlas (مجاني)
1. روحي على https://www.mongodb.com/atlas
2. عملي حساب مجاني
3. عملي Cluster جديد (اختاري M0 Free)
4. في Network Access: اضيفي IP: 0.0.0.0/0
5. في Database Access: عملي يوزر وباسورد
6. اضغطي Connect → Drivers → انسخي الـ Connection String
   مثال: `mongodb+srv://username:password@cluster.mongodb.net/roro-handmade`

### الخطوة 3 - رفع الباك اند على Render
1. روحي على https://render.com وعملي حساب
2. New → Web Service
3. اربطي مع الـ GitHub repo
4. **الإعدادات:**
   - Root Directory: `backend`
   - Build Command: `npm install`
   - Start Command: `npm start`
5. في **Environment Variables** اضيفي:
   ```
   MONGODB_URI = mongodb+srv://....(رابط الأطلس)
   JWT_SECRET = roro_handmade_2024_secret_super_key
   ADMIN_USERNAME = admin
   ADMIN_PASSWORD = roro2024
   NODE_ENV = production
   PORT = 5000
   ```
6. اضغطي Deploy!
7. هتاخدي رابط زي: `https://roro-handmade.onrender.com`

### الخطوة 4 - رفع الفرونت اند على Netlify (مجاني)
1. روحي على https://netlify.com
2. سجلي دخول بـ GitHub
3. New site → Import from Git → اختاري الـ repo
4. **Build settings:**
   - Base directory: `frontend`
   - Publish directory: `frontend`
   - Build command: (اتركيه فاضي)
5. اضغطي Deploy!

### الخطوة 5 - وصّلي الفرونت بالباك
في ملف `frontend/index.html` و `frontend/admin.html`
غيري السطر ده:
```javascript
const API = 'http://localhost:5000/api';
```
لـ:
```javascript
const API = 'https://roro-handmade.onrender.com/api';
```

---

## ⚙️ التشغيل المحلي (للتجربة)

### تثبيت الـ Dependencies
```bash
cd backend
npm install
```

### تشغيل السيرفر
```bash
npm start
# أو للـ development:
npm run dev
```

### فتح الموقع
- افتحي `frontend/index.html` في المتصفح
- لوحة الأدمن: `frontend/admin.html`

---

## 🔐 بيانات الدخول للأدمن
- **Username:** admin
- **Password:** roro2024

> ⚠️ **مهم:** غيري الباسورد في ملف `.env` قبل الرفع على السيرفر!

---

## 📱 مميزات الموقع
- ✅ تصميم بناتي جميل مع ألوان وردية
- ✅ عربي/إنجليزي بزر تبديل
- ✅ الموقع يفضل شغال حتى لو مفيش إنترنت (demo mode)
- ✅ لوحة أدمن كاملة لإدارة المنتجات والأقسام
- ✅ رفع صور للمنتجات
- ✅ فلترة بالأقسام
- ✅ مودال عرض المنتج
- ✅ زر طلب على واتساب مباشرة

---

## 📞 تعديل رقم الواتساب
في `frontend/index.html` دوري على:
```javascript
https://wa.me/201000000000
```
وغيريه برقمك الحقيقي (كود البلد + الرقم بدون +)
مثال مصر: `https://wa.me/201012345678`
