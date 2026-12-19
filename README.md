# Cozy Match

React Native, Expo ve SQLite kullanılarak geliştirilmiş katmanlı üçlü eşleştirme (match-3) mobil oyunu.

## Özellikler

- **6 Katmanlı Bölüm:** Her bölümde artan tür ve katman sayısı (9'dan 45 nesneye kadar).
- **7 Kutulu Tepsi Sistemi:** Yedinci kutuda üçlü eşleşme tamamlanırsa oyun devam eder; eşleşme yoksa tur kaybedilir.
- **Güçler & Yardımcılar:**
  - **Geri al (0 altın):** Önceki tahta, tepsi, puan ve seri durumunu geri yükler (en fazla 3 hamle).
  - **İpucu (2 altın):** Güvenli hamle önerir.
  - **Karıştır (3 altın):** Üst katmandaki nesnelerin yerini değiştirir.
  - **Mıknatıs (5 altın):** Tepsideki ilk türü tamamlar (gerekirse alt katmandan alır).
- **Ekonomi & İlerleme:** Yıldız ve altın kazanımı, seri (chain) puanı, can sistemi ve günlük ödül.
- **Kalıcı Kayıt (SQLite & AsyncStorage):** Yarım kalan oyun, profil, son 10 tur geçmişi ve ses/titreşim tercihleri cihazda saklanır.
- **Ödüllü Devam Hakkı (Simülasyon):** Kaybedilen turda bir defaya mahsus son 3 hamleyi geri alma provası.
- **Otomatik Testler:** `node:test` ve bellek içi SQLite ile doğrulanan 18 birim testi.

## Proje Yapısı

```text
CozyOgrenci/
├── App.js             # Ana uygulama, SQLite sağlayıcısı ve ekran geçişleri
├── src/
│   ├── engine.js      # Oyun motoru (arayüzden bağımsız kurallar ve hesaplamalar)
│   ├── store.js       # SQLite veritabanı işlemleri (profile, history)
│   ├── Board.js       # Katmanlı tahta ve 7'li tepsi bileşeni
│   ├── Item.js        # Tek görselden (sprite) nesne çizimi
│   ├── Home.js        # Ana menü ve bölüm seçimi
│   ├── Play.js        # Oyun, kazanma ve kaybetme ekranları
│   ├── Scores.js      # Son 10 tur ve sınıf sıralaması ekranı
│   ├── widgets.js     # Ortak UI bileşenleri ve Pop animasyonu
│   ├── reward.js      # Ödüllü devam hakkı simülasyonu
│   └── rank.js        # Çevrimdışı sıralama modülü
├── assets/            # Görseller ve ses dosyaları (tap.wav, match.wav, win.wav)
└── test.cjs           # 18 otomatik test
