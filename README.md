# رادار سطح الهجوم والشهادات | Attack Surface & Certificate Radar

**المبرمج مرتضى / Programmer Mortada**

## المعاينة الحية | Live preview
https://murtaza-omr.github.io/attack-surface-cert-radar/

## الفكرة | Idea
اكتشاف حقيقي للنطاقات الفرعية لأي نطاق من الشهادات غير المنتهية المعروفة لدى CertSpotter في سجلات شفافية الشهادات العامة (مع ترقيم الصفحات حتى حد معلن)، ثم فحص كل مضيف مكتشف حياً في DNS (Cloudflare DoH)، وكشف المضيفين المعلّقين المعرّضين لخطر الاستيلاء على النطاق الفرعي (CNAME لخدمة سحابية بلا عنوان خلفه)، والمضيفين حسّاسي الاسم (admin/vpn/dev/backup…)، والشهادات القريبة من الانتهاء أو الملغاة أو الشاملة — مع لوحة تحكم حية بـ8 مؤشرات ورسمين، ودرجة خطورة شفافة بأسباب معلنة، ولقطة مراقبة تكشف المضيفين الجدد في الفحص القادم، وتصدير CSV/JSON. أدوات إدارة سطح الهجوم (ASM) منتشرة في أمريكا وأوروبا ونادرة بالعربية في الشرق الأوسط. الفحص دفاعي وقراءة فقط: لا مسح منافذ ولا محاولات دخول.

Real subdomain discovery for any domain from the non-expired certificates CertSpotter knows in public Certificate Transparency logs (paginated up to a stated cap), live DNS checks for every discovered host (Cloudflare DoH), and detection of dangling subdomain-takeover risk (CNAME to a cloud service with no address behind it), sensitive-named hosts (admin/vpn/dev/backup…), and expiring/revoked/wildcard certificates — with a live 8-indicator dashboard, two charts, transparent risk scores with stated reasons, a watch snapshot that flags new hosts on the next scan, and CSV/JSON export. Attack-surface management (ASM) tools are common in the US/Europe and rare in Arabic in the Middle East. Defensive and read-only: no port scanning, no login attempts.

## طريقة الاستخدام | How to use
1. افتح رابط المعاينة واكتب نطاقاً تملكه أو مصرّحاً بفحصه (مثل `example.com`) ثم اضغط «ابدأ الفحص الحي». / Open the preview, type a domain you own or are authorized to assess (e.g. `example.com`), and press "Start live scan".
2. راجع لوحة التحكم: المضيفون، الأحياء في DNS، المعلّقون بخطر استيلاء، حسّاسو الاسم، والشهادات المنتهية خلال 30 يوماً. / Review the dashboard: hosts, alive in DNS, dangling takeover-risk, sensitive names, certificates expiring within 30 days.
3. في جدول المضيفين صفِّ وابحث ورتّب بالخطورة؛ كل مضيف يعرض DNS الحي وأحدث شهادة وأسباب درجته. / In the host table, filter, search and sort by risk; each host shows live DNS, latest certificate and its score reasons.
4. عالج المعلّقين أولاً: احذف سجل CNAME أو أعد إنشاء المورد على الخدمة. / Fix dangling hosts first: delete the CNAME record or recreate the resource on the service.
5. اضغط «حفظ لقطة مراقبة» ليعلمك الفحص القادم بالمضيفين الجدد، وصدّر CSV/JSON عند الحاجة. / Save a watch snapshot so the next scan flags new hosts, and export CSV/JSON as needed.
6. إذا بلغت خدمة الشهادات حدّها المجاني، الصق قائمة مضيفين يدوياً لفحص DNS والمخاطر فوراً. / If the certificate service hits its free rate limit, paste a host list manually for immediate DNS + risk checks.

## حدود صادقة | Honest limits
- اكتشاف شفافية الشهادات يرى فقط المضيفين على شهادات غير منتهية معروفة لدى CertSpotter؛ وكشف المعلّق يرى CNAME بلا عنوان فقط. / CT discovery only sees hosts on non-expired certificates known to CertSpotter; dangling detection only sees a CNAME with no address.
- CertSpotter المجاني محدود المعدل (~10 طلبات/ساعة لكل IP)؛ عند الحد يظهر الخطأ كما هو. / Free CertSpotter is rate-limited (~10 requests/hour per IP); the error is shown as-is.
- «معلّق» يعني يحتاج مراجعة، لا إثبات استيلاء. درجة الخطورة استدلالية شفافة. / "Dangling" means review needed, not proof of takeover. Risk scores are transparent heuristics.
- لا يغادر جهازك إلا اسم النطاق إلى CertSpotter وأسماء المضيفين إلى Cloudflare DoH، وأسئلة صابونة العامة إلى خادم صابونة. / Only the domain name goes to CertSpotter, hostnames to Cloudflare DoH, and general Sabouna questions to the Sabouna server.

## مساعد صابونة AI | Sabouna AI assistant
الكرة الحمراء في الزاوية (عيونها تتبع مؤشرك) تفتح مساعد «صابونة AI»: يجيب محلياً عن المشروع ونتائج فحصك الحالية، والأسئلة العامة تذهب إلى خادم صابونة دون أي مفتاح API منك.

The red ball in the corner (its eyes follow your pointer) opens the Sabouna AI assistant: it answers project and live-scan questions locally, and general questions go to the Sabouna server with no API key from you.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
