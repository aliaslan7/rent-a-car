🚗 Rent a Car System (Java Backend & CLI)
Bu proje; modern yazılım geliştirme prensipleri (SOLID, Clean Architecture, SoC) temel alınarak geliştirilmiş, katmanlı mimariye (N-Tier) sahip, Docker üzerinde PostgreSQL veritabanı ile çalışan terminal tabanlı bir Araç Kiralama Yönetim Sistemidir.

📌 Proje Özellikleri ve Yetenekleri
N-Tier Katmanlı Mimari: Model (Domain Entities), Repository (DAO), Service (Business Logic), Controller/View (CLI) ve Util/Exception katmanları birbirinden izole edilmiştir.
Güvenlik ve Kimlik Doğrulama:
SHA-256 algoritması ile tek yönlü parola özetleme (hashing).
SQL Injection zafiyetlerine karşı PreparedStatement kullanımı.
Docker & PostgreSQL:
İzole Docker konteyneri üzerinde PostgreSQL 16+ veritabanı altyapısı.
Saat dilimi (Timezone) ve BIGSERIAL otomatik artan anahtar yönetimi.
Polimorfik Araç ve Fiyatlandırma Modeli:
Car, Motorcycle ve Helicopter sınıfları Vehicle soyut sınıfından kalıtım alır.
Saatlik, günlük, haftalık ve aylık bazda süreye bağlı dinamik indirim algoritmaları.
İş Kuralları & Validasyon Zinciri:
Kurumsal Müşteri Kuralı: Kurumsal hesaplar filo politikaları gereği en az 1 aylık (30 gün) kiralama yapabilir.
Lüks Araç Kuralı: Piyasa değeri 2.000.000 TL üzeri araçlarda kiralayan yaşının 
≥
30
 olması ve  zorunlu depozito bloke edilmesi şartı.
Zaman Çakışma Kontrolü (Overlap Checking): Aynı aracın çakışan tarih aralıklarında mükerrer kiralanmasını engelleyen SQL sorguları.
ACID Transaction Yönetimi:
Kiralama kaydı, araç durum güncellemesi (is_available) ve depozito tahsilatı tek bir transaction (commit/rollback) altında atomik olarak yürütülür.
Kapsamlı Hata Yönetimi: Özel RuntimeException sınıfları ve kullanıcı dostu CLI hata bildirimleri.
Veritabanı Tohumlama (Seed Data): Sistem açılışında otomatik yüklenen test kullanıcıları ve araç filosu.
🛠️ Kullanılan Teknolojiler ve Araçlar
Dil: Java 21 (LTS)
Veritabanı: PostgreSQL 16+
Veritabanı Erişimi: JDBC (Java Database Connectivity)
Konteynerizasyon: Docker & Docker Hub
Bağımlılık & Derleme: Apache Maven
Sürüm Kontrolü: Git & GitHub
Geliştirme Ortamı (IDE): IntelliJ IDEA Ultimate / pgAdmin 4
📂 Proje Dizin Yapısı
Rent-a-Car/
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── rentacar/
│                   ├── controller/    # Terminal menü yönlendirmeleri ve girdi kontrolleri
│                   ├── exception/     # Özel hata sınıfları (Custom Exceptions)
│                   ├── model/         # Domain Entity sınıfları (POJO)
│                   ├── repository/    # Veri erişim katmanı ve SQL sorguları (DAO)
│                   ├── service/       # İş mantığı, validasyonlar ve transaction yönetimi
│                   ├── util/          # Veritabanı bağlantı havuzu ve SHA-256 şifreleyici
│                   └── Main.java      # Uygulama başlangıç noktası
├── .gitignore
├── pom.xml                            # Maven bağımlılıkları ve derleme konfigürasyonu
└── README.md