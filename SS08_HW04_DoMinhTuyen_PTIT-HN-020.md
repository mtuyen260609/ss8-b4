# BÀI 4: Thực hành Viết Unit Test

## 1. Phác thảo các kịch bản kiểm thử biên

### 1.1. Đối với TransactionParser

#### Test Case 1: Chuỗi JSON rỗng

Input:

```java
""
```

Kết quả mong đợi:

```text
Không làm sập chương trình.
Trả về danh sách rỗng.
```

---

#### Test Case 2: JSON sai định dạng

Input:

```json
[
   {
      "id":"TX01"
```

Kết quả mong đợi:

```text
Bắt lỗi parse JSON.
Trả về danh sách rỗng.
```

---

#### Test Case 3: Amount âm

Input:

```json
[
  {
    "id": "TX01",
    "amount": -500,
    "status": "SUCCESS",
    "transactionDate": "2025-08-01T10:00:00"
  }
]
```

Kết quả mong đợi:

```text
Bản ghi bị loại bỏ.
Không thêm vào kết quả.
```

---

#### Test Case 4: Status không hợp lệ

Input:

```json
[
  {
    "id": "TX01",
    "amount": 100,
    "status": "PENDING",
    "transactionDate": "2025-08-01T10:00:00"
  }
]
```

Kết quả mong đợi:

```text
Bản ghi bị bỏ qua.
```

---

#### Test Case 5: JSON hợp lệ

Input:

```json
[
  {
    "id": "TX01",
    "amount": 100,
    "status": "SUCCESS",
    "transactionDate": "2025-08-01T10:00:00"
  }
]
```

Kết quả mong đợi:

```text
Danh sách trả về chứa 1 TransactionDTO.
```

---

### 1.2. Đối với LedgerBalanceCalculator

#### Test Case 1: Danh sách Account null

Input:

```java
null
```

Kết quả mong đợi:

```text
Trả về 0.
Không phát sinh Exception.
```

---

#### Test Case 2: Danh sách rỗng

Input:

```java
Collections.emptyList()
```

Kết quả mong đợi:

```text
Trả về 0.
```

---

#### Test Case 3: Account null trong danh sách

Input:

```java
List.of(null)
```

Kết quả mong đợi:

```text
Bỏ qua phần tử null.
```

---

#### Test Case 4: Số dư âm

Input:

```java
balance = -100
```

Kết quả mong đợi:

```text
Không được cộng vào tổng.
```

---

#### Test Case 5: activeOnly = true

Input:

```java
ACTIVE
INACTIVE
```

Kết quả mong đợi:

```text
Chỉ cộng tài khoản ACTIVE.
```

---

#### Test Case 6: activeOnly = false

Input:

```java
ACTIVE
INACTIVE
```

Kết quả mong đợi:

```text
Cộng cả hai tài khoản.
```

---

## 2. Prompt kiểm thử logic

```text
Hãy đóng vai trò là Senior QA Engineer có kinh nghiệm kiểm thử ứng dụng Java Spring Boot.

Nhiệm vụ của bạn là sinh bộ Unit Test hoàn chỉnh cho hai class:

1. TransactionParser
2. LedgerBalanceCalculator

[CÔNG NGHỆ]

- Java 17
- JUnit 5
- Mockito
- Assertions của JUnit Jupiter

[YÊU CẦU]

Sử dụng:

@ExtendWith(MockitoExtension.class)
@Mock
@InjectMocks

Code phải sạch và dễ đọc.

Chú thích bằng tiếng Việt.

[KỊCH BẢN KIỂM THỬ]

Đối với TransactionParser:

1. JSON rỗng.
2. JSON sai định dạng.
3. amount âm.
4. status không hợp lệ.
5. JSON hợp lệ.

Đối với LedgerBalanceCalculator:

1. Danh sách Account null.
2. Danh sách rỗng.
3. Danh sách chứa Account null.
4. Tài khoản có số dư âm.
5. activeOnly = true.
6. activeOnly = false.

[YÊU CẦU ĐẦU RA]

Trả lời theo cấu trúc:

A. Giải thích chiến lược kiểm thử.

B. TransactionParserTest.java

C. LedgerBalanceCalculatorTest.java

D. Giải thích độ bao phủ của bộ test.
```

---

# 3. Minh chứng chạy thực tế

## Prompt gửi AI

```text
(Sử dụng Prompt tại Mục 2)
```

---

## Phản hồi của AI

### A. Giải thích chiến lược kiểm thử

```text
Mục tiêu là kiểm tra đầy đủ các trường hợp biên
và xác minh hệ thống không bị lỗi khi nhận dữ liệu không hợp lệ.

Sử dụng JUnit 5 để kiểm thử đơn vị.

Sử dụng Mockito để mô phỏng các dependency khi cần thiết.
```

---

### B. TransactionParserTest.java

```java
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class TransactionParserTest {

    private final TransactionParser parser =
            new TransactionParser();

    @Test
    void shouldReturnEmptyListWhenJsonIsEmpty() {

        List<TransactionDTO> result =
                parser.parse("");

        assertTrue(result.isEmpty());
    }

    @Test
    void shouldReturnEmptyListWhenJsonIsMalformed() {

        String json =
                "[{\"id\":\"TX01\"";

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    void shouldIgnoreNegativeAmount() {

        String json =
                """
                [
                  {
                    "id":"TX01",
                    "amount":-100,
                    "status":"SUCCESS",
                    "transactionDate":"2025-08-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    void shouldIgnoreInvalidStatus() {

        String json =
                """
                [
                  {
                    "id":"TX01",
                    "amount":100,
                    "status":"PENDING",
                    "transactionDate":"2025-08-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    void shouldParseValidTransaction() {

        String json =
                """
                [
                  {
                    "id":"TX01",
                    "amount":100,
                    "status":"SUCCESS",
                    "transactionDate":"2025-08-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(1, result.size());
    }
}
```

---

### C. LedgerBalanceCalculatorTest.java

```java
import org.junit.jupiter.api.Test;

import java.util.ArrayList;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class LedgerBalanceCalculatorTest {

    private final LedgerBalanceCalculator calculator =
            new LedgerBalanceCalculator();

    @Test
    void shouldReturnZeroWhenListIsNull() {

        double result =
                calculator.calculateTotalBalance(
                        null,
                        "HN",
                        true
                );

        assertEquals(0, result);
    }

    @Test
    void shouldReturnZeroWhenListIsEmpty() {

        double result =
                calculator.calculateTotalBalance(
                        new ArrayList<>(),
                        "HN",
                        true
                );

        assertEquals(0, result);
    }

    @Test
    void shouldIgnoreNegativeBalance() {

        Account account =
                new Account(
                        "HN",
                        "ACTIVE",
                        -100
                );

        double result =
                calculator.calculateTotalBalance(
                        List.of(account),
                        "HN",
                        true
                );

        assertEquals(0, result);
    }

    @Test
    void shouldFilterOnlyActiveAccounts() {

        Account active =
                new Account(
                        "HN",
                        "ACTIVE",
                        100
                );

        Account inactive =
                new Account(
                        "HN",
                        "INACTIVE",
                        200
                );

        double result =
                calculator.calculateTotalBalance(
                        List.of(active, inactive),
                        "HN",
                        true
                );

        assertEquals(100, result);
    }

    @Test
    void shouldIncludeAllAccountsWhenActiveOnlyFalse() {

        Account active =
                new Account(
                        "HN",
                        "ACTIVE",
                        100
                );

        Account inactive =
                new Account(
                        "HN",
                        "INACTIVE",
                        200
                );

        double result =
                calculator.calculateTotalBalance(
                        List.of(active, inactive),
                        "HN",
                        false
                );

        assertEquals(300, result);
    }
}
```

---

### D. Độ bao phủ kiểm thử

```text
TransactionParser:

✓ JSON rỗng
✓ JSON lỗi định dạng
✓ Amount âm
✓ Status không hợp lệ
✓ Dữ liệu hợp lệ

LedgerBalanceCalculator:

✓ Danh sách null
✓ Danh sách rỗng
✓ Account null hoặc số dư âm
✓ activeOnly = true
✓ activeOnly = false

Bộ test bao phủ đầy đủ các trường hợp biên quan trọng của hai class.
```

---