# Changelog / Değişiklik Geçmişi

## [v1.0.0] - 2026-12-31

### İlk Sürüm / Initial Release

**Türkçe (TR):**
- **Global Kurallar (`GEMINI.md`):** Kategori bazlı proje yerleşimi, teslim derlemesi başına otomatik patch sürüm artışı, `PROJE_HAFIZASI.md` otomatik okuma, uçtan uca otonom tamamlama, güvenli Git işlemleri ve kısa/net yanıt (Terse Mode) kuralları eklendi.
- **`planlama` Skill'i:** Kodlama öncesi keşif, 6 sorulu beklenti netleştirme, piyasa incelemesi, robotik olmayan estetik tasarım yönü ve onay kapısı eklendi.
- **`kodlama` Skill'i:** Acele etmeden geliştirme, hedef platform/donanım seçimi (Android 7.0+ / API 24+ ve TV D-Pad dahil), robotik olmayan tasarım sistemi + Koyu/Açık tema, TR/EN çift dil, uygulama içi Yardım/Rehber, Hakkında & platforma özel "Uygulamalarım" mağazası, GitHub'a yönlendirmeden uygulama içi güncelleme, kurulumlu/portable veri koruma ve yerel log standartları eklendi.
- **`hata-kontrolu` Skill'i + 4 `references/` Kontrol Listesi:** P0/P1/P2 önem sınırı, mekanik ön tarama, sınıf bazlı temizlik, gerçek çalıştırma kanıtı (Qt/PySide6 ve Android/TV ek kapıları dahil) ve yazılım dışı 4 alan (`video-kalite.md`, `icerik-kalite.md`, `tasarim-kalite.md`, `cihaz-ariza.md`) referans listeleri eklendi.
- **`github` Skill'i:** Sadece manuel yayın, yayın öncesi güvenlik ve kişisel veri (PII) taraması, zorunlu `screenshots/`, TR/EN saf Markdown `README.md`, SEO/topics temizliği, kategorili `CHANGELOG.md` ve Release notları, standart asset adlandırma + `SHA256SUMS.txt`, zorunlu GitHub Wiki, yayın sonrası doğrulama ve çoklu platform bağımsız sürüm kuralları eklendi.
- **`hafiza` Skill'i:** Uzun sohbetlerde limit tasarrufu ve projeye aylar sonra bile kaldığı yerden devam için `PROJE_HAFIZASI.md` oluşturma/güncelleme ve yükleme akışı eklendi.

**English (EN):**
- **Global Rules (`GEMINI.md`):** Added category-based project placement, once-per-deliverable local patch versioning, `PROJE_HAFIZASI.md` auto-read, autonomous end-to-end completion, safe Git operations, and Terse Mode response rules.
- **`planlama` Skill:** Added unhurried pre-coding discovery (6-question intent clarification), competitor review, non-robotic visual/aesthetic design direction, and explicit approval gate.
- **`kodlama` Skill:** Added personal software standards covering user-specified platforms/architectures (including Android 7.0+ / API 24+ and Android TV D-Pad), non-robotic design system + dark/light theme, TR/EN bilingual support, in-app Help & User Guide, About + platform-specific "My Apps" store, in-app updates without GitHub redirect, installed/portable data preservation, and crash logging.
- **`hata-kontrolu` Skill + 4 `references/` Checklists:** Added P0/P1/P2 severity gate, mechanical pre-scan, whole-bug-class cleanup, evidence-based runtime verification (with Qt/PySide6 and Android/TV gates), and 4 domain checklists (`video-kalite.md`, `icerik-kalite.md`, `tasarim-kalite.md`, `cihaz-ariza.md`).
- **`github` Skill:** Added manual-only release trigger, pre-push security & PII scan, mandatory `screenshots/`, bilingual TR/EN Markdown `README.md`, SEO/topics audit, categorized `CHANGELOG.md` & release notes, standardized assets + `SHA256SUMS.txt`, mandatory GitHub Wiki, post-publish verification, and multi-platform independent versioning.
- **`hafiza` Skill:** Added `PROJE_HAFIZASI.md` save/update/load workflow for token efficiency and seamless cross-session project continuity.
