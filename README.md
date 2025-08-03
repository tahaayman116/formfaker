# FormFaker - أداة اختبار النماذج المتقدمة

## 🚀 نظرة عامة

FormFaker هي أداة متقدمة لاختبار النماذج وإرسال البيانات الوهمية. تدعم جميع أنواع النماذج بما في ذلك Google Forms، نماذج HTML العادية، وGoogle Apps Script.

## ✨ المميزات

### 🎯 دعم شامل للنماذج
- **Google Forms** - دعم كامل مع كشف تلقائي للنوع
- **Google Apps Script** - إرسال مباشر للـ endpoints
- **نماذج HTML العادية** - دعم جميع أنواع النماذج التقليدية
- **APIs مختلفة** - يعمل مع أي endpoint يقبل POST requests

### 🔧 حقول ديناميكية
- **17 نوع مختلف من البيانات:**
  - اسم، بريد إلكتروني، رقم هاتف
  - عنوان، شركة، وظيفة، عمر
  - تاريخ، رقم، نص، رسالة
  - مدينة، دولة، موقع ويب
  - رقم هوية مصري، رقم بطاقة ائتمان
  - حقول مخصصة

### ⚡ تقنيات إرسال متقدمة
- **Iframe Submission** - الطريقة الأكثر موثوقية
- **Direct Fetch** - إرسال مباشر مع no-cors
- **XMLHttpRequest** - طريقة تقليدية موثوقة
- **تجربة تلقائية** - إذا فشلت طريقة، يجرب الأخرى

### ⏱️ تحكم دقيق في التوقيت
- **تأخير قابل للتخصيص** بالميللي ثانية
- **عداد تنازلي** للتأخير الطويل
- **إحصائيات مفصلة** لكل طلب
- **تتبع الوقت الإجمالي** ومتوسط الوقت

### 📊 تتبع مفصل
- **سجل مباشر** لجميع العمليات
- **شريط تقدم** مرئي
- **إحصائيات النجاح/الفشل**
- **معدل النجاح** بالنسبة المئوية

## 🎨 التصميم

- **واجهة عصرية** بتصميم Material Design
- **أشكال هندسية متحركة** في الخلفية
- **دعم اللغة العربية** مع RTL layout
- **تصميم متجاوب** يعمل على جميع الأجهزة

## 🚀 كيفية الاستخدام

### التشغيل المحلي

1. **استنسخ المشروع:**
```bash
git clone https://github.com/yourusername/formfaker.git
cd formfaker
```

2. **شغل خادم محلي:**
```bash
# باستخدام Node.js
node -e "const http = require('http'); const fs = require('fs'); const path = require('path'); const server = http.createServer((req, res) => { let filePath = '.' + req.url; if (filePath === './') filePath = './index.html'; const extname = String(path.extname(filePath)).toLowerCase(); const mimeTypes = { '.html': 'text/html', '.js': 'text/javascript', '.css': 'text/css' }; const contentType = mimeTypes[extname] || 'application/octet-stream'; fs.readFile(filePath, (error, content) => { if (error) { res.writeHead(404); res.end('File not found'); } else { res.writeHead(200, { 'Content-Type': contentType }); res.end(content, 'utf-8'); } }); }); server.listen(8000, () => console.log('Server running at http://localhost:8000/'));"

# أو باستخدام Python
python -m http.server 8000

# أو باستخدام Live Server
npx live-server --port=8000
```

3. **افتح المتصفح:**
```
http://localhost:8000
```

### خطوات الاستخدام

1. **أدخل رابط النموذج** في حقل "رابط الهدف"
2. **اضبط الإعدادات:**
   - عدد الطلبات المطلوب إرسالها
   - التأخير بين كل طلب (بالميللي ثانية)
3. **أضف الحقول المطلوبة:**
   - اضغط "+ إضافة حقل"
   - أدخل اسم الحقل (مثل: name, email, phone)
   - اختر نوع البيانات
   - (اختياري) أدخل قيمة مخصصة
4. **اضغط "بدء الإرسال"**
5. **راقب التقدم** في السجل وشريط التقدم

## 🔧 التقنيات المستخدمة

- **HTML5** - هيكل الصفحة
- **CSS3** - التصميم والأنيميشن
- **Vanilla JavaScript** - المنطق والوظائف
- **Google Fonts** - الخطوط العربية
- **Modern Fetch API** - طلبات الشبكة
- **FormData & URLSearchParams** - تكويد البيانات

## 📁 هيكل المشروع

```
formfaker/
├── index.html          # الصفحة الرئيسية
├── style.css          # ملف التصميم
├── script.js          # منطق التطبيق
├── README.md          # وثائق المشروع
└── LICENSE           # رخصة المشروع
```

## 🛠️ تطوير المشروع

### متطلبات التطوير
- متصفح حديث يدعم ES6+
- خادم محلي لتجنب قيود CORS
- محرر نصوص أو IDE

### إضافة ميزات جديدة
1. **أنواع بيانات جديدة:** أضف في دالة `getFieldTypes()`
2. **طرق إرسال جديدة:** أضف في دالة `sendData()`
3. **تحسينات UI:** عدل في `style.css`

## 🤝 المساهمة

نرحب بالمساهمات! يرجى:

1. Fork المشروع
2. إنشاء branch جديد (`git checkout -b feature/amazing-feature`)
3. Commit التغييرات (`git commit -m 'Add amazing feature'`)
4. Push للـ branch (`git push origin feature/amazing-feature`)
5. فتح Pull Request

## 📄 الرخصة

هذا المشروع مرخص تحت رخصة MIT - انظر ملف [LICENSE](LICENSE) للتفاصيل.

## 👨‍💻 المطور

تم تطوير هذا المشروع بواسطة **tahaayman**

## 🙏 شكر وتقدير

- شكر خاص لجميع المساهمين في المشروع
- مكتبات الخطوط من Google Fonts
- إلهام التصميم من Material Design

## 📞 التواصل

إذا كان لديك أي أسئلة أو اقتراحات، لا تتردد في فتح issue أو التواصل معنا.

---

⭐ إذا أعجبك المشروع، لا تنس إعطاؤه نجمة على GitHub!
