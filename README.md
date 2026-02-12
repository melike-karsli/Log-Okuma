Bu uygulama; Yemeksepeti, Getir, Trendyol gibi popüler satış platformlarından gelen karmaşık API yanıtlarını (JSON) deserialize ederek, sipariş verilerini ve olası bağlantı hatalarını anlamlı bir tabloya dönüştürür.

🎯 Projenin Amacı
Farklı platformlardan gelen heterojen JSON verilerini merkezi bir yapıya (C# Classes) dönüştürmek ve bu verileri operasyonel süreçleri hızlandırmak amacıyla bir DataGridView üzerinde sergilemektir.

🛠 Teknik Yetenekler
JSON Deserialization: Newtonsoft.Json veya System.Text.Json kütüphaneleri kullanılarak karmaşık nesne yapıları (nested objects) C# sınıflarına eşlenmiştir.

Data Mapping: Farklı platformlardan gelen farklı anahtar isimlerini (Örn: Trendyol'da orderId, Getir'de id) tek bir modelde birleştirme.

📂 Dosya Yapısı
Models: API'den dönen JSON'a karşılık gelen C# sınıfları.

Parser: JSON metnini listeye dönüştüren mantıksal katman.

UI: Verilerin filtrelenip gösterildiği Windows Forms / DataGridView ekranı.
