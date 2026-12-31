# Antigravity Skill'lerim / My Antigravity Skills

![Version](https://img.shields.io/badge/version-v1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Antigravity%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)

[Türkçe (TR)](#türkçe-tr) · [English (EN)](#english-en) · [Detaylı Kullanım Rehberi (TR Wiki)](https://github.com/edizdar/antigravity-skills/wiki/Kullanim-Rehberi-TR) · [Detailed User Guide (EN Wiki)](https://github.com/edizdar/antigravity-skills/wiki/User-Guide-EN) · [Önerilen `/` Komutları](https://github.com/edizdar/antigravity-skills/wiki/Antigravity-Komutlari-TR) · [CHANGELOG](CHANGELOG.md)

---

## Türkçe (TR)

Google Antigravity için **hiç teknik bilgisi olmayan birinin bile kolayca kurup kullanabileceği**, gerçek projelerde test edilmiş **Global Kurallar (`GEMINI.md`)** ve **5 temel Global Skill** koleksiyonu.

### 1 Dakikada Mantık: Kural ve Skill Nedir?
* **Global Kural (`GEMINI.md`):** Antigravity'nin her sohbette otomatik bildiği temel çalışma kurallarıdır *(proje klasörü, kısa/net yanıt, yerel derleme sürümü, güvenli Git vb.)*.
* **Global Skill (`skills/<ad>/SKILL.md`):** Yalnızca sen çağırdığında devreye giren uzmanlık paketleridir. Normal sohbetlerde gereksiz limit (token) harcamazlar.

### İçindekiler

| Bileşen | Dosya | Ne İşe Yarar? | Sohbete Ne Yazacaksın? |
|---|---|---|---|
| **Global Kurallar** | [`GEMINI.md`](GEMINI.md) | Kategori klasörüne proje açma, derlemede patch sürüm artırma, `PROJE_HAFIZASI.md` otomatik okuma, güvenli Git ve kısa yanıt modu. | Otomatik aktif *(uzun anlatım için: `"detaylı anlat"`)* |
| **`planlama`** | [`skills/planlama/SKILL.md`](skills/planlama/SKILL.md) | Kod yazmadan önce 6 soruluk keşif, piyasa incelemesi, robotik olmayan estetik tasarım yönü ve onay kapısı. | `"planlama skilliyle ... planla"` |
| **`kodlama`** | [`skills/kodlama/SKILL.md`](skills/kodlama/SKILL.md) | Belirttiğin platforma (Windows, Android 7.0+/TV, Linux, Web) uygun, Koyu/Açık temalı, TR/EN, uygulama içi Yardım & Hakkında + platforma özel "Uygulamalarım", uygulama içi güncelleme ve Kurulumlu/Portable veri korumalı kodlama. | `"kodlama skilliyle android ve windows için ... yap"` |
| **`hata-kontrolu`** | [`skills/hata-kontrolu/SKILL.md`](skills/hata-kontrolu/SKILL.md) | P0/P1/P2 önem sınırı, mekanik ön tarama, sınıf bazlı temizlik, gerçek çalıştırma kanıtı + 4 alan referansı (`video`, `içerik`, `tasarım`, `cihaz arıza`). | `"hata kontrolü yap"` |
| **`github`** | [`skills/github/SKILL.md`](skills/github/SKILL.md) | Sadece manuel yayın, kişisel veri (PII) & güvenlik taraması, zorunlu `screenshots/`, TR/EN `README.md`, SEO/topics, kategorili `CHANGELOG.md`/Release, standart asset + SHA256, zorunlu Wiki ve çoklu platform bağımsız sürüm. | `"GitHub'da yayınla"` |
| **`hafiza`** | [`skills/hafiza/SKILL.md`](skills/hafiza/SKILL.md) | Uzun sohbeti kapatıp yeni sohbette projeyi baştan taramadan devam etmek için `PROJE_HAFIZASI.md` oluşturur/günceller ve yükler. | `"hafızayı güncelle"` / `"hafıza yükle"` |

### Sıfırdan Kurulum (Kod Bilmeyenler İçin Bile Kolay)

#### Yöntem A — ZIP İndirip Kopyalama (En Kolay)
1. Bu sayfada üstteki yeşil **`Code`** butonuna, ardından **`Download ZIP`** seçeneğine tıklayın ve ZIP dosyasını klasöre çıkartın.
2. Çıkan klasördeki `skills` altındaki 5 klasörü (`planlama`, `kodlama`, `hata-kontrolu`, `github`, `hafiza`) kopyalayın.
3. Bilgisayarınızda şu klasörü açıp içine yapıştırın *(klasör yoksa kendiniz oluşturun)*:
   * **Windows:** `C:\Users\<KullaniciAdiniz>\.gemini\config\skills\`
   * **macOS / Linux:** `~/.gemini/config/skills/`
4. İsterseniz `GEMINI.md` dosyasını da `~/.gemini/GEMINI.md` içine kopyalayın ve içindeki `<PROJECTS_ROOT>` yazısını kendi projelerinizin durduğu klasör yoluyla değiştirin.
5. `skills/kodlama/SKILL.md` ve `skills/github/SKILL.md` içindeki `Erol Dizdar`, `https://www.eroldizdar.tr` ve `edizdar` alanlarını kendi adınız/siteniz/GitHub hesabınızla değiştirin.

#### Yöntem B — Git ile Kurulum
```bash
git clone https://github.com/edizdar/antigravity-skills.git
```
Ardından `skills/*` klasörlerini `~/.gemini/config/skills/` içine kopyalayın.

> **Kurulum Testi:** Antigravity'de yeni bir sohbet açıp `"planlama skilliyle küçük bir yapılacaklar listesi planla"` yazın. Önce size 6 keşif sorusu sorup kod yazmadan plan hazırlıyorsa kurulum tamamdır.

### Bu Skill'lerle Birlikte Önerilen Antigravity `/` Komutları

| Komut | Hangi Skill ile Birlikte Kullanılır? | Ne İşe Yarar? | Kota Etkisi |
|---|---|---|---|
| `/grill-me` | `planlama` | Fikrin henüz net değilse seni kısa sorularla sorgulayıp kararları netleştirir. | Düşük |
| `/compact` | `hafiza` / `hata-kontrolu` | Aynı sohbette devam ederken geçmişi özetleyip limiti rahatlatır. | Kota kurtarır |
| `/learn` | `hata-kontrolu` / `hafiza` | O sohbette yaptığın kalıcı bir düzeltmeyi sonraki görevlere öğretir. | Düşük |
| `/browser` | `kodlama` / `hata-kontrolu` / `github` | Yerleşik tarayıcıda canlı arayüz testi, ekran görüntüsü ve ilk Wiki sayfasını açma. | Orta |
| `/boost` | `hata-kontrolu` | Normal yolla çözülemeyen çok inatçı hatalarda derin düşünme uygular. | Yüksek |
| `/goal` / `/teamwork` / `/swarm` | Büyük projeler | Uzun veya çok parçalı işler içindir — günlük işlerde kota nedeniyle gerekmedikçe kullanmayın. | Çok yüksek |

> **Adım Adım Tüm Senaryolar, SSS ve Örnek Sohbetler:**
> * **[Detaylı Kullanım Rehberi (TR Wiki)](https://github.com/edizdar/antigravity-skills/wiki/Kullanim-Rehberi-TR)**
> * **[Önerilen Antigravity `/` Komutları Rehberi (TR Wiki)](https://github.com/edizdar/antigravity-skills/wiki/Antigravity-Komutlari-TR)**

---

## English (EN)

A beginner-friendly, battle-tested collection of **Global Rules (`GEMINI.md`)** and **5 core Global Skills** for Google Antigravity.

### Quick Setup
1. Download the ZIP (`Code` → `Download ZIP`) or clone:
   ```bash
   git clone https://github.com/edizdar/antigravity-skills.git
   ```
2. Copy the 5 folders inside `skills/` (`planlama`, `kodlama`, `hata-kontrolu`, `github`, `hafiza`) into:
   * **Windows:** `C:\Users\<YourUsername>\.gemini\config\skills\`
   * **macOS / Linux:** `~/.gemini/config/skills/`
3. Optionally copy `GEMINI.md` to `~/.gemini/GEMINI.md` and replace `<PROJECTS_ROOT>` with your own projects directory.
4. Replace `Erol Dizdar`, `https://www.eroldizdar.tr`, and `edizdar` in `skills/kodlama/SKILL.md` and `skills/github/SKILL.md` with your own details.

### Full Documentation (Wiki)
* **[Detailed User Guide (EN Wiki)](https://github.com/edizdar/antigravity-skills/wiki/User-Guide-EN)**
* **[Recommended Antigravity `/` Commands (EN Wiki)](https://github.com/edizdar/antigravity-skills/wiki/Antigravity-Commands-EN)**

---

### Geliştirici / Developer
**Erol Dizdar** · [https://www.eroldizdar.tr](https://www.eroldizdar.tr) · [GitHub (@edizdar)](https://github.com/edizdar)

### Lisans / License
Bu proje [MIT Lisansı](LICENSE) altında yayınlanmıştır. / Licensed under the [MIT License](LICENSE).
