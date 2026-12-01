# 🎄 Archam 2027 — Telegram bot + Mini App

O‘zbekcha interfeys, 3 archa dizayni, 6 bezak, yashirin/anonim tilaklar, shaxsiy havola, PNG story rasmi, ortga hisob, bot xabarlari va admin panel.

## Holat
Private ko‘rish sayti frontendning brauzerda saqlanadigan sinov versiyasi. Haqiqiy Telegram foydalanuvchilari uchun quyidagi Node serverini HTTPS domenda ishga tushiring. Sinov ma’lumotlari haqiqiy bazaga ko‘chmaydi. Bot tokeni kiritilmagan va Telegram bilan jonli sinov hali o‘tkazilmagan.

## Ishga tushirish
Node.js 24 yoki undan yangi versiya. PostgreSQL ulanishi uchun `pg` paketi ishlatiladi.

```sh
cp .env.example .env
# .env faylini o‘zingiz to‘ldiring
npm install
npm start
```

BOT_TOKEN: @BotFather bergan token (ommaga yubormang).
BOT_USERNAME: @ belgisiz bot username.
APP_URL: serverning HTTPS manzili, oxirida / bo‘lmasin.
ADMIN_IDS: administratorlarning raqamli Telegram IDlari, vergul bilan ajratiladi.
DATABASE_URL: Supabase loyihangizdagi PostgreSQL ulanish manzili. Server uchun Session pooler URI’dan foydalaning.
DATABASE_SSL: TLS ulanishini yoqadi (odatda `true`).
DB_POOL_SIZE: PostgreSQL ulanishlari soni (standart `3`).

@BotFather → /mybots → bot → Bot Settings → Configure Mini App orqali Main Mini App URLni APP_URLga sozlang. Menyu tugmasini server ham sozlaydi. Botga /start yuboring. Main Mini App havolalari `https://t.me/BOT_USERNAME?startapp=TREE_ID` ko‘rinishida.

## Hosting
Node 24 server yoki Docker konteyner va Supabase loyihasi kerak. Supabase Connect bo‘limidan PostgreSQL Session pooler manzilini oling; parolni `.env`dagi `DATABASE_URL`ga kiriting (parolda maxsus belgilar bo‘lsa, URL formatida kodlang). Render kabi hostingda bu qiymatni Environment Variables/Secrets bo‘limida saqlang. Publishable/anon kalit PostgreSQL parolining o‘rnini bosmaydi; `DATABASE_URL`ni hech kimga yubormang. Jadvallar va indekslar server birinchi ishga tushganda avtomatik yaratiladi. HTTPSni hosting yoki reverse proxy ta’minlasin. Node server frontend va API uchun bir xil originni ishlatadi. Bot polling bilan ishlaydi: bir token bilan faqat bitta nusxa! Oldingi webhook mavjud bo‘lsa Telegram Bot API deleteWebhook bilan olib tashlang. Sitesdagi private sinov URLni Telegram ishlab chiqarish URLi sifatida ishlatmang.

## Tilaklar va xavfsizlik
Ochilish vaqti qat’iy: 2027-01-01 00:00 Asia/Tashkent (2026-12-31 19:00 UTC). Server vaqti ishlatiladi, tilak matni muddatidan oldin APIga chiqarilmaydi. Telegram initData HMAC imzosi va 24 soatlik muddati tekshiriladi. Adminlik faqat serverdagi ADMIN_IDS orqali. Anonimlik archa egasiga nisbatan; tizim spam va bloklash uchun jo‘natuvchi IDni saqlaydi. Shikoyat yuborilgan matnni admin ko‘radi. Bazada tilaklar oddiy matn shaklida: bu end-to-end shifrlash emas.

Bir foydalanuvchidan daqiqasiga 3 tilak, bir archaga 3 tilak, archada jami 200 tilak. Tilak ochilgach egasi uni o‘chirishi, jo‘natuvchini bloklashi yoki shikoyat qilishi mumkin. Admin statistikani va shikoyatlarni ko‘radi, tilak qabul qilishni to‘xtata oladi.

## Xabarlar
Botga /start yuborganlarga yangi bezak xabari va ochilish eslatmasi yuboriladi. Faqat Mini Appni ochish botga yozish ruxsatini bermaydi. Navbat Supabase PostgreSQL bazasiga yoziladi; vaqtinchalik xatolar 8 martagacha qayta uriniladi. Server qayta ishga tushsa navbat saqlanadi. Telegram cheklovlari sabab xabar aynan 00:00 da yetib kelishi kafolatlanmaydi; tilaklarning ochilishi esa server vaqti bilan ishlaydi.

## Test va foydalanish chegarasi
`npm test` — imzo, eskirgan sessiya, egasi/begona ruxsati, yashirin matn, admin va spam cheklovlari.
Story rasmi PNG sifatida yuklanadi; Telegram storyga qo‘lda joylanadi. Ba’zi Telegram mobil WebViewlarida yuklash uchun tashqi brauzer kerak bo‘lishi mumkin. 200 bezak ustma-ust tushishi mumkin. Keng auditoriyaga chiqarishdan oldin haqiqiy Android/iOS Telegram bilan test qiling. Bazani muntazam zaxiralang; bitta server uchun mo‘ljallangan.

Telegram hujjati: https://core.telegram.org/bots/webapps#validating-data-received-via-the-mini-app

# v2 — O‘yinlar va kengaytirilgan admin panel

## Uchta o‘yin
- **Sovg‘alarni tut:** 30 soniya, barmoq/sichqoncha yoki klaviaturaning chap-o‘ng tugmalari bilan. Sovg‘a +10, muz −15 ball.
- **Juftini top:** 60 soniyada 12 kartadan 6 juft topish. Kamroq yurish va tezroq yakunlash ko‘proq ball beradi.
- **Archani bezat:** 8 bezak ketma-ketligini 6 soniya kuzatib, yoddan qaytarish. To‘g‘ri bezak uchun 20 ball.

Har 5 ballga 1 qor parchasi, bitta o‘yinda ko‘pi bilan 30. Standart kunlik limit 150, kun Toshkent vaqti bilan 00:00 da yangilanadi. Ball va mukofotlarni server hisoblaydi, bir sessiyaga ikki marta mukofot yozilmaydi. Aloqa uzilsa natijani qayta yuborish tugmasi bor. Bir foydalanuvchida bir vaqtda bitta faol o‘yin. O‘yindan chiqish yoki ilovani yopish raundni saqlamaydi.

Do‘konda ⛄ (40), 🔮 (60), 🦌 (90) bezaklari bor. Olingan bezaklar tilak yozish formasida paydo bo‘ladi. Kunlik va barcha vaqt reytingida har o‘yin bo‘yicha eng yaxshi 30 natija ko‘rsatiladi. Telegram ismi reytingda ko‘rinadi. Mukofotlar virtual, pulga almashtirilmaydi.

## Admin panelni ochish
1. `.env` ichida `ADMIN_IDS=123456789` yozing (raqamli Telegram ID; bir nechta admin uchun vergul bilan).
2. Serverni qayta ishga tushiring.
3. Botga `/admin` yuboring va Mini App tugmasini bosing. Yoki Mini App pastidagi **Admin panel** tugmasini bosing.

Admin huquqi URL yoki brauzer tugmasi orqali berilmaydi: server Telegram imzosini va ADMIN_IDSni tekshiradi. Sinov saytida **Admin panelni ko‘rish** faqat bo‘sh namoyish interfeysi.

## Admin bo‘limlari
- **Umumiy:** foydalanuvchilar, 24 soatda faollar, archalar, tilaklar, o‘yin natijalari, shikoyatlar, bloklanganlar va xabarlar navbati.
- **Foydalanuvchilar:** ism/ID bilan qidirish, sahifalash, sabab bilan bloklash va blokdan chiqarish. Adminni bloklab bo‘lmaydi.
- **Archalar:** ism/ID bilan qidirish, nomini tuzatish, yashirish va qayta ko‘rsatish. Yashirish ma’lumotlarni o‘chirmaydi.
- **Shikoyatlar:** shikoyat matnini ko‘rish, shikoyatni yopish, tilakni o‘chirish yoki yuboruvchini bloklash. Boshqa yashirin tilaklar matni ochilmaydi.
- **Natijalar:** o‘yin natijasi va mukofoti, shubhali natijani bekor qilish. Sarflangan mukofot bekor qilinsa balans manfiy bo‘lishi mumkin, keyingi o‘yinlar uni to‘ldiradi.
- **Sozlamalar:** o‘yinlarni alohida yoqish/o‘chirish, mukofot va spam limitlari, tilak qabul qilishni to‘xtatish, Mini App uchun e’lon.
- **Xabarlar:** navbatdagi xabar, urinishlar soni va qayta navbatga qo‘yish. Ommaviy xabar yuborish bu versiyaga kiritilmagan.
- **Amallar tarixi:** admin, amal, obyekt, vaqt va tafsilot. Boshqaruv amallari tasdiqlanadi va jurnalga yoziladi.
- Jadvalning joriy sahifasini CSVga yuklash mumkin.

## Eski versiyani yangilash
SQLite ishlatgan oldingi serverdan ko‘chayotgan bo‘lsangiz, eski `.env` va `data/archam.sqlite` zaxira nusxasini saqlang. SQLite ichidagi ma’lumotlar Supabase’ga avtomatik ko‘chmaydi; yangi jadvallar bo‘sh yaratiladi. Serverni yangilagandan so‘ng `npm install`, `.env`da `DATABASE_URL`ni to‘ldirib, `npm start` qiling.

## Tekshiruv va amaliy chegaralar
Testlar: kirish imzosi, ruxsatlar, yashirin tilaklar, o‘yin voqealarini tekshirish, mukofotni ikki marta yozmaslik, do‘kon, kunlik limit, admin amallari, eski ma’lumotlarni saqlash. Brauzerda uchala o‘yin va 390px mobil admin interfeysi tekshirildi. Haqiqiy Telegram Android/iOS va jonli bot xabarlari token bo‘lmagani uchun tekshirilmagan.

Server o‘yin harakatlari va vaqtlarini tekshiradi, lekin brauzer o‘yinlari avtomatlashtirishdan to‘liq himoyalanmagan. Bu virtual bezaklar uchun ko‘ngilochar tizim; pul yoki qimmat sovrinlar berish uchun ishlatmang. Sahifa fon rejimida tursa animatsiya/to‘plangan ball kamayishi mumkin. Browser preview balansi faqat shu brauzerda saqlanadi va server balansiga ko‘chmaydi.
