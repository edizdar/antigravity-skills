# Antigravity Skill'lerim / My Antigravity Skills

![Version](https://img.shields.io/badge/version-v1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Antigravity%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)

[Türkçe (TR)](#türkçe-tr) · [English (EN)](#english-en) · [GitHub Wiki](https://github.com/edizdar/antigravity-skills/wiki) · [CHANGELOG](CHANGELOG.md)

---

## Türkçe (TR)

Google Antigravity için gerçek proje geliştirme süreçlerinde test edilerek olgunlaştırılmış kişisel **Global Kurallar (`GEMINI.md`)** ve **5 temel Global Skill** koleksiyonu.

### Neden Bu Koleksiyon?
* **Ezbere ve aceleci geliştirme yerine kontrollü akış:** Önce netleştirme (`planlama`), sonra standartlı üretim (`kodlama`), ardından kanıtlı kalite kontrolü (`hata-kontrolu`) ve eksiksiz yayın (`github`).
* **Daha az limit (token) harcaması:** Kısa/net yanıt modu (`GEMINI.md`), `PROJE_HAFIZASI.md` ile yeni sohbete temiz geçiş (`hafiza`) ve yalnızca gerektiğinde yüklenen `references/` alt dosyaları.
* **Sıfır robotik şablon arayüz:** Özgün renk/tipografi sistemi, tek aile vektör simgeler ve projeye özel logo kuralları.

### İçerik

| Bileşen | Konum | Ne İşe Yarar? | Nasıl Çağrılır? |
|---|---|---|---|
| **Global Kurallar** | [`GEMINI.md`](GEMINI.md) | Kategori klasörüne proje açma, derlemede otomatik patch sürüm artışı, `PROJE_HAFIZASI.md` otomatik okuma, güvenli Git ve kısa yanıt modu. | Her sohbette otomatik aktif |
| **`planlama`** | [`skills/planlama/SKILL.md`](skills/planlama/SKILL.md) | Kod yazmadan önce 6 soruluk keşif, piyasa incelemesi, estetik tasarım yönü, kapsam/risk analizi ve onay kapısı. | `"planlama skilliyle ..."` |
| **`kodlama`** | [`skills/kodlama/SKILL.md`](skills/kodlama/SKILL.md) | Seçili platform/donanım (Android 7.0+ & TV dahil), non-robotik tasarım sistemi, Koyu/Açık tema, TR/EN, uygulama içi Yardım, Hakkında + platforma özel "Uygulamalarım", uygulama içi güncelleme, Kurulumlu/Portable veri koruma ve loglama. | `"kodlama skilliyle android yap"` |
| **`hata-kontrolu`** | [`skills/hata-kontrolu/SKILL.md`](skills/hata-kontrolu/SKILL.md) | P0/P1/P2 önem sınırı, mekanik ön tarama, sınıf bazlı temizlik, gerçek çalıştırma kanıtı (Qt/PySide6 & Android/TV) + 4 alan referansı (`video`, `içerik`, `tasarım`, `cihaz arıza`). | `"hata kontrolü yap"` |
| **`github`** | [`skills/github/SKILL.md`](skills/github/SKILL.md) | Sadece manuel yayın, PII & güvenlik taraması, zorunlu `screenshots/`, TR/EN `README.md`, SEO/topics, kategorili `CHANGELOG.md`/Release, standart asset + SHA256, zorunlu Wiki ve çoklu platform bağımsız sürüm. | `"GitHub'da yayınla"` |
| **`hafiza`** | [`skills/hafiza/SKILL.md`](skills/hafiza/SKILL.md) | Uzun sohbetleri kapatıp yeni sohbette projeyi baştan taramadan devam etmek için `PROJE_HAFIZASI.md` oluşturur/günceller ve yükler. | `"hafızayı güncelle"` / `"hafıza yükle"` |

### Kurulum

1. Depoyu klonlayın veya indirin:
   ```bash
   git clone https://github.com/edizdar/antigravity-skills.git
   ```
2. `skills/` klasörü içindeki skill klasörlerini Antigravity global skill dizininize kopyalayın:
   * **Windows:** `C:\Users\<KullaniciAdiniz>\.gemini\config\skills\`
   * **macOS / Linux:** `~/.gemini/config/skills/`
3. İsterseniz [`GEMINI.md`](GEMINI.md) dosyasını `~/.gemini/GEMINI.md` konumuna kopyalayın ve `<PROJECTS_ROOT>` yer tutucusunu kendi proje dizininizle değiştirin.
4. `skills/kodlama/SKILL.md` ve `skills/github/SKILL.md` içindeki `Erol Dizdar`, `https://www.eroldizdar.tr` ve `edizdar` alanlarını kendi geliştirici bilgilerinizle güncelleyin.

### Önerilen Kullanım Akışı
1. `"planlama skilliyle ... planla"` → planı onayla
2. `"kodlama skilliyle <platform> için yap"` → derle ve test et
3. `"hata kontrolü yap"` → P0/P1 bulguları kapat, P2 listesini değerlendir
4. `"hafızayı güncelle"` → yeni sohbette devam için temiz hafıza
5. `"GitHub'da yayınla"` → tam sürüm paketi + Wiki yayını

Detaylı kullanım için [GitHub Wiki](https://github.com/edizdar/antigravity-skills/wiki) sayfasına bakabilirsiniz.

---

## English (EN)

A battle-tested personal collection of **Global Rules (`GEMINI.md`)** and **5 core Global Skills** for Google Antigravity, refined through real-world software, UI/UX, and release workflows.

### Why This Collection?
* **Disciplined end-to-end workflow:** Clarify intent first (`planlama`), build to consistent standards (`kodlama`), verify with hard evidence (`hata-kontrolu`), and ship complete releases (`github`).
* **Token & quota efficiency:** Terse Mode (`GEMINI.md`), compact project memory (`hafiza` → `PROJE_HAFIZASI.md`) for clean session handoffs, and on-demand `references/` checklists.
* **No robotic AI-slop UI:** Explicit design-system rules, cohesive vector icons, and custom logos.

### What's Included

| Component | Path | Purpose | Trigger Example |
|---|---|---|---|
| **Global Rules** | [`GEMINI.md`](GEMINI.md) | Category-based project directory, once-per-deliverable local patch versioning, `PROJE_HAFIZASI.md` auto-read, safe Git, and Terse Mode. | Always active |
| **`planlama`** | [`skills/planlama/SKILL.md`](skills/planlama/SKILL.md) | Unhurried pre-coding discovery (6 questions), competitor review, visual/aesthetic direction, scope/risks, and approval gate. | `"planlama skilliyle ..."` |
| **`kodlama`** | [`skills/kodlama/SKILL.md`](skills/kodlama/SKILL.md) | User-specified platforms/architectures (Android 7.0+ & TV D-Pad), non-robotic UI + dark/light theme, TR/EN, in-app Help, About + platform-specific "My Apps", in-app updates without GitHub redirect, installed/portable data preservation, and crash logs. | `"kodlama skilliyle android yap"` |
| **`hata-kontrolu`** | [`skills/hata-kontrolu/SKILL.md`](skills/hata-kontrolu/SKILL.md) | P0/P1/P2 severity gate, mechanical pre-scan, whole-bug-class cleanup, evidence-based runtime checks (Qt/PySide6 & Android/TV) + 4 domain checklists (`video`, `content`, `design`, `hardware`). | `"hata kontrolü yap"` |
| **`github`** | [`skills/github/SKILL.md`](skills/github/SKILL.md) | Manual-only release trigger, pre-push security & PII scan, mandatory `screenshots/`, TR/EN Markdown `README.md`, SEO/topics audit, categorized `CHANGELOG.md`/Release, standardized assets + SHA256, mandatory Wiki, and multi-platform independent versioning. | `"GitHub'da yayınla"` |
| **`hafiza`** | [`skills/hafiza/SKILL.md`](skills/hafiza/SKILL.md) | Creates, updates, and loads `PROJE_HAFIZASI.md` so new chats resume seamlessly without re-scanning the entire repo. | `"hafızayı güncelle"` / `"hafıza yükle"` |

### Installation

1. Clone or download this repository:
   ```bash
   git clone https://github.com/edizdar/antigravity-skills.git
   ```
2. Copy the folders inside `skills/` into your Antigravity global skills directory:
   * **Windows:** `C:\Users\<YourUsername>\.gemini\config\skills\`
   * **macOS / Linux:** `~/.gemini/config/skills/`
3. Optionally copy [`GEMINI.md`](GEMINI.md) to `~/.gemini/GEMINI.md` and replace `<PROJECTS_ROOT>` with your own projects root path.
4. Customize `Erol Dizdar`, `https://www.eroldizdar.tr`, and `edizdar` in `skills/kodlama/SKILL.md` and `skills/github/SKILL.md` with your own details.

---

### Geliştirici / Developer
**Erol Dizdar** · [https://www.eroldizdar.tr](https://www.eroldizdar.tr) · [GitHub (@edizdar)](https://github.com/edizdar)

### Lisans / License
Bu proje [MIT Lisansı](LICENSE) altında yayınlanmıştır. / Licensed under the [MIT License](LICENSE).
