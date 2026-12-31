# Cihaz / Sistem / Donanım Arıza Tespiti Kontrol Listesi

Tüm adımlarda tahmin yerine **kanıt ve katmanlı eleme** uygula. Geri alınamaz veya veri/donanım riski taşıyan hiçbir işlemi onay almadan yaptırma.

## 1. Güvenlik ve Veri Koruma (İlk Adım)
- Elektrik, yüksek sıcaklık, pil şişmesi veya veri kaybı riski varsa **önce güvenlik ve yedekleme uyarısı** ver.
- BIOS/firmware güncellemesi, disk biçimlendirme veya kayıt defteri değişikliği öncesi geri dönüş/yedek planını belirt.

## 2. Belirti ve Değişiklik Toplama
- Sorun tam olarak ne zaman başladı; öncesinde güncelleme, düşme/darbe, yeni yazılım/sürücü veya donanım değişikliği oldu mu?
- Hata kodu, mavi ekran (BSOD) kodu, bip/LED sinyali veya tekrar etme koşulu nedir?

## 3. Katmanlı Kök Neden Elemesi (Basitten Zora)
Her adımda **yalnızca tek değişken** değiştir ve sonucu doğrula:
1. **Güç ve Fiziksel Bağlantı:** Priz, adaptör, pil, kablo, port, gevşek soket/RAM/SSD, aşırı ısınma/fan tıkanıklığı.
2. **Firmware / BIOS / Ağ Katmanı:** BIOS algılama, boot sırası, tarih/saat, ağ bağlantısı/DNS/IP.
3. **İşletim Sistemi ve Sürücü:** Windows Event Viewer (Olay Görüntüleyici), Aygıt Yöneticisi hata kodları, son sürücü/güncelleme, güvenli mod testi.
4. **Yazılım / Çakışma:** Arka plan servisi, antivirüs/izin, bozuk profil/yapılandırma, temiz önyükleme.
5. **Donanım Sağlığı (Kanıtlı):** Disk SMART/sağlık, RAM testi, CPU/GPU sıcaklık ve yük testi, farklı kablo/port/cihazda çapraz deneme.

## 4. Doğrulama ve Kapanış
- Çözüm uygulandıktan sonra sorunun yeniden tetiklenmediğini (yeniden başlatma / yük altında test) doğrula.
- Kök nedeni, uygulanan adımı ve tekrarlamaması için önleyici tavsiyeyi kısa raporla.
