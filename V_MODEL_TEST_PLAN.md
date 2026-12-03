# V_MODEL_TEST_PLAN.md — `nexus-plm-enterprise` V-Model Doğrulama ve Test Planı

> **Standart Uyumluluğu:** Savunma ve Havacılık Sistem Mühendisliği V-Modeli (ISO/IEC/IEEE 29119 & AS9100 izlenebilirlik ilkeleri)  
> **Test Yığını:** JUnit 5, Mockito, ArchUnit, Testcontainers (`PostgreSQL 16`, `Redis 7`), Apache CXF / WireMock, Vitest, JaCoCo, SonarQube

---

## 1. V-Model Doğrulama ve Geçerleme (V&V) Stratejisi

`nexus-plm-enterprise` projesinde her tasarım aşaması, V-Model'in sağ kolundaki karşılık gelen bir test katmanıyla birebir doğrulanır. Hiçbir gereksinim, karşılık gelen otomatik test senaryosu geçmeden "tamamlandı" kabul edilmez.

```mermaid
flowchart LR
    subgraph Left["Sol Kol: Spesifikasyon ve Tasarım"]
        L1["Sistem Gereksinimleri<br/>(SYS-REQ-01..10)"]
        L2["Sistem & Hexagonal Mimari<br/>(ARCHITECTURE.md)"]
        L3["Modül & Kontrat Tasarımı<br/>(OpenAPI 3.0, WSDL, State Machine)"]
        L4["Birim Tasarım & Kodlama<br/>(plm-domain, plm-application)"]
        L1 --> L2 --> L3 --> L4
    end

    subgraph Right["Sağ Kol: Doğrulama ve Geçerleme"]
        R4["Birim & Mimari Testleri<br/>(JUnit 5, Mockito, ArchUnit)"]
        R3["Bileşen & Entegrasyon Testleri<br/>(Testcontainers PG16/Redis, CXF SOAP)"]
        R2["Sistem & Performans Testleri<br/>(E2E Akışlar, CTE Benchmark)"]
        R1["Kabul & Kalite Kapısı<br/>(RTM %100, SonarQube, JaCoCo >= %85)"]
        R4 --> R3 --> R2 --> R1
    end

    L4 -. Doğrular .-> R4
    L3 -. Doğrular .-> R3
    L2 -. Doğrular .-> R2
    L1 -. Geçerler .-> R1
```

---

## 2. Sistem Gereksinimleri Kataloğu (`SYS-REQ-01` – `SYS-REQ-10`)

| Gereksinim ID | Başlık | Gereksinim Tanımı ve Kabul Kriteri | Öncelik | Hedef Faz |
| :--- | :--- | :--- | :--- | :--- |
| **`SYS-REQ-01`** | **Çok Seviyeli BOM Patlatma (Recursive CTE)** | Sistem, PostgreSQL 16 `WITH RECURSIVE` sorgusuyla en az 10 seviye derinliğindeki EBOM/MBOM ağaçlarını toplam bileşen miktarıyla (*extended quantity*) tek sorguda patlatmalıdır. 5.000 düğümlü bir ağaç için p95 sorgu süresi $\le 200\text{ ms}$ olmalıdır. | Kritik | Faz 1 |
| **`SYS-REQ-02`** | **Döngüsel BOM Bağımlılığının Engellenmesi** | Sistem, doğrudan (`A -> A`) veya dolaylı (`A -> B -> C -> A`) döngü oluşturan tüm BOM ekleme/güncelleme işlemlerini hem domain katmanında (`BomCycleDetector`) hem veritabanı savunma tetikleyicisinde engellemeli ve `422 Unprocessable Entity` (`BOM_CYCLE_DETECTED`) dönmelidir. | Kritik | Faz 1 |
| **`SYS-REQ-03`** | **Parça Revizyon Yaşam Döngüsü ve Değişmezlik** | `RELEASED` durumundaki bir `PartRevision` veya ona bağlı BOM ilişkisi yerinde değiştirilemez/silinemez (`409 Conflict`). Değişiklik yalnızca yeni revizyon (`A -> B`, `IN_WORK`) oluşturularak yapılabilir. | Kritik | Faz 1 |
| **`SYS-REQ-04`** | **EBOM $\rightarrow$ MBOM Dönüşümü ve İzlenebilirlik** | Sistem, EBOM tasarım düğümlerini fabrika bazlı (`plant_code`), iş istasyonu sırası (`operation_seq`) ve sanal montaj (`is_phantom`) özellikleriyle MBOM'a dönüştürmeli; her MBOM satırının `source_ebom_relation_id` izlenebilirliğini ve miktar mutabakatını (*reconciliation*) sağlamalıdır. | Kritik | Faz 2 |
| **`SYS-REQ-05`** | **ECR / ECO / ECN Durum Makinesi ve CCB Onayı** | Değişiklik talepleri Spring State Machine ile `DRAFT -> SUBMITTED -> IMPACT_ANALYSIS -> CCB_REVIEW -> APPROVED -> IMPLEMENTING -> RELEASED -> CLOSED` akışından geçmeli; görevler ayrılığı (`CreatorNotApprover`) ve CCB çoğunluk kuralı (`CcbQuorumMet`) ihlal edilememelidir. | Kritik | Faz 2 |
| **`SYS-REQ-06`** | **Onaylanmamış ECR/ECO ile MBOM Aktarımının Engellenmesi** | `APPROVED` statüsüne ulaşmamış (`DRAFT`, `SUBMITTED`, `IMPACT_ANALYSIS`, `CCB_REVIEW`, `REJECTED`, `CANCELLED`) hiçbir ECR/ECO için EBOM $\rightarrow$ MBOM yayınlama veya ERP aktarım işlemi başlatılamaz; `EcoApprovedGuard` işlemi `409 Conflict` (`ECO_NOT_APPROVED`) ile durdurmalıdır. | Kritik | Faz 2 |
| **`SYS-REQ-07`** | **Legacy ERP SOAP/WSDL & WS-Security Entegrasyonu ve Hata Telafisi** | Yayınlanan MBOM, Apache CXF ile WS-Security (`Timestamp` + `UsernameToken`/X.509) imzalı `PublishMbomRelease` SOAP çağrısıyla ERP'ye gönderilmelidir. Geçici hatalarda Transactional Outbox üzerinden üstel bekleme (*exponential backoff*) ve `idempotencyKey` ile yeniden denenmeli; kalıcı hatalarda yerel PLM verisi bozulmadan telafi (`FAILED_COMPENSATION_REQUIRED` / `RevokeMbomRelease`) devreye girmelidir. | Kritik | Faz 3 |
| **`SYS-REQ-08`** | **OpenAPI 3.0 Uyumlu REST API ve RBAC Güvenliği** | Tüm REST uç noktaları OpenAPI 3.0 şemasına %100 uymalı, JWT tabanlı rol ayrımını (`DESIGN_ENGINEER`, `MFG_ENGINEER`, `CCB_APPROVER`, `PLM_ADMIN`) zorlamalı ve hataları RFC 7807 `ProblemDetail` formatında dönmelidir. | Yüksek | Faz 3 |
| **`SYS-REQ-09`** | **Redis Önbellekleme, TTL ve Olay Bazlı Geçersiz Kılma** | Sık erişilen BOM patlatma sorguları Redis üzerinde TTL (15 dk) ile önbelleklenmelidir. İkinci okumada veritabanına gidilmeden cache hit sağlanmalı; `BomStructureUpdatedEvent` veya `EcoReleasedEvent` sonrası ilgili anahtarlar $\le 1\text{ sn}$ içinde geçersiz kılınmalıdır. | Yüksek | Faz 2 |
| **`SYS-REQ-10`** | **3D CAD (STEP/GLTF) Önizleme ve Patlatılmış Görünüm** | `plm-portal`, parça revizyonuna bağlı GLTF/GLB (STEP türevi) 3D modeli React Three Fiber ile yüklemeli, BOM satırı seçildiğinde ilgili 3D mesh'i vurgulamalı ve patlatma faktörü (`0.0`–`1.0`) ile parçaları `exploded_vector_meta` vektörleri boyunca ayırmalıdır. | Orta | Faz 4 |

---

## 3. Gereksinim İzlenebilirlik Matrisi (RTM — Requirements Traceability Matrix)

| Req ID | Mimari Modül / Bileşen | Test Seviyesi | Test Senaryosu ID'leri | Doğrulama Aracı | Faz 0 Durumu |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SYS-REQ-01` | `plm-adapters-persistence` (`BomRecursiveCteRepository`) | Entegrasyon & Performans | `TC-BOM-01`, `TC-BOM-02` | Testcontainers (PG16), JUnit 5 | Planlandı |
| `SYS-REQ-02` | `plm-domain` (`BomCycleDetector`), Liquibase `006` Trigger | Birim & Entegrasyon | `TC-CYC-01`, `TC-CYC-02`, `TC-CYC-03` | JUnit 5, Testcontainers (PG16) | Planlandı |
| `SYS-REQ-03` | `plm-domain` (`PartRevision`), `plm-application` | Birim & Entegrasyon | `TC-REV-01`, `TC-REV-02` | JUnit 5, Mockito | Planlandı |
| `SYS-REQ-04` | `plm-domain` (`EbomToMbomReconciler`), `plm-application` | Birim & Entegrasyon | `TC-TRF-01`, `TC-TRF-02` | JUnit 5, Testcontainers (PG16) | Planlandı |
| `SYS-REQ-05` | `plm-application` (`ChangeOrderWorkflowService` / State Machine) | Birim & Bileşen | `TC-ECO-01`, `TC-ECO-02`, `TC-ECO-03` | Spring State Machine Test, JUnit 5 | Planlandı |
| `SYS-REQ-06` | `plm-application` (`EcoApprovedGuard`), `plm-adapters-rest` | Birim, Bileşen & API | `TC-GATE-01`, `TC-GATE-02`, `TC-GATE-03` | JUnit 5, MockMvc, Testcontainers | Planlandı |
| `SYS-REQ-07` | `plm-adapters-soap` (`CxfErpMbomSyncClient`), `ErpSyncOutboxScheduler` | Bileşen & Entegrasyon | `TC-ERP-01`, `TC-ERP-02`, `TC-ERP-03`, `TC-ERP-04` | Apache CXF, WireMock, Testcontainers | Planlandı |
| `SYS-REQ-08` | `plm-adapters-rest` (Controllers, Security, Advice) | API Kontrat & Güvenlik | `TC-API-01`, `TC-API-02` | MockMvc, Spring Security Test, OpenAPI Validator | Planlandı |
| `SYS-REQ-09` | `plm-adapters-persistence` (`RedisBomTreeCacheAdapter`), `BomCacheCoordinator` | Entegrasyon | `TC-CAC-01`, `TC-CAC-02` | Testcontainers (Redis 7 + PG16) | Planlandı |
| `SYS-REQ-10` | `frontend/plm-portal` (`CadViewer3D`, `BomWorkbench`) | Frontend Birim & Bileşen | `TC-CAD-01`, `TC-CAD-02` | Vitest, React Testing Library | Planlandı |
| **Mimari Kural** | Tüm Backend Modülleri (Hexagonal İzolasyon) | Mimari Doğrulama | `TC-ARCH-01`, `TC-ARCH-02` | ArchUnit | Planlandı |

---

## 4. Kritik Test Senaryoları

### 4.1. Döngüsel BOM Bağımlılığı Engelleme (`SYS-REQ-02`)

#### `TC-CYC-01`: Doğrudan Kendine Referans (Self-Loop) Engelleme — Birim Testi
* **Ön Koşul:** `NX-ASM-100` (`Rev A`, `IN_WORK`) mevcut.
* **Test Adımı:** `NX-ASM-100 (Rev A)` $\rightarrow$ `NX-ASM-100 (Rev A)` şeklinde EBOM ilişkisi eklenmek istenir.
* **Beklenen Sonuç:** `BomCycleDetector` işlemi reddeder, `CircularBomDependencyException` fırlatılır; veritabanına yazma yapılmaz. REST katmanında HTTP `422 Unprocessable Entity` (`errorCode: BOM_CYCLE_DETECTED`) döner.

#### `TC-CYC-02`: Çok Seviyeli Dolaylı Döngü (`A -> B -> C -> D -> A`) Engelleme — Entegrasyon Testi
* **Ön Koşul:** PostgreSQL 16 Testcontainer üzerinde `A -> B -> C -> D` şeklinde 4 seviyeli geçerli bir EBOM zinciri kayıtlıdır.
* **Test Adımı:** `POST /api/v1/bom/relations` ile `parent = D`, `child = A` ilişkisi gönderilir.
* **Beklenen Sonuç:**
  1. Uygulama servisi `A`'nın `D`'nin atası olduğunu tespit eder ve `422 Unprocessable Entity` ile döngü yolunu (`A > B > C > D > A`) raporlar.
  2. `bom_relations` tablosundaki kayıt sayısı değişmez.

#### `TC-CYC-03`: Veritabanı Savunma Katmanı (Bypass Koruması) — Entegrasyon Testi
* **Ön Koşul:** `A -> B -> C` zinciri veritabanında mevcut.
* **Test Adımı:** Domain katmanı atlanarak doğrudan SQL `INSERT INTO bom_relations (parent=C, child=A)` çalıştırılır.
* **Beklenen Sonuç:** Liquibase `006-create-bom-cycle-guard-trigger.yaml` ile tanımlanan PostgreSQL tetikleyicisi `SQLSTATE P0001 (BOM_CYCLE_DETECTED)` hatası fırlatarak işlemi geri alır (*rollback*).

---

### 4.2. Onaylanmamış ECR'nin MBOM'a Aktarılamaması (`SYS-REQ-05`, `SYS-REQ-06`)

#### `TC-GATE-01`: `DRAFT` veya `CCB_REVIEW` Durumundaki ECR ile MBOM Dönüşümünün Reddi
* **Ön Koşul:** `EC-2026-0042` numaralı değişiklik talebi `CCB_REVIEW` durumundadır (henüz CCB çoğunluk onayı tamamlanmamış).
* **Test Adımı:** `ROLE_MFG_ENGINEER` yetkili kullanıcı `POST /api/v1/bom/transform/ebom-to-mbom` uç noktasına `ecNumber = EC-2026-0042` parametresiyle istek atar.
* **Beklenen Sonuç:**
  1. `EcoApprovedGuard` ön koşulu başarısız olur.
  2. HTTP `409 Conflict` (`errorCode: ECO_NOT_APPROVED`, `currentState: CCB_REVIEW`) döner.
  3. Veritabanında hiçbir MBOM ilişkisi (`bom_type = 'MBOM'`) oluşturulmaz ve `erp_sync_outbox` tablosuna kayıt yazılmaz.

#### `TC-GATE-02`: `REJECTED` Durumundaki ECO'nun Yayınlanma Girişiminin Engellenmesi
* **Ön Koşul:** `EC-2026-0043` CCB tarafından reddedilerek `REJECTED` terminal durumuna geçmiştir.
* **Test Adımı:** `START_MBOM_TRANSFORM` veya `RELEASE_ECN` geçişi tetiklenmeye çalışılır.
* **Beklenen Sonuç:** Spring State Machine geçişi reddeder; durum `REJECTED` olarak kalır; hedef parça revizyonları `RELEASED` durumuna geçmez ve ECN/ERP olayı üretilmez.

#### `TC-GATE-03`: Görevler Ayrılığı (`CreatorNotApprover`) ve Onay Sonrası Başarılı MBOM Yayını
* **Ön Koşul:** `eng.alice` kullanıcısı `EC-2026-0044` talebini oluşturur ve `CCB_REVIEW` aşamasına taşır.
* **Test Adımı:**
  1. `eng.alice` kendi talebine `APPROVE_ECO` gönderir $\rightarrow$ `CreatorNotApprover` Guard tarafından `403 Forbidden` ile reddedilir.
  2. Yetkili CCB üyeleri (`ccb.bob`, `ccb.carol`) onay verir $\rightarrow$ ECO `APPROVED` durumuna geçer.
  3. Üretim mühendisi EBOM $\rightarrow$ MBOM dönüşümünü tamamlar, miktar mutabakatı (`MbomReconciled`) geçer ve `RELEASE_ECN` tetiklenir.
* **Beklenen Sonuç:** MBOM revizyonu `RELEASED` olur, ECO `RELEASED` durumuna geçer, Redis önbelleği temizlenir ve `erp_sync_outbox` içinde `PENDING` durumunda bir kayıt oluşur.

---

### 4.3. SOAP ERP Senkronizasyon Hata Telafisi (`SYS-REQ-07`)

#### `TC-ERP-01`: Geçici Ağ Kesintisi / Timeout Sonrası İdempotent Yeniden Deneme
* **Ön Koşul:** `EC-2026-0050` yayınlanmış ve `erp_sync_outbox` kaydı `idempotency_key = "EC-2026-0050:MBOM:REV-B"` ile `PENDING` durumundadır. Mock Legacy ERP ilk 2 SOAP çağrısında `SocketTimeoutException` (veya HTTP 503) verecek, 3. çağrıda `PublishMbomReleaseResponse (ACCEPTED)` dönecek şekilde programlanır.
* **Test Adımı:** `ErpSyncOutboxScheduler` tetiklenir.
* **Beklenen Sonuç:**
  1. 1. ve 2. denemede `retry_count` artar (`1`, `2`), `next_attempt_at` üstel olarak ötelenir, `sync_status = RETRY` kalır.
  2. 3. denemede aynı `idempotencyKey` ve geçerli WS-Security `Timestamp`/`UsernameToken` başlığıyla gönderim başarılı olur.
  3. Outbox `CONFIRMED`, ECO `CLOSED` durumuna geçer; Legacy ERP tarafında mükerrer kayıt oluşmaz.

#### `TC-ERP-02`: Kalıcı İş Kuralı Hatası (`ErpIntegrationFault`) ve Telafi Akışı
* **Ön Koşul:** Mock Legacy ERP, `PublishMbomRelease` çağrısına `faultCode = ERR_PLANT_LOCKED`, `retryable = false` içeren bir SOAP 1.2 Fault dönecek şekilde yapılandırılır.
* **Test Adımı:** Outbox işçisi SOAP isteğini gönderir.
* **Beklenen Sonuç:**
  1. `CxfErpMbomSyncClient` hatayı `ErpSyncBusinessFault` olarak sınıflandırır; gereksiz retry döngüsüne girmez.
  2. Outbox durumu `FAILED_COMPENSATION_REQUIRED` olarak işaretlenir ve `last_error` kaydedilir.
  3. **Veri Tutarlılığı:** Yerel PLM veritabanındaki `RELEASED` MBOM ve ECO kaydı bozulmaz (`RELEASED` kalır, `CLOSED` olmaz).
  4. Operatör fabrika kilidi açıldıktan sonra replay başlattığında veya telafi olarak `RevokeMbomRelease` çağrısı gönderdiğinde süreç izlenebilir biçimde sonuçlanır.

#### `TC-ERP-03`: Maksimum Deneme Aşımı ve Dead-Letter İzolasyonu
* **Ön Koşul:** Mock Legacy ERP tüm çağrılarda kesintisiz hata verir (`maxRetries = 5`).
* **Test Adımı:** 5 deneme tamamlanır.
* **Beklenen Sonuç:** Outbox kaydı `DEAD_LETTER` statüsüne taşınır, sonraki kuyruk kayıtlarının işlenmesini bloke etmez (*head-of-line blocking* olmaz) ve metrik/alarm sayacı (`plm.erp.sync.deadletter.count`) 1 artar.

#### `TC-ERP-04`: WS-Security Geçersiz Kimlik / Süresi Dolmuş Timestamp Doğrulaması
* **Ön Koşul:** Apache CXF `WSS4JOutInterceptor` / `WSS4JInInterceptor` aktif.
* **Test Adımı:** Yanlış parolalı `UsernameToken` veya 5 dakikadan eski `Timestamp` içeren SOAP zarfı gönderilir.
* **Beklenen Sonuç:** WSS4J güvenlik katmanı isteği iş mantığına ulaşmadan `WSSecurityException` (SOAP Security Fault) ile reddeder.

---

### 4.4. Ek Kritik Doğrulama Senaryoları (`SYS-REQ-01`, `SYS-REQ-03`, `SYS-REQ-09`, `SYS-REQ-10`)

* **`TC-BOM-01` & `TC-BOM-02` (Recursive CTE Doğruluk ve Performans):** 10 seviye derinliğinde, phantom assembly içeren ve 5.000 düğümlü sentetik BOM ağacı Testcontainers PostgreSQL 16 üzerinde tek Recursive CTE sorgusuyla patlatılır; yaprak düğümlerin `extended_quantity` değerlerinin beklenen çarpımlara eşit olduğu ve p95 yanıt süresinin $\le 200\text{ ms}$ kaldığı doğrulanır.
* **`TC-REV-01` (Yayınlanmış Revizyon Değişmezliği):** `RELEASED` durumundaki `PartRevision` üzerine BOM satırı ekleme/silme girişimi `409 Conflict` (`IMMUTABLE_RELEASED_REVISION`) ile engellenir.
* **`TC-CAC-01` & `TC-CAC-02` (Redis Cache Hit & Invalidation):** İlk `GET /api/v1/bom/{id}/explode` çağrısında PostgreSQL sorgulanır ve Redis anahtarı yazılır; ikinci çağrıda SQL sorgu sayacı artmadan yanıt döner; ilgili ECO yayınlandığında (`EcoReleasedEvent`) Redis anahtarı temizlenir ve sonraki okumada güncel MBOM döner.
* **`TC-CAD-01` & `TC-CAD-02` (3D CAD Etkileşim & Patlatılmış Görünüm):** `CadViewer3D` bileşeninde BOM ağacından `NX-BRK-204` seçildiğinde ilgili 3D mesh vurgulama state'i aktif olur; patlatma sürgüsü `0.5` değerine çekildiğinde mesh konumu `basePosition + 0.5 * explodedVector` formülüyle güncellenir.
* **`TC-ARCH-01` (Hexagonal İzolasyon — ArchUnit):** `plm-domain` altında herhangi bir Spring/JPA/CXF bağımlılığı eklendiğinde derleme/test aşaması anında kırılır.

---

## 5. Kalite Kapısı (SonarQube & JaCoCo) ve Test Ortamı

### 5.1. SonarQube & JaCoCo Zorunlu Eşikler

| Metrik | Hedef Eşik | Kapsam |
| :--- | :--- | :--- |
| **Line Coverage (JaCoCo)** | $\ge \%85$ (Çekirdek `plm-domain` için $\ge \%92$) | Tüm Backend Modülleri |
| **Branch Coverage (JaCoCo)** | $\ge \%80$ | Tüm Backend Modülleri |
| **Blocker / Critical Bugs & Vulnerabilities** | `0` | Tüm Repo |
| **Security Hotspots Reviewed** | `%100` | Tüm Repo |
| **Code Smell / Technical Debt Ratio** | $< \%3.0$ | Yeni ve Mevcut Kod |
| **Duplicated Lines Density** | $< \%3.0$ | Tüm Repo |

### 5.2. Test Yürütme Politikası
* **Birim Testleri (`*Test.java`):** Harici konteyner gerektirmez, Maven `test` fazında $< 15\text{ sn}$ içinde çalışır.
* **Entegrasyon Testleri (`*IT.java`):** Maven `verify` (Failsafe) fazında **Testcontainers** (`postgres:16-alpine`, `redis:7-alpine`) ve gömülü **Mock Legacy ERP SOAP** servisiyle çalışır; hiçbir zaman H2 veya in-memory sahte veritabanı ile Recursive CTE testi yapılmaz.
* **İzlenebilirlik Etiketleme:** Her JUnit 5 test sınıfı/metodu `@Tag("SYS-REQ-XX")` ile işaretlenir; CI çıktısı otomatik olarak RTM kapsam raporu üretir.
