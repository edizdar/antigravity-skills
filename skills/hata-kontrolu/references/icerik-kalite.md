# Makale / Blog / Hukuk / Belge Kalite Kontrol Listesi

Tüm bulguları **P0 / P1 / P2** olarak sınıflandır; doğrulamadan bilgi veya link bırakma.

## 1. Amaç, Doğruluk ve Tutarlılık
- Metin kullanıcının asıl amacına ve hedef kitlesine tam cevap veriyor mu?
- **5N1K** (Ne, Nerede, Ne Zaman, Nasıl, Neden, Kim) eksiksiz ve çelişkisiz mi?
- Tarih, sürüm numarası, istatistik, kanun maddesi veya emsal karar numarası **uydurulmuş mu**? Doğrulanmayan her detay temizlenmeli veya `[DOĞRULANACAK]` işaretlenmeli.
- Kişisel veri/gizli bilgi sızıntısı (yayınlanacak içerikte istenmeyen özel bilgi) var mı?

## 2. Dil, İmla ve Okunabilirlik
- Türkçe dilbilgisi, yazım/noktalama, başlık hiyerarşisi (`H1`–`H3`) ve paragraf akıcılığı temiz mi?
- Robotik/tekrarlı yapay zeka kalıpları veya gereksiz dolgu ifadeler var mı?

## 3. Blog / Web HTML Özel Kontrolleri (Blog/Tanıtım/Download ise)
- SEO paketi eksiksiz mi (Title 50–60 karakter, Meta Description 145–160 karakter, temiz slug, odak/LSI anahtar kelimeler, SSS)?
- HTML etiketleri dengeli ve geçerli mi (kapanmayan etiket, bozuk tablo/kod bloğu yok)?
- Tüm `<a href>` bağlantılarında `target="_blank"`, site dışı linklerde `rel="nofollow noopener noreferrer"` var mı?
- GitHub ekran görüntüleri (`raw.githubusercontent.com/...`) gerçekten mevcut ve `alt` + `<figcaption>` dolu mu?
- İndirme bağlantısı varsa belirgin buton/kutu olarak mı verilmiş?

## 4. Hukuk / Dilekçe Özel Kontrolleri (Dilekçe ise)
- Makam adı, taraf bilgileri, `KONU`, `AÇIKLAMALAR`, `EMSAL KARARLAR`, `HUKUKİ SEBEPLER`, `DELİLLER`, `SONUÇ VE İSTEM` ve `EKLER` eksiksiz mi?
- Yargılama giderlerinin karşı tarafa yükletilmesi ve matbu usul talepleri yer alıyor mu?
- Taslak/avukat kontrolü uyarısı sonda bulunuyor mu?
