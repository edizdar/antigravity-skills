---
name: hafiza
description: >-
  Creates or updates a short project memory file (PROJE_HAFIZASI.md) in the project root so a new
  chat can continue without re-scanning the whole project, and loads it in a new chat.
  Activate ONLY when the user explicitly asks (e.g., "hafiza", "hafızayı güncelle",
  "proje hafızası çıkar", "hafıza yükle"). Do NOT activate automatically.
---

# Proje Hafızası (PROJE_HAFIZASI.md)

Amaç: sohbet geçmişi silinse bile projeye kısa sürede kaldığı yerden devam edebilmek ve token/limit harcamasını azaltmak.

## Mod 1: Kaydet / Güncelle ("hafıza", "hafızayı güncelle", "proje hafızası çıkar")
1. Mevcut `PROJE_HAFIZASI.md` varsa önce onu oku; **sıfırdan yazma, güncelle**. Eski ve hâlâ geçerli bilgiyi koru, geçersiz olanı çıkar.
2. Yalnızca gerekli kaynakları oku: `README.md`, klasör yapısı, `git log -n 15 --oneline`, `git status --short`, ana yapılandırma dosyası (`package.json`, `pyproject.toml` vb.). Tüm kaynak kodu okuma.
3. Dosyayı proje kök dizinine yaz. Gereksiz uzatmadan öz ve net tut (küçük/orta projelerde ~100–150 satır; büyük veya çoklu platformlu projelerde projenin geleceği için kritik hiçbir bilgiyi kaybetmemek adına gerektiği kadar uzayabilir).
4. Yalnızca gerçekten gördüğünü yaz. Tahmin ve uydurma bilgi yazma. Emin değilsen `[DOĞRULANACAK]` işaretle.
5. **Asla** şifre, API anahtarı, token, kişisel veri veya `.env` içeriği yazma.
6. **Public GitHub'a gönderme:** `PROJE_HAFIZASI.md` iç çalışma notudur; projede `.gitignore` varsa `PROJE_HAFIZASI.md` satırının eklendiğinden emin ol (yerelde ve Yandex Disk yedeğinde kalır, Public GitHub reposuna karışmaz).

### Dosya Şablonu
```markdown
# PROJE HAFIZASI — <Proje Adı>
Son güncelleme: <YYYY-MM-DD> | Branch: <branch>
Sürümler (Yerel / GitHub): <v1.0.1 / v1.0.0 — çoklu platformda: Windows v1.0.3 (GH v1.0.2) · Android v1.0.1 (GH v1.0.1)>

## 1. Amaç ve Kullanım
<Proje ne amaçla yapıldı, kim nerede nasıl kullanır, 2-3 cümle>

## 2. Ana Özellikler ve Çalışma Mantığı
- Özellikler: <uygulamanın tüm ana özellikleri kısa maddelerle>
- Çalışma akışı: <girdi → işlem → depolama/çıktı, ekranlar/modüller nasıl bağlanır>

## 3. Teknoloji, Ortam ve Derleme
- Teknoloji / Platformlar: ...
- Repo / Yayın: `https://github.com/edizdar/<repo>` *(veya "Henüz GitHub'da yayınlanmadı — yalnızca yerel")* · Canlı adres *(varsa)*
- Ortam gereksinimleri: *(ör. Python 3.12, Node 20, JDK 17, FFmpeg)*
- Çalıştır / derle / paketle: `komutlar` *(varsa InnoSetup/PyInstaller/Gradle script'i ve Android `.jks` dosya yolu — şifre yazma)*
- Gerekli `.env` anahtarları *(yalnızca anahtar adları, değer/şifre yazma)* & Veri konumu *(kurulumlu `%APPDATA%` / portable `data/`)*

## 4. Dosya Haritası
| Dosya / Klasör | Görevi |
|---|---|

## 5. Alınan Kritik Kararlar
- <Karar> — <neden>

## 6. Mevcut Durum ve Son Değişiklikler
- Son değişiklikler (son 3–5 önemli değişiklik, tarih/sürümle):
  - `<YYYY-MM-DD>` (`vX.Y.Z`): ...
- Tamamlanan: ...
- Yarım kalan: ...

## 7. Bilinen Sorunlar ve Yapılacaklar
- [ ] ...

## 8. Dikkat Edilecek Kurallar
- <Bu projeye özgü tuzaklar, değiştirilmemesi gerekenler>
```

## Mod 2: Yükle ("hafıza yükle", yeni sohbetin başında)
1. Yalnızca `PROJE_HAFIZASI.md` dosyasını oku.
2. 3-5 satırda özetle: amaç, mevcut durum, sıradaki iş.
3. Projeyi baştan tarama. Sadece görev için gereken dosyaları aç.
4. Dosya yoksa bunu bildir ve "hafıza" ile oluşturmayı öner.

## Doğrulama
- Yazdıktan sonra dosyanın var olduğunu, kritik bilgilerin eksiksiz olduğunu ve şifre/gizli veri içermediğini kontrol et.
- Kullanıcıya yalnızca dosya yolunu ve neyin güncellendiğini kısaca söyle; içeriği sohbette tekrar yazma.
- Kapanışta her birinin ne işe yaradığını belirterek kısa hatırlat:
  - Aynı sohbette devam edip bağlamı/limiti rahatlatmak için: **`/compact`**
  - Yeni temiz sohbette kaldığın yerden devam etmek için: **`hafıza yükle`**
  - Bu oturumda çıkan kalıcı bir düzeltmeyi/kuralı sonraki işlere öğretmek için: **`/learn`**
