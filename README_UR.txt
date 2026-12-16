# Cita España Alert Bot — موجودہ بیس پیکج

## اہم حقیقت
یہ ZIP آپ کی موجودہ فائلوں کو صاف ناموں کے ساتھ پیک کرتی ہے۔ موجودہ سرچ انجن صرف محفوظ کیے گئے ایک کلائنٹ کے منتخب صوبے/ایک دفتر کو چیک کرتا ہے؛ یہ ابھی پورے اسپین کے تمام صوبوں اور تمام پولیس دفاتر کی مکمل نگرانی نہیں کرتا۔ اس لیے اسے "All Spain live scanner" سمجھ کر استعمال نہ کریں۔

## Render پر لگانے کا طریقہ
1. ZIP کھولیں اور اس کے اندر کی تمام فائلیں اپنے GitHub ریپوزٹری کے مین فولڈر میں اپ لوڈ کریں۔
2. Render میں اسی GitHub ریپوزٹری سے Web Service deploy کریں۔
3. Build Command: `pip install -r requirements.txt`
4. Start Command: `gunicorn --workers 1 --threads 4 --timeout 120 bot:app`
5. Environment Variables:
   - `BOT_TOKEN` = اپنے Telegram bot کا token (کسی کو نہ بھیجیں)
   - `ADMIN_ID` = اپنا Telegram numeric user ID
   - `DATABASE_URL` = Render PostgreSQL کی Internal Database URL
   - `BOT_URL` = آپ کی Render service کا public URL، اگر webhook استعمال کرنا ہو
   - `MONITOR_INTERVAL_SECONDS` = کم از کم 900 (15 منٹ)

## Telegram استعمال
`/start`, `/addprofile`, `/viewclients`, `/monitor ID`, `/stopmonitor`, `/checknow`, `/health`

## لازمی نوٹ
- `/monitor ID` صرف اس کلائنٹ کے منتخب صوبے پر چلتا ہے۔
- موجودہ کوڈ میں polling کا کم از کم وقفہ 15 منٹ ہے۔
- نئی دستیابی اگلی کامیاب سرچ پر ہی معلوم ہو سکتی ہے؛ فوری/اسی سیکنڈ الرٹ کی ضمانت نہیں۔
- CAPTCHA اور آخری بکنگ دستی طور پر مکمل کریں؛ بوٹ انہیں bypass یا خودکار طور پر حل نہیں کرتا۔
- کلائنٹ کا NIE/پاسپورٹ، فون اور ای میل حساس معلومات ہیں۔ انہیں صرف اجازت کے ساتھ استعمال کریں، Telegram چیٹ میں غیر ضروری طور پر شیئر نہ کریں، اور PostgreSQL/اکاؤنٹ کی رسائی محفوظ رکھیں۔
- اس ZIP میں all-province/all-office scanning کا دعویٰ یا غیر آزمودہ تبدیلی شامل نہیں کی گئی۔
