---
name: hata-kontrolu
description: >-
  Single authoritative quality gate for software, video production, articles/documents,
  2D/3D design, and device/system troubleshooting: systematic root-cause debugging,
  purpose-driven inspection, P0/P1/P2 severity gate, and evidence-based verification.
  Activate when the user asks for "hata kontrolü", "hata ayıkla", "bug çöz", "code review",
  "arıza tespit", or for a non-trivial bug that survived one fix attempt.
  Do NOT load for trivial typos/one-line fixes.
---

# Hata Kontrolü ve Sistematik Hata Ayıklama

Tek ve eksiksiz kalite kapısı: tahmine dayalı düzeltme ve yapay hata uydurma yasaktır. Her bulgu gerçek kanıta dayanır.

### Önem Sınıflandırması ve Durma Kuralı (Zorunlu)
- **P0 (Kritik):** Çökme, veri kaybı, kırık ana akış, güvenlik/sızıntı, derleme/başlatma hatası → **Mutlaka düzelt.**
- **P1 (Önemli):** Yanlış mantık/hesaplama, bozuk UI/kırpılma/taşma, eksik `TR`/`EN`, ölü buton/menü → **Mutlaka düzelt.**
- **P2 (Kozmetik / Stil / Teorik İyileştirme):** Kendiliğinden koda **dokunma** (regresyon yaratma). Tüm P0/P1 işleri bitince bulduğun P2 maddelerini kısa numaralı liste olarak kullanıcıya sun, **ara verip sor**: *"Bunlardan düzeltmemi istediğin var mı, yoksa burada kapatalım mı?"*
- Gerçek **P0/P1/P2** hiçbir bulgu yoksa yapay hata uydurma; *"Hata bulunamadı, temiz"* deyip dur.

---

## Bölüm 1: Amaç ve Test Matrisi (Kodu Okumadan Önce)
İncelemeye başlamadan önce kısa bir liste çıkar:
1. Uygulama ne amaçla yapıldı, gerçek kullanımda nasıl çalışmalı?
2. Ana kullanıcı akışları (her önemli buton, form, ekran, komut, çıktı).
3. Olumsuz ve uç durumlar: boş/hatalı girdi, çevrimdışı/ağ hatası, dosya/izin hatası, sayfa yenileme/yeniden başlatma, büyük veri, `TR`/`EN` geçişi.

---

## Bölüm 2: Mekanik Ön Tarama + Satır Satır Hata Avı
Önce gözle okumadan **tek seferde mekanik/otomatik tarama** yap (derleyici/typecheck, linter, tüm `TR`/`EN` anahtar eşitliği kontrolü, boş `catch` / hardcoded gizli veri / kırık import grep taraması). Ardından ilgili/değiştirilen tüm dosyaları baştan sona, **satır satır** oku. Yüzeysel tarama ve "muhtemelen doğrudur" yasaktır. Her dosyada şunları özellikle ara:
- Tanımsız veya yanlış yazılmış değişken, eksik/bozuk `import`/`require`, yanlış dosya yolu veya büyük/küçük harf farkı.
- `null`/`undefined`/boş liste, sıfıra bölme, tip dönüşümü ve sınır (`off-by-one`) hataları.
- Eksik `await`, sessiz/boş `catch`, yakalanmayan promise reddi ve yarış durumu (race condition).
- State/UI kopukluğu; ölü veya işlevsiz buton, form ya da menü bağlantıları.
- **Mantık ve veri kalıcılığı hataları:** Hesaplama, tarih/saat, filtreleme, sıralama ve durum geçişi mantık hataları; uygulama kapatılıp açıldığında (kurulumlu & portable `data/`) ayar ve kullanıcı verilerinin gerçekten korunduğunu doğrula.
- Kaynak sızıntısı: kapatılmayan listener, timer, dosya veya bağlantı; çift tetiklenen event.
- Eksik `TR`/`EN` dil anahtarları, UTF-8/Türkçe karakter bozulması, Windows yol (`\`) ve satır sonu farkları.
- Güvenlik: sabit yazılmış API anahtarı/token/şifre, `.env` sızıntısı, XSS, injection veya güvensiz komut çalıştırma.
- **Tek Seferde Tam Tarama (Single-Pass Exhaustive Audit):** Kısmi örnekleme yapma. İlk turda tüm kaynak, layout, resource ve manifest dosyalarını envanterle; TR/EN anahtar eşitliği, koda gömülü metin, ölü dosya, boş/yedek UI durumu (ör. başlıksız not), ham HTML/Base64 içinde arama ve görsel/emülatör kontrolünü tek seferde tamamla.

---

## Bölüm 3: Gerçek Çalıştırma ve Kanıt (Tahmin Yasak)
**Kural:** `NO COMPLETION OR "FIXED" CLAIMS WITHOUT FRESH EXECUTION EVIDENCE.`
1. Build, lint/typecheck ve mevcut testleri çalıştır; hepsi sıfır hatayla geçmeli.
2. Uygulamayı **gerçekten başlat**; konsol, log ve terminalde hata veya kritik uyarı olmadığını doğrula.
3. Bölüm 1'deki her ana akış ve uç durumu tek tek çalıştırıp sonucu gör. UI projelerinde mobil, tablet ve masaüstü responsive görünümünü ve `TR`/`EN` geçişini doğrula.
4. Çalıştırılamayan (cihaz, ortam veya ağ eksikliği) adımları asla "geçti" sayma; açıkça `TEST EDİLEMEDİ (sebep)` yaz.

### Masaüstü GUI (Qt/PySide6) Ek Doğrulama Kapısı
- **Asla yalnızca `QT_QPA_PLATFORM=offscreen` görüntüsüne güvenerek "sorunsuz" deme** (eksik sistem fontları kırpılma ve taşmayı gizler). Geçici DB/config ile gerçek GUI platformunda ekran görüntüsü al.
- Tüm sayfaları, tüm alt sekmeleri, **tüm diyalogları** (oluşturma/düzenleme/ödeme dahil), açık `QComboBox` popup'ını ve `QCalendarWidget` takvimini hem **Açık** hem **Koyu** temada ve hem **`TR`** hem **`EN`** dilinde kontrol et.
- Qt QSS tuzaklarını zorunlu tara:
  - Kapsamsız `setStyleSheet("background: transparent;")` kullanma (alt butonlara sızar); `objectName` ile sınırla (`QWidget#transparentWrap`).
  - `app.setStyle("Fusion")` ve tema değişiminde `app.setPalette(...)` çağrıldığını doğrula (popup/takvim/tooltip OS temasını sızdırmasın).
  - `QPushButton`, `setTabText` ve menü metinlerinde `&` karakterini `&&` olarak kaçır.
  - Seçilebilir filtre/tarih butonlarının `checkable` + `QButtonGroup` ile aktif durumunu net gösterdiğini doğrula.

### Android / Mobil & TV Kısa Doğrulama Kapısı
- `minSdk` (varsayılan API 24 / Android 7.0+) uyumluluğunu, her derlemede `versionCode` artışını ve uygulama içi güncellemede `FileProvider` + `REQUEST_INSTALL_PACKAGES` izin akışını kontrol et.
- Farklı ekran boyutları/yoğunlukları ile Android TV'de kumanda/D-Pad odak sırasının takılmadan çalıştığını doğrula.

---

## Bölüm 4: Kök Neden Düzeltme, Regresyon ve Rapor
- **Kök neden kanıtlanmadan düzeltme yapma:** Tam hata izini oku, hatayı tekrar üret, `git diff` ve bileşen sınırlarını geriye doğru izle.
- **Sınıf Bazlı Temizlik (Fix the Whole Bug Class):** Bir dosyada bir hata sınıfı bulduğunda (ör. eksik `TR`/`EN`, QSS sızıntısı, yakalanmayan `null`, bozuk yol) yalnızca o satırı yamalayıp geçme — **tüm projede aynı kalıptan başka nerede varsa hepsini tek seferde tara ve kapat** ki sonraki turlarda aynı tür hata tekrar çıkmasın.
- **Tek hedefli düzeltme:** Yalnızca kanıtlı **P0/P1** hataları düzelt; alakasız refactor veya P2 kozmetik değişiklik yapma.
- **Düzeltme sonrası doğrulama:** Dokunulan dosyayı tekrar oku, düzeltilen hatayı ve etkilenen akışı yeniden test et.
- **Regresyon kontrolü:** Tüm düzeltmeler bitince build'i ve tüm test matrisini son kez baştan çalıştır.
- **3 deneme kuralı:** 3 denemede çözülmüyorsa veya her düzeltme yeni hata üretiyorsa **dur**, mimariyi kullanıcıyla tartış.
- **Limit tasarrufu:** Küçük/orta projelerde subagent açma; yalnızca büyük/çok modüllü projelerde bağımsız `research` (salt okunur) subagent kullan.

### Zorunlu Kısa Teslim Raporu
1. Test edilen senaryolar (`GEÇTİ` / `KALDI` / `TEST EDİLEMEDİ`).
2. Bulunup düzeltilen hatalar (`dosya:satır` veya konum + kök neden).
3. Çalıştırılan komutlar/kontroller ve sonuçları.
4. Varsa **P2 (kozmetik/iyileştirme)** listesi → kullanıcıya sor.

---

## Bölüm 5: Kodlama Dışı Alanlarda Kalite Kontrolü (Yalnızca İlgili Dosyayı Oku)
Görev yazılım dışındaysa derleme/Qt/Android adımları yerine **yalnızca ilgili tek referans dosyasını** oku ve aynı **P0/P1/P2 + kanıt** disiplinini uygula:
- **Video & Animasyon:** [video-kalite.md](./references/video-kalite.md)
- **Makale / Blog / Hukuk / Belge:** [icerik-kalite.md](./references/icerik-kalite.md)
- **2D / 3D Tasarım & CAD:** [tasarim-kalite.md](./references/tasarim-kalite.md)
- **Cihaz / Sistem / Donanım Arıza Tespiti:** [cihaz-ariza.md](./references/cihaz-ariza.md)

---

## Kapanış Adımı (İşlemler Bittikten Sonra)
Tüm kontroller ve kullanıcı onaylı düzeltmeler tamamlandığında:
1. Bir proje klasöründe değişiklik yapıldıysa **`hafızayı güncelle`** (veya `PROJE_HAFIZASI.md` yoksa oluşturmayı öner).
2. Kapanışta her birinin ne işe yaradığını belirterek kısa hatırlat:
   - Aynı sohbette devam edip bağlamı/limiti rahatlatmak için: **`/compact`**
   - Bu oturumda çıkan kalıcı bir düzeltmeyi/kuralı sonraki işlere öğretmek için: **`/learn`**
