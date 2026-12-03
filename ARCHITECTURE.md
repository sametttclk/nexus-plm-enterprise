# ARCHITECTURE.md — `nexus-plm-enterprise` Sistem Mimarisi ve Teknik Tasarım

> **Belge Kapsamı:** C4 Mimari Görünümleri (L1–L3), Hexagonal Bağımlılık Kuralları, BOM Revizyon ve ECR/ECO/ECN Durum Makineleri, PostgreSQL 16 + Liquibase Şema Tasarımı, Redis Önbellek Mimarisi, OpenAPI 3.0 REST ve Apache CXF SOAP/WSDL Kontratları.

---

## 1. C4 Mimari Diyagramları

### 1.1. C4 Seviye 1 — Sistem Bağlam Diyagramı (System Context)

```mermaid
flowchart TB
    DesignEng["Tasarım Mühendisi<br/>(CAD / EBOM / ECR Oluşturur)"]
    MfgEng["Üretim Mühendisi<br/>(EBOM -> MBOM Dönüştürür)"]
    CCB["Değişiklik Kontrol Kurulu (CCB)<br/>(ECO İnceler ve Onaylar)"]

    NexusPLM["Nexus PLM Enterprise<br/>(EBOM/MBOM, ECR/ECO/ECN,<br/>3D CAD, Hibrit ERP Entegrasyonu)"]

    LegacyERP["Legacy ERP Sistemi<br/>(SAP ECC / IFS / Özel ERP)<br/>(Üretim Emri & Malzeme Master)"]
    IdP["Kurumsal Kimlik Sağlayıcı<br/>(OIDC / OAuth2 / JWT)"]
    ObjStore["CAD Nesne Deposu<br/>(MinIO / S3 - STEP & GLTF)"]

    DesignEng -->|HTTPS / PLM Portal| NexusPLM
    MfgEng -->|HTTPS / PLM Portal| NexusPLM
    CCB -->|HTTPS / Onay Panosu| NexusPLM

    NexusPLM -->|OIDC / JWKS Doğrulama| IdP
    NexusPLM -->|STEP / GLTF İndirme-Yükleme| ObjStore
    NexusPLM -->|SOAP 1.2 + WSDL + WS-Security| LegacyERP
```

### 1.2. C4 Seviye 2 — Konteyner Diyagramı (Container View)

```mermaid
flowchart LR
    User["Mühendislik / CCB Kullanıcıları"]

    subgraph Boundary["Nexus PLM Enterprise Sınırı"]
        WebPortal["plm-portal<br/>(React 18, TypeScript, Tailwind,<br/>Three.js / React Three Fiber)"]
        ApiBackend["plm-backend<br/>(Java 21, Spring Boot 3.x,<br/>Hexagonal + State Machine + CXF)"]
        Postgres[("PostgreSQL 16<br/>(Recursive CTE BOM,<br/>Liquibase, Outbox)")]
        Redis[("Redis 7<br/>(BOM Tree & Revizyon<br/>TTL Önbelleği)")]
        ObjectStorage[("CAD Object Store<br/>(STEP, GLB/GLTF)")]
    end

    LegacyERP["Legacy ERP<br/>(SOAP / WSDL)"]

    User -->|HTTPS| WebPortal
    WebPortal -->|REST JSON / OpenAPI 3.0| ApiBackend
    WebPortal -->|Presigned URL / GLB Stream| ObjectStorage
    ApiBackend -->|JDBC / SQL CTE| Postgres
    ApiBackend -->|RESP / Lettuce| Redis
    ApiBackend -->|S3 API / Checksum| ObjectStorage
    ApiBackend -->|Apache CXF SOAP + WS-Security| LegacyERP
```

### 1.3. C4 Seviye 3 — Backend Bileşen Diyagramı (Component View — Hexagonal)

```mermaid
flowchart TD
    subgraph Inbound["Giriş Adaptörleri (Driving Adapters)"]
        RestCtrl["plm-adapters-rest<br/>PartController, BomController,<br/>ChangeOrderController, CadController"]
        SoapIn["plm-adapters-soap (Inbound)<br/>ErpCallbackSoapEndpoint (CXF)"]
    end

    subgraph App["Uygulama Katmanı (plm-application)"]
        BomUC["BomManagementUseCase<br/>(Patlatma, EBOM->MBOM Dönüşüm)"]
        EcoUC["ChangeOrderWorkflowService<br/>(Spring State Machine Orkestratörü)"]
        OutboxWorker["ErpSyncOutboxScheduler<br/>(Transactional Outbox & Telafi)"]
        CacheAspect["BomCacheCoordinator<br/>(Cache-Aside & Event Invalidation)"]
    end

    subgraph Domain["Çekirdek Domain (plm-domain — Saf Java 21)"]
        Aggregates["Aggregates & Records<br/>Part, PartRevision, BomRelation,<br/>ChangeOrder, CadArtifact"]
        DomainSvc["Domain Services<br/>BomCycleDetector,<br/>EbomToMbomReconciler"]
        Ports["Ports (Interfaces)<br/>Inbound: BomUseCase, EcoUseCase<br/>Outbound: BomRepositoryPort,<br/>BomCachePort, ErpSyncPort"]
    end

    subgraph Outbound["Çıkış Adaptörleri (Driven Adapters)"]
        PgAdapter["plm-adapters-persistence (PG)<br/>BomRecursiveCteRepository,<br/>ChangeOrderJpaAdapter, OutboxRepo"]
        RedisAdapter["plm-adapters-persistence (Redis)<br/>RedisBomTreeCacheAdapter"]
        SoapOut["plm-adapters-soap (Outbound)<br/>CxfErpMbomSyncClient<br/>(WSS4J + Resilience4j)"]
    end

    RestCtrl --> BomUC
    RestCtrl --> EcoUC
    SoapIn --> OutboxWorker

    BomUC --> DomainSvc
    BomUC --> Aggregates
    BomUC --> Ports
    EcoUC --> Aggregates
    EcoUC --> Ports
    BomUC --> CacheAspect
    OutboxWorker --> Ports

    PgAdapter -. implements .-> Ports
    RedisAdapter -. implements .-> Ports
    SoapOut -. implements .-> Ports
```

---

## 2. Hexagonal Katman Bağımlılık Kuralları

Bağımlılık yönü daima **dıştan içe doğru** (*Dependency Inversion Principle*) akar. Çekirdek iş kuralları (`plm-domain`), çerçeve ve taşıma katmanı detaylarından tamamen izole edilir.

### 2.1. Modül Bağımlılık Matrisi

| Modül | İzin Verilen İç Bağımlılıklar | Yasaklı Bağımlılıklar |
| :--- | :--- | :--- |
| `plm-domain` | **Hiçbiri** (Yalnızca JDK 21 Standard Library) | Spring, JPA/Hibernate, Jackson, Apache CXF, Redis, Liquibase |
| `plm-application` | `plm-domain` | `plm-adapters-rest`, `plm-adapters-soap`, `plm-adapters-persistence` |
| `plm-adapters-rest` | `plm-application`, `plm-domain` | `plm-adapters-persistence`, `plm-adapters-soap`, JPA Entity'leri |
| `plm-adapters-soap` | `plm-application`, `plm-domain` | `plm-adapters-rest`, `plm-adapters-persistence` |
| `plm-adapters-persistence` | `plm-domain` (Port implementasyonları) | `plm-adapters-rest`, `plm-adapters-soap`, `plm-application` |
| `plm-bootstrap` | Tüm modüller (yalnızca Spring Bean wiring) | İş mantığı kodu barındırmaz |

### 2.2. Zorunlu ArchUnit Kuralları (Faz 1'de Otomatize Edilir)
1. `domain_must_be_framework_free`: `com.nexus.plm.domain..` paketindeki sınıflar `org.springframework..`, `jakarta.persistence..`, `org.apache.cxf..` paketlerine erişemez.
2. `adapters_must_not_depend_on_each_other`: `rest`, `soap` ve `persistence` adaptör paketleri birbirinden doğrudan sınıf import edemez.
3. `controllers_must_use_inbound_ports`: `plm-adapters-rest` yalnızca `plm-domain` / `plm-application` giriş portlarını (*Inbound Ports*) çağırır; repository sınıflarına erişemez.

### 2.3. Java 21 Tip Modelleme İlkeleri (`plm-domain`)
* **Sealed Interfaces (Kapalı Durum Uzayı):**
  * `sealed interface PartLifecycleState permits InWork, InReview, Released, Obsolete`
  * `sealed interface ErpSyncOutcome permits ErpSyncAccepted, ErpSyncTransientFailure, ErpSyncBusinessFault`
* **Records (Değişmez Değer Nesneleri):**
  * `record PartNumber(String value)` (Regex doğrulamalı: `^[A-Z]{2,4}-[A-Z0-9]{3,12}$`)
  * `record RevisionCode(String major, int minor)`
  * `record BomNode(UUID revisionId, PartNumber partNumber, String revision, BigDecimal quantity, String uom, int depth, String path, boolean phantom)`
* **Pattern Matching:** Durum geçişleri ve ERP yanıt sınıflandırması `switch` ifadeleriyle `default` dalına ihtiyaç duymadan derleme zamanında (*exhaustiveness check*) doğrulanır.

---

## 3. Durum Geçiş Diyagramları (State Diagrams)

### 3.1. Parça Revizyon Yaşam Döngüsü (`PartRevision`)

`RELEASED` durumundaki bir revizyon **kesinlikle değişmezdir (immutable)**. Yeni bir mühendislik değişikliği gerektiğinde mevcut revizyon kopyalanarak (`Rev A` $\rightarrow$ `Rev B`) yeni bir `IN_WORK` revizyonu oluşturulur.

```mermaid
stateDiagram-v2
    [*] --> IN_WORK : Yeni Parça veya Revizyon Oluşturma (ECO Bağlı)
    IN_WORK --> IN_REVIEW : İncelemeye Gönder (CAD & BOM Doğrulandı)
    IN_REVIEW --> IN_WORK : Revizyon İsteği (Geri Gönderim)
    IN_REVIEW --> RELEASED : ECO Onaylandı ve Yayınlandı [Guard: EcoApprovedGuard]
    RELEASED --> OBSOLETE : Üst Revizyon Yayınlandı / Kullanımdan Kaldırıldı
    OBSOLETE --> [*]
```

### 3.2. ECR / ECO / ECN Durum Makinesi (Spring State Machine)

Mühendislik değişiklik süreci tek bir `ChangeOrder` agregası üzerinde **Spring State Machine** ile yönetilir. Her geçişin açık bir **Event**, **Guard** (ön koşul) ve **Action** (yan etki) tanımı vardır.

```mermaid
stateDiagram-v2
    [*] --> DRAFT : CREATE_ECR

    DRAFT --> SUBMITTED : SUBMIT_ECR [Guard: AffectedPartsNonEmpty]
    DRAFT --> CANCELLED : CANCEL

    SUBMITTED --> IMPACT_ANALYSIS : START_IMPACT_ANALYSIS [Guard: RoleIsEngineer]
    SUBMITTED --> REJECTED : REJECT_ECR

    IMPACT_ANALYSIS --> CCB_REVIEW : SUBMIT_FOR_CCB [Guard: ImpactReportComplete & NoBomCycle]
    IMPACT_ANALYSIS --> DRAFT : REQUEST_REWORK

    CCB_REVIEW --> APPROVED : APPROVE_ECO [Guard: CcbQuorumMet & CreatorNotApprover]
    CCB_REVIEW --> REJECTED : REJECT_ECO [Action: RecordRejectionReason]
    CCB_REVIEW --> IMPACT_ANALYSIS : RETURN_FOR_ANALYSIS

    APPROVED --> IMPLEMENTING : START_MBOM_TRANSFORM [Guard: EcoApprovedGuard]

    IMPLEMENTING --> RELEASED : RELEASE_ECN [Guard: MbomReconciled & NoBomCycle / Action: ReleaseRevisions + InvalidateRedis + EnqueueErpOutbox]
    IMPLEMENTING --> APPROVED : ROLLBACK_DRAFT_MBOM

    RELEASED --> CLOSED : CONFIRM_ERP_SYNC [Guard: ErpOutboxConfirmed]

    REJECTED --> [*]
    CANCELLED --> [*]
    CLOSED --> [*]
```

#### Kritik Spring State Machine Guard Tanımları

| Guard Adı | Doğruladığı İş Kuralı | İlgili Gereksinim |
| :--- | :--- | :--- |
| `NoBomCycle` | Etkilenen EBOM/MBOM ilişkilerinde doğrudan veya dolaylı döngü olmadığını (`BomCycleDetector`) doğrular. | `SYS-REQ-02` |
| `CcbQuorumMet` | Tasarım, Üretim ve Kalite temsilcilerinden en az belirlenen sayıda CCB onayı toplandığını doğrular. | `SYS-REQ-05` |
| `CreatorNotApprover` | Görevler ayrılığı (*Segregation of Duties*): ECR'yi oluşturan kullanıcı kendi ECO'sunu onaylayamaz. | `SYS-REQ-05` |
| `EcoApprovedGuard` | MBOM dönüşümünü yayınlamak ve ERP aktarımını başlatmak için bağlı `ChangeOrder` statüsünün `APPROVED` (veya `IMPLEMENTING`) olduğunu zorunlu kılar. `DRAFT`/`SUBMITTED`/`CCB_REVIEW`/`REJECTED` durumlarında `409 Conflict` fırlatır. | `SYS-REQ-06` |
| `MbomReconciled` | EBOM'daki tüm zorunlu tasarım parçalarının MBOM içinde eşleştirildiğini (*consumed*) ve miktar dengesinin korunduğunu doğrular. | `SYS-REQ-04` |

---

## 4. Veritabanı (PostgreSQL 16), Liquibase ve Redis Mimarisi

### 4.1. Varlık-İlişki Diyagramı (ER Diagram)

```mermaid
erDiagram
    PARTS ||--o{ PART_REVISIONS : has
    PART_REVISIONS ||--o{ BOM_RELATIONS : parent_of
    PART_REVISIONS ||--o{ BOM_RELATIONS : child_of
    PART_REVISIONS ||--o{ CAD_ARTIFACTS : attaches
    CHANGE_ORDERS ||--o{ CHANGE_ORDER_ITEMS : affects
    PART_REVISIONS ||--o{ CHANGE_ORDER_ITEMS : referenced_by
    CHANGE_ORDERS ||--o{ CHANGE_APPROVALS : audited_by
    CHANGE_ORDERS ||--o{ ERP_SYNC_OUTBOX : dispatches

    PARTS {
        uuid id PK
        varchar part_number UK
        varchar name
        varchar part_type
        varchar unit_of_measure
        timestamptz created_at
    }

    PART_REVISIONS {
        uuid id PK
        uuid part_id FK
        varchar revision_code
        varchar lifecycle_state
        uuid released_by_eco_id FK
        bigint version
        timestamptz created_at
        timestamptz released_at
    }

    BOM_RELATIONS {
        uuid id PK
        varchar bom_type
        uuid parent_revision_id FK
        uuid child_revision_id FK
        uuid source_ebom_relation_id FK
        numeric quantity
        varchar plant_code
        integer operation_seq
        boolean is_phantom
        varchar find_number
        date effectivity_from
        date effectivity_to
    }

    CAD_ARTIFACTS {
        uuid id PK
        uuid part_revision_id FK
        varchar format
        varchar storage_key
        varchar sha256_checksum
        jsonb exploded_vector_meta
        timestamptz uploaded_at
    }

    CHANGE_ORDERS {
        uuid id PK
        varchar ec_number UK
        varchar change_phase
        varchar current_state
        varchar title
        text impact_summary
        varchar created_by
        bigint version
        timestamptz updated_at
    }

    CHANGE_ORDER_ITEMS {
        uuid id PK
        uuid change_order_id FK
        uuid target_revision_id FK
        varchar action_type
    }

    CHANGE_APPROVALS {
        uuid id PK
        uuid change_order_id FK
        varchar approver_id
        varchar approver_role
        varchar decision
        text comment
        timestamptz decided_at
    }

    ERP_SYNC_OUTBOX {
        uuid id PK
        uuid change_order_id FK
        uuid mbom_root_revision_id FK
        varchar idempotency_key UK
        varchar sync_status
        integer retry_count
        text payload_xml
        text last_error
        timestamptz next_attempt_at
        timestamptz created_at
    }
```

### 4.2. Liquibase Changelog Yapısı

Tüm şema geçişleri `backend/plm-adapters-persistence/src/main/resources/db/changelog/` altında tutulur:

```text
db/changelog/
├── db.changelog-master.yaml
└── changes/
    ├── 001-create-parts-and-revisions.yaml        # parts, part_revisions, unique(part_id, revision_code)
    ├── 002-create-bom-relations.yaml              # bom_relations, CHECK(parent != child), bileşik indeksler
    ├── 003-create-change-management.yaml          # change_orders, change_order_items, change_approvals, state_audit
    ├── 004-create-cad-artifacts.yaml              # cad_artifacts + JSONB exploded_vector_meta GIN indeksi
    ├── 005-create-erp-sync-outbox.yaml            # erp_sync_outbox + partial index (sync_status IN ('PENDING','RETRY'))
    └── 006-create-bom-cycle-guard-trigger.yaml    # Veritabanı savunma katmanı: BEFORE INSERT/UPDATE döngü tetikleyicisi
```

### 4.3. PostgreSQL 16 Recursive CTE ile Çok Seviyeli BOM Patlatma

PostgreSQL 16'nın standart SQL `CYCLE` cümleciği kullanılarak derin BOM ağaçları tek sorguda, döngü korumalı ve toplam miktar çarpanıyla (*extended quantity*) çekilir:

```sql
WITH RECURSIVE bom_tree AS (
    -- Kök düğüm (Depth 0)
    SELECT
        pr.id                       AS revision_id,
        p.part_number               AS part_number,
        pr.revision_code            AS revision_code,
        CAST(NULL AS UUID)          AS parent_revision_id,
        CAST(1.0000 AS NUMERIC)     AS quantity,
        CAST(1.0000 AS NUMERIC)     AS extended_quantity,
        0                           AS depth,
        FALSE                       AS is_phantom,
        CAST(NULL AS VARCHAR)       AS plant_code,
        CAST(p.part_number AS TEXT) AS bom_path
    FROM part_revisions pr
    JOIN parts p ON p.id = pr.part_id
    WHERE pr.id = :rootRevisionId

    UNION ALL

    -- Alt düğümler (Depth 1..N)
    SELECT
        c_pr.id,
        c_p.part_number,
        c_pr.revision_code,
        br.parent_revision_id,
        br.quantity,
        bt.extended_quantity * br.quantity,
        bt.depth + 1,
        br.is_phantom,
        br.plant_code,
        bt.bom_path || ' > ' || c_p.part_number
    FROM bom_tree bt
    JOIN bom_relations br
      ON br.parent_revision_id = bt.revision_id
     AND br.bom_type = :bomType
     AND (:plantCode IS NULL OR br.plant_code = :plantCode OR br.plant_code IS NULL)
     AND (br.effectivity_to IS NULL OR br.effectivity_to >= CURRENT_DATE)
    JOIN part_revisions c_pr ON c_pr.id = br.child_revision_id
    JOIN parts c_p ON c_p.id = c_pr.part_id
    WHERE bt.depth < :maxDepth
)
CYCLE revision_id SET is_cycle USING path_array
SELECT
    revision_id, part_number, revision_code, parent_revision_id,
    quantity, extended_quantity, depth, is_phantom, plant_code, bom_path, is_cycle
FROM bom_tree
ORDER BY bom_path;
```

### 4.4. Redis Önbellekleme ve Geçersiz Kılma (Cache Strategy)

* **Örüntü:** Cache-Aside (Okuma yoğunluklu BOM ağaçları ve 3D düğüm ağacı).
* **Anahtar Uzayı ve TTL:**
  * Patlatılmış BOM Ağacı: `plm:bom:{bomType}:{rootRevisionId}:{plantCode|ALL}` — **TTL: 15 dakika**
  * Parça Revizyon Özeti: `plm:part:{partNumber}:rev:{revisionCode}` — **TTL: 30 dakika**
  * Ters Kullanım (*Where-Used*): `plm:whereused:{childRevisionId}:{bomType}` — **TTL: 10 dakika**
* **Olay Tabanlı Geçersiz Kılma (Event-Driven Invalidation):**
  * `BomStructureUpdatedEvent` veya `EcoReleasedEvent` veritabanı transaction'ı `AFTER_COMMIT` aşamasında işlendiğinde, etkilenen kök ve üst revizyonların Redis anahtarları anında silinir (`DEL` / tag bazlı temizlik).
  * `RELEASED` durumundaki revizyonlar değişmez olduğu için `plm:part:*` anahtarları güvenle uzun süre önbellekte tutulabilir.

---

## 5. REST API (OpenAPI 3.0) ve SOAP/WSDL Kontratları

### 5.1. REST API Kontratı (`plm-adapters-rest`)

* **Taban Yol:** `/api/v1`
* **Kimlik Doğrulama:** `Authorization: Bearer <JWT>` (Roller: `ROLE_DESIGN_ENGINEER`, `ROLE_MFG_ENGINEER`, `ROLE_CCB_APPROVER`, `ROLE_PLM_ADMIN`)
* **Hata Formatı:** RFC 7807 `application/problem+json` (`type`, `title`, `status`, `detail`, `instance`, `errorCode`, `traceId`)

| Metot | Uç Nokta | Yetki | Açıklama |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/parts` | `DESIGN_ENGINEER` | Yeni parça ve başlangıç revizyonu (`A` / `IN_WORK`) oluşturur. |
| `GET` | `/api/v1/parts/{partNumber}/revisions/{rev}` | Tüm Roller | Parça revizyon detayını (Redis cache destekli) getirir. |
| `POST` | `/api/v1/bom/relations` | `DESIGN_ENGINEER` / `MFG_ENGINEER` | BOM ilişkisi ekler (döngü tespiti durumunda `422 Unprocessable Entity` döner). |
| `GET` | `/api/v1/bom/{rootRevisionId}/explode?type=EBOM&maxDepth=15` | Tüm Roller | PostgreSQL Recursive CTE + Redis cache ile çok seviyeli BOM patlatır. |
| `POST` | `/api/v1/bom/transform/ebom-to-mbom` | `MFG_ENGINEER` | Onaylı ECO referansı ile EBOM $\rightarrow$ MBOM dönüşümü başlatır (`EcoApprovedGuard`). |
| `POST` | `/api/v1/change-orders` | `DESIGN_ENGINEER` | Yeni ECR taslağı (`DRAFT`) oluşturur. |
| `POST` | `/api/v1/change-orders/{ecNumber}/transitions` | Role Göre | State Machine event tetikler (`SUBMIT_ECR`, `APPROVE_ECO`, `RELEASE_ECN`). |
| `GET` | `/api/v1/change-orders/{ecNumber}/audit` | Tüm Roller | ECO'nun tüm durum geçiş ve CCB onay kayıtlarını döner. |
| `POST` | `/api/v1/parts/{revisionId}/cad-artifacts` | `DESIGN_ENGINEER` | STEP/GLTF 3D model ve patlatılmış görünüm vektör metaverisini yükler. |
| `GET` | `/api/v1/erp-sync/outbox/{ecNumber}` | `MFG_ENGINEER` / `PLM_ADMIN` | Legacy ERP SOAP senkronizasyon durumunu ve yeniden deneme geçmişini sorgular. |

### 5.2. Legacy ERP SOAP / WSDL Kontratı (`plm-adapters-soap`)

`plm-adapters-soap`, **Apache CXF** ile kontrat-öncelikli (*contract-first*) çalışır.

* **Target Namespace:** `urn:nexus:plm:erp:mbom:v1`
* **Servis Adı:** `ErpMbomSyncService`
* **Güvenlik (WS-Security — WSS4J):**
  * `Timestamp` (5 dakika TTL, replay attack koruması)
  * `UsernameToken` (`PasswordDigest` + `Nonce`) ve üretim ortamında X.509 `Signature` (XML Digital Signature)

```xml
<!-- Özet WSDL 1.1 Kontrat Spesifikasyonu (wsdl/ErpMbomSyncService.wsdl) -->
<wsdl:definitions xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
                  xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap12/"
                  xmlns:tns="urn:nexus:plm:erp:mbom:v1"
                  targetNamespace="urn:nexus:plm:erp:mbom:v1">
  <wsdl:types>
    <xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema"
                targetNamespace="urn:nexus:plm:erp:mbom:v1">
      <xsd:element name="PublishMbomReleaseRequest">
        <xsd:complexType>
          <xsd:sequence>
            <xsd:element name="idempotencyKey" type="xsd:string"/>
            <xsd:element name="ecNumber" type="xsd:string"/>
            <xsd:element name="plantCode" type="xsd:string"/>
            <xsd:element name="rootPartNumber" type="xsd:string"/>
            <xsd:element name="rootRevision" type="xsd:string"/>
            <xsd:element name="effectiveDate" type="xsd:date"/>
            <xsd:element name="bomLines" type="tns:MbomLineList"/>
          </xsd:sequence>
        </xsd:complexType>
      </xsd:element>
      <xsd:element name="PublishMbomReleaseResponse">
        <xsd:complexType>
          <xsd:sequence>
            <xsd:element name="erpTransactionId" type="xsd:string"/>
            <xsd:element name="status" type="xsd:string"/> <!-- ACCEPTED | DUPLICATE_IGNORED -->
            <xsd:element name="processedAt" type="xsd:dateTime"/>
          </xsd:sequence>
        </xsd:complexType>
      </xsd:element>
      <xsd:element name="RevokeMbomReleaseRequest">
        <xsd:complexType>
          <xsd:sequence>
            <xsd:element name="idempotencyKey" type="xsd:string"/>
            <xsd:element name="ecNumber" type="xsd:string"/>
            <xsd:element name="reason" type="xsd:string"/>
          </xsd:sequence>
        </xsd:complexType>
      </xsd:element>
      <xsd:element name="ErpIntegrationFault">
        <xsd:complexType>
          <xsd:sequence>
            <xsd:element name="faultCode" type="xsd:string"/> <!-- ERR_PLANT_LOCKED | ERR_SCHEMA | ERR_TIMEOUT -->
            <xsd:element name="retryable" type="xsd:boolean"/>
            <xsd:element name="message" type="xsd:string"/>
          </xsd:sequence>
        </xsd:complexType>
      </xsd:element>
    </xsd:schema>
  </wsdl:types>

  <wsdl:portType name="ErpMbomSyncPortType">
    <wsdl:operation name="PublishMbomRelease"/>
    <wsdl:operation name="QueryErpSyncStatus"/>
    <wsdl:operation name="RevokeMbomRelease"/>
  </wsdl:portType>
</wsdl:definitions>
```

### 5.3. SOAP ERP Senkronizasyon ve Hata Telafi Akışı (Sequence Diagram)

PLM'in yerel `RELEASED` tutarlılığını bozmadan legacy ERP kesintilerine dayanmak için **Transactional Outbox + Resilience4j + Telafi (Compensation)** deseni uygulanır:

```mermaid
sequenceDiagram
    autonumber
    participant App as ChangeOrderWorkflowService
    participant DB as PostgreSQL 16
    participant Redis as Redis 7
    participant Worker as ErpSyncOutboxScheduler
    participant CXF as CxfErpMbomSyncClient (WS-Security)
    participant ERP as Legacy ERP (SOAP)

    App->>DB: TX Başlat: MBOM RELEASED + ECO RELEASED + Outbox(PENDING, idempotencyKey)
    DB-->>App: TX Commit
    App->>Redis: BOM Cache Invalidation (DEL plm:bom:*)

    Worker->>DB: PENDING / RETRY Outbox kayıtlarını kilitle (FOR UPDATE SKIP LOCKED)
    Worker->>CXF: PublishMbomRelease(idempotencyKey, payload)
    CXF->>ERP: SOAP 1.2 + WS-Security (Timestamp + Signature)

    alt Başarılı (ACK)
        ERP-->>CXF: PublishMbomReleaseResponse (ACCEPTED)
        CXF-->>Worker: ErpSyncAccepted
        Worker->>DB: Outbox = CONFIRMED + ECO -> CLOSED
    else Geçici Hata (Timeout / 503 / retryable=true)
        ERP-->>CXF: SocketTimeout / SOAP Fault (retryable=true)
        CXF-->>Worker: ErpSyncTransientFailure
        Worker->>DB: retry_count++ & exponential backoff (next_attempt_at)
        Note over Worker,DB: Max retry (5) aşılırsa status = DEAD_LETTER ve alarm üretilir
    else İş Kuralı Hatası (SOAP Fault retryable=false)
        ERP-->>CXF: ErpIntegrationFault (ERR_PLANT_LOCKED, retryable=false)
        CXF-->>Worker: ErpSyncBusinessFault
        Worker->>DB: Outbox = FAILED_COMPENSATION_REQUIRED (ECO RELEASED kalır, veri bozulmaz)
        Note over Worker,ERP: Operatör veya telafi akışı düzeltme sonrası tekrar gönderir veya RevokeMbomRelease çağırır
    end
```

---

## 6. Frontend ve 3D CAD Görselleştirme Mimarisi (`plm-portal`)

* **Bileşen Yapısı:**
  * `BomWorkbench`: Sol panelde EBOM, sağ panelde MBOM ağacı; sürükle-bırak eşleştirme, phantom assembly işaretleme ve eşleşmemiş (*unconsumed*) EBOM kalemleri vurgusu.
  * `ChangeManagementBoard`: ECR $\rightarrow$ ECO $\rightarrow$ ECN yaşam döngüsü Kanban/stepper görünümü, CCB onay imzaları ve denetim günlüğü.
  * `CadViewer3D`: **Three.js / React Three Fiber** sahnesi; `CadArtifact` üzerinden gelen GLTF/GLB (STEP'ten dönüştürülmüş hafif 3D ağ) dosyasını yükler.
* **BOM $\leftrightarrow$ 3D Mesh Senkronizasyonu ve Patlatılmış Görünüm (*Exploded View*):**
  * Her 3D alt bileşenin `mesh.name` değeri `part_number` ile eşleşir; BOM ağacında bir satır seçildiğinde 3D sahnede ilgili parça vurgulanır (*emissive highlight*) ve kamera odaklanır.
  * `exploded_vector_meta` JSONB alanı her alt parça için normalize edilmiş yön vektörü (`[dx, dy, dz]`) ve uzaklık çarpanı saklar; kullanıcı patlatma sürgüsünü (`0.0`–`1.0`) hareket ettirdiğinde parçalar çarpışma olmadan dışa doğru ayrılır.
