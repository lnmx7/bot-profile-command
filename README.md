# Bot Profile Command — Change Name & Avatar (Owner Only)

> A /botprofile slash command that changes the bot's name and avatar from Discord, owner only. It accepts an uploaded image or a link, validates the name and the image (type and size) before sending, and if anything goes wrong (like changing the name too fast) it tells you what the error is instead of crashing the bot. Works without the Message Content Intent, a newer and safer replacement for the old +setname and +setavatar commands.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/bot-profile-command)

**Language:** JavaScript  
`Discord` `Discord.js` `Slash Commands` `Bot Profile` `Avatar` `Username` `Owner Only` `Error Handling` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `botprofile.js` file inside the `commands` folder of your bot project (same style as other commands: it exports `data` and `execute`)
2. Leave it as is to use the application owner automatically, or put your ID in `OWNER_IDS` like `['123456789012345678']` (you can add more than one)
3. Make sure your project registers slash commands and calls `execute(interaction)` in the `interactionCreate` event, then start with {{Run command}}
4. Use `/botprofile name` to change the name and `/botprofile avatar` to change the picture (upload an image or give a direct link)
5. It needs no special intents, and no `+` prefix or Message Content Intent like the old code
6. Discord limits name and avatar changes to a few per hour, so if you hit the limit the command tells you instead of crashing the bot
7. Errors never stop the project: the command catches every error and replies with it, and the end of the file has a global safety net that logs any unexpected error to the console

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `botprofile.js` داخل مجلد `commands` في مشروع البوت (نفس طريقة بقية الأوامر: يصدّر `data` و`execute`)
2. اتركه كما هو ليأخذ مالك التطبيق تلقائياً، أو ضع ايديك في `OWNER_IDS` مثل `['123456789012345678']` (تقدر تحط أكثر من ايدي)
3. تأكد إن مشروعك يسجّل أوامر السلاش ويستدعي `execute(interaction)` في حدث `interactionCreate`، ثم شغّل {{أمر التشغيل}}
4. استخدم `/botprofile name` لتغيير الاسم، و`/botprofile avatar` لتغيير الصورة (ارفع صورة أو حط رابط مباشر)
5. لا يحتاج أي Intent خاص، ولا تحتاج بادئة `+` ولا Message Content Intent مثل الكود القديم
6. ديسكورد يحدّ تغيير الاسم والصورة بعدد مرات قليل في الساعة، فإذا وصلت للحد يقولك الأمر بدل ما يفصل البوت
7. الأخطاء لا تطفّي المشروع: الأمر يمسك كل خطأ ويرد عليك به، وآخر الملف فيه حماية عامة تسجّل أي خطأ غير متوقع في الكونسول

## 💻 Code

See [`botprofile.js`](botprofile.js).

## 📝 بالعربي

**كود أمر تغيير اسم وصورة البوت (للمالك فقط)**

أمر سلاش /botprofile لتغيير اسم البوت وصورته من ديسكورد، للمالك فقط. يقبل صورة مرفوعة أو رابط، ويفحص الاسم والصورة (النوع والحجم) قبل الإرسال، ولو صار أي خطأ (مثل تغيير الاسم بسرعة) يقولك شو الخطأ بدل ما يطفّي البوت. يشتغل بدون Message Content Intent، وهو بديل أحدث وأأمن لأوامر +setname و+setavatar القديمة.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/bot-profile-command/releases)
