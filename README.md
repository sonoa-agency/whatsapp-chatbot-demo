# ديمو شات بوت واتساب (WhatsApp-Style Chatbot Demo)

محاكاة كاملة لبوت رد آلي لنشاط تجاري بأسلوب محادثة واتساب، ويعمل **100% داخل المتصفح**: بدون خادم، بدون API، بدون أي اعتماديات. الديمو من تطوير [وكالة صُنع](https://sonoa.online)، و**ديمو داخلي بيوضح الشكل والمنطق، مش مشروع عميل**.

![معاينة الديمو](assets/screenshot.png)

**معاينة مباشرة:** https://sonoa-agency.github.io/whatsapp-chatbot-demo/

## إيه اللي بيوضحه؟

- **محرك نوايا (Intent Engine)** بسيط وواضح: كلمات مفتاحية ← رد جاهز، مكتوب بأسلوب يسهل على أي مطور تعديله.
- **تجربة واقعية**: مؤشر "يكتب الآن…"، تأخير يناسب طول الرد، وردود سريعة بأزرار.
- **واجهة عربية RTL** بتصميم واتساب المألوف، فالعميل يرى شكل الخدمة قبل طلبها.
- **نقطة بداية جاهزة**: مثال مبني لصيدلية، ويتحول لأي نشاط (مطعم، عيادة، متجر) بتعديل ملف واحد.
- **بدون أي بنية تحتية**: مفيش سيرفر ولا مفاتيح API، فالملفات كلها ثابتة وتشتغل من أي استضافة.

## التشغيل

افتح `index.html` في المتصفح مباشرة، ولا يحتاج أي تثبيت.

## تحويله لنشاطك التجاري

كل شيء يخص المحتوى في `js/chatbot.js`:

```js
// 1) رسالة الترحيب
var BOT_WELCOME = 'أهلاً بك في …';

// 2) الردود السريعة
var QUICK_REPLIES = ['مواعيد العمل', 'التوصيل', …];

// 3) النوايا: كلمات مفتاحية ورد، أضف أو عدّل بحرية
var INTENTS = [
  { name: 'hours', keywords: ['مواعيد', 'مفتوح'], reply: 'مواعيد عملنا…' },
  …
];
```

الألوان والهوية من متغيرات `:root` في `css/style.css`.

## هيكل المشروع

```
├── index.html        # إطار الهاتف وواجهة المحادثة
├── css/style.css     # تصميم واتساب RTL
├── js/chatbot.js     # محرك النوايا والردود (كل المحتوى هنا)
└── js/app.js         # ربط المحرك بالواجهة (لا تحتاج تعديله)
```

## التقنيات

HTML + CSS + JavaScript عادي، بدون أي مكتبة أو خطوة بناء.

## كيف يتحول هذا لبوت واتساب حقيقي؟

هذا الديمو يعرض تجربة المستخدم فقط. النسخة الإنتاجية تربط نفس منطق النوايا بـ WhatsApp Business API (أو Telegram/Messenger)، تواصل معنا عبر [sonoa.online](https://sonoa.online) لتفاصيل التنفيذ.

## الرخصة

MIT: استخدمه بحرية في مشاريعك.

---

# WhatsApp-Style Chatbot Demo

A complete simulation of a business reply bot in a WhatsApp-style chat, running **100% in the browser**: no server, no API, no dependencies. Built by [Sonoa Agency](https://sonoa.online). This is an **in-house demo that shows the look and the logic, not client work**.

![Demo preview](assets/screenshot.png)

## What it demonstrates

- **A simple, readable intent engine**: keywords to canned replies, written so any developer can edit it.
- **A realistic feel**: a "typing…" indicator, reply delays that follow the reply length, and quick-reply buttons.
- **An Arabic RTL interface** in the familiar WhatsApp layout, so a client sees the service before ordering it.
- **A ready starting point**: the example is built for a pharmacy and turns into any business (restaurant, clinic, store) by editing one file.
- **No infrastructure**: no server and no API keys, just static files that run on any host.

## Running it

Open `index.html` in a browser. Nothing to install.

## Adapting it to your business

Everything about the content lives in `js/chatbot.js`:

```js
// 1) welcome message
var BOT_WELCOME = 'Welcome to …';

// 2) quick replies
var QUICK_REPLIES = ['Opening hours', 'Delivery', …];

// 3) intents: keywords and reply, add or edit freely
var INTENTS = [
  { name: 'hours', keywords: ['hours', 'open'], reply: 'We are open…' },
  …
];
```

Colors and brand come from the CSS variables in `css/style.css`.

## Project structure

```
├── index.html        # phone frame and chat UI
├── css/style.css     # RTL WhatsApp styling
├── js/chatbot.js     # intent engine and replies (all content here)
└── js/app.js         # wires the engine to the UI (no edits needed)
```

## Stack

Plain HTML, CSS and JavaScript. No library, no build step.

## How does this become a real WhatsApp bot?

This demo shows the user experience only. A production version connects the same intent logic to the WhatsApp Business API (or Telegram/Messenger), reach us through [sonoa.online](https://sonoa.online) for the implementation details.

## License

MIT licence: use it freely in your projects.
