# metapsikoloji — site notları

Statik tek sayfa site. Derleme adımı yok; Vercel doğrudan `index.html` dosyasını
servis eder.

## Dosya düzeni

- `index.html` — tüm sayfa
- `assets/css/style.css` — tema değişkenleri en üstte (`--font-*`, renkler)
- `assets/js/main.js` — mobil menü ve iletişim formu (mailto)
- `ICERIK.md` — hâlâ eksik olan içerik ve varlıkların listesi
- `404.html` — Vercel'in hatalı adreslerde gösterdiği sayfa (`noindex`). Her adreste açılabildiği için görsel, CSS ve JS yolları `/assets/...` diye kökten yazılır; sitemap'e girmez.
- `.vercelignore` — yayımlanmayacak dosyalar. Kök dizindeki diğer her dosya herkese açık yayımlanır; yeni not ya da araç dosyası eklerken buraya da yazın.
- Hizmet sayfaları (22.10.2026): `seans-ucretleri.html`, `psikolog-macka-nisantasi-besiktas.html`,
  `psikolog-kadikoy-suadiye.html`, `online-terapi.html`, `psikolog-umraniye-cekmekoy-sancaktepe.html`
  (23.10.2026; 29.10.2026'dan beri açık adresiyle), `hakkimda.html` (01.11.2026). Her birinde başlığın hemen altında ve
  sayfa sonunda `.cta-satir` (Hemen Ara + WhatsApp) var; telefonda "Hemen Ara" ilk ekranda
  kalmalı. Unvan yalnızca "Psikolog"; "Uzman/Klinik Psikolog" yazılmaz.
- `cift-terapisi.html`: Hizmet sayfası (28.12.2026), elle yazıldı; metin site sahibinin onayıyla. Çift ücretleri burada ve ücret sayfasında yazılır.
- `online-psikolog-nasil-secilir.html` — Bilgi sayfası (09.11.2026), elle yazıldı; metin site sahibinin
  onayıyla; online-terapi.html'den bağlantı 23.11.2026'da eklendi.
- `psikodinamik-terapi-nedir.html` — Bilgi sayfası (23.11.2026), elle yazıldı; metin site sahibinin onayıyla.
- `aktarim-odakli-terapi-nedir.html` — Bilgi sayfası (24.11.2026), elle yazıldı; metin site sahibinin onayıyla.
- `emdr-nedir.html` — Bilgi sayfası (24.11.2026), elle yazıldı; metin site sahibinin onayıyla.
- `psikolog-psikiyatrist-farki.html` — Bilgi sayfası (24.11.2026), elle yazıldı; metin site sahibinin onayıyla. Kaynaklar bölümü yok (araştırma iddiası içermiyor).
- `online-terapi-etkili-mi.html` — Bilgi sayfası (24.11.2026), elle yazıldı; metin site sahibinin onayıyla. Kaynaklar: Aafjes-van Doorn 2024, Berryhill 2019, Giovanetti 2022, Kelber 2025, Norwood 2018 (PubMed/Crossref özetleriyle doğrulandı). Sayfaya bağlantı /online-terapi ve /online-psikolog-nasil-secilir sayfalarından eklendi.
- `evlilik-korkusu.html`: Bilgi sayfası (28.12.2026), elle yazıldı; metin site sahibinin onayıyla. Bağlantılar /cift-terapisi ve /calisma-alanlari sayfalarından.
- `aldatilma-psikolojisi.html`: Bilgi sayfası (28.12.2026), elle yazıldı; metin site sahibinin onayıyla. Bağlantılar /cift-terapisi ve /calisma-alanlari sayfalarından.
- `evlilige-hazirlik.html`: Bilgi sayfası (30.12.2026), elle yazıldı; metin site sahibinin onayıyla. Bağlantılar /cift-terapisi ve /calisma-alanlari sayfalarından.
- Konu sayfaları (`/nisantasi-*`) ve `/calisma-alanlari` **elle düzenlenmez**:
  içerik `tools/konular.py`'de durur, sayfalar `python3 tools/konu-sayfalari-uret.py`
  ile üretilir (görünen SSS ile FAQPage şeması aynı veriden çıkar, sitemap de
  güncellenir). Kurallar: başlık/H1'de aranan ad, metinde teşhis ya da "tedavi"
  dili yok, her sayfada köklü kaynaklar (WHO, NIMH, NICE, APA, hakemli yayın) ve
  yazar/tarih satırı. İstatistik ve araştırma rakamı yalnız doğrulanmış birincil
  kaynaktan (DSÖ, NIMH, NICE gibi kurumlar ya da DOI'li hakemli yayın) alınır,
  metinde kaynağa atıfla yazılır ve sayfanın Kaynaklar listesinde DOI ya da resmî
  bağlantıyla yer alır. Kaynağı gösterilemeyen rakam yazılmaz; rakamlar sonuç
  vaadi gibi sunulmaz. İlgili konu bağlantıları yalnız yayımlanmış
  sayfalara verilir; metin içinde yayımlanmamış bir konuya verilen bağlantı
  üretimde düz yazıya döner. Sayfa adresleri Türkçe karaktersiz.
  Bir konunun `tema_karti` alanı ana sayfadaki tema kartının başlığıyla eşleşirse
  üretici o kartı konu sayfasına bağlar ("Devamını oku"); kart metni değişmez.
- Hizmet ve konu sayfalarında `.cta-satir` H1'in hemen altında, girişten önce
  durur: telefonda çerez şeridi açıkken bile "Hemen Ara" görünür kalmalı.

## Asistanla çalışma biçimi

Her görevin başında, token tasarrufunu gözeten model ve çaba önerisi tek
satırla yazılır (ör. tek dosyalık metin düzeltmesi: Haiku/Sonnet, düşük çaba;
çok dosyalı mekanik iş: Sonnet, orta; ölçüm ya da karar gerektiren iş: Opus,
orta; hassas içerik ve kapsamlı denetim: Opus, yüksek). Test kapsamı işe göre
daraltılır: tek sayfalık değişiklikte yalnız o sayfa, ortak dosya (CSS,
şablon, üretici) değişince tüm site test edilir. Raporlar kısa tutulur.

## Renk paleti

Renkler sitenin kendi fotoğraflarından (Boğaz, gün batımı, Kız Kulesi)
türetildi ve `style.css` içindeki `:root` bloğunda tanımlı: derin deniz
`#0d2a4d`, deniz `#165290`, orta mavi `#2e73b4`, gök `#6ca7cf`, kehribar
`#c49a72`, koyu kehribar `#9a5f2c` (çağrı butonları). Logonun gül tonu
`#dd376c` yalnızca üstteki gradyan şeritte, markayla bağı korumak için durur.

Koyu tema gece Boğaz'ıdır: zemin `#0a1a2e`, vurgu gök mavisi `#8cc3ec`,
çağrı kehribar `#e0a66a`.

## Fotoğraflı bölümler

`.photo-section` sınıfı fotoğrafın üzerine sabit koyu bir perde koyar ve
bölüm içindeki renk değişkenlerini açık tonlarla ezer; böylece metin hem
temadan hem de fotoğrafın hangi bölgesine denk geldiğinden bağımsız olarak
okunur kalır. Şu an hero (gün batımı), `#koltuk` (Kız Kulesi) ve `#online`
(sahil) bu sınıfı kullanır.

Yeni bir fotoğraflı bölüm eklerken perdeyi ölçerek doğrulayın: bölümdeki
metinleri gizleyip ekran görüntüsü alın ve **en parlak zemin pikselini**
bulun; en soluk metin rengi (`#d8e4f0`) o piksele karşı en az 4.5:1 vermeli.
Kız Kulesi karesinin göğü parlak olduğu için o bölüm ayrıca koyulaştırıldı.

## Erişilebilirlik

Yeni renk eklerken WCAG AA kontrastı (normal metin 4.5:1, büyük metin 3:1)
açık ve koyu temanın ikisinde de sağlanmalı. `.nav a` gibi genel seçicilerin
`.btn` rengini ezmemesine dikkat edin — bu daha önce menüdeki butonu okunmaz
hâle getirmişti.

## SEO

Sitenin asıl adresi **`https://www.metapsikoloji.tr/`**, www'lu hâlidir.
Canonical, `sitemap.xml`, `robots.txt`, Open Graph ve JSON-LD'nin tamamı bu
adrese göre yazıldı; adres değişirse hepsi birlikte güncellenmeli, yarısı
www'lu yarısı www'suz kalmamalı.

www'suz hâl (`metapsikoloji.tr`) yalnızca yönlendirme içindir. Yönlendirmeyi
`vercel.json` içindeki host koşullu `redirects` kuralı yapar; bu kural,
www'suz adresin DNS'te Vercel'i göstermeye başladığı anda kendiliğinden
devreye girer, panelde ayrıca bir şey yapılmasını gerektirmez. Kuralı
silmeyin.

Bu seçim bir sebebe dayanıyor: reklamların iniş adresi www'lu hâl ve DNS'te
çalışan da o. Bir gün www'suz hâl asıl adres yapılacaksa yön tersine
çevrilmeli, ikisi aynı anda asıl adres olamaz.
Vercel `cleanUrls` açık, bu yüzden iç bağlantılar `.html` uzantısız yazılır
(`/iptal-politikasi`).

`index.html` sonundaki JSON-LD bloğunda `FAQPage` şeması var ve **sayfadaki
görünür SSS metniyle birebir aynı olmak zorunda**. Google, şemayla görünen
içeriğin uyuşmamasını yaptırım sebebi sayar. SSS'de bir soru ya da yanıt
değiştirildiğinde şemayı elle düzenlemeyin, şunu çalıştırın:

    python3 tools/sss-semasi-guncelle.py

Arama motorlarına kaydolma adımları (Search Console, Bing, Yandex, IndexNow,
alan adı yönlendirmesi) `SEO-ADIMLAR.md` dosyasında. Kök dizindeki
`e3017c05809369738e58a7ad7ff55537.txt` IndexNow anahtar dosyasıdır, silinmemeli.

Marka adı "metapsikoloji" hem üst bilgide hem alt bilgide logo **görseli**
olarak geçiyor. Alt bilgiye ayrıca görünür metin olarak eklendi; arama
motorları için görsel alt metni tek başına zayıf bir sinyal.

### Site sahibinin kararları (30.10.2026)

- Ana sayfa H1'i ("Sözün, ilişkinin ve kendiliğin izinde") olduğu gibi kalır.
- Ana sayfa title'ı (5.12.2026, cbebe13): "Psikolog Emin Soydan | Ümraniye,
  Nişantaşı, Kadıköy ve Online". Sitenin konum odağı Ümraniye'dir; ana sayfa
  marka ağırlıklı kalır ve "ümraniye psikolog" aramasını hedeflemez (bu aramanın
  hedefi Ümraniye sayfasıdır). Nişantaşı ve Suadiye görüşme yeri olarak kalır;
  onların sayfa adresleri ve /nisantasi-* konu sayfalarının adresleri değişmez.
  Title'lar site sahibinin açık talimatı olmadan değiştirilmez.
- Kapı numaraları Ayla Algan Sk. No: 22 ve Alemdağ Cd. No: 466; sitedeki
  metinler doğrudur.
- Site sahibi TPD üyesi değildir. TPD'den ya da mesleki üyelikten söz
  edilmez, önerilmez.
- İşletme şemasının adresi, görüşme yerleri ve harita bağlantıları, Google
  İşletme Profili taşınana kadar değiştirilmez. Tek istisna 30.10.2026'daki
  Suadiye ve Nişantaşı adres düzeltmeleridir.
- Sitede kat, apartman adı, daire, zil ve oda ayrıntısı yazılmaz; bu bilgiler
  ön görüşmeden sonra iletilir. Yerlere göre çalışma günü yazılmaz.

## Çerez onayı ve ölçüm

Google etiketi (GA4, `G-00PCBRRYYT`) **Consent Mode "gelişmiş" kurulumla**
çalışır (25.09.2026'da site sahibinin isteğiyle; Google Ads'in etiket testinin
geçmesi için gerekiyordu). Her sayfanın `<head>` bölümünde (53 HTML; konu
sayfalarında şablon olan `psikolog-kadikoy-suadiye.html`'den gelir, yeniden
üretimde kalmalı) sıra şudur ve bozulmamalıdır:

1. `gtag('consent', 'default', {... hepsi 'denied'})`
2. `localStorage` içinde kabul varsa `consent update → granted`
3. `gtag('js', ...)`, `gtag('config', 'G-00PCBRRYYT')` ve hemen altında
   `gtag('config', 'AW-11025962940')` (Google Ads)
4. `gtag.js` betiği (`async`)

İkinci bir `gtag.js` yüklenmez ve yeni `dataLayer` tanımı açılmaz: tek betik
`id=G-00PCBRRYYT`'dir, `AW-` hesabı yalnız yukarıdaki config satırıyla eklenir.

**Çerez onayı olay göndermeyi engellemez.** Onay yoksa ya da reddedilmişse
izinler `denied` kalır; Google'a yalnızca çerezsiz, kimliksiz sinyal gider,
çerez yazılmaz. Ziyaretçi şeritte kabul edince `main.js` içindeki `etiketiYukle`
izni `granted` yapar; reddedince izin `denied` kalır ve Google çerezleri
silinir. Çerez şeridi ve consent default bloğu değiştirilmez. Dönüşüm olayları
(`olcumBildir`) onaydan bağımsız gönderilir; onay şartı geri eklenmez.

Şerit `main.js` tarafından oluşturulur, HTML'de durmaz; böylece her sayfada tek
bir metin vardır. Alt bilgideki "Çerez tercihleri" düğmesi de aynı yerden
eklenir, kararı değiştirmek için bu düğme kullanılır.

Karar `localStorage` içinde `cerez-onayi-v2` anahtarıyla saklanır. Metin ya da
kapsam değişirse anahtarın sonundaki sürümü artırın; eski onaylar geçersiz olur
ve şerit herkese yeniden sorar.

**GA4 olayı.** Telefon (`tel:`), WhatsApp (`wa.me`) ve e-posta (`mailto:`)
bağlantı tıklamaları ile iletişim formu gönderimi `olcumBildir` üzerinden
`generate_lead` adıyla gider; aralarındaki fark `method` parametresindedir
(`telefon`, `whatsapp`, `eposta`, `form`). Yeni bir iletişim yolu eklenirse
olayı `main.js` içindeki tıklama dinleyicisine ekleyin, ayrı bir olay adı
uydurmayın. Gönderim `olcumBildir` içinde tek yerde durur, kopyalamayın.

Tek istisna telefon: site sahibi telefonla aramayı öncelikli dönüşüm saymak
istediği için (25.09.2026) telefon tıklamasında `generate_lead`'e ek olarak
`telefon_arama` olayı da gider. Google Ads'te `telefon_arama` **birincil**,
`generate_lead` **ikincil** dönüşüm olmalı; ikisi birden birincil olursa
telefon tıklaması iki kez sayılır.

**Google Ads dönüşümü.** `olcumBildir` içinde yalnız **telefon ve WhatsApp**
tıklamasında ayrıca
`gtag('event', 'conversion', {send_to: 'AW-11025962940/Kp00COur374dELyvy4kp',
value: 0, currency: 'TRY'})` gider. E-posta ve form dönüşüm göndermez; sayfa
görüntülemede dönüşüm gönderilmez. Bu olay ve `AW-` config satırı **kalıntı
değildir**; silinmez ve değiştirilmez. Dönüşüm kimliği/etiketi (`send_to`)
Google Ads hesabında tanımlıdır; kod değişikliği öncesi site sahibine sorulur.

`main.js` sürümü (`?v=`) değiştirilirse tüm sayfalarda birlikte artırılır
(şu an 21).

Ölçümle ilgili bir değişiklik yapıldığında `gizlilik-politikasi.html`
içindeki çerez listesi ve açıklamalar da güncellenmeli. O sayfa sitenin
gerçekte ne yaptığını anlatır; ikisinin ayrışması hem yanlış beyan olur hem de
KVKK açısından sorun yaratır. Sayfa Google Ads ölçümünü zaten anar; ölçüm
davranışı değişirse metin site sahibine sorularak gözden geçirilir.

## İletişim kısayolları

WhatsApp, telefon ve sosyal medya bağlantıları üç yerde: hero butonları,
iletişim bölümünün üstündeki hızlı erişim satırı ve alt bilgideki ikonlar.
Ayrıca `#yuzenWa` yüzen düğmesi var; `main.js` bunu ilk ekranda ve iletişim
bölümü görünürken gizler, arada gösterir. Düğme WhatsApp yeşili değil marka
lacivertidir; paletle çakışmaması için böyle seçildi.

Bağlantılar tek yerde değil, HTML'e gömülü. Numara ya da hesap değişirse
`index.html` ve `iptal-politikasi.html` içinde ve JSON-LD'nin `sameAs`
alanında güncellenmeli.

## Önbellek ve statik dosyalar

Dosya adlarında içerik özeti (hash) yok. Bu yüzden `vercel.json` içinde CSS ve
JS `no-cache` ile servis edilir; her istekte doğrulanır, değişmemişse 304 döner.
Görseller bir hafta önbelleklenir.

Bu kural bir kere ihlal edildi ve site bozuldu: CSS bir gün önbelleğe alınmıştı,
yeni HTML eski stille eşleşti ve `.ikon` kuralı bulunmayınca satır içi SVG'ler
300×150 varsayılan boyutunda açıldı, butonlar dev dairelere dönüştü. İki önlem
var, ikisini de bozmayın:

1. Satır içi SVG'lerde **`width` ve `height` öznitelikleri bulunur**. CSS
   gelmese bile ikon makul boyutta kalır. Yeni ikon eklerken bunları da yazın.
2. CSS ya da JS'te davranış değiştiren bir düzenleme yaptığınızda `index.html`
   ve `iptal-politikasi.html` içindeki `?v=` sürüm numarasını artırın.

## Metin yazarken üslup

Site sahibi: 2019'da mezun, 7 yılı aşkın klinik deneyim ve 5.000+ seans saati olan
psikoterapist. 3,5 yılı aşan psikanalitik/psikodinamik formasyon. Yapay zekânın
girişimciler üzerindeki psikolojik etkileri üzerine tezli yüksek lisans sürüyor.
14 yaş üzeri ergenler ve yetişkinlerle **bireysel** dinamik psikoterapi yürütüyor —
ayrıca yetişkin çiftlerle görüşüyor; aile görüşmesi yapmıyor, çocuk danışan kabul etmiyor.

EMDR eğitimi var. Bu yöntem **ana çerçeve değil**: ağırlıklı olarak travma ve
TSSB çalışmalarında, ayrıca vakanın uygun olduğu durumlarda danışan talebiyle
kullanılıyor. Sürecin çerçevesi her hâlükârda psikodinamik psikoterapidir.

Yüz yüze görüşme yerleri (29.10.2026, site sahibinden; tek doğru kaynak):
Nişantaşı (Halaskargazi Cd., Ayla Algan Sk. No: 22, Şişli; Osmanbey M2),
Kadıköy / Suadiye (Suadiye Mah., Şemsettin Günaltay Cd. No: 93, 34740) ve Ümraniye / Çakmak (Armağanevler Mah., Alemdağ
Cd. No: 466; M5 Çakmak durağı karşısı). Görüşmeler Maçka'da yapılmıyor; "Maçka"
yalnızca "Maçka'ya yakın" ifadesinde geçer. Vişnezade/Beşiktaş adresi yalnızca
**yasal adres**tir, görüşme yeri gibi sunulmaz. Nişantaşı sayfasının adresi
geçmişten kalma `/psikolog-macka-nisantasi-besiktas`'tır, değiştirilmez.

Kuramsal zemin üç katmanlı:

- **Winnicott** — seans, sahte kendilik savunmalarının gevşeyebildiği bir
  "kucaklayıcı çevre"dir. Destekleyici zemin sürekli isimlendirilir, imgelenir.
- **Aktarım Odaklı Terapi (TFP)** — "şimdi ve burada" kurulan terapist–danışan
  ilişkisi sürecin pusulasıdır.
- **Lacan** — özne dilin içinde kurulur; sözcüklerin ardındaki gösterenler,
  ötekinin bakışı ve arzunun dolaylı yolları dinlenir.

Ton: sıcak, güven veren, metaforik, şiirsel bir psikanalitik duyarlılık.
Didaktik, soğuk ya da reçete veren bir uzman dili **kullanılmaz**. "Şu 5 adımı
uygulayın" türü vaatler, garanti edilen sonuçlar ve pazarlama dili bu sitede yer
almaz.

## Uydurulmayacak bilgiler

Eğitim bilgileri site sahibinden geldi (01.11.2026), tek kaynak hakkimda.html.
Çift görüşmesi yapılır (site sahibi, 28.12.2026), tek kaynak cift-terapisi.html.
Yetişkinlerle ve 14 yaş üzeri gençlerle bireysel, ayrıca yetişkin çiftlerle çalışılır.
Aile görüşmesi yapılmaz. Bireysel danışanla sonradan çift görüşmesine geçilmez.
"Aile danışmanlığı" ve "çift terapisti" yazılmaz. Çift
ücretleri 1 Ocak 2027'den Temmuz 2027'ye kadar: 50 dk online 4.500, yüz yüze
6.000 TL; 90 dk online 7.000, yüz yüze 10.000 TL.
Anka deneyiminde çift terapisi yazılmaz. Kasım 2026'da
başlayacak AOT eğitimi başlamadan yazılmaz.

Eğitim kurumları, sertifika adları, üyelikler, seans ücreti, seans süresi,
görüşme sıklığı, telefon ve adres — bunlar yalnızca site sahibinden geldiğinde
yazılır. Ücretler site sahibinden (28.12.2026), 1 Ocak 2027'den Temmuz
2027'ye kadar. Bireysel 50 dk: online 4.500, yüz yüze 6.000 TL. Çift 50 dk: online
4.500, yüz yüze 6.000 TL. Çift 90 dk: online 7.000, yüz yüze 10.000 TL. Eski ücret
ya da oran gösterilmez. Ücret sayfası 09.11.2026'dan beri index ve sitemap'te.
"İndirim", "kampanya", "promosyon", "ücretsiz" yazılmaz. Ücret değişirse
`seans-ucretleri.html`, ana sayfa SSS, üç görüşme yeri sayfası ve online sayfanın SSS'si
ile FAQPage şemaları birlikte güncellenir. Gelene kadar `.todo` sınıfıyla işaretli yer tutucu olarak kalır.
