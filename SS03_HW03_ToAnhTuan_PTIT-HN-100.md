# SESSION 3 - BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

## 1. Phân tích lý do thất bại của prompt thô

Prompt ban đầu:

```text
Code này có chạy được không?
```

là một prompt quá chung chung và không cung cấp đủ thông tin để AI thực hiện việc kiểm tra chuyên sâu.

Mục đích của câu hỏi này chỉ tập trung vào việc kiểm tra:

- Code có đúng cú pháp Java hay không.
- Có lỗi biên dịch hay không.

Do không có yêu cầu cụ thể về kiểm thử logic hoặc trường hợp biên, AI có thể chỉ kiểm tra bề mặt và đưa ra kết luận rằng đoạn code có thể chạy.

Tuy nhiên, trong thực tế đoạn code tồn tại các lỗi logic:

### Trường hợp 1: Danh sách numbers bằng null

Khi gọi:

```java
calculateAverage(null)
```

vòng lặp:

```java
for (int num : numbers)
```

sẽ truy cập vào một danh sách không tồn tại.

Kết quả:

```text
NullPointerException
```

---

### Trường hợp 2: Danh sách numbers rỗng

Khi danh sách không có phần tử:

```java
numbers.size()
```

sẽ trả về:

```text
0
```

Phép tính:

```java
sum / numbers.size()
```

trở thành:

```text
0 / 0
```

gây lỗi chia cho 0.

---

Nguyên nhân prompt thất bại:

- Không xác định vai trò người kiểm tra.
- Không yêu cầu tìm lỗi logic.
- Không yêu cầu kiểm thử trường hợp biên.
- Không yêu cầu phân tích hành vi khi dữ liệu đầu vào bất thường.

Vì vậy AI chỉ trả lời dựa trên khả năng chạy cú pháp thay vì kiểm thử chất lượng phần mềm.

---

# 2. Nội dung Prompt tối ưu mới

```text
Bạn hãy đóng vai trò là một Chuyên gia Kiểm thử phần mềm Java (QA/Tester) có kinh nghiệm.

Nhiệm vụ của bạn là phân tích hàm Java tính giá trị trung bình của danh sách số nguyên được cung cấp.

Bối cảnh:
Đây là một chức năng trong hệ thống thực tế và cần đảm bảo không bị lỗi khi nhận dữ liệu đầu vào không hợp lệ.

Yêu cầu:
1. Kiểm tra code theo cả hai khía cạnh:
- Lỗi cú pháp.
- Lỗi logic và lỗi khi chạy.

2. Hãy tìm tất cả trường hợp biên có thể làm chương trình bị lỗi:
- Danh sách null.
- Danh sách rỗng.
- Dữ liệu bất thường.

3. Sau khi phân tích, hãy viết lại mã nguồn Java đã sửa lỗi hoàn chỉnh.

4. Viết thêm JUnit test case để kiểm thử:
- Danh sách có dữ liệu hợp lệ.
- Danh sách rỗng.
- Danh sách null.

5. Trình bày kết quả rõ ràng:
- Phần phân tích lỗi.
- Code Java sau khi sửa.
- Code JUnit Test.

Không được chỉ kiểm tra code có chạy hay không, hãy đánh giá theo góc nhìn kiểm thử phần mềm thực tế.
```

---

# 3. Code Java đã sửa lỗi do AI sinh ra

```java
import java.util.List;

public class AverageCalculator {


    /**
     * Tính giá trị trung bình của danh sách số nguyên
     *
     * @param numbers danh sách số cần tính trung bình
     * @return giá trị trung bình
     */
    public static double calculateAverage(List<Integer> numbers) {


        if (numbers == null) {
            throw new IllegalArgumentException(
                    "Danh sach khong duoc null"
            );
        }


        if (numbers.isEmpty()) {
            throw new IllegalArgumentException(
                    "Danh sach khong duoc rong"
            );
        }


        int sum = 0;


        for (int num : numbers) {

            sum += num;

        }


        return (double) sum / numbers.size();
    }
}
```

---

# 4. Mã nguồn JUnit Test Case kiểm thử trường hợp biên

```java
import static org.junit.jupiter.api.Assertions.*;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import org.junit.jupiter.api.Test;


public class AverageCalculatorTest {


    @Test
    void testCalculateAverageWithValidData() {


        List<Integer> numbers =
                Arrays.asList(10, 20, 30);


        double result =
                AverageCalculator.calculateAverage(numbers);


        assertEquals(20.0, result);
    }



    @Test
    void testCalculateAverageWithEmptyList() {


        List<Integer> numbers =
                Collections.emptyList();


        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(numbers)
        );
    }



    @Test
    void testCalculateAverageWithNullList() {


        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(null)
        );
    }

}
```

---

# Kết luận

Prompt tối ưu giúp AI hoạt động giống một chuyên gia QA thay vì chỉ là công cụ sinh code.

Việc thêm các thành phần:

- Role: QA/Tester chuyên nghiệp.
- Goal: Kiểm tra lỗi và sửa code.
- Context: Chức năng thực tế trong hệ thống.
- Constraint: Kiểm tra trường hợp biên.
- Format: Xuất code Java và JUnit test.

giúp tăng độ chính xác và đảm bảo AI đưa ra kết quả có tính kiểm chứng cao hơn.