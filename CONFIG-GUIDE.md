# PDF Toolkit — تغيير محتوى التطبيق من غير بيلد

التطبيق بيقرا الملف ده كل ما يتفتح:
**https://nourgad.github.io/pdf-toolkit-privacy/config.json**

عدّل `config.json` من GitHub (من الموبايل أو الكمبيوتر) ← **Commit changes**.
التغيير بيوصل للناس خلال حوالي 10 دقايق، أول ما يفتحوا التطبيق، ومن غير ما ترفع نسخة جديدة على المتجر.

> لو فيه غلطة في الملف، التطبيق بيتجاهل الجزء الغلط ويكمّل عادي (مش هيقع).
> قبل ما تحفظ، تقدر تتأكد إن الملف سليم على https://jsonlint.com

---

## 1) صفحات التواصل الاجتماعي `social`

كل صفحة بتبقى سطر فيه `id` و `label` و `url`. الـ `id` هو اللي بيحدد شكل الأيقونة ولونها:

`whatsapp` · `facebook` · `instagram` · `tiktok` · `youtube` · `x` · `linkedin` · `telegram` · `snapchat` · `threads` · `website` · `email` · `phone`

```json
{ "id": "instagram", "label": "Instagram", "url": "https://instagram.com/YOUR_PAGE" },
{ "id": "facebook",  "label": "Facebook",  "url": "https://facebook.com/YOUR_PAGE" },
{ "id": "tiktok",    "label": "TikTok",    "url": "https://www.tiktok.com/@YOUR_PAGE" },
{ "id": "youtube",   "label": "YouTube",   "url": "https://youtube.com/@YOUR_CHANNEL" },
{ "id": "phone",     "label": "Call",      "url": "tel:+201040056434" }
```

اللينكات اللي مسموح بيها بس اللي بتبدأ بـ `https://` أو `mailto:` أو `tel:`.
الترتيب في الملف هو نفس ترتيب الأيقونات في التطبيق.

## 2) المناسبات `seasons` (رمضان، العيد، الكريسماس…)

كل مناسبة بتطلع في أول الصفحة الرئيسية **بانر تهنئة** ملوّن، وزينة بتنزل على الشاشة، و**إشعار تهنئة** الساعة 10 الصبح أول يوم فيها.

```json
{
  "id": "ramadan-2027",            // اسم مختلف لكل مناسبة
  "from": "2027-02-07",            // أول يوم
  "to":   "2027-03-08",            // آخر يوم
  "emoji": "🌙",
  "titleEn": "Ramadan Kareem",
  "titleAr": "رمضان كريم 🌙",
  "subEn": "…سطر صغير تحت العنوان",
  "subAr": "…سطر صغير تحت العنوان",
  "colors": ["#1B2A4A", "#6B4E16"], // لونين للبانر
  "decor": "lanterns",             // snow ❄️ · lanterns 🏮 · confetti 🎉 · stars ⭐ · hearts 💖 · none
  "notifyEn": "Ramadan Kareem 🌙",  // إشعار أول يوم (اختياري)
  "notifyAr": "رمضان كريم 🌙",
  "tool": "jpg2pdf"                // اختياري: الضغط على البانر يفتح أداة
}
```

⚠️ مواعيد رمضان والعيدين في الملف **تقريبية**. صحّحها لما الرؤية تتعلن.
(الكومنتات اللي فوق للشرح بس، متحطهاش في الملف الحقيقي.)

## 3) لينك «أعلن معانا» `advertiseUrl`

الزرار اللي في «كل المزايا» ← «أعلن معانا» بيفتح اللينك ده. ممكن يبقى واتساب، أو إيميل `mailto:`، أو Google Form:

```json
"advertiseUrl": "https://wa.me/201040056434?text=Hi%2C%20I%20want%20to%20advertise"
```

## 4) خبر أو إعلان `news`

كارت بيظهر فوق في الرئيسية لحد ما المستخدم يقفله:

```json
"news": [
  { "id": "promo-1", "en": "New: edit the text in your PDFs ✨", "ar": "جديد: عدّل الكلام في ملفاتك ✨", "tool": "edit", "until": "2027-02-01" }
]
```

`tool` بيفتح أداة، و `url` بيفتح لينك (اختار واحد منهم)، و `until` آخر يوم الخبر يظهر فيه.

### أسماء بعض الأدوات اللي تنفع في `tool`
`edit` · `compress-pdf` · `scan2word` · `jpg2pdf` · `sign` · `merge` · `pdf2word` · `word2pdf` · `id-card` · `ocr-photo` · `protect` · `watermark`
