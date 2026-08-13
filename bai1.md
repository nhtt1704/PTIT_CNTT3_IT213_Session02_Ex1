# Bài 1: Phân tích & Lựa chọn — Cấu hình đa môi trường (Profiles)

## 1. Đáp án tối ưu

**Đáp án: Phương án B**

Phương án B là phương án tối ưu nhất vì tận dụng đúng cơ chế **Spring Profiles** của Spring Boot để tách riêng cấu hình cho từng môi trường.

Cấu trúc cấu hình:

```text
application.properties
        │
        ├── application-local.properties
        │       └── Qwen + Ollama
        │
        └── application-cloud.properties
                └── Gemini + OpenRouter
```

Khi chạy môi trường Development/Testing:

```properties
spring.profiles.active=local
```

Spring Boot sẽ nạp:

```text
application.properties
+
application-local.properties
```

Khi chạy môi trường Staging/Production:

```properties
spring.profiles.active=cloud
```

Spring Boot sẽ nạp:

```text
application.properties
+
application-cloud.properties
```

Nhờ đó, việc chuyển đổi giữa hai mô hình AI chỉ cần thay đổi cấu hình profile mà **không cần sửa bất kỳ dòng mã nguồn Java nào**.

---

## 2. Phân tích chi tiết phương án B

### `application-local.properties`

```properties
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
```

File này chứa các cấu hình dành riêng cho môi trường local.

Ứng dụng sẽ kết nối tới Ollama đang chạy trên máy phát triển:

* Base URL: `http://localhost:11434`
* Model: `qwen2.5-coder:7b`

---

### `application-cloud.properties`

```properties
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

File này chứa cấu hình dành cho môi trường Staging/Production.

Ứng dụng sử dụng API tương thích OpenAI của OpenRouter để gọi model Gemini.

API key được lấy từ biến môi trường:

```properties
${OPENROUTER_API_KEY}
```

Điều này tốt hơn việc ghi trực tiếp API key vào source code hoặc file cấu hình được commit lên Git.

---

### `application.properties`

```properties
spring.profiles.active=local
```

File này xác định profile mặc định được kích hoạt.

Nếu muốn chạy môi trường Cloud thì có thể thay đổi thành:

```properties
spring.profiles.active=cloud
```

Do đó, Java code không cần thay đổi.

---

## 3. Tại sao phương án B phù hợp với Spring Profiles?

Spring Profiles cho phép ứng dụng Spring Boot sử dụng những bộ cấu hình khác nhau tùy thuộc vào môi trường chạy.

Trong trường hợp này có hai môi trường chính:

| Profile | Môi trường          | AI Model         | Provider   |
| ------- | ------------------- | ---------------- | ---------- |
| `local` | Development/Testing | Qwen 2.5 Coder   | Ollama     |
| `cloud` | Staging/Production  | Gemini 2.5 Flash | OpenRouter |

Khi profile `local` được kích hoạt, Spring Boot sẽ ưu tiên nạp cấu hình trong:

```text
application-local.properties
```

Khi profile `cloud` được kích hoạt, Spring Boot sẽ nạp:

```text
application-cloud.properties
```

Điều này giúp mỗi môi trường chỉ chứa những cấu hình cần thiết.

---

## 4. Phân tích phương án A

### Cấu hình

```properties
spring.profiles.active=local

spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b

spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

### Nhược điểm

Phương án A đưa **cả cấu hình Ollama và OpenRouter vào cùng một file**.

Mặc dù:

```properties
spring.profiles.active=local
```

được thiết lập, điều này **không có nghĩa các property OpenAI sẽ tự động bị vô hiệu hóa**.

Nếu các auto-configuration tương ứng của Spring AI được kích hoạt, ứng dụng có thể đồng thời tạo nhiều implementation của `ChatModel`, ví dụ:

```text
Ollama ChatModel
OpenAI ChatModel
```

Khi Java code sử dụng:

```java
ChatModel chatModel;
```

Spring có thể không biết phải chọn bean nào nếu có nhiều bean cùng kiểu.

Điều này có thể dẫn tới lỗi như:

```text
NoUniqueBeanDefinitionException
```

hoặc yêu cầu phải cấu hình thêm `@Primary`, `@Qualifier` hoặc các cơ chế lựa chọn bean khác.

### Vấn đề về bảo trì

A cũng làm giảm tính đóng gói cấu hình.

Ví dụ môi trường local không cần:

```properties
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
```

nhưng cấu hình này vẫn xuất hiện trong file local.

Ngược lại, production vẫn chứa cấu hình Ollama:

```properties
spring.ai.ollama.base-url=http://localhost:11434
```

Điều này làm cấu hình trở nên khó quản lý khi hệ thống mở rộng thêm nhiều môi trường.

### Kết luận về A

**Phương án A có thể hoạt động trong một số trường hợp, nhưng không phải lựa chọn tốt về mặt thiết kế Profiles.**

Nó không tách biệt rõ ràng cấu hình giữa các môi trường và có nguy cơ tạo ra xung đột khi nhiều `ChatModel` cùng được auto-configure.

---

## 5. Phân tích phương án C

### Cấu hình

```properties
spring.ai.active-model-type=ollama
spring.ai.ollama.url=http://localhost:11434
spring.ai.openai.url=https://openrouter.ai/api/v1
```

### Lỗi thứ nhất: Không sử dụng Spring Profiles

Phương án C không có:

```properties
spring.profiles.active=...
```

và cũng không có:

```text
application-local.properties
application-cloud.properties
```

Do đó nó không giải quyết được bài toán cấu hình đa môi trường theo đúng cơ chế Spring Profiles.

---

### Lỗi thứ hai: Tự tạo property không có nghĩa Spring Boot sẽ hiểu

Property:

```properties
spring.ai.active-model-type=ollama
```

không tự động khiến Spring AI hiểu rằng phải sử dụng Ollama.

Nếu đây là property tự định nghĩa thì phải có Java code đọc property này và thực hiện logic tương ứng.

Ví dụ:

```java
@Value("${spring.ai.active-model-type}")
private String modelType;
```

Sau đó Java phải tự quyết định sử dụng Ollama hay OpenAI.

Điều này đi ngược yêu cầu của đề bài là:

> Có thể chuyển đổi môi trường thông qua properties mà không cần sửa đổi mã nguồn Java.

---

### Lỗi thứ ba: Sai tên property của Spring AI

Các key:

```properties
spring.ai.ollama.url
spring.ai.openai.url
```

không phải cách cấu hình chuẩn tương ứng với các property được sử dụng trong đề bài.

Ví dụ cấu hình Ollama đúng theo đề bài là:

```properties
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
```

Cấu hình OpenAI-compatible endpoint:

```properties
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

Vì vậy, việc tự đặt:

```properties
spring.ai.ollama.url=...
```

hoặc:

```properties
spring.ai.openai.url=...
```

không đảm bảo Spring AI sẽ sử dụng chúng để auto-configure `ChatModel`.

### Kết luận về C

Phương án C **không phù hợp** vì:

1. Không sử dụng Spring Profiles.
2. Sử dụng các property tự định nghĩa không có cơ chế xử lý tương ứng.
3. Có các key không đúng với cấu hình chuẩn của Spring AI.
4. Có thể phải sửa Java code để xử lý `active-model-type`.
5. Không đảm bảo chuyển đổi môi trường chỉ bằng configuration.

---

## 6. So sánh ba phương án

| Tiêu chí                     | Phương án A       | **Phương án B**   | Phương án C   |
| ---------------------------- | ----------------- | ----------------- | ------------- |
| Sử dụng Spring Profiles      | Có nhưng chưa tốt | **Có, đúng cách** | Không         |
| Tách local/cloud             | Không             | **Có**            | Không         |
| Không cần sửa Java           | Có                | **Có**            | Không thực sự |
| Cấu hình Spring AI           | Đúng              | **Đúng**          | Có key sai    |
| Tránh cấu hình dư thừa       | Không             | **Có**            | Không         |
| Nguy cơ conflict `ChatModel` | **Có**            | **Thấp hơn**      | Có thể có     |
| Tính đóng gói                | Trung bình        | **Tốt**           | Kém           |
| Tính dễ bảo trì              | Trung bình        | **Tốt nhất**      | Kém           |
| Khả năng mở rộng             | Trung bình        | **Tốt**           | Kém           |

---

## 7. Kết luận

**Phương án B là phương án tối ưu nhất.**

Lý do chính là phương án B tận dụng đúng cơ chế **Spring Profiles**, giúp tách biệt cấu hình theo từng môi trường:

```text
Development / Testing
        ↓
application-local.properties
        ↓
Qwen + Ollama
```

và:

```text
Staging / Production
        ↓
application-cloud.properties
        ↓
Gemini + OpenRouter
```

Việc chuyển đổi môi trường chỉ cần thay đổi:

```properties
spring.profiles.active=local
```

thành:

```properties
spring.profiles.active=cloud
```

mà không cần sửa Java code.

Về mặt **tính đóng gói**, mỗi profile chỉ chứa cấu hình liên quan đến môi trường đó.

Về mặt **bảo trì**, khi cần thay đổi model hoặc endpoint, lập trình viên chỉ cần chỉnh file cấu hình tương ứng.

Về mặt **mở rộng**, nếu sau này có thêm môi trường như `staging`, `uat`, hoặc `production`, chỉ cần tạo thêm các file:

```text
application-staging.properties
application-uat.properties
application-prod.properties
```

mà không cần thay đổi logic Java.

### Đáp án cuối cùng: **B**
