![CosmicEye](docs/assets/cosmiceye-banner.png)

[English](README.md) · [Türkçe](README.tr.md)

# CosmicEye

![Status](https://img.shields.io/badge/status-in_development-805ad5) ![License](https://img.shields.io/badge/license-MIT-blue)

**Modüler monolitten olay tabanlı mikroservislere uzanan Spring Boot bitirme projesi.**

> Durum: M01 — Project Foundation. Proje yönetimi altyapısı oluşturuldu; uygulama özellikleri ve aşağıdaki mimari henüz hedef niteliğindedir. Çalışan bir ürün sürümü ilan edilmemiştir.

## Projenin amacı

CosmicEye, uzay meraklılarının farklı astronomik veri kaynaklarını tek bir yerde keşfetmesini, gökyüzü gözlemlerini planlamasını ve kişisel gözlem geçmişini tutmasını amaçlayan bir platformdur. Dağınık verileri ortak bir modele dönüştürmek ve anlaşılır bir kullanıcı deneyimi sunmak temel problemdir. Aynı zamanda Java ve Spring Boot ile sürdürülebilir bir backend geliştirmeyi, gerçek HTTP entegrasyonlarını ve gerekçeli mimari dönüşümleri uygulamalı olarak öğrenmek için tasarlanmıştır.

## Planlanan modüller

| Modül | Amaç |
| --- | --- |
| Astronomy | Astronomi görselleri, açıklamalar ve kaynak bilgileri. |
| Asteroid Tracker | Dünya yakınından geçişler, tahmini boyut, hız ve mesafe. |
| Solar Watch | Kaydedilmiş güneş aktiviteleri ve uzay hava durumu olayları. |
| Smart Sky | Hava ve astronomik koşullara göre açıklanabilir gözlem uygunluğu. |
| My Universe | Favoriler, gözlem notları ve kişisel koleksiyonlar. |
| Notifications | İsteğe bağlı bildirimler ve asenkron raporlar. |

## Teknoloji yığını

| Teknoloji | Kullanım amacı | Durum |
| --- | --- | --- |
| Git, GitHub, CLI | Versiyon kontrolü ve proje otomasyonu | Aktif |
| Java, Spring Boot, Maven | Backend ve derleme yönetimi | Planlandı |
| Spring MVC, RestClient, Jackson | Senkron REST entegrasyonu | Planlandı |
| PostgreSQL, JPA, Hibernate, Flyway | Kalıcı veri ve şema geçişleri | Planlandı |
| WebClient, Reactor | Eş zamanlı non-blocking HTTP | Planlandı |
| CompletableFuture, @Async, Scheduler | Arka plan işleri ve periyodik veri toplama | Planlandı |
| RabbitMQ | Olay tabanlı mesajlaşma | Planlandı |
| Redis, Resilience4j | Önbellekleme ve hata toleransı | Planlandı |
| Spring Security, JWT | Kimlik doğrulama ve yetkilendirme | Planlandı |
| Spring Cloud Gateway, Eureka, Config, OpenFeign | Dağıtık servis altyapısı | Planlandı |
| JUnit, Mockito, Testcontainers | Otomatik test | Planlandı |
| Actuator, Micrometer, Prometheus, Grafana | Gözlemlenebilirlik | Planlandı |
| Docker, Compose, GitHub Actions | Paketleme ve CI/CD | Planlandı |
| React, TypeScript, Three.js | Panel ve isteğe bağlı 3B görseller | Planlandı |

## Hedef sistem tasarımı

Aşağıdaki diyagram planlanan sistem sınırlarını gösterir. Ayrıntılı UML sınıf ve sequence taslakları ile üç mimari aşama için [sistem tasarımı](docs/architecture/system-design.tr.md).

```mermaid
flowchart LR
    U[Observer] --> CE[CosmicEye]
    CE --> NASA[NASA / JPL data]
    CE --> W[Weather data provider]
    CE --> N[Notification provider]
```

## Geliştirme yol haritası

| Aşama | Kapsam |
| --- | --- |
| M01–M05 | Temel altyapı, REST istemcileri, astronomi entegrasyonu ve veri katmanı |
| M06–M12 | Reaktif HTTP, gözlem puanı, arka plan işleri, mesajlaşma, dayanıklılık ve güvenlik |
| M13–M15 | Servis ayrıştırma, Spring Cloud ve dağıtık sistem desenleri |
| M16–M20 | Kalite, gözlemlenebilirlik, dağıtım, arayüz ve final sürümü |

20 milestone ve 200 öğrenme/geliştirme görevi için [yol haritası](docs/roadmap/ROADMAP.md). Issue içerikleri aşamalı olarak yayımlanır.

## Proje yönetimi

[Issues](https://github.com/ec4tes/cosmiceye/issues) · [Milestones](https://github.com/ec4tes/cosmiceye/milestones) · [Development Board](https://github.com/users/ec4tes/projects/2/views/1) (erişim izni gerekebilir).

Backlog → Ready → In Progress → Review → Done. Her görevde öğrenme, uygulama, test ve kabul kriterleri kontrol edilir.

## Başlangıç

```bash
git clone https://github.com/ec4tes/cosmiceye.git
cd cosmiceye
```

Spring Boot uygulaması oluşturulduğunda derleme, çalıştırma ve ortam değişkenleri burada belgelenir. Şimdilik çalıştırılabilir backend veya canlı demo taahhüt edilmiyor.

## Veri kaynakları ve sınırlamalar

Aday kaynaklar: [NASA APIs](https://api.nasa.gov/), [JPL SSD APIs](https://ssd-api.jpl.nasa.gov/), [Open-Meteo](https://open-meteo.com/). Erişim, kotalar, lisanslar ve yanıt şemaları entegrasyon aşamasında doğrulanacaktır. CosmicEye resmî bir uzay hava durumu uyarı sistemi veya çarpışma tahmin aracı değildir. Gözlem puanı eğitim amaçlı bir sezgisel model olacaktır. API anahtarları Git’e eklenmemelidir.

## Lisans

[MIT](LICENSE). Harici veriler ve görseller kendi kaynak koşullarına tabidir.
