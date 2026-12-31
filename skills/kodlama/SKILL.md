---
name: kodlama
description: >-
  Applies Erol Dizdar's personal software coding standards (unhurried execution, user-specified
  target platforms & hardware/architecture builds, crafted non-robotic UI/UX with cohesive
  design system & vector icons, dark/light theme, TR/EN bilingual support, in-app Help & User
  Guide, developer About section, MIT license, versioning, in-app updates without GitHub
  redirect, platform-specific My Apps / App Store, installed/portable data preservation,
  professional logo & icon, and logic/scenario error checking).
  Activate ONLY when the user explicitly asks to apply coding standards
  (e.g., "kodlama", "kodlama skilliyle yap", "kodlama standartlarıyla yap").
  Do NOT activate automatically unless requested.
---

# Erol Dizdar — Kodlama Standartları

## 0. Temel Kural: Acele Etme ve Ezbere Gitme (En Baştan Sona Geçerli)
- **Hiçbir aşamada bir an önce bitirmek için acele etme; anlamadan ezbere kodlama yapma.**
- Mimari, kodlama, arayüz, platform derlemeleri ve hata/mantık kontrolü adımlarının hiçbirini kestirmeden geçme, atlama veya yüzeysel bırakma.
- Hız yerine **doğruluk, estetik kalite, kararlılık ve eksiksizlik** önceliklidir.

## 1. Plan ve Mevcut Proje Uyumu
- **Onaylı bir plan varsa** (`planlama` skill'i veya sohbetten): Plana sadık kalarak kodla.
- **Sıfırdan yeni büyük bir proje başlatılıyorsa ve plan yoksa:** Önce `planlama` skill'ini kullanmayı öner; kullanıcı doğrudan kodla derse kritik belirsizlikleri kısaca netleştirip başla.
- **Yarıdan devam edilen mevcut projede:** Baştan gereksiz planlama yapma; varsa `PROJE_HAFIZASI.md` ve mevcut mimariye uyarak ilerle.

## 2. Hedef Platform ve Donanım Seçimi
- **Kullanıcı talimatında platform belirtmişse** (ör. *"android yap"*, *"android ve windows yap"*, *"web tabanlı"*, *"uzantı"*, *"bat dosyası"*): **yalnızca belirtilen platform(lar)** için geliştirme ve derleme yap; istenmeyen platformlarla limit harcama.
- **Hafif / arayüzsüz türler:** `.bat`, tek dosya script veya küçük uzantı gibi hafif türlerde yalnızca o türe teknik olarak uygun maddeleri uygula (ör. `.bat` dosyasında tema/mağaza zorlama).
- **Platform hiç belirtilmemişse:** Kodlamaya başlamadan önce (Madde 1 plan aşamasında) hangi platform(lar)la başlanacağını kısaca sor (ör. Windows PC, Android Mobil/TV, Linux, Web).
- **Donanım, mimari ve Android sürümü:** Seçilen platform(lar) için işlemci mimarilerini (`x64`, `arm64`, Android `arm64-v8a`/`armeabi-v7a`) değerlendir. **Android** projelerinde varsayılan hedef **Android 7.0+ (API 24+)**, tüm ekran boyutları/yoğunlukları ve telefon/tablet + **Android TV** (kumanda/D-Pad uyumu) olsun; yalnızca kullanılan özellik/API zorunlu kılıyorsa daha yüksek `minSdk` seç.

## 3. Profesyonel Estetik Arayüz, Tasarım Sistemi ve Kullanım Kolaylığı
- **Planla tam uyum:** `planlama` aşamasında onaylanmış bir renk paleti, tipografi, yerleşim veya simge/logo kararı varsa onu değiştirme — doğrudan tasarım token'ları / CSS değişkenleri ile birebir koda uygula. Planlama yapılmadan doğrudan kodlamaya geçildiyse aşağıdaki kuralları uygulayarak özgün tasarım sistemini oluştur.
- **Robotik "yapay zeka şablonu" görünümü yasaktır:** Sıradan mor/neon AI gradyanları, her yere tekdüze kutu kartlar yığma, abartılı parlama/gölge ve arayüz kontrollerinde rastgele emoji simgeler kullanma.
- **Özgün ve tutarlı tasarım sistemi:** Projenin karakterine uygun, göz yormayan, yüksek kontrastlı renk paleti (zemin → yüzey → yükseltilmiş katman + tek dengeli ana vurgu rengi), net tipografi hiyerarşisi ve ferah boşluk (whitespace) kullan.
- **Tema desteği:** Koyu / Açık tema (Dark / Light) ve sistem temasına uyum ekle; kullanıcı tercihi kalıcı kaydedilsin.
- **Profesyonel vektör simgeler:** Tüm buton, menü ve durum göstergelerinde tek bir tutarlı SVG simge ailesi (ör. Lucide, Tabler veya Material Symbols) kullan.
- **Responsive & Kolay Kullanım:** Telefon, tablet, masaüstü ve Android TV (kumanda/D-Pad odağı dahil) tüm ekran boyutlarına taşma/bozulma olmadan tam uyumlu olsun; en sık yapılan işlemler tek tıkla erişilebilir, sade ve sezgisel olsun.

## 4. Çift Dil Desteği (TR / EN)
- Her uygulamada mutlaka **Türkçe (`TR`)** ve **İngilizce (`EN`)** dil desteği olsun; varsayılan dil **`TR`**, dil seçimi kalıcı kaydedilsin (`localStorage`/config).
- Dil seçicide yalnızca `TR` / `EN` (veya `Türkçe` / `English`) kullan. `GB`, `UK`, `US` kodlarını ve bayrak emojilerini kullanma (Windows harf olarak gösterir).
- Kullanım rehberi, yardım sayfası, güncelleme bildirimi, "Uygulamalarım" mağazası ve hata mesajları dahil **tüm** metinler iki dilde eksiksiz olsun. `README.md` iki dilde yazılsın.

## 5. Uygulama İçi Kullanım Rehberi ve Yardım Sayfası
- Uygulama içinde tüm özellikleri ve adım adım kullanımı detaylı şekilde gösteren ayrı bir **Kullanım Rehberi / Yardım (Help & User Guide)** sayfası veya menüsü ekle (hem `TR` hem `EN`).

## 6. Geliştirici Bilgisi, Hakkında, Lisans ve Platforma Özel "Uygulamalarım"
- **Hakkında (About) bölümü:** **Erol Dizdar**, web **`https://www.eroldizdar.tr`**, GitHub **`edizdar`** (`https://github.com/edizdar`), güncel sürüm numarası ve *(varsa)* lisans bilgisini içerir (footer ve `README.md`'de de yer alır).
- **Lisans (projeye göre):** Kullanıcı başka bir lisans belirtmedikçe ve proje açık kaynak/lisans gerektiriyorsa Erol Dizdar adına **MIT** `LICENSE` ekle; proje için lisans gerekmiyorsa veya farklı lisans seçildiyse zorla MIT yazma.
- GitHub API çağrılarında her zaman `edizdar` kullanıcı adını kullan (asla yer tutucu bırakma).
- **Platforma Özel Uygulama Mağazası ("Uygulamalarım / My Apps"):**
  - Ana arayüzü kalabalıklaştırmadan **Hakkında (About) bölümü içinde veya hemen yanında uygun bir sekme/buton** olarak ekle *(saf CLI araçlarında gerekmez)*.
  - **Platforma özel filtreleme zorunludur:** Windows uygulamasında **yalnızca Windows** (`.exe`/`.msi`), Android (telefon/tablet/TV) uygulamasında **yalnızca Android** (`.apk`), Linux uygulamasında **yalnızca Linux** (`.AppImage`/`.deb`/vb.) sürümü bulunan `edizdar` uygulamaları listelenir ve ilgili platform dosyası doğrudan **uygulama içinden indirilir** *(Web/PWA'da CORS nedeniyle tarayıcı içi indirme mümkün değilse doğrudan release asset indirme linkini ver, GitHub repo sayfasına değil)*.
  - **Rate limit koruması:** `https://api.github.com/users/edizdar/repos?per_page=100&sort=updated` (fork/arşiv hariç) ve platform eşleşmesi yerel olarak **1–6 saat önbelleklenir (cache)**; açılışta gereksiz toplu API isteğiyle saatlik 60 istek limiti tüketilmez.
  - Mevcut uygulamayı `Yüklü / Installed` olarak işaretle. Çevrimdışı veya API limiti doluysa önbellekteki son listeyi göster, yoksa çökmeden TR/EN bilgi mesajı ver.

## 7. Logo ve Simge
- Projeye özel, işlevini yansıtan, sade, akılda kalıcı ve **`16px`–`32px` küçük boyutta bile net okunan** profesyonel vektör **logo** ve **uygulama simgesi** hazırla; rastgele geometrik şekil veya varsayılan framework simgesi bırakma.
- **Web/PWA:** `.svg` logo, `favicon`, `apple-touch-icon.png`, manifest simgeleri (`192`, `512`).
- **Masaüstü (Windows/Linux):** pencere, görev çubuğu, kurulum simgeleri (`.ico`/`.png`) build ayarına bağlı.
- **Android (Mobil/TV):** launcher/adaptive simgeler ve Android TV banner.
- Logoyu arayüzde (header/Hakkında) ve `README.md`'de göster.

## 8. Sürüm ve Uygulama İçi Güncelleme
- Her projede `v1.0.0` biçiminde sürüm olsun (Hakkında/footer/CLI `--version`, metadata ve `README.md`).
- Her yerel derlemede `GEMINI.md` kuralına uygun olarak patch sürümünü artır; **GitHub'a push, tag veya release yapma**.
- **Çoklu platform uyumlu kontrol:** Yalnızca `/releases/latest` yerine `https://api.github.com/repos/edizdar/<repo>/releases` listesini `User-Agent` başlığıyla sorgula; **yalnızca kendi platformuna ve mimarisine uygun asset** (`.exe`/`.msi`, `.apk`, `.AppImage`/`.deb`, `.dmg`) içeren en yüksek sürümü seç ve sonucu önbellekle.
- **Uygulama içi bildirim & indirme (GitHub sayfasına yönlendirme yasak):**
  - Açılışta engellemeden ve **"Güncellemeleri Kontrol Et / Check for Updates"** butonuyla kontrol et.
  - Yeni sürüm varsa TR/EN bildirim göster (sürüm numarası + sürüm notları özeti); dosyayı ilerleme çubuğuyla **uygulama içinden indirip yükle**.
  - **Windows:** Geçici klasöre indir; kurulum `.exe`/`.msi` ise başlatıp uygulamayı kapat, portable `.exe` ise küçük yardımcı script (`.bat`/PowerShell) ile kapatıp eski `.exe`'yi değiştir ve yeniden başlat.
  - **Android:** Uygulama içinde indir; `FileProvider` ve `REQUEST_INSTALL_PACKAGES` izniyle sistem kurulum ekranını aç. Üstüne kurulumun sorunsuz çalışması için her derlemede `versionCode` değerini artır ve **aynı release keystore (`.jks`)** ile imzala.
  - **Web / PWA:** Service Worker ile güncelleme bildir ve tek tıkla yenile.
  - **CLI:** Terminalde yeni sürümü bildir ve indirme/güncelleme seçeneği sun.
- Çevrimdışıysa veya GitHub API limiti (`403`/`429`) dolduysa hata verme, sessizce devam et.

## 9. Veri Koruma (Kurulumlu & Portable), Çevrimdışı Çalışma ve Loglama
- **Kurulumlu & Portable veri ayrımı:**
  - **Kurulumlu sürümde** ayar ve kullanıcı verilerini işletim sisteminin standart kullanıcı dizininde (`%APPDATA%`, `~/.config`, Android uygulama verisi) sakla; güncellemede sıfırlanmasın.
  - **Portable (taşınabilir) sürümde** verileri uygulamanın kendi yanındaki `data/` klasöründe tut (klasör taşındığında verilerle birlikte taşınsın); portable güncelleme yalnızca uygulama ikili dosyasını değiştirsin, `data/` klasörüne **asla dokunmasın**.
  - Kullanıcı verisi/ayarı tutan uygulamalarda tek tıkla **Yedekle / Geri Yükle (Dışa/İçe Aktar)** seçeneği sun.
- **Çevrimdışı çalışma:** İnternet gerektirmeyen çekirdek işlevler internetsiz ortamda sorunsuz çalışsın.
- **Çökme koruması ve yerel log:** Beklenmedik hatada uygulama sessizce kapanmasın; kullanıcıya TR/EN anlaşılır uyarı gösterip teknik hatayı yerel log dosyasına (`logs/`) yazsın.

## 10. Acele Etmeden Hata, Senaryo ve Mantık Kontrolü
- Kodlama bittikten sonra **acele etmeden** tüm kodları olası hatalara, gerçek kullanım senaryolarına ve **mantık hatalarına (logic bugs)** karşı detaylı kontrol et.
- Build, lint/typecheck ve mevcut testleri sıfır hatayla geçir.
- Uygulamayı gerçekten başlatıp temel akışları, kenar/uç durumları, `TR`/`EN` geçişini, Kullanım Rehberi/Yardım sayfasını, responsive/TV düzenini, güncelleme kontrolünü, platforma özel Uygulama Mağazasını ve gizli bilgi (`.env`/API key) olmadığını doğrula. Kanıtsız "çalışıyor" deme.
- Derin satır satır denetim veya inatçı bir hata çıktığında **`hata-kontrolu`** skill'ini kullan.
