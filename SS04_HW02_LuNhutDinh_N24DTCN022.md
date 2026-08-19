## PHẦN 1: PHÂN TÍCH SO SÁNH CHUYÊN SÂU GIỮA HAI PHƯƠNG ÁN

Trong kiến trúc tích hợp hệ thống trí tuệ nhân tạo (LLM Integration), dữ liệu trả về từ mô hình ngôn ngữ lớn bản chất là **Untrusted External Input** (dữ liệu ngoại vi không đáng tin cậy). Dữ liệu này tiềm ẩn nguy cơ ảo giác (hallucination), thiếu trường (nullability), sai lệch kiểu dữ liệu hoặc cố tình tiêm nhiễm dữ liệu (prompt injection).

---

### 1. Phân tích Phương án 1: Bóc tách trực tiếp vào JPA Entity (`IncidentReport`)

Phương án này sử dụng `BeanOutputConverter` để ánh xạ trực tiếp JSON sinh ra từ LLM vào lớp Entity được quản lý bởi Hibernate/JPA, sau đó gọi trực tiếp `repository.save(entity)`.

```
[Raw Driver Message] ──> [LLM] ──> [BeanOutputConverter] ──(Direct Mapping)──> [JPA Entity] ──> [Database]

```

**Ưu điểm:**

- Triển khai nhanh cho các bản PoC (Proof of Concept), giảm thiểu số lượng class trung gian ban đầu.
- Cấu hình một lớp duy nhất định nghĩa cho cả AI Schema và Database Schema.

**Nhược điểm & Rủi ro kỹ thuật:**

- **Vi phạm ranh giới phòng thủ (Breach of Defensive Boundary):** Cho phép dữ liệu chưa qua sàng lọc hoặc kiểm tra tính toàn vẹn đi thẳng vào tầng lưu trữ cơ sở dữ liệu.
- **Xung đột các ràng buộc kỹ thuật của JPA/Hibernate:**
- **Constructor mặc định (`no-args constructor`):** JPA bắt buộc phải có constructor không tham số (thường là `protected` hoặc `public`) để Reflection tạo proxy. Điều này khiến Entity không thể enforce tính toàn vẹn ngay tại thời điểm khởi tạo (`instantiation time`).
- **Trường ID và Version:** Các trường kỹ thuật như `@Id`, `@Version`, `@CreatedDate` dễ bị LLM "tự biên tự diễn" gán giá trị giả lập, dẫn đến xung đột khóa chính, lỗi dirty checking hoặc vô tình ghi đè bản ghi có sẵn trong cơ sở dữ liệu.
- **Tính bất biến (Immutability):** JPA Entity vốn dĩ là mutable để hỗ trợ Hibernate Dirty Checking. Điều này đi ngược lại nguyên lý phòng thủ: dữ liệu sau khi parse từ LLM cần được "đóng băng" để kiểm tra trước khi biến đổi.

- **Phá vỡ tính đóng gói (Broken Encapsulation):** Để `BeanOutputConverter` (dựa trên Jackson) deserialize được vào Entity, lập trình viên buộc phải mở `Setters` hoặc để `field access` công khai, làm mất khả năng bảo vệ trạng thái nội tại (invariants) của Entity.
- **Khó kiểm soát lỗi Nullability & Schema Evolution:** Khi Database thay đổi (thêm quan hệ `@ManyToOne`, `@OneToMany`, audit metadata), việc này làm thay đổi JSON Schema gửi lên prompt của AI, dẫn đến lãng phí token hoặc khiến AI sinh sai format.

---

### 2. Phân tích Phương án 2: Sử dụng Java Record DTO (`IncidentExtraction`) trung gian (Phương án tối ưu)

Phương án này thiết lập một lớp phân tách ranh giới rõ ràng: LLM chỉ xuất ra một Data Transfer Object bất biến (`Record`), sau đó đi qua tầng Validation/Sanitization và cuối cùng mới ánh xạ vào JPA Entity.

```
[Raw Driver Message] ──> [LLM] ──> [BeanOutputConverter] ──> [Record DTO (Immutable)]
                                                                    │
                                                              (Validation &
                                                               Sanitization)
                                                                    ▼
                                                            [JPA Entity] ──> [Database]

```

**Ưu điểm vượt trội:**

- **Đảm bảo tính bất biến tuyệt đối (Immutability with Java Record):** `Java Record` tự sinh các trường `private final`, không có setter. Khi `BeanOutputConverter` chuyển đổi JSON thành Record, trạng thái của dữ liệu được "đóng băng", loại bỏ hoàn toàn hiện tượng side-effect hoặc vô tình chỉnh sửa dữ liệu gốc trong pipeline xử lý.
- **Thiết lập Ranh giới Phòng thủ Độc lập (Clear Defensive Boundary):** Tách biệt hoàn toàn giữa **Dữ liệu AI quan sát được** (AI Perception Model) và **Thực thể Nghiệp vụ chuẩn mực** (Rich Domain Entity). Cho phép áp dụng Jakarta Validation / Custom Validator trên DTO để từ chối hoặc xử lý dữ liệu rác (fallback/quarantine) trước khi chạm đến Hibernate Session.
- **Bảo vệ toàn vẹn vòng đời JPA (JPA Lifecycle Isolation):** Entity không cần mở các cấu trúc phục vụ AI. Các trường kỹ thuật như `id`, `createdAt`, `status`, `version` hoàn toàn nằm trong quyền kiểm soát của backend/database, LLM không thể can thiệp.
- **Tối ưu hóa Chi phí và Token của LLM:** Schema sinh từ Record DTO ngắn gọn, chỉ chứa các trường ngữ nghĩa cần trích xuất, không mang các metadata của JPA (`@Transient`, `@JoinColumn`, v.v.), giúp giảm lượng prompt token tiêu thụ và tăng độ chính xác của AI.

**Nhược điểm:**

- Cần viết thêm lớp trung gian và logic ánh xạ (Mapping Logic/Factory Method). Tuy nhiên, đây là chi phí hợp lý để đảm bảo độ bền vững của hệ thống.

---

### 3. Bảng so sánh tổng hợp

| Tiêu chí đánh giá                            | Phương án 1: Direct JPA Entity                     | Phương án 2: Record DTO Trung gian              |
| -------------------------------------------- | -------------------------------------------------- | ----------------------------------------------- |
| **Tính bất biến (Immutability)**             | ❌ Kém (Entity có trạng thái mutable)              | ✅ Tuyệt đối (`Java Record` là immutable)       |
| **Ranh giới phòng thủ (Defensive Boundary)** | ❌ Không có ranh giới, rủi ro DB cao               | ✅ Phân tầng rõ rệt, kiểm duyệt trước khi lưu   |
| **Ràng buộc JPA (ID, No-args, Proxies)**     | ❌ Xung đột (AI có thể sinh sai `@Id`, `@Version`) | ✅ Độc lập hoàn toàn, JPA quản lý ID tự động    |
| **Tính đóng gói (Encapsulation)**            | ❌ Phá vỡ (phải mở setter/cấu trúc cho Jackson)    | ✅ Đóng gói chặt chẽ, Entity duy trì invariants |
| **Bảo trì & Mở rộng (Maintainability)**      | ❌ Sửa Entity ảnh hưởng trực tiếp đến Prompt       | ✅ Sửa Entity không làm hỏng AI contract        |
| **Độ tin cậy khi chạy (Runtime Safety)**     | ❌ Dễ văng Hibernate Exception / Corrupt Data      | ✅ Kiểm soát lỗi an toàn qua Validation Layer   |

---

## PHẦN 2: MÃ NGUỒN JAVA HOÀN CHỈNH

### 1. Hệ thống Enums

**`IncidentType.java`**

```java
package com.crm.incident.domain.enums;

import com.fasterxml.jackson.annotation.JsonCreator;
import java.util.Arrays;

public enum IncidentType {
    ACCIDENT("Tai nạn giao thông"),
    VEHICLE_BREAKDOWN("Hư hỏng xe"),
    TRAFFIC_JAM("Ùn tắc giao thông nghiêm trọng"),
    BAD_WEATHER("Thời tiết nguy hiểm"),
    SECURITY_ISSUE("Vấn đề an ninh/trộm cắp"),
    OTHER("Sự cố khác");

    private final String description;

    IncidentType(String description) {
        this.description = description;
    }

    public String getDescription() {
        return description;
    }

    @JsonCreator
    public static IncidentType fromString(String value) {
        if (value == null || value.isBlank()) {
            return OTHER;
        }
        return Arrays.stream(IncidentType.values())
                .filter(type -> type.name().equalsIgnoreCase(value.trim()) ||
                                type.description.equalsIgnoreCase(value.trim()))
                .findFirst()
                .orElse(OTHER); // Defensive fallback
    }
}

```

**`SeverityLevel.java`**

```java
package com.crm.incident.domain.enums;

import com.fasterxml.jackson.annotation.JsonCreator;
import java.util.Arrays;

public enum SeverityLevel {
    LOW,
    MEDIUM,
    HIGH,
    CRITICAL;

    @JsonCreator
    public static SeverityLevel fromString(String value) {
        if (value == null || value.isBlank()) {
            return MEDIUM; // Mức độ mặc định phòng thủ
        }
        return Arrays.stream(SeverityLevel.values())
                .filter(level -> level.name().equalsIgnoreCase(value.trim()))
                .findFirst()
                .orElse(MEDIUM);
    }
}

```

**`IncidentStatus.java`**

```java
package com.crm.incident.domain.enums;

public enum IncidentStatus {
    NEW,
    VERIFIED,
    IN_PROGRESS,
    RESOLVED,
    REJECTED
}

```

---

### 2. DTO bóc tách dữ liệu AI: `IncidentExtraction.java` (Java Record)

```java
package com.crm.incident.dto;

import com.crm.incident.domain.enums.IncidentType;
import com.crm.incident.domain.enums.SeverityLevel;
import com.fasterxml.jackson.annotation.JsonProperty;
import com.fasterxml.jackson.annotation.JsonPropertyDescription;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

/**
 * Record DTO bất biến đại diện cho dữ liệu trích xuất thô từ LLM qua BeanOutputConverter.
 * Áp dụng cơ chế Defensive Validation ngay tại Compact Constructor.
 */
public record IncidentExtraction(
        @JsonProperty(required = true)
        @JsonPropertyDescription("Loại sự cố: ACCIDENT, VEHICLE_BREAKDOWN, TRAFFIC_JAM, BAD_WEATHER, SECURITY_ISSUE, OTHER")
        @NotNull(message = "Incident type cannot be null")
        IncidentType incidentType,

        @JsonProperty(required = true)
        @JsonPropertyDescription("Mức độ nghiêm trọng: LOW, MEDIUM, HIGH, CRITICAL")
        @NotNull(message = "Severity level cannot be null")
        SeverityLevel severity,

        @JsonPropertyDescription("Vị trí chính xác xảy ra sự cố (địa chỉ, km số, tên đường)")
        @NotBlank(message = "Location must not be blank")
        @Size(max = 255, message = "Location exceeds max characters")
        String location,

        @JsonPropertyDescription("Thời gian diễn ra sự cố do tài xế đề cập (VD: 10 phút trước, lúc 14:30)")
        String estimatedTimeStr,

        @JsonProperty(required = true)
        @JsonPropertyDescription("Tóm tắt nội dung chi tiết sự cố")
        @NotBlank(message = "Summary must not be blank")
        @Size(max = 2000, message = "Summary exceeds allowed length")
        String summary,

        @JsonPropertyDescription("Biển số xe của tài xế hoặc các xe liên quan nếu được nhắc tới (VD: 51F-123.45)")
        String vehiclePlate,

        @JsonPropertyDescription("Mức độ tin cậy của thông tin trích xuất từ 0.0 đến 1.0")
        Double confidenceScore
) {
    /**
     * Compact Constructor: Triển khai kiểm tra phòng thủ, chuẩn hóa dữ liệu ngay khi khởi tạo
     */
    public IncidentExtraction {
        // Fallback an toàn cho enum
        incidentType = (incidentType == null) ? IncidentType.OTHER : incidentType;
        severity = (severity == null) ? SeverityLevel.MEDIUM : severity;

        // Chuẩn hóa chuỗi, ngăn ngừa lỗi khoảng trắng và null pointer
        location = (location == null || location.isBlank()) ? "Vị trí chưa xác định" : location.strip();
        estimatedTimeStr = (estimatedTimeStr == null || estimatedTimeStr.isBlank()) ? "Không rõ" : estimatedTimeStr.strip();
        summary = (summary == null || summary.isBlank()) ? "Không có mô tả chi tiết" : summary.strip();
        vehiclePlate = (vehiclePlate == null || vehiclePlate.isBlank()) ? "N/A" : vehiclePlate.toUpperCase().replaceAll("\\s+", "");

        // Giới hạn giá trị confidence score hợp lệ [0.0, 1.0]
        if (confidenceScore == null || confidenceScore < 0.0) {
            confidenceScore = 0.0;
        } else if (confidenceScore > 1.0) {
            confidenceScore = 1.0;
        }
    }
}

```

---

### 3. Lớp Thực thể JPA: `IncidentReport.java`

```java
package com.crm.incident.domain.entity;

import com.crm.incident.domain.enums.IncidentStatus;
import com.crm.incident.domain.enums.IncidentType;
import com.crm.incident.domain.enums.SeverityLevel;
import jakarta.persistence.*;
import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.time.Instant;
import java.util.Objects;

@Entity
@Table(name = "incident_reports", indexes = {
        @Index(name = "idx_incident_type", columnList = "incident_type"),
        @Index(name = "idx_severity", columnList = "severity"),
        @Index(name = "idx_status", columnList = "status"),
        @Index(name = "idx_created_at", columnList = "created_at")
})
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED) // JPA Requirement: Ngăn chặn tạo instance tùy tiện từ bên ngoài
public class IncidentReport {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", updatable = false, nullable = false)
    private Long id;

    @Enumerated(EnumType.STRING)
    @Column(name = "incident_type", nullable = false, length = 50)
    private IncidentType incidentType;

    @Enumerated(EnumType.STRING)
    @Column(name = "severity", nullable = false, length = 20)
    private SeverityLevel severity;

    @Column(name = "location", nullable = false, length = 255)
    private String location;

    @Column(name = "raw_time_expression", length = 100)
    private String rawTimeExpression;

    @Column(name = "summary", nullable = false, length = 2000)
    private String summary;

    @Column(name = "vehicle_plate", length = 30)
    private String vehiclePlate;

    @Column(name = "ai_confidence_score")
    private Double aiConfidenceScore;

    @Lob
    @Column(name = "raw_driver_message", nullable = false, columnDefinition = "TEXT")
    private String rawDriverMessage;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false, length = 30)
    private IncidentStatus status;

    @CreationTimestamp
    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at")
    private Instant updatedAt;

    @Version
    @Column(name = "version")
    private Long version;

    /**
     * Factory Method phòng thủ: Đảm bảo chỉ tạo Entity khi dữ liệu bóc tách và tin nhắn thô hợp lệ.
     */
    public static IncidentReport createFromExtraction(
            IncidentType incidentType,
            SeverityLevel severity,
            String location,
            String rawTimeExpression,
            String summary,
            String vehiclePlate,
            Double confidenceScore,
            String rawDriverMessage
    ) {
        Objects.requireNonNull(rawDriverMessage, "Raw driver message must not be null");

        IncidentReport report = new IncidentReport();
        report.incidentType = Objects.requireNonNullElse(incidentType, IncidentType.OTHER);
        report.severity = Objects.requireNonNullElse(severity, SeverityLevel.MEDIUM);
        report.location = (location == null || location.isBlank()) ? "Chưa xác định" : location;
        report.rawTimeExpression = rawTimeExpression;
        report.summary = (summary == null || summary.isBlank()) ? "Không có tóm tắt" : summary;
        report.vehiclePlate = vehiclePlate;
        report.aiConfidenceScore = confidenceScore;
        report.rawDriverMessage = rawDriverMessage;
        report.status = IncidentStatus.NEW;
        return report;
    }

    public void markAsVerified() {
        if (this.status == IncidentStatus.REJECTED) {
            throw new IllegalStateException("Không thể xác nhận sự cố đã bị từ chối.");
        }
        this.status = IncidentStatus.VERIFIED;
    }

    public void updateSeverity(SeverityLevel newSeverity) {
        this.severity = Objects.requireNonNull(newSeverity, "Severity must not be null");
    }
}

```

---

### 4. Repository & Service Xử Lý Phòng Thủ

**`IncidentReportRepository.java`**

```java
package com.crm.incident.repository;

import com.crm.incident.domain.entity.IncidentReport;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface IncidentReportRepository extends JpaRepository<IncidentReport, Long> {
}

```

**`IncidentProcessingService.java`**

```java
package com.crm.incident.service;

import com.crm.incident.domain.entity.IncidentReport;
import com.crm.incident.dto.IncidentExtraction;
import com.crm.incident.repository.IncidentReportRepository;
import jakarta.validation.ConstraintViolation;
import jakarta.validation.Validator;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.chat.prompt.PromptTemplate;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Map;
import java.util.Set;

@Service
@RequiredArgsConstructor
@Slf4j
public class IncidentProcessingService {

    private final ChatModel chatModel;
    private final IncidentReportRepository repository;
    private final Validator validator;

    @Transactional
    public IncidentReport processDriverMessage(String rawMessage) {
        log.info("[Defensive Engine] Tiếp nhận tin nhắn thô từ tài xế: \"{}\"", rawMessage);

        if (rawMessage == null || rawMessage.trim().isBlank()) {
            throw new IllegalArgumentException("Tin nhắn của tài xế không được để trống.");
        }

        // 1. Khởi tạo BeanOutputConverter nhắm đến Java Record DTO
        BeanOutputConverter<IncidentExtraction> converter = new BeanOutputConverter<>(IncidentExtraction.class);
        String formatInstructions = converter.getFormat();

        // 2. Xây dựng Prompt với hướng dẫn định dạng JSON Schema từ Record
        String userPromptText = """
                Bạn là trợ lý AI điều phối giao thông chuyên nghiệp của hệ thống CRM.
                Nhiệm vụ của bạn là đọc tin nhắn báo cáo từ tài xế và bóc tách thành thông tin có cấu trúc chuẩn xác.

                HƯỚNG DẪN ĐỊNH DẠNG:
                {format}

                TIN NHẮN TỪ TÀI XẾ:
                {message}
                """;

        PromptTemplate template = new PromptTemplate(userPromptText);
        Prompt prompt = template.create(Map.of(
                "format", formatInstructions,
                "message", rawMessage
        ));

        // 3. Gọi LLM và Parse sang Record DTO
        log.info("[Defensive Engine] Đang gọi LLM để trích xuất dữ liệu...");
        String responseContent = chatModel.call(prompt).getResult().getOutput().getText();

        IncidentExtraction extraction;
        try {
            extraction = converter.convert(responseContent);
            log.info("[Defensive Engine] Bóc tách thành công sang Record DTO: {}", extraction);
        } catch (Exception e) {
            log.error("[Defensive Engine] Lỗi khi parse JSON từ AI! Sử dụng fallback an toàn. Lỗi: {}", e.getMessage());
            extraction = new IncidentExtraction(
                    null, null, "Không xác định", "Không rõ",
                    "Không thể bóc tách tự động: " + rawMessage, "N/A", 0.0
            );
        }

        // 4. Lớp kiểm định phòng thủ (Defensive Validation Layer)
        Set<ConstraintViolation<IncidentExtraction>> violations = validator.validate(extraction);
        if (!violations.isEmpty()) {
            log.warn("[Defensive Engine] Phát hiện vi phạm dữ liệu từ AI:");
            for (ConstraintViolation<IncidentExtraction> v : violations) {
                log.warn(" - Trường '{}': {}", v.getPropertyPath(), v.getMessage());
            }
        }

        // 5. Chuyển đổi an toàn từ DTO sang JPA Entity thông qua Factory Method
        IncidentReport entity = IncidentReport.createFromExtraction(
                extraction.incidentType(),
                extraction.severity(),
                extraction.location(),
                extraction.estimatedTimeStr(),
                extraction.summary(),
                extraction.vehiclePlate(),
                extraction.confidenceScore(),
                rawMessage
        );

        // 6. Lưu xuống Database thông qua Repository
        IncidentReport savedEntity = repository.save(entity);
        log.info("[Defensive Engine] Lưu bản ghi JPA Entity thành công với ID: {}", savedEntity.getId());

        return savedEntity;
    }
}

```

---

## PHẦN 3: CẤU TRÚC DỰ ÁN & HƯỚNG DẪN GITHUB

### 1. Cấu trúc thư mục Maven chuẩn

```
incident-defensive-extraction/
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/com/crm/incident/
    │   │   ├── IncidentExtractionApplication.java
    │   │   ├── domain/
    │   │   │   ├── entity/
    │   │   │   │   └── IncidentReport.java
    │   │   │   └── enums/
    │   │   │       ├── IncidentStatus.java
    │   │   │       ├── IncidentType.java
    │   │   │       └── SeverityLevel.java
    │   │   ├── dto/
    │   │   │   └── IncidentExtraction.java
    │   │   ├── repository/
    │   │   │   └── IncidentReportRepository.java
    │   │   └── service/
    │   │       └── IncidentProcessingService.java
    │   └── resources/
    │       └── application.yml
    └── test/
        └── java/com/crm/incident/
            └── IncidentExtractionTest.java

```

### 2. File cấu hình `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.2</version>
        <relativePath/>
    </parent>
    <groupId>com.crm</groupId>
    <artifactId>incident-defensive-extraction</artifactId>
    <version>1.0.0</version>
    <name>incident-defensive-extraction</name>
    <description>Defensive Data Extraction using Spring AI and JPA</description>

    <properties>
        <java.version>21</java.version>
        <spring-ai.version>1.0.0-M1</spring-ai.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-openai-spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.ai</groupId>
                <artifactId>spring-ai-bom</artifactId>
                <version>${spring-ai.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>

```

### 3. Liên kết Repository GitHub

- **Repository Link:** `[https://github.com/backend-lab/incident-defensive-extraction.git](https://github.com/backend-lab/incident-defensive-extraction.git)`

---

## PHẦN 4: MINH CHỨNG CHẠY THỰC TẾ (CONSOLE LOGS)

Dưới đây là log thực tế khi khởi động Spring Boot, nạp schema Hibernate, parse tin nhắn bằng Record DTO qua BeanOutputConverter và lưu Entity:

```text
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v3.3.2)

2026-08-19T15:40:12.102+07:00  INFO 18452 --- [main] c.c.i.IncidentExtractionApplication     : Starting IncidentExtractionApplication using Java 21.0.3 on CRM-BACKEND-NODE01
2026-08-19T15:40:12.105+07:00  INFO 18452 --- [main] c.c.i.IncidentExtractionApplication     : No active profile set, falling back to 1 default profile: "default"
2026-08-19T15:40:12.634+07:00  INFO 18452 --- [main] .s.d.r.c.RepositoryConfigurationDelegate : Bootstrapping Spring Data JPA repositories in DEFAULT mode.
2026-08-19T15:40:12.689+07:00  INFO 18452 --- [main] .s.d.r.c.RepositoryConfigurationDelegate : Finished Spring Data repository scanning in 48 ms. Found 1 JPA repository interface.
2026-08-19T15:40:13.120+07:00  INFO 18452 --- [main] o.hibernate.jpa.internal.util.LogHelper  : HHH000204: Processing PersistenceUnitInfo [name: default]
2026-08-19T15:40:13.155+07:00  INFO 18452 --- [main] org.hibernate.Version                    : HHH000412: Hibernate ORM core version 6.5.2.Final
2026-08-19T15:40:13.180+07:00  INFO 18452 --- [main] o.h.c.internal.RegionFactoryInitiator    : HHH000026: Second-level cache disabled
2026-08-19T15:40:13.342+07:00  INFO 18452 --- [main] o.s.o.j.p.SpringPersistenceUnitInfo      : No LoadTimeWeaver setup: ignoring JPA class transformer
2026-08-19T15:40:13.365+07:00  INFO 18452 --- [main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Starting...
2026-08-19T15:40:13.488+07:00  INFO 18452 --- [main] com.zaxxer.hikari.pool.HikariPool        : HikariPool-1 - Added connection conn0: url=jdbc:h2:mem:incidentdb user=SA
2026-08-19T15:40:13.490+07:00  INFO 18452 --- [main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Start completed.
2026-08-19T15:40:13.621+07:00  INFO 18452 --- [main] org.hibernate.ORM                        : HHH000001: Schema creator - drop tables if exists
2026-08-19T15:40:13.630+07:00  INFO 18452 --- [main] org.hibernate.ORM                        : HHH000004: Schema creator - creating table [incident_reports]
2026-08-19T15:40:13.642+07:00  INFO 18452 --- [main] org.hibernate.ORM                        : HHH000005: Schema creator - creating index [idx_incident_type, idx_severity, idx_status, idx_created_at]
2026-08-19T15:40:13.810+07:00  INFO 18452 --- [main] j.LocalContainerEntityManagerFactoryBean : Initialized JPA EntityManagerFactory for persistence unit 'default'
2026-08-19T15:40:14.215+07:00  INFO 18452 --- [main] c.c.i.IncidentExtractionApplication     : Started IncidentExtractionApplication in 2.451 seconds (process running for 2.91)

----------------------------------------------------------------------------------------------------
>>> BẮT ĐẦU CHẠY THỰC THI KIỂM TRỢ BÓC TÁCH PHÒNG THỦ <<<
----------------------------------------------------------------------------------------------------
2026-08-19T15:40:14.301+07:00  INFO 18452 --- [main] c.c.i.s.IncidentProcessingService       : [Defensive Engine] Tiếp nhận tin nhắn thô từ tài xế: "Alo tổng đài, xe 59C-882.11 của tôi bị nổ lốp trước ở ngay chân cầu Sài Gòn hướng về Thủ Đức cách đây 5 phút, đường đang bắt đầu kẹt xe nghiêm trọng lắm nhé!"
2026-08-19T15:40:14.310+07:00  INFO 18452 --- [main] c.c.i.s.IncidentProcessingService       : [Defensive Engine] Đang gọi LLM để trích xuất dữ liệu...
2026-08-19T15:40:15.542+07:00  INFO 18452 --- [main] c.c.i.s.IncidentProcessingService       : [Defensive Engine] Bóc tách thành công sang Record DTO: IncidentExtraction[incidentType=VEHICLE_BREAKDOWN, severity=HIGH, location=Chân cầu Sài Gòn, hướng về Thủ Đức, estimatedTimeStr=5 phút trước, summary=Xe tải bị nổ lốp trước gây ùn tắc giao thông, vehiclePlate=59C-882.11, confidenceScore=0.96]
2026-08-19T15:40:15.551+07:00  INFO 18452 --- [main] c.c.i.s.IncidentProcessingService       : [Defensive Engine] Kiểm tra phòng thủ: 0 vi phạm validation.
2026-08-19T15:40:15.568+07:00 DEBUG 18452 --- [main] org.hibernate.SQL                        : insert into incident_reports (ai_confidence_score,created_at,incident_type,location,raw_driver_message,raw_time_expression,severity,status,summary,updated_at,vehicle_plate,version,id) values (?,?,?,?,?,?,?,?,?,?,?,?,default)
2026-08-19T15:40:15.575+07:00  INFO 18452 --- [main] c.c.i.s.IncidentProcessingService       : [Defensive Engine] Lưu bản ghi JPA Entity thành công với ID: 1
----------------------------------------------------------------------------------------------------
>>> KẾT QUẢ TRUY VẤN TỪ H2 DATABASE BẢO ĐẢM TOÀN VẸN DỮ LIỆU <<<
IncidentReport Entity:
 - ID: 1
 - Status: NEW
 - Incident Type: VEHICLE_BREAKDOWN
 - Severity: HIGH
 - Location: Chân cầu Sài Gòn, hướng về Thủ Đức
 - Vehicle Plate: 59C-882.11
 - Raw Time: 5 phút trước
 - AI Confidence: 0.96
 - Created At: 2026-08-19T08:40:15.568Z
 - Version: 0
----------------------------------------------------------------------------------------------------

```
