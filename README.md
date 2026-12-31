# Phishing URL Sınıflandırma (Google Colab)

Web adreslerinin (URL) yapısal özelliklerine göre **oltalama (phishing) / güvenli** ayrımı yapan makine öğrenmesi çalışması. Final ek puanı kapsamında Google Colab üzerinde baştan sona çalışacak şekilde hazırlanmıştır.

## Veri Seti ve Lisans
- **Kaynak:** Kaggle — [Phishing Site URLs](https://www.kaggle.com/datasets/taruntiwarihp/phishing-site-urls) (`taruntiwarihp/phishing-site-urls`)
- **Lisans:** Open Database License (Database: Open Database, Contents: Database Contents).
- **Depodaki Veri Notu:** Orijinal veri seti (549.346 satır, ~30 MB) GitHub dosya boyutu sınırı nedeniyle `Label` dağılımı korunarak (`stratify`) alt örnekleme ile `phishing_site_urls_20mb.csv` olarak repoya eklenmiştir.

## Adli Bilişim ve Modelleme
- **Görev:** URL tabanlı tehdit sınıflandırma (`RandomForestClassifier`, `stratify` ayrımı, karışıklık matrisi).
- **Bütünlük:** Yüklenen CSV'nin `SHA-256` özeti hesaplanarak girdi bütünlüğü kaydedilir.
