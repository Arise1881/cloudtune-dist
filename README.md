<p align="center">
  <img src="https://raw.githubusercontent.com/Arise1881/cloudtune-dist/main/icon.png" width="120" height="120" alt="CloudTune">
  <h1 align="center">🎵 CloudTune</h1>
  <p align="center"><b>Açık kaynak, YouTube destekli, reklamsız müzik çalar</b></p>
  <p align="center">
    <a href="#-indirme"><img src="https://img.shields.io/badge/indir-APK%20%2F%20DEB%20%2F%20IPA-1DB954?style=flat-square"></a>
    <a href="https://raw.githubusercontent.com/Arise1881/cloudtune-dist/main/update.json"><img src="https://img.shields.io/badge/güncelleme-OTA-9C27B0?style=flat-square"></a>
    <a href="https://github.com/Arise1881/cloudtune"><img src="https://img.shields.io/badge/kaynak-kod-1E88E5?style=flat-square"></a>
  </p>
</p>

**CloudTune**, şarkıları doğrudan cihazdan YouTube üzerinden arayıp çalan,
reklamsız ve açık kaynak bir müzik uygulamasıdır. Güncel sürüm `3.0.87+288` (OTA). Gerçek cihazda Wi-Fi ve mobil veriyle kapsamlı geçiş testi yapıldı; eski sesin yeni başlık altında çalması, ses karışması ve takılan parçada kilitlenme giderildi. Android + Linux paketleri güncellendi; `CloudTune-web.zip`, `CloudTune.ipa` ve varsa Windows paketleri korundu. Linux oynatma
motoru `media_kit + libmpv`'dir; `deb` paketi `libmpv2`'yi otomatik kurar. Windows
11 paketi eski; iOS kaynak/CI hazır, mevcut IPA eski sürümde.
Otomatik güncelleme Android/Linux içindir. Hesap, abonelik veya PC sunucusu gerekmez.

**3.0.87+288 (Android + Linux OTA):** Bildirim/kilit ekranı ve sihirli kapsüldeki önceki tuşu gerçek önceki parçaya geçiyor; başa sarma kaldırıldı. Kuyruk sonunda ileri tuşu radyo/tekrar açıkken etkin. Geçişte başlık/kapak/buffering anında yayınlanıyor, kuyruk her geçişte yeniden serileştirilmiyor. Peş peşe skip tek hedefde birleşiyor; çift stop, sessizlik ve kilitlenme giderildi. Web/iOS/Windows asset’leri korundu.

**3.0.86+287 (Android + Linux OTA):** Next/prev sırasında eski motor kaynak açılmadan `stopActive()` ile susturuluyor; ikinci stop ile iki ses track’inin üst üste binmesi engellendi. Başlık/görsel değişip eski parçanın çalmaya devam etmesi düzeltildi. İlerlemeyen kaynak 1,5 sn yerel `pause→play` sonrası 4 sn içinde atlanıyor; kısıtlı parçada tüm kurtarma yolları bitince sonraki çalınabilir parçaya geçiliyor. Kuyruk sonundaki next parçayı sıfırlamıyor. HONOR/Android 15’te sessiz çalmaya yol açan Android AudioEffect kaldırıldı. Web/iOS/Windows asset’leri korundu.

**3.0.85+286 (Android + Linux OTA):** Başarısız parçalar otomatik tekrar denenmiyor, elle yeniden seçim taze hak veriyor. `WEB_EMBEDDED_PLAYER` ve `TVHTML5_SIMPLY_EMBEDDED_PLAYER` InnerTube istemcileri eklendi.

**3.0.84+285 (Android + Linux OTA):** Android `AndroidEqualizer`/`AudioPipeline` tamamen kaldırıldı; HONOR/Android 15 `Cannot initialize effect engine ... Error: -3` kaynaklı sessiz oynatma düzeltildi. Eski motor güvenli kapatılıyor, effect-engine ve `Loading interrupted` hataları kurtarma dışında tutuluyor.

**3.0.79+279 (Android + Linux + Web OTA):** İlk açılışta UI oynuyor görünüp ses gelmeme sorunu düzeltildi: `AudioSession.instance` music config (`initAudioSession`) eklendi. 3.0.78’in 403 recovery, idle safety net, delayed same-track retry, YoutubeService warmup ve kapak/liste perf düzeltmeleri korunur. Android/Linux/Web güncellendi; Windows bu sürümde yok; iOS IPA 3.0.77 binary korundu.

**3.0.78+278 (Android + Linux + Web OTA):** İlk açılışta rastgele parçaya basınca 403/çözüm hatasında oynatmama düzeltildi: hata durumunda URI drop + aynı parça yeniden deneme, idle error safety net, gecikmeli same-track retry eklendi; otomatik atlama yok, parça seçili kalır. YoutubeService warmup eklendi. Kapak/liste perf (RepaintBoundary, low filterQuality, cacheExtent, epoch cache-bust) iyileştirildi. Android/Linux/Web güncellendi; Windows bu sürümde yok (Linux host build yok); iOS IPA 3.0.77 binary korundu (macOS build yok).

**3.0.77+277 (Android + Linux + Web OTA):** Oynatma başlatma güvenilirliği düzeltildi: play() başlamazsa _ensurePlaying başarısız sayılır ve alternatif resolve/retry denenir. Kapaklar sayfa yenilenince cache-bust ile yenilenir; küçük kapaklarda filterQuality.low + memCache optimizasyonu ile simge/kapak kasması azaltıldı. Çalmayınca otomatik atlama kapalı, hızlı açılış yolu korundu. Linux güncelleme sonrası sistem binary relaunch varsayılan. Windows/IPA mevcut paketler korundu.

**3.0.76+276 (Android + Linux + Web OTA):** 3.0.65 hızlı açılış yolu doğrulandı/korundu (priority resolve, visitorData 600ms timeout, googlevideo hızlı reuse). Parça çalmayınca otomatik atlama kapatıldı; parça seçili kalır, ayrıntı Onarım kayıtlarına yazılır. Kapak görsellerinde memCacheHeight kaldırıldı (görüntü bozulması fix) ve fade optimizasyonu eklendi. Linux güncellemede sistem kurulu binary tercih edilir; güncelleme ekranı tekrar gösterilmez. Windows/IPA mevcut paketler korundu.

**3.0.75+275 (Android + Linux + Web OTA):** 3.0.72 taban düzeltmeleri + indirme özellikleri + 3.0.74 hızlı açılış/performans birleştirildi. 10 dk müzik çalmayınca inactivity auto-stop geri eklendi. İndirme grubu/tek parça silme, iptal, dedupe/retry ve notify throttle kararlı. Windows/IPA mevcut paketler korundu.

**3.0.74+274 (Android + Linux + Web OTA):** Parça açılış hızı 3.0.65 akışına yaklaştırıldı: player resolve öncelikli (semafor bypass), visitorData 600ms timeout, googlevideo URI hızlı reuse. İndirme bildirimleri throttle edildi, kapak görselleri memCache/fade optimize edildi, indirme init dosya kontrolleri async. Windows/IPA mevcut paketler korundu.

**3.0.73+273 (Android + Linux + Web OTA):** YouTube çözümleme/indirme güvenilirliği artırıldı (visitorData, güncel client’lar, çözüm semaforu). Toplu indirme dedupe/iptal/dayanıklılık ve indirme grubu silme/tek parça silme düzeltildi. Uygulama içi görsel hata mesajları gizlendi; ayrıntılar Ayarlar > Onarım kayıtlarında. Arama/playlist başlıklarında overflow düzeltildi. Linux otomatik güncelleme sonrası yeniden başlatma korunur. Windows/IPA mevcut paketler korundu.

**3.0.72+272 (Linux + Android + TV OTA):** Linux güncelleme kurulumundan sonra uygulama kendini yeniden başlatır ve tekrar güncelle promptu göstermez. Oynatma listesi/kapak görsellerinde göreli/protokol-göreli URL’ler normalize edildi. Windows/IPA/web korunur.

Güncel sürüm ve indirme bağlantıları: **`update.json`** — uygulama içi
güncelleme de bu dosyayı okur.

---

## 📸 Ekran görüntüleri

Gerçek cihazdan alınmış güncel görünümler. Büyütmek için görsele tıklayın.

<p align="center">
  <a href="docs/screenshots/device-01.png"><img src="docs/screenshots/device-01.png" width="24%" alt="CloudTune cihaz görünümü 1"></a>
  <a href="docs/screenshots/device-02.png"><img src="docs/screenshots/device-02.png" width="24%" alt="CloudTune cihaz görünümü 2"></a>
  <a href="docs/screenshots/device-03.png"><img src="docs/screenshots/device-03.png" width="24%" alt="CloudTune cihaz görünümü 3"></a>
  <a href="docs/screenshots/device-04.png"><img src="docs/screenshots/device-04.png" width="24%" alt="CloudTune cihaz görünümü 4"></a>
</p>

<details>
<summary>Tam boyut bağlantılar</summary>

1. [Cihaz görünümü 1](docs/screenshots/device-01.png)
2. [Cihaz görünümü 2](docs/screenshots/device-02.png)
3. [Cihaz görünümü 3](docs/screenshots/device-03.png)
4. [Cihaz görünümü 4](docs/screenshots/device-04.png)

</details>

---

## ✨ Özellikler

### 🎧 Çalma
- **Doğrudan YouTube** — aracı sunucu yok, arama ve akış cihazda çözülür
- **Sonsuz radyo** — kuyruk bitmeden benzer parçalarla genişletilir; kaynak düşse de alternatifler denenir
- **Tekrar modu** — kapalı / tüm listeyi tekrarla / tek parçayı tekrarla; oynatıcıdaki döngü ikonundan değişir
- **Karışık çal** — kuyruğu karıştırır, ikon anında durumu gösterir
- **Ses kalitesi** — düşük / orta / yüksek / kayıpsız; değişimde parça aynı pozisyondan yeniden açılır
- **Arka plan çalma** — ekran kilitliyken devam eder, bildirim/kilit ekranı kontrolleri
- **Ekolayzer** — açılışta ve ayar değişiminde uygulanır, parça değişiminde kesilme yapmaz
- **Ses düzeltmeleri** — ilk oynatmada sessizlik/çizirti oluşmaz
- **Çalma listeleri** — oluşturma, adlandırma, silme ve liste içi sıralama düzenleme; sıra kalıcıdır
- **Sanatçı profilleri** — sanatçının parçaları ayrı çalma listesi olarak kaydedilir ve indirilir

### 🔎 Arama
- **Metin arama** — şarkı, sanatçı ve YouTube bağlantıları; sonuçlar önbellekte tutulur
- **Yerel Whisper sesli arama** — Google/sistem tanıma kullanılmaz; kayıt cihazda
  metne çevrilir. İlk kullanımda ~32 MB model indirilir. Mikrofon **yalnızca**
  düğmeye basıldığında açılır ve izin o anda istenir
- **Arama sonuçları** — müsify benzeri ekran: açık mavi **Ara** başlığı, koyu gri
  yuvarlatılmış arama çubuğu, **Artists** ve **Parçalar** kartları. Kapakta süre
  rozeti, başta `...`, satır sonunda dikey 3 nokta menü (çal / radyo / beğen /
  indir / sanatçı / playlist). Kayıtlı çalma listeleri ve sanatçı radyoları da
  aynı ekrandan erişilebilir.
- **Kendiliğinden değişmez** — ana sayfa ve sonuçlar yalnızca yukarıdan aşağıya
  kaydırınca yenilenir; sanatçı parçaları da ancak o zaman tazelenir

### 🎨 Kişiselleştirme
- **18 vurgu rengi**, **Koyu / Açık / Sistem** teması, OLED siyah zemin
- Açık temada tüm yüzeyler ve metinler tema duyarlı paletten gelir; siyah yazı
  koyu zemin üstünde kalmaz
- **Dil** — Ayarlar'dan seçilen dil uygulamaya anında uygulanır (TR/EN tam,
  diğer diller İngilizceye düşer); sesli aramanın dili de bu ayarı izler
- Dinleme geçmişine göre kişisel ana sayfa

### ⬇️ İndirme ve oda
- Şarkılar doğrudan cihaz depolamasına kaydedilir (`Download/CloudTune`);
  itag/MIME'ye göre doğru uzantı (`.webm` / `.m4a` / `.mp3`), sanatçı ve arama
  grupları ayrı kartlarda; internet olmadan çalınabilir. Masaüstünde Belgeler
  klasörü kullanılır.
- **Odalar** — oda listesi (ad, kod, kişi sayısı, kilit), şifresiz odaya tek
  dokunuşla katılım, davet linkinde şifre (`cloudtune://room/KOD?p=...`),
  uzaktan katılımcı avatarları. Başka cihaz bilgileri kullanıcı onayına bağlıdır.
- **Kararlı avatar** — sürümlü dosya adı ve cache key'i; her çizimde değişmez.

### 🛠️ Onarım botu
Arka planda düşük kaynakla çalışır; akış, indirme ve bağlantı hatalarını sessizce
onarır. Ayarlar → **Tam onarımı çalıştır** tüm aşamaları zorla koşar ve sonucu
gösterir. Loglar yalnızca cihazda tutulur; e-posta/uzak servise veri gönderilmez.

### 🔗 Bağlantılar
Desteklenen adresler: `youtu.be`, `m.youtube.com`, `music.youtube.com`,
`youtube.com`, `www.youtube.com`. Ayarlar → **Desteklenen bağlantılar**
anahtarıyla uygulama içi açma kapatılabilir.

---

## ⬇️ İndirme

| Platform | Dosya | Not |
|---|---|---|
| Android — tüm cihazlar | `CloudTune-universal.apk` | Mimari bilmiyorsanız bunu seçin (Android 7.0+) |
| Android TV / Google TV / Fire TV | [CloudTune-androidtv.apk](https://github.com/Arise1881/cloudtune-dist/releases/download/cloudtune-latest/CloudTune-androidtv.apk) | TV ana ekranında görünür; uzaktan kumanda odağı ve büyük arayüz otomatik |
| Android arm64 | `CloudTune-arm64.apk` | Çoğu modern telefon |
| Android armv7 | `CloudTune-armv7.apk` | Eski 32-bit cihazlar |
| Android x86_64 | `CloudTune-x86_64.apk` | x86 tablet / emülatör |
| Linux (deb) | `CloudTune-linux.deb` | `sudo apt install ./CloudTune-linux.deb` — Başlat Menüsü ikonu/kısayolu gelir, `cloudtune` komutu çalışır |
| Linux (tar.gz) | `CloudTune-linux.tar.gz` | `libmpv2` kurulu olmalı: `sudo apt install libmpv2` |
| Windows 11 | `CloudTune-setup.exe` / `CloudTune-windows.zip` | ⚠️ Mevcut paket korundu; bu Linux ortamında yeni Windows build üretilemedi. |
| iOS | `apps.json` kaynağı | ⚠️ Mevcut IPA korundu; bu Linux ortamında yeni iOS build üretilemedi. |

Tüm dosyalar: [son sürüm](https://github.com/Arise1881/cloudtune-dist/releases/tag/cloudtune-latest)

### 3.0.87+288 — Android + Linux OTA

- Önceki tuşu bildirimde, kilit ekranında ve sihirli kapsülde konum fark etmeksizin gerçek önceki parçaya geçiyor.
- Kuyruk sonunda ileri; radyo açıkken ileri, tekrar tüm liste açıkken her iki yön etkin.
- Geçiş önizlemesi senkron: başlık, kapak ve buffering durumu dokunuş anında yayınlanıyor; eski motor susturması arayüzü bloklamıyor.
- Kuyruk listesi yalnızca gerçekten değiştiğinde gönderiliyor; bildirim ve kapsül başlıkları gecikmiyor.
- Peş peşe skip’ler atomik tek grupta toplanıyor; tek net hedef açılıyor.

### 3.0.86+287 — Android + Linux OTA

- Eski ses: next/prev/önizleme sırasında eski motor kaynak açılmadan durdurulur; başlık/görsel değişince önceki parça çalmaya devam etmez.
- Ses karışması: kaynak açılmadan ikinci `stopActive()` ve 500 ms stop timeout; aynı anda iki `AudioTrack` oluşumu engellenir.
- Takılma: ilerlemeyen kaynakta 1,5 sn yerel `pause→play`, 4 sn içinde sonraki çalınabilir parçaya geçiş; hata ekranında kilitlenme yok.
- Kuyruk: son parçada next sıfırlama yapmaz; kurtarma tükenince başarısız parça tekrar denenmez, elle seçim taze hak verir.
- Uyum: HONOR/Android 15 `AudioEffect` engine hatası kaynaklı sessiz çalma kaldırıldı; InnerTube embedded client’ları eklendi.
- Doğrulama: `flutter analyze` temiz, `flutter test` 120/120; gerçek cihazda Wi-Fi + mobil kapsamlı geçiş testi.
- Web/iOS/Windows asset’leri korundu.

### 3.0.85+286 — Android + Linux OTA

- `recoverySkipIndex()` tüm kurtarma yolları bitince sonraki çalınabilir parçaya geçer; `_unplayableIds` başarısız parçayı otomatik tekrar denemez.
- `WEB_EMBEDDED_PLAYER`, `TVHTML5_SIMPLY_EMBEDDED_PLAYER` istemcileri eklendi.

### 3.0.84+285 — Android + Linux OTA

- Android `AndroidEqualizer`/`AudioPipeline` kaldırıldı; effect-engine `-3` hatası kaynaklı sessiz oynatma düzeltildi.
- Eski motor güvenli kapatılıyor; effect-engine ve `Loading interrupted` hataları kurtarma dışında tutuluyor.

### 3.0.77+277 — Android + Linux + Web OTA

- Oynatma: şarkı başlatılınca play() başlamazsa failure/recovery yolu çalışır; 3 şarkı değiştirince başlama sorunu hedeflendi.
- Görseller: pull-to-refresh kapak cache-bust (`CoverImage.refresh()`), küçük kapaklarda `filterQuality.low`, memCache optimizasyonu.
- Performans: kapak decode/render maliyeti azaltıldı; kaydırma kasması azaltıldı.
- Linux: güncelleme sonrası sistem kurulu binary relaunch varsayılan, güncelleme ekranı tekrar gösterilmez.
- Windows paketleri bu sürümde geçici olarak eksik (Linux hostta yeniden derlenemedi, eski retained binary’ler kayıp); IPA güncellendi/korundu.

### 3.0.76+276 — Android + Linux + Web OTA

- Hızlı açılış: 3.0.65 yolu korundu (priority resolve, visitorData 600ms timeout, googlevideo hızlı reuse).
- Oynatma: parça çalmayınca otomatik atlama kapatıldı; başarısız parça seçili kalır, ayrıntı Onarım kayıtlarına yazılır.
- Görseller: memCacheHeight kaldırıldı (bozulma fix), kapaklarda fade optimizasyonu; donma/jank azaltıldı.
- Linux: güncelleme sonrası sistem kurulu binary ile relaunch; güncelleme ekranı tekrar gösterilmez.
- Windows paketleri bu sürümde geçici olarak eksik (Linux hostta yeniden derlenemedi, eski retained binary’ler kayıp); IPA güncellendi/korundu.

### 3.0.75+275 — Android + Linux + Web OTA

- 3.0.72 düzeltmeleri + yeni indirme özellikleri + 3.0.74 performans iyileştirmeleri birleştirildi.
- Inactivity: 10 dk müzik çalmayınca auto-stop geri eklendi.
- İndirme: grup/tek parça silme, iptal, dedupe/retry, notify throttle, async init.
- Oynatma: priority resolve, visitorData 600ms timeout, googlevideo hızlı reuse.
- Windows/IPA bu Linux ortamında yeniden derlenemedi; mevcut paketler korundu.

### 3.0.74+274 — Android + Linux + Web OTA

- Oynatma: parça açılışı 3.0.65 hızlı yoluna çekildi (öncelikli resolve, semafor bypass, visitorData 600ms timeout, googlevideo hızlı reuse).
- Performans: DownloadService notify throttle, kapaklarda memCache/fade optimizasyonu, indirme init async dosya kontrolleri.
- Linux: otomatik güncelleme sonrası yeniden başlatma/güncelle yazısı temizlenmesi korunur.
- Web yenilendi. Windows/IPA bu Linux ortamında yeniden derlenemedi; mevcut paketler korundu.

### 3.0.73+273 — Android + Linux + Web OTA (yeniden yayın)

- Android/YouTube: `visitorData` + VISIONOS/ANDROID_VR/ANDROID/WEB/MWEB client akışı, playability durumu yenileme, global çözüm semaforu; paralel istek patlaması azaltıldı.
- İndirme: toplu indirmede aynı id dedupe, 3 worker + başarısızlara tek retry, kullanıcı iptali retry dışı, URI çözüm yolu sadeleştirildi.
- İndirme grubu: grup silme bool dönüş + id/name fallback; UI yalnızca gerçek silmede “silindi” gösterir. Grup içi tek parça silme korunur.
- Ekolayzer: `Cannot initialize effect engine` durumunda effect devre dışı bırakılır, ayar kapatılır, akış yeniden açılır.
- UI: oynatıcı/mini oynatıcı/indirilenler görsel hata mesajları gizlendi; hata nedenleri Ayarlar > Onarım kayıtlarına yazılır. Arama/playlist/indirilenler başlıklarında overflow düzeltildi.
- Linux: otomatik güncelleme kurulumundan sonra yeniden başlatma ve güncelle bildiriminin temizlenmesi akışı korunur.
- Web paketi yenilendi. Windows/IPA bu Linux ortamında yeniden derlenemedi; mevcut paketler korundu.

### 3.0.72+272 — Linux + Android + TV OTA

- Linux: güncelleme kurulumu başarılı olunca uygulama kendini yeniden başlatır;
  tekrar aynı güncelle promptu gösterilmez.
- Linux/oynatma listeleri: göreli ve protokol-göreli kapak URL’leri normalize
  edildi (`//`, `/vi/...`, mutlak http/https korunur); playlist/kapak görselleri
  yüklenir.
- Android/TV aynı kod tabanı ile 3.0.72+272’ye hizalandı.
- Windows/IPA/web korunur.

### 3.0.70+271 — Android mobil OTA

- Bildirim dokunuşunda uygulama açılışı düzeltildi (`notificationClicked` ->
  `bringToFront`/root). Honor/MagicOS sihirli kapsül görsel dokunuşu standart
  MediaSession/bildirim intent yolunu tetiklemiyor; OEM kısıtı olarak kaldı.
- Arama/kesinti sonrası otomatik devam ettirme kaldırıldı; çalma kullanıcı
  aksiyonuyla sürer.
- 10 dk hareketsizlik oto-kapanma yalnızca gerçekten çalmıyor/yüklenmiyor/
  açılmıyor/ilerlemiyor/kurtarılıyor değilken tetiklenir.
- Şarkı sayfası: tekrar aktif renk vurgusu kaldırıldı, indirme ikonu sola
  kaydırıldı, kontrol satırı taşması düzeltildi.
- Windows/IPA/web korunur; Linux/TV paketleri manifest uyumu için 3.0.70+271
  hizalandı.
- Doğrulama: `flutter analyze` temiz, `flutter test` 106/106; Honor 90'a
  release arm64 APK kuruldu.

### 3.0.54+255 — hata sonrası parça atlama düzeltmesi

- Ağ hatası veya boş tampon sonrası ExoPlayer'ın ürettiği bayat `completed`
  sinyali otomatik parça geçişi tetiklemiyor. Geçiş yalnızca parçanın bilinen
  süresinin sonuna gelindiyse yapılıyor.
- Hazırlanmış oynatıcı havuzunda hata veren/sonlanan motor aktif motora
  yükseltilmeden önce atılıyor.
- Emülatörde ağ kesilerek doğrulandı: aktif parça aynı sırada kaldı, başka
  müziğe atlanmadı. `flutter analyze` 0 issue, `flutter test` 96/96.

### 3.0.53+254 — akış çözümleme ve kapak yenileme

- YouTube ses adresi resmî InnerTube `VISIONOS` istemcisi ve oturum kimliğiyle
  çözülüyor; ölü yansıma sunucuları beklenmiyor. Parça açılışı ölçümde 196–483 ms.
- Akış hatasında otomatik başka parçaya geçiş kaldırıldı; parça aynı sırada
  kalıyor ve Türkçe hata gösteriliyor. Radyo modu da aynı kuralı izliyor.
- Ana sayfa kapakları iki CDN yolunu deniyor, görüntülenen boyuta göre decode
  ediliyor ve pull-to-refresh sonrası yeni cache nesliyle taze indiriliyor.
- Türk radyoları, `youtu.be` / `m.youtube.com` / `music.youtube.com` /
  `youtube.com` / `www.youtube.com` bağlantıları ve kullanıcı verileri korundu.
- Doğrulama: `flutter analyze` 0 issue, `flutter test` 91/91; emülatörde
  `PLAYING`, ilerleyen pozisyon, radyo çalma, kapak yenileme ve YouTube
  aktivitesi olmadığı kontrol edildi.

### 3.0.46+247 — arama sonuçları sabit kalır

- Aratılan şarkı kendiliğinden başka parçalara dönüşmüyor; sonuç listesi sabit.
- Sanatçının ilgili yeni parçaları yalnızca yukarıdan aşağıya kaydırıp
  yenileyince listeye ekleniyor. Arama ayarları değişmedi.
- Doğrulama: `flutter analyze` 0 issue, `flutter test` 73/73, emülatör 18/18.

### 3.0.45+246 — hızlı parça açılışı

- InnerTube istemcileri ve Invidious örnekleri eşzamanlı deneniyor; ilk çalışan
  yanıt parçayı açıyor. Takılan bir aday diğerlerini 6'şar sn bekletmiyor.
- Radyo önerisi geçişi bloklamıyor; parça arası boşluk 300 ms'ye indi. Sonraki
  parça adresi daha erken önbelleğe alınıyor, `play()` hazır sinyalini uzun
  beklemiyor.
- Doğrulama: `flutter analyze` 0 issue, `flutter test` 71/71, emülatör 18/18.

### 3.0.44+245 — temiz kurulum varsayılanları ve ekran galerisi

- **Açılış:** uygulama doğrudan **ana sayfa** ile başlar; aramaya üstteki
  büyüteçten veya alt nav’dan geçilir. **Sonsuz radyo** ilk kurulumda açık gelir;
  sonraki açılışlarda kullanıcı tercihi korunur, beğeni/geçmiş/playlist silinmez.
- **Arama:** ortalanmış açık mavi **Ara**, koyu gri yuvarlatılmış çubuk, X ile
  temizleme; **Artists** (yuvarlak avatar + `Sanatçı` + `>`) ve **Parçalar**
  (kare kapak + süre rozeti + `...` + dikey menü) kartları.
- **Erişim:** her parça çalınabilir; menüden radyo, beğeni, indirme, sanatçı ve
  çalma listesine ekleme yapılabilir. Alt nav Home / **Search** / Library /
  Settings; aktif Search ovali, başlık ve ikonlar kullanıcının vurgu rengini
  izler. Library eski kitaplık ekranını açar: profil/avatar ayarları, beğeniler
  ve dinleme geçmişi. Çalma listeleri arama kartlarından ve ana sayfa üstünden;
  Odalar ana sayfa üstünde ve aktif oda banner'ından erişilebilir.
- **Android:** R8 + kaynak küçültme açık; ABI APK'ları 20–26 MB. HTTP trafiği
  kapalı, tüm bağlantılar HTTPS/wss. CI, özel manifest/izinleri koruyan
  commit'li `android/` dosyalarını kullanıyor.
- **Linux:** Stripped binary, `ldd` ile doğrulanan `libmpv2` bağımlılığı,
  sürüm+build numaralı deb (`3.0.44-245`), doğru `StartupWMClass`,
  `/usr/bin/cloudtune` kısayolu ve tarball içinde masaüstü dosyası.
- **Windows:** MSVC LTCG + zorunlu `flutter_windows.dll`. `3.0.52+253` Setup.exe yayında;
  güncelleme bildirimi ZIP indirmez, GitHub sürüm sayfasını açar.
- **iOS:** 3.0.52+253 IPA kullanıcı tarafından verildiği gibi yüklendi; yeni iOS build bu Linux ortamında üretilemedi.
- **Uygulama:** Oda presence/ack senkronu, doğru kişi sayısı, avatar/discovery
  temizliği; yerel Whisper, indirme/kaydetme, sıralanabilir playlist ve TR/EN dil.

### İlk kurulum
1. Dosyayı indirin; Android'de **Bilinmeyen kaynaklardan yükleme** iznini verin.
2. APK'yı kurun ve uygulamayı açın. Uygulama doğrudan **ana sayfa** ile açılır;
   **sonsuz radyo** varsayılan olarak açıktır.
3. Bildirim iznini verin (arka plan çalma için); mikrofon izni yalnızca sesli
   arama düğmesine bastığınızda istenir.
4. Ayarlar → **Tema**'dan açık/koyu/sistem modunu ve vurgu rengini seçin.
5. Arama kutusuna şarkı yazın veya YouTube bağlantısı yapıştırın. İçerik
   kendiliğinden değişmez; yenilemek için yukarıdan aşağıya kaydırın.

### Cihaz uyumu

| Android | API | Destek |
|---|---|---|
| 7.0 – 7.1 | 24 – 25 | ✅ (`minSdk 24`) |
| 8 – 10 | 26 – 29 | ✅ |
| 11 – 14 | 30 – 34 | ✅ |
| 15+ | 35+ | ✅ (`targetSdk 36`) |

`arm64-v8a`, `armeabi-v7a`, `x86_64` ayrı paketler; bilinmeyen mimaride
`CloudTune-universal.apk` kullanılır. Uygulama güncelleyicisi cihazın ABI'sini
algılar ve uygun paketi indirir. Telefon, tablet, katlanabilir ve geniş ekran
cihazlar desteklenir (`supports-screens`, `resizeableActivity`).

---

## 🔄 Güncelleme

Uygulama açılışta `update.json` dosyasını okur; yeni sürüm varsa ana sayfada
bildirim çıkar. İndirilen APK cihazın ABI'sine göre seçilir (arm64 / armv7 /
x86_64 / evrensel). Kurulum için “Bilinmeyen kaynaklardan yükleme” izni gerekir.

Manifest iki adresten erişilebilir:

- Raw (her zaman güncel): `https://raw.githubusercontent.com/Arise1881/cloudtune-dist/main/update.json`
- GitHub Pages (CDN önbellekli): `https://arise1881.github.io/cloudtune-dist/update.json`

## 📁 Bu depodaki dosyalar

| Dosya | Açıklama |
|---|---|
| `README.md` | Bu sayfa — indirme, kurulum, uyum, güncelleme, gizlilik |
| `index.html` | GitHub Pages indirme portalı (sürüm kartları, QR kodlar) |
| `update.json` | Uygulama içi güncelleyicinin okuduğu OTA manifest |
| `apps.json` | AltStore / SideStore için iOS kaynak manifesti |
| `icon.png` | Uygulama ikonu (Pages ve Linux masaüstü girişi) |
| `header.png` | Pages başlık görseli |
| `apk-qr.png` | Android indirme QR kodu |
| `ipa-qr.png` | iOS kaynak QR kodu |
| `sidestore-qr.png` | SideStore kurulum QR kodu |
| `video-poster.png` | Pages video kapak görseli |
| `tunnel.txt` | Cloudflare tünel / altyapı notu |

Kurulabilir dosyalar depoda değil,
[son sürüm](https://github.com/Arise1881/cloudtune-dist/releases/tag/cloudtune-latest)
asset'lerinde tutulur: `CloudTune-arm64.apk`, `CloudTune-armv7.apk`,
`CloudTune-x86_64.apk`, `CloudTune-universal.apk`, `CloudTune-linux.deb`,
`CloudTune-linux.tar.gz`, `CloudTune-setup.exe`, `CloudTune.ipa`.

---

## 🔐 Gizlilik

Dinleme geçmişi, beğeniler, çalma listeleri, avatar, indirilenler, Whisper
transkriptleri ve dil tercihi yalnızca cihazda saklanır. Ses kaydı cihazda metne
çevrilir, sunucuya gönderilmez; mikrofon yalnızca siz dokunduğunuzda açılır.
Oda durumu genel bir MQTT relay üzerinden taşınır; oda kodunu/şifresini bilmeyen
kişiler aynı kanalı dinleyebilir, bu yüzden hassas bilgi paylaşmayın. Onarım
logları cihazda kalır; e-posta veya uzak servise veri gönderilmez. PC kapalıyken
de uygulama çalışır; yerel servis bağımlılığı yoktur.

## 📄 Lisans

MIT — [kaynak depo](https://github.com/Arise1881/cloudtune)
