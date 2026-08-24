# BÀI 2: DÒ LỖI & TỐI ƯU CODE TÍCH HỢP SDK TRACING

## 1. Phân tích lỗi trong code cũ

### 1.1. Hardcode API Key

Code cũ đặt trực tiếp `publicKey` và `secretKey` trong mã nguồn:

```java
"pk-lf-1234567890abcdef",
"sk-lf-0987654321fedcba"
```

Đây là lỗi bảo mật nghiêm trọng vì:

* API Key có thể bị lộ khi push code lên GitHub.
* Người khác có thể sử dụng Secret Key để truy cập Langfuse.
* Không nên lưu thông tin xác thực trực tiếp trong source code.
* Khi thay đổi key phải sửa và build lại ứng dụng.

**Giải pháp:** Đưa cấu hình ra `application.yml` và sử dụng `@ConfigurationProperties`. Secret thực tế nên được cung cấp thông qua Environment Variable hoặc Secret Manager.

---

### 1.2. Rò rỉ thông tin PII

Code cũ gửi trực tiếp các thông tin:

```java
"User " + user
"toAccount " + toAccount
"amount " + amount
```

Những dữ liệu này có thể chứa thông tin nhạy cảm của khách hàng, đặc biệt là số tài khoản.

Nếu telemetry được gửi lên Langfuse dưới dạng plain-text thì người có quyền truy cập hệ thống tracing có thể xem được dữ liệu giao dịch.

**Giải pháp:** Masking dữ liệu trước khi gửi lên Langfuse.

Ví dụ:

```text
Người dùng: Nguyễn Văn A
Số tài khoản: 123456789

Sau khi masking:

Người dùng: N********* A
Số tài khoản: ******789
```

---

### 1.3. Thiếu `userId` và `sessionId`

Code cũ chỉ tạo Trace:

```java
.name("bank-transfer")
```

nhưng không thiết lập định danh người dùng và phiên giao dịch.

Điều này gây khó khăn khi:

* Tìm lịch sử giao dịch của một khách hàng.
* Gom nhóm các request thuộc cùng một phiên.
* Điều tra lỗi.
* Theo dõi toàn bộ hành trình của một giao dịch.

**Giải pháp:** Mỗi Trace cần có:

* `userId`: định danh khách hàng.
* `sessionId`: định danh phiên giao dịch.

---

### 1.4. Sử dụng `System.out.println`

Code sử dụng:

```java
System.out.println("Processing transfer...");
```

Cách này không phù hợp với hệ thống Production.

Nên sử dụng Logger của Spring Boot để:

* Quản lý log tập trung.
* Phân loại log level.
* Dễ dàng tích hợp với hệ thống monitoring.
* Tránh vô tình log dữ liệu nhạy cảm.

---

### 1.5. Sử dụng Field Injection

Code cũ sử dụng:

```java
@Autowired
private LangfuseClient langfuseClient;
```

Nên chuyển sang **Constructor Injection**.

Ưu điểm:

* Dependency rõ ràng.
* Dễ Unit Test.
* Đảm bảo dependency không bị `null`.
* Phù hợp với cách viết Spring hiện đại.

---

# 2. Code sau khi refactor

## 2.1. LangfuseProperties.java

```java
package com.rikkeipay.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "langfuse")
public class LangfuseProperties {

    private String publicKey;
    private String secretKey;
    private String host;

    public String getPublicKey() {
        return publicKey;
    }

    public void setPublicKey(String publicKey) {
        this.publicKey = publicKey;
    }

    public String getSecretKey() {
        return secretKey;
    }

    public void setSecretKey(String secretKey) {
        this.secretKey = secretKey;
    }

    public String getHost() {
        return host;
    }

    public void setHost(String host) {
        this.host = host;
    }
}
```

---

## 2.2. LangfuseConfig.java

```java
package com.rikkeipay.config;

import io.langfuse.client.LangfuseClient;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableConfigurationProperties(LangfuseProperties.class)
public class LangfuseConfig {

    @Bean
    public LangfuseClient langfuseClient(LangfuseProperties properties) {

        return new LangfuseClient(
                properties.getPublicKey(),
                properties.getSecretKey(),
                properties.getHost()
        );
    }
}
```

Điểm cải tiến:

* Không còn hardcode API Key.
* Configuration được quản lý tập trung.
* Có thể thay đổi key mà không cần sửa Java code.

---

# 3. PII Masking

Tạo class hỗ trợ masking:

```java
package com.rikkeipay.service;

public final class PiiMaskingUtil {

    private PiiMaskingUtil() {
    }

    public static String maskAccount(String account) {
        if (account == null || account.length() <= 3) {
            return "***";
        }

        return "*".repeat(account.length() - 3)
                + account.substring(account.length() - 3);
    }

    public static String maskUser(String user) {
        if (user == null || user.isBlank()) {
            return "***";
        }

        String[] parts = user.trim().split("\\s+");

        if (parts.length == 1) {
            return parts[0].charAt(0) + "***";
        }

        StringBuilder result = new StringBuilder();

        for (int i = 0; i < parts.length - 1; i++) {
            result.append(parts[i].charAt(0))
                    .append("*** ");
        }

        result.append(parts[parts.length - 1]);

        return result.toString();
    }
}
```

Ví dụ:

```text
Nguyễn Văn An
→ N*** V*** An

123456789
→ ******789
```

---

# 4. TransferService.java sau khi refactor

```java
package com.rikkeipay.service;

import io.langfuse.client.LangfuseClient;
import io.langfuse.client.model.Trace;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.util.UUID;

@Service
public class TransferService {

    private static final Logger log =
            LoggerFactory.getLogger(TransferService.class);

    private final LangfuseClient langfuseClient;

    public TransferService(LangfuseClient langfuseClient) {
        this.langfuseClient = langfuseClient;
    }

    public void processTransfer(
            String userId,
            String userName,
            String fromAccount,
            String toAccount,
            double amount,
            String sessionId
    ) {

        if (sessionId == null || sessionId.isBlank()) {
            sessionId = UUID.randomUUID().toString();
        }

        String maskedUser = PiiMaskingUtil.maskUser(userName);
        String maskedFromAccount =
                PiiMaskingUtil.maskAccount(fromAccount);
        String maskedToAccount =
                PiiMaskingUtil.maskAccount(toAccount);

        Trace trace = langfuseClient.trace(
                new Trace()
                        .name("bank-transfer")
                        .userId(userId)
                        .sessionId(sessionId)
                        .input(
                                "Chuyển tiền từ tài khoản "
                                        + maskedFromAccount
                                        + " sang "
                                        + maskedToAccount
                                        + ", số tiền: "
                                        + amount
                        )
        );

        try {

            log.info(
                    "Processing bank transfer, userId={}, sessionId={}",
                    userId,
                    sessionId
            );

            // Business logic xử lý giao dịch
            boolean success = true;

            if (success) {

                trace.output(
                        "Chuyển khoản thành công. "
                                + "User: "
                                + maskedUser
                                + ", từ tài khoản "
                                + maskedFromAccount
                                + " sang "
                                + maskedToAccount
                                + ", số tiền: "
                                + amount
                );

                log.info(
                        "Transfer completed, userId={}, sessionId={}",
                        userId,
                        sessionId
                );

            } else {

                trace.output("Chuyển khoản thất bại");

                log.warn(
                        "Transfer failed, userId={}, sessionId={}",
                        userId,
                        sessionId
                );
            }

        } catch (Exception e) {

            trace.output("Lỗi khi xử lý giao dịch");

            log.error(
                    "Transfer error, userId={}, sessionId={}",
                    userId,
                    sessionId,
                    e
            );

            throw e;
        }
    }
}
```

---

# 5. application.yml

Không ghi Secret Key thật trực tiếp vào file cấu hình.

Sử dụng Environment Variable:

```yaml
langfuse:
  public-key: ${LANGFUSE_PUBLIC_KEY}
  secret-key: ${LANGFUSE_SECRET_KEY}
  host: ${LANGFUSE_HOST:https://cloud.langfuse.com}
```

Trong đó:

```text
LANGFUSE_PUBLIC_KEY
LANGFUSE_SECRET_KEY
LANGFUSE_HOST
```

được cấu hình trong Environment Variables của máy hoặc server.

Ví dụ:

```text
LANGFUSE_PUBLIC_KEY=pk-lf-xxxxxxxx
LANGFUSE_SECRET_KEY=sk-lf-xxxxxxxx
LANGFUSE_HOST=https://cloud.langfuse.com
```

Không nên commit các giá trị Secret thật lên GitHub.

---

# 6. Kết quả sau khi refactor

| Vấn đề               | Code cũ              | Code mới                                       |
| -------------------- | -------------------- | ---------------------------------------------- |
| API Key              | Hardcode             | Environment Variable                           |
| Configuration        | Trong Java           | `application.yml` + `@ConfigurationProperties` |
| PII                  | Gửi plain-text       | Masking trước khi trace                        |
| User ID              | Không có             | Có `userId`                                    |
| Session ID           | Không có             | Có `sessionId`                                 |
| Dependency Injection | Field Injection      | Constructor Injection                          |
| Logging              | `System.out.println` | SLF4J Logger                                   |
| Khả năng truy vết    | Thấp                 | Cao                                            |
| An toàn Production   | Thấp                 | Tốt hơn                                        |

# 7. Kết luận

Code cũ có ba vấn đề nghiêm trọng nhất:

1. **Hardcode API Key** làm lộ thông tin xác thực.
2. **Gửi PII và thông tin giao dịch dưới dạng plain-text** lên hệ thống tracing.
3. **Thiếu `userId` và `sessionId`**, khiến việc truy vết giao dịch gặp khó khăn.

Sau khi refactor, hệ thống sử dụng `@ConfigurationProperties` để quản lý cấu hình Langfuse, Environment Variables để bảo vệ API Key, PII Masking để hạn chế rò rỉ dữ liệu và `userId`/`sessionId` để hỗ trợ truy vết tập trung.

Giải pháp mới an toàn và phù hợp hơn với môi trường Production của RikkeiPay.
