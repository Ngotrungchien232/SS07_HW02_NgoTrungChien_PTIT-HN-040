# BÀI 2: Tối ưu Prompt Giải Nghĩa Stack Trace và Gỡ Lỗi Java

## 1. Nội dung Prompt sau khi tối ưu

### Prompt tối ưu theo cấu trúc 5 thành phần

```text
Hãy đóng vai trò là một Java Debugger có nhiều năm kinh nghiệm trong việc phân tích Stack Trace và gỡ lỗi ứng dụng Java/Spring Boot.

[Mục tiêu]

Phân tích nguyên nhân gây lỗi trong chương trình Java dưới đây, giải thích Root Cause dựa trên Stack Trace thực tế và đề xuất cách sửa an toàn nhất theo nguyên tắc OOP.

[Ngữ cảnh]

Mã nguồn:

import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates;

    public double processPayment(String currency, double amount) {

        double rate = exchangeRates.get(currency);

        return amount * rate;

    }
}

Stack Trace:

Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)

at Main.main(Main.java:8)

[Ràng buộc]

1. Phân tích Stack Trace theo từng dòng.

2. Chỉ ra chính xác dòng mã gây lỗi.

3. Giải thích Root Cause (nguyên nhân gốc rễ).

4. Không đề xuất cách sửa làm phá vỡ tính bao đóng (Encapsulation).

5. Không chuyển thuộc tính exchangeRates thành public.

6. Không sử dụng giá trị null để né lỗi.

7. Khởi tạo exchangeRates bằng ConcurrentHashMap.

8. Giải thích tại sao ConcurrentHashMap phù hợp hơn trong môi trường nhiều luồng.

[Định dạng đầu ra]

Trình bày theo các phần sau:

1. Phân tích Stack Trace

2. Root Cause

3. Giải pháp sửa lỗi

4. Mã nguồn Java hoàn chỉnh sau khi sửa

5. Giải thích vì sao giải pháp mới an toàn hơn
```

---

# 2. Phân tích cấu trúc 5 thành phần

## 2.1. Vai trò (Role)

```text
Hãy đóng vai trò là một Java Debugger
```

Mục đích:

- Ép AI suy nghĩ như chuyên gia gỡ lỗi.
- Tập trung vào phân tích Stack Trace.
- Hạn chế trả lời lan man.

---

## 2.2. Mục tiêu (Goal)

```text
Phân tích nguyên nhân gây lỗi
Giải thích Root Cause
Đề xuất cách sửa an toàn
```

Mục đích:

- Không chỉ sửa lỗi.
- Phải hiểu nguyên nhân trước khi sửa.

---

## 2.3. Ngữ cảnh (Context)

Cung cấp đầy đủ:

- Mã nguồn.
- Stack Trace thực tế.

Nhờ đó AI không phải suy đoán.

---

## 2.4. Ràng buộc (Constraints)

Yêu cầu rõ:

```text
Khởi tạo bằng ConcurrentHashMap
Không phá vỡ Encapsulation
Không chuyển thuộc tính thành public
```

Giúp AI tạo lời giải đúng định hướng kiến trúc phần mềm.

---

## 2.5. Định dạng đầu ra (Output Format)

Bắt AI trả lời theo trình tự:

```text
Phân tích Stack Trace
Root Cause
Giải pháp
Code hoàn chỉnh
Giải thích
```

Giúp kết quả dễ đọc và dễ chấm điểm.

---

# 3. Mã nguồn Java đã sửa hoàn chỉnh

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();

        exchangeRates.put("USD", 1.0);
        exchangeRates.put("EUR", 0.92);
        exchangeRates.put("JPY", 145.0);
    }

    public double processPayment(String currency, double amount) {

        Double rate = exchangeRates.get(currency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Không tìm thấy tỷ giá cho tiền tệ: " + currency
            );
        }

        return amount * rate;
    }
}
```

---

# 4. Giải thích lỗi do AI sinh ra

## Bước 1: Đọc Stack Trace

```text
java.lang.NullPointerException
```

Đây là lỗi xảy ra khi chương trình cố gắng sử dụng một đối tượng đang có giá trị null.

---

Dòng tiếp theo:

```text
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null
```

Java cho biết:

```java
exchangeRates.get(currency)
```

được gọi khi:

```java
exchangeRates == null
```

---

Vị trí lỗi:

```text
at PaymentProcessor.processPayment(PaymentProcessor.java:7)
```

Chính là dòng:

```java
double rate = exchangeRates.get(currency);
```

---

## Bước 2: Root Cause

Thuộc tính:

```java
private Map<String, Double> exchangeRates;
```

được khai báo nhưng chưa khởi tạo.

Khi đối tượng PaymentProcessor được tạo ra:

```java
PaymentProcessor processor = new PaymentProcessor();
```

thì:

```java
exchangeRates == null
```

Do đó khi gọi:

```java
exchangeRates.get(currency);
```

hệ thống phát sinh:

```text
NullPointerException
```

---

## Bước 3: Giải pháp sửa lỗi

Khởi tạo Map ngay trong constructor:

```java
this.exchangeRates = new ConcurrentHashMap<>();
```

Lợi ích:

- Đảm bảo đối tượng luôn ở trạng thái hợp lệ.
- Không phát sinh NullPointerException.
- Tuân thủ nguyên tắc Encapsulation.

---

## Bước 4: Tại sao không dùng thuộc tính public

Ví dụ không nên làm:

```java
public Map<String, Double> exchangeRates;
```

Vì:

- Bất kỳ lớp nào cũng có thể sửa dữ liệu.
- Khó kiểm soát trạng thái đối tượng.
- Vi phạm tính bao đóng của OOP.

---

## Bước 5: Tại sao dùng ConcurrentHashMap

Ưu điểm:

1. An toàn trong môi trường đa luồng.

2. Nhiều luồng có thể đọc dữ liệu đồng thời.

3. Hiệu năng tốt hơn Hashtable.

4. Giảm nguy cơ lỗi tranh chấp dữ liệu (Race Condition).

Ví dụ:

```java
Thread A đọc tỷ giá USD
Thread B cập nhật tỷ giá EUR
```

ConcurrentHashMap vẫn hoạt động an toàn.

---

# 5. Kết luận

Nguyên nhân lỗi:

```text
exchangeRates chưa được khởi tạo nên có giá trị null.
```

Giải pháp tối ưu:

```java
private final Map<String, Double> exchangeRates =
        new ConcurrentHashMap<>();
```

hoặc khởi tạo trong constructor.

Giải pháp này:

- Loại bỏ NullPointerException.
- Giữ nguyên Encapsulation.
- Hỗ trợ môi trường đa luồng.
- Tuân thủ thực hành tốt trong Java.
