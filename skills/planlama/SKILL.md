---
name: planlama
description: >-
  Deep, unhurried planning skill for software, UI/UX, video, content, or general projects.
  Prevents rushing and guesswork: clarifies exact intent first, researches comparable real-world
  products when useful, defines intentional visual/aesthetic direction (avoiding generic robotic
  AI-looking UIs), maps real user flows, risks, and edge cases, and waits for explicit approval
  before any implementation starts.
  Activate when the user explicitly requests planning (e.g., "planlama", "planlama skilliyle",
  "önce planla", "detaylı plan çıkar"). Do NOT activate automatically unless requested.
---

# Detaylı Planlama ve Tasarım Yönü Standartları

## 0. Temel Kurallar (Kesinlikle İhlal Edilmez)
- **Acele etme ve ezbere gitme:** İsteği hazır kalıplara sıkıştırıp hızlıca kodlamaya geçmek **kesinlikle yasaktır**.
- **Anlamadan ilerleme:** Eksik, muğlak veya birden fazla anlama gelebilecek her kritik noktada varsayım yapma; önce kullanıcıya kısa ve net sorular sor.
- **Bu skill kod yazmaz:** `planlama` aşamasının tek çıktısı, kullanıcı onayına sunulan eksiksiz ve uygulanabilir plandır. Kullanıcı açıkça onay vermeden uygulamaya/kodlamaya geçme.

---

## 1. İsteği Gerçekten Anlama (Keşif ve Netleştirme — En Kritik Adım)
Plan yazmadan önce projenin ruhunu ve beklentisini eksiksiz kavra. Aşağıdaki 6 soruyu tek tek netleştir; kullanıcının mesajında açıkça cevaplanmayanları **tahmin etme, kısa ve net sorularla kullanıcıya sor**:
1. **Neden yapılıyor?** Bu proje belirli bir **sorunu çözmek** için mi, yoksa mevcut bir **işi kolaylaştırmak / hızlandırmak / otomatikleştirmek** için mi yapılıyor?
2. **Temel amaç ve beklenti ne?** Proje bittiğinde hangi somut sonucu üretmeli; kullanıcı ne görürse *"tam istediğim gibi olmuş"* diyecek?
3. **Hedef kitle kim, kimler kullanacak?** (Örn. sadece geliştiricinin kendisi, teknik olmayan son kullanıcılar, TV/kumanda kullanıcıları, mobil kullanıcılar, belirli bir meslek grubu vb.)
4. **Nerede ve hangi koşullarda kullanılacak?** (Evde, ofiste, internetsiz ortamda, taşınabilir USB/portable, mobilde tek elle, TV karşısında uzaktan kumandayla vb.)
5. **Nasıl çalışması isteniyor?** Kullanıcının kafasındaki temel işleyiş, kullanım akışı ve deneyim tarzı nasıl olmalı?
6. **Kapsam ve teknik/format tercihleri:**
   - **Yazılım projelerinde:** Hedef platform(lar) *(Windows, Android Mobil/TV, Linux, Web, uzantı, CLI)*, çevrimdışı/çevrimiçi ihtiyaçlar, veri saklama (kurulumlu / portable), öncelikli vs. ikincil özellikler.
   - **Yazılım dışı işlerde (video, blog, hukuk, sistem, tasarım):** Format/süre/uzunluk, ton/üslup, kaynaklar ve teslim çıktısı.

Tüm cevapları kendi cümlelerinle kısa bir **"Proje Özeti ve Beklenti"** bloğunda toparla; kritik sorular yanıtlanmadan kesin planı kilitleme.

---

## 2. Piyasa ve Benzer Örnek İncelemesi (Gerektiğinde)
- Konu yeni bir uygulama, araç, tasarım veya içerik formatıysa piyasadaki başarılı benzer örnekleri (gerekirse `search_web` ile) incele.
- Şu 3 soruyu kısa ve somut yanıtla:
  1. Benzer iyi ürünler neyi doğru yapıyor?
  2. Kullanıcıların sık şikayet ettiği eksikler neler?
  3. Bizim çözümümüz nasıl daha sade, kullanışlı ve öne çıkan olacak?

---

## 3. Estetik ve Profesyonel Görsel Tasarım Planı (Arayüzlü / Görsel İşlerde)
Robotik, şablonumsu "yapay zeka çıktısı" görünümünü engellemek için kodlamadan önce bilinçli bir tasarım yönü belirle:
- **Görsel Kimlik & Renk Paleti:** Projenin karakterine uygun, göz yormayan, yüksek kontrastlı özgün bir renk sistemi tanımla (arka plan katmanları, yüzeyler, ana vurgu rengi, durum renkleri; **sıradan mor/neon AI gradyanlarından ve her yerde aynı kutu kart yığınlarından kaçın**).
- **Tipografi ve Hiyerarşi:** Başlık, gövde, etiket ve sayısal/kod alanları için net boyut ve ağırlık hiyerarşisi ile ferah boşluk (whitespace) düzeni belirle.
- **Simge ve Logo Yönü:** Projeye özel sade, tanınabilir vektör logo fikri ve tutarlı tek aile profesyonel vektör simgeler (ör. Lucide/Tabler/Material SVG; arayüzde rastgele emoji simge kullanma).
- **Kullanıcı Deneyimi (UX):** En sık yapılan 2–3 işlemi tek tıkla erişilebilir kıl; ekranı gereksiz panel ve metin kalabalığıyla boğma. Android TV/mobil/masaüstü farklarını baştan planla.

---

## 4. Mimari, Kapsam ve Uç Durumlar
1. **Özellik Kapsamı:**
   - *Olmazsa olmazlar (Çekirdek):* İlk sürümde eksiksiz çalışacak ana özellikler.
   - *Sonraya bırakılabilecekler:* İsteğe bağlı genişlemeler (kapsam şişmesini ve gereksiz limit harcamasını önler).
2. **Kullanıcı Akışları ve Veri Mantığı:** Adım adım gerçek kullanım akışı (girdi → işlem → saklama/çıktı), teknik yapı / klasör düzeni ve seçilen teknolojinin kısa gerekçesi.
3. **Olası Hatalar, Riskler ve Uç Durumlar:** Boş/hatalı girdi, çevrimdışı durum, izin/dosya kilidi, büyük veri, farklı ekran boyutu, platform kısıtları ve bunların planlanan çözümü.
4. **Uygulama Aşamaları (Adım Adım):** İşin hangi sırayla ve hangi doğrulama adımlarıyla yapılacağı.

---

## 5. Onay Kapısı
Planı temiz, okunabilir ve eksiksiz şekilde sun; ardından kullanıcıdan onay veya değişiklik iste. Kullanıcı planı onayladığında ilgili uygulama skill'ine *(ör. `kodlama`, `blog`, `hukuk`)* veya doğrudan uygulamaya geçilir.
