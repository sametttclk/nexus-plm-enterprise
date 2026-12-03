# PROJECT.md — `nexus-plm-enterprise` Mühendislik Yönetim ve AI Agent Spesifikasyonu

> **Faz Durumu:** Faz 0 — Spesifikasyon ve Mimari Temel (Kodlama Öncesi)  
> **Hedef Sektör:** Savunma, Havacılık ve Otomotiv Üretimi (AS9100 / ISO 10007 / CMII Konfigürasyon Yönetimi uyumlu)  
> **Mimari Stil:** Hexagonal Architecture (Ports & Adapters), Domain-Driven Design (DDD), Event-Driven Integration

---

## 1. Proje Vizyonu ve Kapsamı

`nexus-plm-enterprise`, karmaşık mekanik/elektromekanik ürünlerin yaşam döngüsünü uçtan uca yöneten kurumsal bir **Product Lifecycle Management (PLM)** platformudur. Sistem aşağıdaki beş çekirdek yetkinliği tek bir tutarlı mimari altında birleştirir:

1. **Çok Seviyeli Ürün Ağacı Yönetimi (EBOM & MBOM):** Mühendislik Ürün Ağacı (*Engineering Bill of Materials*) ile Üretim Ürün Ağacı (*Manufacturing Bill of Materials*) arasındaki yapısal dönüşümü, revizyon bazlı izlenebilirlikle (*as-designed* $\rightarrow$ *as-planned*) yönetir.
2. **Mühendislik Değişiklik Yönetimi (ECR / ECO / ECN):** Değişiklik taleplerini (*Engineering Change Request*), değişiklik emirlerini (*Engineering Change Order*) ve değişiklik bildirimlerini (*Engineering Change Notice*) **Spring State Machine** tabanlı, deterministik ve denetlenebilir (*audit-ready*) bir onay akışından geçirir.
3. **CAD / 3D Revizyon ve Görselleştirme:** Parça revizyonlarına bağlı STEP/GLTF 3D modellerin versiyon takibini yapar ve **Three.js / React Three Fiber** üzerinden etkileşimli 3D önizleme ile patlatılmış görünüm (*exploded view*) sunar.
4. **Hibrit Kurumsal Entegrasyon (REST + Legacy SOAP/WSDL):** Modern istemciler ve iç servisler için **OpenAPI 3.0** uyumlu REST API, savunma/havacılık ekosistemindeki mevcut ERP sistemleri (SAP ECC, IFS, özel legacy ERP'ler) için **Apache CXF** tabanlı **SOAP/WSDL + WS-Security** entegrasyon adaptörü sağlar.
5. **Yüksek Performanslı Veri Erişimi:** **PostgreSQL 16 Recursive CTE** ile derin BOM ağaçlarını tek sorguda döngü korumalı olarak çözer; sık erişilen BOM ve revizyon ağaçlarını **Redis** üzerinde TTL ve olay tabanlı geçersiz kılma (*cache invalidation*) stratejisiyle önbelleğe alır.

---

## 2. AI Agent Geliştirme Kuralları (Engineering Guardrails)

Bu repoda çalışacak tüm geliştiriciler ve otonom AI Coding Agent'ları aşağıdaki bağlayıcı kurallara uymak zorundadır:

### 2.1. Mimari ve Kodlama Disiplini
* **Saf Domain İzolasyonu (`plm-domain`):** `backend/plm-domain` modülü **sıfır framework bağımlılığına** sahip olmalıdır. Bu modülde `org.springframework.*`, `jakarta.persistence.*`, `org.apache.cxf.*` veya `com.fasterxml.jackson.*` import'ları kesinlikle yasaktır. Bu kural Faz 1'den itibaren ArchUnit testleri ile zorunlu kılınır.
* **Java 21 Modern Dil Özellikleri:**
  * Değer nesneleri (*Value Objects*), DTO'lar, komutlar (*Commands*) ve domain olayları (*Domain Events*) için Java `record` kullanılmalıdır.
  * Yaşam döngüsü durumları, BOM düğüm tipleri ve entegrasyon sonuçları için `sealed interface` + `switch` Pattern Matching kullanılmalıdır.
  * Null döndürmek yerine `Optional` veya kapalı sonuç tipleri (`sealed interface Result`) tercih edilmelidir.
* **Domain Değişmezleri (Invariants):**
  * **Döngü Yasağı:** Hiçbir parça revizyonu, doğrudan veya dolaylı olarak kendi alt bileşeni olamaz (DAG garantisi).
  * **Yayınlanmış Revizyon Değişmezliği:** `RELEASED` durumundaki bir `PartRevision` veya BOM ilişkisi asla yerinde güncellenemez (*immutable*); değişiklik yalnızca onaylı bir ECO ile yeni revizyon oluşturularak yapılır.
  * **Onay Kapısı:** `APPROVED` statüsüne ulaşmamış bir ECR/ECO üzerinden MBOM dönüşümü yayınlanamaz ve ERP senkronizasyonu tetiklenemez.
* **Veritabanı Değişiklik Yönetimi:** `spring.jpa.hibernate.ddl-auto` yalnızca `validate` olarak ayarlanır. Tüm şema değişiklikleri **Liquibase** changeset dosyalarıyla (`infra/` veya persistence modülündeki `db/changelog/`) versiyonlanır; mevcut uygulanmış changeset dosyaları asla düzenlenmez.
* **Kontrat Öncelikli (Contract-First) Entegrasyon:**
  * REST uç noktaları OpenAPI 3.0 spesifikasyonuyla senkronize tutulur ve hatalar RFC 7807 (`ProblemDetail`) formatında dönülür.
  * SOAP entegrasyonu `wsdl/ErpMbomSyncService.wsdl` şemasından Apache CXF JAXB üretimi ile geliştirilir; el ile XML string birleştirme yasaktır.

### 2.2. Kalite, Güvenlik ve Doğrulama Kuralları
* **Test Odaklı İlerleme (V-Model Uyumlu):** Her yeni kullanım senaryosu (*Use Case*), `V_MODEL_TEST_PLAN.md` içindeki ilgili `SYS-REQ-XX` gereksinimine `@Tag("SYS-REQ-XX")` veya izlenebilirlik yorumu ile bağlanmalıdır.
* **Kalite Kapısı (SonarQube + JaCoCo):**
  * Yeni kodda satır kapsamı (*Line Coverage*) $\ge \%85$, dal kapsamı (*Branch Coverage*) $\ge \%80$.
  * `0` Blocker/Critical zafiyet, `0` Blocker/Critical bug, teknik borç oranı $< \%3$.
* **Gerçek Bağımlılıklarla Entegrasyon Testi:** PostgreSQL Recursive CTE ve Redis cache testleri H2 ile taklit edilmez; **Testcontainers** (`postgres:16-alpine`, `redis:7-alpine`) üzerinde çalıştırılır.
* **Gizli Bilgi Güvenliği:** API anahtarları, WS-Security sertifika parolaları ve veritabanı kimlik bilgileri asla kod tabanına yazılmaz; yalnızca ortam değişkenleri ve `.env.example` şablonları kullanılır.
* **Faz Sınırlarına Sadakat:** Bir fazın kabul kriterleri ve testleri tamamen geçmeden sonraki faza ait üretim kodu yazılmaz.

---

## 3. Monorepo Yapısı

Proje, çok modüllü Maven (Backend) ve Vite/TypeScript (Frontend) bileşenlerini barındıran tek bir monorepo düzeninde kurgulanmıştır:

```text
nexus-plm-enterprise/
├── PROJECT.md                          # Proje kuralları, monorepo yapısı ve Faz 1-5 yol haritası
├── README.md                           # İngilizce mühendislik özeti, diyagramlar ve hızlı başlangıç
├── ARCHITECTURE.md                     # C4, Hexagonal kurallar, State Machine, DB ve API/WSDL tasarımı
├── V_MODEL_TEST_PLAN.md                # SYS-REQ-01..10 gereksinimleri, RTM ve test senaryoları
│
├── backend/                            # Java 21 / Spring Boot 3.x Multi-Module Maven Projesi
│   ├── pom.xml                         # Parent POM (bağımlılık yönetimi, JaCoCo, SonarQube, Checkstyle)
│   ├── plm-domain/                     # [CORE] Saf Java 21 Domain (Aggregates, Records, Sealed, Ports)
│   │   └── src/{main,test}/java/com/nexus/plm/domain/
│   ├── plm-application/                # [APP] Use Case'ler, Spring State Machine, Cache & Outbox orkestrasyonu
│   │   └── src/{main,test}/java/com/nexus/plm/application/
│   ├── plm-adapters-rest/              # [INBOUND ADAPTER] REST Controllers, OpenAPI 3.0, DTO/Mapper, Security
│   │   └── src/{main,test}/java/com/nexus/plm/adapters/rest/
│   ├── plm-adapters-soap/              # [ERP ADAPTER] Apache CXF SOAP/WSDL istemci-sunucu, WS-Security, Telafi
│   │   └── src/{main,test}/{java,resources/wsdl}/
│   ├── plm-adapters-persistence/       # [OUTBOUND ADAPTER] PostgreSQL 16 (Recursive CTE), Liquibase, Redis
│   │   └── src/{main,test}/{java,resources/db/changelog}/
│   └── plm-bootstrap/                  # [RUNTIME] Spring Boot Application entry-point, profil ve wiring yapılandırması
│       └── src/{main,test}/{java,resources}/
│
├── frontend/
│   └── plm-portal/                     # React 18, TypeScript, Tailwind CSS, Three.js / React Three Fiber
│       ├── package.json
│       ├── src/
│       │   ├── api/                    # OpenAPI'dan üretilen tipli REST istemcileri
│       │   ├── features/
│       │   │   ├── bom-workbench/      # EBOM <-> MBOM karşılaştırma ve ağaç düzenleyici
│       │   │   ├── change-management/  # ECR / ECO / ECN onay panosu ve durum geçiş arayüzü
│       │   │   └── cad-viewer-3d/      # Three.js / React Three Fiber 3D CAD önizleme ve patlatılmış görünüm
│       │   └── components/             # Ortak tasarım sistemi bileşenleri
│       └── tests/                      # Vitest birim ve bileşen testleri
│
└── infra/                              # Altyapı, Yerel Geliştirme ve Kalite Araçları
    ├── docker-compose.yml              # PostgreSQL 16, Redis 7, SonarQube, Mock Legacy ERP (SOAP), Backend, Frontend
    ├── postgres/                       # PostgreSQL 16 başlangıç ve performans ayarları
    ├── redis/                          # Redis 7 bellek politikası (allkeys-lru) ve TTL yapılandırması
    ├── mock-erp-soap/                  # Apache CXF / WireMock tabanlı legacy ERP SOAP simülatörü
    └── sonarqube/                      # Quality Gate profili ve kuralları
```

> **Not:** `plm-adapters-persistence` ve `plm-bootstrap`, Hexagonal mimaride veritabanı/önbellek dış adaptörünü ve Spring Boot çalıştırma katmanını `plm-domain`, `plm-application`, `plm-adapters-rest` ve `plm-adapters-soap` modüllerinden temiz biçimde ayırmak için ayrılmış yardımcı backend alt modülleridir.

---

## 4. Faz 1 – Faz 5 Geliştirme Yol Haritası

| Faz | Adı | Kapsam ve Temel Teslimatlar | Çıkış Kriteri (Definition of Done) |
| :--- | :--- | :--- | :--- |
| **Faz 0** | **Spesifikasyon & Mimari Temel** *(Mevcut Faz)* | `PROJECT.md`, `README.md`, `ARCHITECTURE.md`, `V_MODEL_TEST_PLAN.md` dokümanlarının oluşturulması, Git deposunun başlatılması. | Tüm 4 temel doküman eksiksiz, çapraz tutarlı ve ilk commit alınmış durumda. |
| **Faz 1** | **Çekirdek Domain & Veritabanı Altyapısı** | Multi-module Maven iskeleti, `plm-domain` (Part, PartRevision, BomRelation, ChangeOrder, sealed state'ler, döngü tespit algoritması), `plm-adapters-persistence` (PostgreSQL 16 Recursive CTE sorguları, Liquibase `001`–`005` şeması), `infra/docker-compose.yml` temel servisler. | ArchUnit bağımlılık kuralları yeşil; döngüsel BOM testi ve Recursive CTE Testcontainers entegrasyon testleri geçer (`SYS-REQ-01..03`). |
| **Faz 2** | **EBOM $\rightarrow$ MBOM Dönüşümü & ECO State Machine** | `plm-application` kullanım senaryoları, Spring State Machine (ECR/ECO/ECN durumları, Guard'lar, CCB onay kuralları), EBOM $\rightarrow$ MBOM dönüşüm servisi (phantom assembly, plant routing), Redis önbellekleme ve olay bazlı invalidation. | Onaylanmamış ECR'nin MBOM yayınını engelleme ve Redis cache invalidation testleri yeşil (`SYS-REQ-04..06, SYS-REQ-09`). |
| **Faz 3** | **REST API & Legacy ERP SOAP/WSDL Entegrasyonu** | `plm-adapters-rest` (OpenAPI 3.0, Swagger UI, RBAC JWT güvenliği, RFC 7807 hataları), `plm-adapters-soap` (Apache CXF WSDL/JAXB üretimi, WS-Security `Timestamp`+`UsernameToken`/X.509, Transactional Outbox, Resilience4j Retry/CircuitBreaker, telafi mekanizması), `infra/mock-erp-soap`. | OpenAPI kontrat testleri ve SOAP ERP timeout/fault hata telafisi entegrasyon testleri yeşil (`SYS-REQ-07, SYS-REQ-08`). |
| **Faz 4** | **PLM Portal & 3D CAD Görselleştirme (Frontend)** | `frontend/plm-portal` (React 18 + TypeScript + Tailwind CSS), EBOM/MBOM yan yana ağaç karşılaştırma ekranı, ECR/ECO onay iş akışı arayüzü, Three.js / React Three Fiber ile GLTF/STEP türevi 3D parça önizleme, düğüm seçimi ve patlatılmış görünüm (*exploded view*) kontrolü. | Frontend build + Vitest birim testleri yeşil; 3D sahnede BOM düğümü $\leftrightarrow$ 3D mesh eşleşmesi doğrulanır (`SYS-REQ-10`). |
| **Faz 5** | **V-Model Doğrulama, Kalite Kapısı & Operasyonel Hazırlık** | Tüm `SYS-REQ-01..10` uçtan uca kabul testleri, JaCoCo $\ge \%85$ kapsam doğrulaması, SonarQube Quality Gate entegrasyonu, tam yığın Docker Compose duman testi, performans benchmark raporu (10 seviye / 5.000 düğüm BOM patlatma). | RTM tablosundaki tüm gereksinimler %100 `PASSED`; SonarQube Quality Gate `OK`; tek komutla ayağa kalkan üretim benzeri ortam. |

---

## 5. Sürümleme, Dal (Branch) ve Commit Stratejisi

* **Branch Modeli:** Trunk-based / GitHub Flow (`main` her zaman derlenebilir ve testleri yeşil; geliştirme dalları `feat/phase-1-domain`, `fix/bom-cycle-guard`, `docs/phase-0-specs`).
* **Commit Standardı:** Conventional Commits (`docs:`, `feat:`, `fix:`, `refactor:`, `test:`, `chore:`, `ci:`).
* **İzlenebilirlik:** Kod içeren her commit veya PR açıklamasında ilgili faz ve gereksinim kimliği belirtilir (ör. `feat(domain): enforce DAG cycle guard [SYS-REQ-02]`).
