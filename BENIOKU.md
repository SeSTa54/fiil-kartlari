# Fiil Kartları — BENİ OKU

İngilizce düzensiz fiillerin 1., 2. ve 3. hallerini çalışmak için telefonda çalışan bilgi kartı (flashcard) uygulaması. GitHub Pages üzerinden yayınlanır; Claude hesabı gerektirmez.

## Telefona kurulum (iPhone)

1. Safari'de uygulamanın adresini aç: `https://sesta54.github.io/fiil-kartlari/`
2. Alttaki **Paylaş** düğmesine dokun → **Ana Ekrana Ekle** → **Ekle**.
3. Ana ekranda "Fiil Kartları" simgesi oluşur. Uygulama gibi tam ekran açılır.
4. Bir kez açıldıktan sonra internetsiz de çalışır.

Android'de: Chrome'da adresi aç → sağ üstteki menü → **Ana ekrana ekle** / **Uygulamayı yükle**.

## Mac'e kurulum (MacBook)

1. Safari'de adresi aç: `https://sesta54.github.io/fiil-kartlari/`
2. Menüden **Dosya → Dock'a Ekle** (File → Add to Dock) → **Ekle**.
3. Dock'ta "Fiil Kartları" simgesi oluşur; kendi penceresinde açılır.
4. İlerleme kalıcıdır: uygulama kapanınca sıfırlanmaz. (Dock'a eklenen web uygulamalarının verisi Safari'nin 7 günlük otomatik silme kuralına takılmaz; sayfa ayrıca tarayıcıdan kalıcı depolama ister.)
5. Klavye: Boşluk = çevir, → bildim, ← bilmedim.

## Ne yapar?

- 135 düzensiz fiili (Set 1: 88, Set 2: 47), Türkçe anlamlarıyla birlikte kart olarak gösterir.
- Fiiller kolaydan zora 4 gruba ayrılmıştır:
  - Grup 1: üç hali aynı olanlar (cut – cut – cut)
  - Grup 2: 2. ve 3. hali aynı olanlar (buy – bought – bought)
  - Grup 3: 1. ve 3. hali aynı olanlar (come – came – come)
  - Grup 4: üç hali farklı olanlar (write – wrote – written)
- İki çalışma şekli: **Kart çevir** (aklından söyle, kartı çevir, Bildim/Bilmedim) ve **Yazarak cevapla** (2. ve 3. hali yaz, kontrol et).
- Bilmediğin kart 3 kart sonra tekrar gelir. Tur sonunda zorlandığın fiiller listelenir.
- "Zorlandıklarım" grubu: yanlış bilinen ve henüz art arda 2 kez doğru bilinmeyen fiiller.
- Hoparlör simgesi fiilin üç halini sesli okur.
- İlerleme telefonda saklanır (localStorage). "İlerlemeyi sıfırla" iki kez basılınca siler.

## Kabul edilen alternatif cevaplar

- be → 2. hal: "was", "were" veya "was/were"
- get → 3. hal: "got" veya "gotten"

## Dosyalar

| Dosya | Görevi |
| --- | --- |
| `index.html` | Uygulamanın tamamı (HTML, CSS, JavaScript ve fiil listesi) |
| `manifest.webmanifest` | Ana ekrana eklenince uygulama adı, simgesi ve renkleri |
| `sw.js` | Service worker: dosyaları önbelleğe alır, internetsiz çalışmayı sağlar |
| `apple-touch-icon.png`, `icon-*.png`, `favicon.png` | Uygulama simgeleri |
| `BENIOKU.md` | Bu dosya |

## Güncelleme yaparken

- `index.html` değiştiğinde `sw.js` içindeki `CACHE` adını bir artır (`fiil-kartlari-v2` gibi). Böylece telefonlar yeni sürümü indirir.
- Yeni fiil eklemek için `index.html` içindeki `RAW` listesine `grup|1. hal|2. hal|3. hal|Türkçe` biçiminde satır ekle.

## Yapılanlar (sürüm geçmişi)

- **2026-12-11 — İlk sürüm (Claude artifact):** 88 düzensiz fiil, 4 grup, kart çevirme ve yazarak cevaplama modları, tur sonu özeti, zorlanılan fiilleri tekrar çalışma, sesli okuma, klavye kısayolları, ilerleme kaydı.
- **2026-12-11 — Masaüstü uygulaması:** Claude masaüstü uygulamasından yüklenebilme ve kendi simgesi.
- **2026-12-11 — Telefon sürümü (bu depo):** GitHub Pages'te yayın, ana ekrana eklenebilir web uygulaması (PWA), "V3" kart simgesi, internetsiz çalışma (service worker), iPhone çentik/alt çubuk boşlukları, dokunmatik ekranda klavye ipuçlarının gizlenmesi. Masaüstüne özel kodlar çıkarıldı.
- **2026-12-15 — Mac sürümü:** Safari "Dock'a Ekle" kurulumu, kalıcı depolama isteği (navigator.storage.persist) ile ilerlemenin silinmemesi, önbellek sürümü v2.
- **2026-12-15 — Yazarak cevaplama düzeltmeleri:** Enter 2. hal kutusunda artık 3. hal kutusuna geçiyor (yarım cevap yanlış sayılmıyor); boş kutuyla kontrol yapılmıyor; her kutunun altında ayrı "Doğrusu" gösteriliyor; kontrolden sonra kutular kilitleniyor; "Bilmiyorum, göster" düğmesi ve Esc kısayolu; Mac/iPhone otomatik düzeltme kapatıldı; Türkçe klavyede yanlışlıkla yazılan "ı" harfi "i" sayılıyor, nokta/boşluk hataları yok sayılıyor. Önbellek v3.
- **2026-12-15 — Gece modu:** "Gece modu" düğmesi; mavi ışığı azaltan sıcak, koyu kahve/amber renkler (zemin #14110e, kart #221d18, yazı #e6d6bf, vurgu #c99a45, kırmızı #c4705c, yeşil #5f8a5a), gölgeler kapalı. Seçim hatırlanır, açılışta yanıp sönme olmaz. Önbellek v4.
- **2026-12-15 — Onarım:** Önceki güncellemelerde sw.js dosyası yanlışlıkla boşalmıştı (internetsiz çalışma bozuktu); dosya geri yüklendi.
- **2026-12-15 — Daha iyi ses:** Uygulama cihazdaki en kaliteli İngilizce sesi otomatik seçiyor (Premium > Enhanced > Siri > İngiliz aksanı; şaka sesleri eleniyor). Alt kısımdaki "Ses" listesinden ses değiştirilebiliyor, seçim hatırlanıyor. Mac'te daha iyi ses için: Sistem Ayarları → Erişilebilirlik → Seslendirilen İçerik → Sistem sesi → Sesleri Yönet → English (UK) → Daniel/Serena (Premium/Enhanced) indir. Önbellek v5.
- **2026-12-15 — Gece modu yenilendi (araştırmaya dayalı):** Kahverengi ton yerine e-okuyucu gece temalarına benzer çok koyu nötr gri (#121110), göz kamaştırmayan kırık beyaz yazı (#d9d1c4, kontrast ~12:1), soluklaştırılmış vurgu renkleri (amber #d2a55a, kırmızı #d07a68, yeşil #7fa874); kart çizgileri kaldırıldı, gölge yerine ince kenarlık; macOS yazı yumuşatma; belirgin odak çerçevesi. Seçim yapılmamışsa Mac karanlık moddayken gece modu kendiliğinden açılır. Önbellek v6.
- **2026-12-15 — Ayrı ayrı okuma:** Fiilin üç hali artık tek cümle gibi değil, her biri ayrı okunuyor ve aralarında kısa bir duraklama oluyor (Siri/say: her hal ayrı komut + 0,45 sn bekleme; tarayıcı sesi: her hal ayrı cümle). Önbellek v7.
- **2026-12-15 — Sade arayüz ve renk temaları:** Grup düğmeleri, mod düğmeleri ve gece modu düğmesi tek satırda üç küçük açılır listeye (Grup, Çalışma şekli, Tema) ve bir ↻ düğmesine indirildi; açıklama satırı kaldırıldı. Temalar: Gündüz, Gece · gri, Gece · sepya, Gece · lacivert, Gece · siyah (seçim hatırlanır). Gece temalarında büyük sarı düğmeler içi boş, kenarlıklı yapıldı. Hata düzeltmesi: kart çevirme modunda gizli olması gereken yazma kutuları görünüyordu. Önbellek v8.
- **2026-12-15 — Tek kutuda yazma:** Yazarak cevaplamada iki kutu yerine tek kutu var. İki hal boşlukla yazılıyor ("bought bought"); 2. ve 3. hal aynıysa bir kez yazmak yeterli ("bought"); "was were been" gibi yazımlar da kabul ediliyor. Doğru cevapta 0,8 sn sonra sonraki karta kendiliğinden geçiliyor; yanlışta hangi halin yanlış olduğu gösterilip Enter bekleniyor. Önbellek v9.
- **2026-12-15 — Yeni paletler:** Tema listesine Nord (soğuk mavi-gri), Solarized (koyu petrol) ve Gruvbox (sıcak retro) eklendi. Önbellek v10.
- **2026-12-15 — Klavye ve otomatik ses:** M = dinle, K = bildim (→), J = bilmedim (←); kart kapalıyken J/K kartı çevirir. Otomatik seslendirme: yeni kart gelince sadece 1. hal okunur (cevap ele verilmesin diye), kart çevrilince veya cevap kontrol edilince üç hal okunur. Alt kısımdaki "Otomatik seslendir" kutusuyla kapatılabilir. Önbellek v11.
- **2026-12-15 — Sonuçlar ekranı:** Üstteki "Sonuçlar" düğmesi her fiil için doğru/yanlış sayısını (en çok yanlış yapılan üstte) ve yazarak modda yanlış yazılan son 5 cevabı gösteriyor; "Kopyala" ile metin olarak Claude'a yapıştırılabiliyor. Yanlış yazılan cevaplar bu sürümden itibaren kaydediliyor. Tema adları kısaltıldı. Önbellek v12.
- **2026-12-15 — Yazarak modda seslendirme:** Doğru cevaptan sonra otomatik geçiş kaldırıldı; artık Enter ile kontrol edilince üç hal okunuyor ve sonraki karta ancak tekrar Enter'a basınca geçiliyor (eskiden otomatik geçiş sesi kesiyordu). Safari'de sesin bazen hiç çalmaması da düzeltildi. Önbellek v13.
- **2026-12-15 — Aralıklı tekrar, kalıp grupları, yedekleme:** "Bugünün tekrarı" grubu (aralıklı tekrar: bir fiil art arda doğru bilindikçe 1, 3, 7, 14, 30 gün sonra tekrar gelir; yanlışta hemen); uygulama tekrar edilecek fiil varsa bu grupla açılır. Kalıp grupları: Günlük fiiller, i→a→u, -ew→-own, -ought/-aught, -d→-t, ses kısalır, 3. hal -en. Yazarak modda "-ed" eklenen yanlışlarda "düzensiz fiiller -ed almaz" ipucu. Sonuçlar ekranında "Yedekle / başka cihaza taşı": ilerleme metin olarak kopyalanıp diğer sürüme yüklenebilir (daha çok çalışılmış kayıt korunur). Önbellek v14.
- **2026-12-15 — Büyük güncelleme:** (1) Set 2: 47 yeni düzensiz fiil (deal, shoot, swear, beat, freeze, lie, seek, tear…); grup listesinde Set 1 / Set 2 seçimi, toplam 135 fiil; burn/learn/smell/spell/dream için -ed hali de kabul. (2) Örnek cümleler: kart çevrilince her fiil için kısa bir cümle, fiilin 2./3. hali vurgulu. (3) Türkçeden modu: Türkçe anlam gösterilir, 1., 2. ve 3. hal yazılır (ör. "buy bought"; üçü aynıysa bir kez). (4) Günlük hedef ve seri: "Bugün x / 20 kart · Seri: n gün"; hedef alt kısımdan 10/20/30/50 seçilebilir. Önbellek v15.
- **2026-12-15 — Sadeleştirme:** Üstte yalnızca Grup, Mod ve Sonuçlar kaldı. Grup listesi kısaldı: Bugünün tekrarı, Zorlandıklarım, Set 1, Set 2, Hepsi; kalıplar listenin altında "Kalıba göre" başlığında. Grup 1–4 seçenekleri kaldırıldı. Tema ve "Karıştır, baştan başla" sayfanın altına taşındı. Önbellek v16.
- **2026-12-15 — Otomatik plan:** Grup seçimi kaldırıldı; uygulama her turu kendisi hazırlıyor: önce zorlanılan fiiller, sonra tekrar zamanı gelenler, kalan yer yeni fiillerle (önce Set 1, sonra Set 2) doldurulur. Bir tur en fazla günlük hedef kadar kart (varsayılan 20). Tur bitince "Devam et" sonraki partiyi hazırlar; tekrar kalmayınca "Bugünlük bu kadar" ve isteğe bağlı "Ekstra tur". Üst satırda "Bu tur: x tekrar + y yeni fiil" yazar. Önbellek v17.
- **2026-12-15 — Varsayılan mod Yazarak:** Uygulama artık yazarak cevaplama moduyla açılıyor, imleç doğrudan kutuda. Seçilen mod hatırlanıyor. Önbellek v18.
