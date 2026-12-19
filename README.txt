صوف بلدي / SOUF BELDI — one-page site
=====================================

Files
  index.html      the whole page (HTML + CSS + JS in one file)
  img/            photos used by the page
  video/          put the ad film here as ad.mp4 (see video/README.txt)

The film comes first
  The video player is in the hero, beside the headline, before anything else.
  His closing line sits under it in Arabic, English and French:
  «تواصل معانا وحنا فالخدمة ديالك، من أجل راحتك وراحة بالك.»

The offer on the page
  A free 100% natural wool pillow with every order over 2,000 MAD, in three
  places: a stamp under the hero facts, a stamp in the order column beside the
  form, and one line under the five product cards. Typographic only, no pillow
  photo. If the threshold or the wording changes, edit those three blocks.

Five product lines
  1. Wool mattresses (فراش الصوف الطبيعي)
  2. Wool clothing in a timeless design (ملابس صوف بتصميم الزمن الجميل)
  3. Wool blankets (بطانيات صوفية)
  4. Wool rugs (سجادات صوفية)
  5. Natural leather cushions (مخدات من الجلد الطبيعي)
  Wool stays the heart of the brand — four of the five lines are wool — and the
  leather is presented as the same idea of honest natural materials. Three cards
  have no photo yet: blankets (PHOTO SLOT 12), rugs (PHOTO SLOT 13) and leather
  (PHOTO SLOT 11) are marked placeholder blocks. No price, size list, knot count,
  region of origin or tanning claim is made for any of them — sizes, patterns,
  colours and details are settled on WhatsApp.

Filling claim
  Stated in three places (hero facts, mattress card, benefits card): 100% pure
  natural wool filling, no foam, no synthetic filling, in Arabic, English and
  French. Confirmed by him; edit the three places together if it ever changes.

Order flow — one path only
  Every order button on the page (header, product cards, floating button)
  jumps to the form at #order. The form composes a complete WhatsApp message
  — product, size, name, city, country, notes (+ phone if given) — and opens
  WhatsApp to 06 61 69 77 44, where the conversation continues.
  Nothing is paid on the page.

WhatsApp number is set: 06 61 69 77 44 (link: wa.me/212661697744). It lives in
the CONFIG block near the bottom of index.html as
  whatsapp: "212661697744"          <- for the link, digits only
  whatsappDisplay: "06 61 69 77 44" <- how it is printed
Change both together if the number ever changes.

Delivery line is set in three languages: "we deliver to every city in Morocco
and worldwide, wherever you are", with shipping details confirmed in the reply.
Do not add costs or times.

Look and feel
  Warm paper and clay, classical Arabic display face (Amiri) with a traditional
  serif in English and French, zellige stars used only as thin section rules,
  photos matted like prints, hand-loomed cloth texture on the dark bands.

Still to fill
  1. Photos — search "PHOTO SLOT" in index.html: 13 marked slots
     (hero panorama, 3 gallery, 2 product cards, 3 Morocco tiles, 1 ambience,
     and the blankets, rugs and leather cards, which are placeholder blocks
     rather than <img> tags).
     Swap the src, or paste the image block given in the comment; nothing else
     changes.
  2. The film — video/ad.mp4, still img/video-poster.jpg.

No prices, no warranty, no delivery times, no certifications are claimed.
Languages: Arabic (default, right to left), English, French — switch in the
header, or link with ?lang=en / ?lang=fr.
Photos: Unsplash (Unsplash License) and Wikimedia Commons (public domain),
credited at the bottom of the page.
