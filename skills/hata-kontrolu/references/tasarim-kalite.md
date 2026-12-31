# 2D / 3D Tasarım Kalite Kontrol Listesi

Tüm bulguları **P0 / P1 / P2** olarak sınıflandır; çıktı görselini/modelini incelemeden "hazır" deme.

## 1. Estetik, Kompozisyon ve Robotik Görünüm Kontrolü
- Tasarım sıradan "yapay zeka şablonu" (aşırı mor/neon gradyan, gereksiz parlama, tekdüze kutu yığını, rastgele emoji simge) gibi mi duruyor?
- Görsel hiyerarşi net mi: bakış ilk olarak ana mesaja/öğeye gidiyor mu?
- Hizalama, grid, kenar boşlukları (padding/margin) ve simetri/denge tutarlı mı?

## 2. Renk, Kontrast ve Tipografi
- Metin–arka plan kontrastı rahat okunuyor mu (küçük ekranda ve uzaktan bile)?
- Renk paleti uyumlu ve kontrollü mü (çok fazla rastgele renk yok)?
- Yazı tipleri, boyut/ağırlık hiyerarşisi ve Türkçe karakterler (`ğ, ü, ş, ı, İ, ö, ç`) düzgün mü?
- Kesilen, taşan veya üst üste binen metin/öğeler var mı?

## 3. Logo, Simge ve 2D Çıktılar
- Logo küçük boyutta (`16px`–`32px` favicon/ikon) hâlâ net ve tanınabilir mi?
- Simgeler tek bir tutarlı çizgi kalınlığı ve tarzda mı?
- Hedef boyut/oran (thumbnail `1280x720`, Instagram, baskı/CMYK, şeffaf PNG/SVG) doğru mu?

## 4. 3D / CAD Özel Kontrolleri (Blender / Three.js / CAD ise)
- Ölçüler, birimler (mm/cm/m) ve parçalar arası toleranslar doğru mu?
- Çakışan/içe geçen yüzey (Z-fighting / intersection), ters normal veya delikli/su geçirir mesh (3D baskıda manifold hatası) var mı?
- Işıklandırma, gölge, materyal/doku UV eşlemesi ve kamera kadrajı temiz mi?
- Dışa aktarma formatı (`STL`, `STEP`, `DXF`, `GLB`, `PNG`) gerçekten açılıp doğrulandı mı?
