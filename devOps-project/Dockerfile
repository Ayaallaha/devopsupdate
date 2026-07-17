# 1. استخدام نسخة Alpine مصغرة لتقليل الحجم وتحسين الأمان
FROM node:20-alpine

# 2. تحديد بيئة العمل داخل الحاوية
WORKDIR /app

RUN apk add --no-cache wget

# 3. نسخ ملفات الحزم أولاً للاستفادة من الكاش وتسريع البناء
COPY package*.json ./

# 4. تثبيت الاعتماديات الخاصة بالإنتاج فقط لتوفير المساحة
RUN npm install --omit=dev

# 5. نسخ كود التطبيق الأساسي ومجلد الواجهات الساكنة
COPY index.js ./
COPY public ./public

# 6. تشغيل الحاوية بمستخدم غير مسؤول (Non-root user) لزيادة الأمان
USER node

# 7. فتح المنفذ المطابق للتطبيق
EXPOSE 8081

# 8. فحص صحة التطبيق
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
CMD wget --quiet --tries=1 --spider http://localhost:8081 || exit 1

# 9. أمر تشغيل التطبيق
CMD [ "node", "index.js" ]