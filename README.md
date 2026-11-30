# 🎄 Archam 2027 — Telegram bot + Mini App

O‘zbekcha interfeys, 3 archa dizayni, 6 bezak, yashirin/anonim tilaklar, shaxsiy havola, PNG story rasmi, ortga hisob, bot xabarlari va admin panel.

## Holat
Private ko‘rish sayti frontendning brauzerda saqlanadigan sinov versiyasi. Haqiqiy Telegram foydalanuvchilari uchun quyidagi Node serverini HTTPS domenda ishga tushiring. Sinov ma’lumotlari haqiqiy bazaga ko‘chmaydi. Bot tokeni kiritilmagan va Telegram bilan jonli sinov hali o‘tkazilmagan.

## Ishga tushirish
Node.js 24 yoki undan yangi versiya. Qo‘shimcha npm paketlari kerak emas.

```sh
cp .env.example .env
# .env faylini o‘zingiz to‘ldiring
npm start
```

BOT_TOKEN: @BotFather bergan token (ommaga yubormang).
BOT_USERNAME: @ belgisiz bot username.
APP_URL: serverning HTTPS manzili, oxirida / bo‘lmasin.
ADMIN_IDS: administratorlarning raqamli Telegram IDlari, vergul bilan ajratiladi.
DATA_DIR: doimiy saqlanadigan papka. SQLite bazasi shu yerda.

@BotFather → /mybots → bot → Bot Settings → Configure Mini App orqali Main Mini App URLni APP_URLga sozlang. Menyu tugmasini server ham sozlaydi. Botga /start yuboring. Main Mini App havolalari `https://t.me/BOT_USERNAME?startapp=TREE_ID` ko‘rinishida.

## Hosting
Bitta Node 24 server yoki Docker konteyner yetarli. PORTni hosting belgilashi mumkin. Docker env qiymatlarini hosting panelida kiriting. `/data`ga doimiy disk ulang. HTTPSni hosting yoki reverse proxy ta’minlasin. Node server frontend va API uchun bir xil originni ishlatadi. Bot polling bilan ishlaydi: bir token bilan faqat bitta nusxa! Oldingi webhook mavjud bo‘lsa Telegram Bot API deleteWebhook bilan olib tashlang. Sitesdagi private sinov URLni Telegram ishlab chiqarish URLi sifatida ishlatmang.

## Tilaklar va xavfsizlik
Ochilish vaqti qat’iy: 2027-01-01 00:00 Asia/Tashkent (2026-12-31 19:00 UTC). Server vaqti ishlatiladi, tilak matni muddatidan oldin APIga chiqarilmaydi. Telegram initData HMAC imzosi va 24 soatlik muddati tekshiriladi. Adminlik faqat serverdagi ADMIN_IDS orqali. Anonimlik archa egasiga nisbatan; tizim spam va bloklash uchun jo‘natuvchi IDni saqlaydi. Shikoyat yuborilgan matnni admin ko‘radi. Bazada tilaklar oddiy matn shaklida: bu end-to-end shifrlash emas.

Bir foydalanuvchidan daqiqasiga 3 tilak, bir archaga 3 tilak, archada jami 200 tilak. Tilak ochilgach egasi uni o‘chirishi, jo‘natuvchini bloklashi yoki shikoyat qilishi mumkin. Admin statistikani va shikoyatlarni ko‘radi, tilak qabul qilishni to‘xtata oladi.

## Xabarlar
Botga /start yuborganlarga yangi bezak xabari va ochilish eslatmasi yuboriladi. Faqat Mini Appni ochish botga yozish ruxsatini bermaydi. Navbat SQLitega yoziladi; vaqtinchalik xatolar 8 martagacha qayta uriniladi. Server qayta ishga tushsa navbat saqlanadi. Telegram cheklovlari sabab xabar aynan 00:00 da yetib kelishi kafolatlanmaydi; tilaklarning ochilishi esa server vaqti bilan ishlaydi.

## Test va foydalanish chegarasi
`npm test` — imzo, eskirgan sessiya, egasi/begona ruxsati, yashirin matn, admin va spam cheklovlari.
Story rasmi PNG sifatida yuklanadi; Telegram storyga qo‘lda joylanadi. Ba’zi Telegram mobil WebViewlarida yuklash uchun tashqi brauzer kerak bo‘lishi mumkin. 200 bezak ustma-ust tushishi mumkin. Keng auditoriyaga chiqarishdan oldin haqiqiy Android/iOS Telegram bilan test qiling. Bazani muntazam zaxiralang; bitta server uchun mo‘ljallangan.

Telegram hujjati: https://core.telegram.org/bots/webapps#validating-data-received-via-the-mini-app
