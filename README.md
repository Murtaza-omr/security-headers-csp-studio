# استوديو تدقيق ترويسات الأمان وCSP | Security Headers & CSP Audit Studio

**المبرمج مرتضى / Programmer Mortada**

- المعاينة | Preview: https://murtaza-omr.github.io/security-headers-csp-studio/
- المستودع | Repository: https://github.com/Murtaza-omr/security-headers-csp-studio
- منصة المبرمج مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## الفكرة | Idea

أدوات تدقيق ترويسات الأمان مثل Mozilla Observatory وSecurityHeaders.com منتشرة في أمريكا وأوروبا ونادرة بالعربية. هذا الاستوديو يدقّق ترويسات موقعك الحقيقية محلياً في المتصفح: HSTS وCSP (unsafe-inline / wildcards / object-src / base-uri) وحماية الإطارات والعزل COOP/CORP وReferrer وPermissions وبصمة الخادم والكوكيز (Secure/HttpOnly/SameSite) وCORS وCache-Control — بدرجة شفافة بأوزان معلنة، ولوحة تحكم بارزة، ومستكشف توجيهات CSP، وتدقيق كوكيز، ومولّد إعدادات تحصين جاهز لـ Nginx وApache وExpress وNext.js وCloudflare Workers، وسجل تدقيقات وتصدير تقرير JSON. ثنائي اللغة عربي RTL / إنجليزي LTR، ومساعد صابونة AI داخل المشروع.

Security-header graders like Mozilla Observatory and SecurityHeaders.com are common in the US/EU and rare in Arabic. This studio audits your site's real headers locally in the browser: HSTS, CSP (unsafe-inline / wildcards / object-src / base-uri), framing and COOP/CORP isolation, Referrer, Permissions, server fingerprint, cookies (Secure/HttpOnly/SameSite), CORS and Cache-Control — with a transparent weighted grade, a prominent dashboard, a CSP directive explorer, cookie audit, a hardening config generator for Nginx, Apache, Express, Next.js and Cloudflare Workers, audit history and JSON report export. Fully bilingual Arabic RTL / English LTR, with the Sabouna AI assistant inside.

بصراحة: المتصفح يمنع قراءة ترويسات مواقع أخرى (CORS)، فلا يدّعي المشروع فحصاً مباشراً من رابط — تلصق الترويسات الحقيقية من `curl -I` أو أدوات المطور، والتحليل محلي بالكامل ولا تُرسل الترويسات لأي خادم.

Honestly: browsers block reading other sites' headers (CORS), so the project does not claim a live URL scan — you paste real headers from `curl -I` or DevTools, and analysis is fully local; headers are never sent to a server.

## طريقة الاستخدام | How to use

1. اجلب ترويسات موقعك: `curl -I https://yoursite` من الطرفية، أو F12 ← Network ← حدّث ← أول طلب ← Response Headers. لا تلصق كلمات مرور أو توكنات حقيقية — قيمة الكوكي لا تهم، فقط أعلامها.
2. الصق الترويسات واضغط «دقّق الآن» — أو جرّب الأمثلة المُعلَّمة (ضعيف / ووردبريس / مُحصَّن).
3. راجع لوحة التحكم: الدرجة والتقدير وأشرطة الفئات الخمس، ثم جدول النتائج مرتباً من الفاشل الأعلى وزناً، مع الدليل والإصلاح لكل فحص.
4. افحص توجيهات CSP والكوكيز في البطاقتين، وصدّر تقرير JSON أو انسخ الملخص.
5. في مولّد التحصين: اختر خادمك ونطاقاتك الحقيقية وخياراتك، انسخ المقتطف، واضغط «اختبر هذا المقتطف في المدقّق» لترى درجته قبل النشر. جرّب CSP بوضع Report-Only على موقعك أولاً.
6. اسأل صابونة AI (الكرة الحمراء) عن نتيجتك وأخطر إصلاح.

1. Get your headers: `curl -I https://yoursite`, or F12 → Network → reload → first request → Response Headers. Never paste real passwords/tokens — cookie values do not matter, only flags.
2. Paste the headers and press "Audit now" — or try the labeled examples (weak / WordPress / hardened).
3. Read the dashboard: score, grade and five category bars, then the results table sorted by highest-weight failures, each with evidence and fix.
4. Inspect CSP directives and cookies in their cards; export the JSON report or copy the summary.
5. In the hardening generator: pick your server, real hosts and options, copy the snippet, and press "Audit this snippet" to see its grade before deploying. Test CSP in Report-Only on your site first.
6. Ask Sabouna AI (the red ball) about your result and top fix.

## التواصل | Contact

- Instagram: [@hd34](https://instagram.com/hd34)
- هاتف | Phone: [+17633422732](tel:+17633422732)
- هاتف | Phone: [+447576061496](tel:+447576061496)

المبرمج مرتضى / Programmer Mortada
