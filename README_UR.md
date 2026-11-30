# Amna AI — Android Starter Project

یہ مکمل ابتدائی Android Studio پروجیکٹ ہے۔ اس میں:
- Amna AI کے نام سے چیٹ اسکرین
- اردو/English ٹیکسٹ ان پٹ
- فون کی دستیاب Speech Recognition سے آواز کو متن میں بدلنا
- فون کے Text-to-Speech سے جواب پڑھنا
- آف لائن نمونہ جوابات

## APK بنانے کا طریقہ
1. کمپیوٹر پر Android Studio انسٹال کریں۔
2. Android Studio میں **Open** منتخب کرکے اس فولڈر کو کھولیں۔
3. Gradle Sync مکمل ہونے دیں اور اگر SDK انسٹال کرنے کو کہے تو انسٹال کریں۔
4. فون USB سے جوڑیں یا Emulator کھولیں، پھر **Run** دبائیں۔
5. APK بنانے کے لیے **Build → Build Bundle(s) / APK(s) → Build APK(s)** منتخب کریں۔
6. APK عام طور پر `app/build/outputs/apk/debug/app-debug.apk` میں ملے گی۔

## اہم بات
یہ ابھی مکمل طور پر آف لائن starter ہے۔ چیٹ انٹرفیس، voice input اور فون کی TTS سہولت موجود ہے، لیکن حقیقی ChatGPT جیسے جوابات کے لیے backend server درکار ہے۔ API key کو APK میں ہرگز شامل نہ کریں؛ اسے سرور پر secret کے طور پر محفوظ رکھیں۔ سرور کی تیاری اور API اکاؤنٹ/خرچ کے لیے کسی قابلِ اعتماد بڑے کی مدد لیں۔

مائیکروفون کی اجازت صرف اس وقت مانگی جاتی ہے جب آپ 🎙 بٹن دبائیں۔ Speech Recognition فون میں دستیاب سروس اور زبان کی سپورٹ پر منحصر ہے۔
