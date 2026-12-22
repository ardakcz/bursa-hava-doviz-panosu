# Hafta 11 — Veri Uygulaması ve Dönem Projesi Önerisi

- **Öğrenci:** Arda Kaçmaz (`222503074`)
- **Canlı Uygulama:** https://ardakcz.github.io/bursa-hava-doviz-panosu/

## 1. Ücretsiz API Veri Uygulaması
- **Kullanılan API'ler:** `Open-Meteo` (Bursa canlı hava durumu) ve `Frankfurter API` (canlı EUR/TRY ve USD/TRY kurları) — API anahtarı gerektirmez.
- **Durum Yönetimi:** Her iki kartta ayrı `Yükleniyor...` durumu, `try/catch` hata yakalama mesajı ve `Yenile` düğmesi bulunur.

---

## 2. Dönem Projesi Önerisi (1 Sayfa): Bursa Belediyesi Şikâyet Hattı (Takım Rigel)
- **Kim için:** Günde ~800 yazılı vatandaş şikâyetini ilgili birimlere aktaran Bursa Belediyesi çağrı merkezi görevlileri (Kerem Bey).
- **Ne yapacak:** Şikâyet metnini 5 belediye birimine (`su`, `yol`, `temizlik`, `ulaşım`, `park`) sınıflandıracak; Türkçe yazım hatalı ve kısa metinlerde çalışacak; emin olmadığı veya birden fazla birimi ilgilendiren şikâyetleri **insan incelemesine** bırakacak.
- **Ne yapmayacak:** Vatandaşa otomatik hukuki yanıt üretmeyecek, kapsam dışı belediye sorularını (emlak vergisi, nikah, iş başvurusu) tahmine zorlamayacak ve kişisel veri toplamayacak.
- **Hangi veri:** Tamamen anonimleştirilmiş, Bursa yerel ifadelerini (BUSKİ, Bursaray, 1/K, Görükle vb.) içeren 75 örneklik `sikayetler.csv` veri seti ve `anahtar-kelimeler.json` Bag-of-Words sözlüğü.
