## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

### 1. Phân tích lý do thất bại của prompt thô:

* **Thiếu định hướng ngữ cảnh và tiêu chí kiểm duyệt:** Câu hỏi *"Code này có chạy được không?"* quá mơ hồ, khiến AI
  hiểu sai rằng lập trình viên chỉ đang muốn kiểm tra tính đúng đắn về mặt cú pháp (Syntax Check).
* **AI mặc định kịch bản lý tưởng (Happy Path):** Bản chất của LLM là tối ưu câu trả lời dựa trên xác suất phổ biến. Nếu
  không ép buộc kiểm tra lỗi biên, AI sẽ tự giả định danh sách `numbers` luôn có phần tử hợp lệ, từ đó bỏ qua hai lỗi
  nghiêm trọng hệ thống:
    1. `NullPointerException` khi `numbers == null` do cố gắng duyệt vòng lặp hoặc gọi `.size()`.
    2. Kết quả trả về là `NaN` hoặc ném ra lỗi toán học do phép chia cho số 0 (`numbers.size() == 0`).

---

### 2. Ý tưởng/Yêu cầu thiết kế prompt mới:

Thiết kế một prompt áp dụng bộ khung 5 thành phần cốt lõi. Chỉ định rõ vai trò chuyên môn khắt khe (QA/Tester), đặt mục
tiêu bóc tách lỗi và yêu cầu tạo cả mã nguồn sửa đổi lẫn bộ kịch bản kiểm thử (JUnit Test cases) để chứng minh tính toàn
vẹn của mã nguồn sau khi sửa.

* **Nội dung Prompt tối ưu mới:**

> "Hãy đóng vai trò là một Chuyên gia Kiểm thử phần mềm (QA/Tester) sắc bén với tư duy Zero Trust. Tôi có một hàm Java
> tính giá trị trung bình dưới đây nhưng nó đang chứa các lỗi logic biên nghiêm trọng có thể làm sập hệ thống (như danh
> sách rỗng hoặc bị null).
> Nhiệm vụ của bạn là: (1) Phân tích cụ thể các lỗi biên có thể xảy ra từ đoạn code gốc, (2) Viết lại một hàm
`calculateAverage` hoàn chỉnh bằng Java đã được xử lý chặn lỗi an toàn, ném ra ngoại lệ `IllegalArgumentException` kèm
> thông báo rõ ràng, (3) Sinh bộ kịch bản kiểm thử JUnit 5 test case để bao phủ hoàn toàn (100% Test Coverage) từ trường
> hợp dữ liệu đúng đến các trường hợp biên nguy hiểm trên. Trình bày rõ ràng dưới dạng khối mã nguồn."

---

### 3. Minh chứng lịch sử trò chuyện (Text Block):

```text
[BẠN]:
(Đã gửi nội dung câu Prompt tối ưu kèm mã nguồn lỗi ở trên)

[AI]:
Chào bạn, với tư duy của một QA/Tester chuyên nghiệp, tôi xin phân tích các lỗi biên nghiêm trọng trong đoạn code gốc của bạn và đưa ra giải pháp khắc phục triệt để như sau:

Phần 1: Phân tích lỗi logic biên (Edge Cases) của mã nguồn gốc
1. Lỗi NullPointerException (NPE): Nếu đối tượng danh sách truyền vào bị `null`, việc gọi `for (int num : numbers)` hoặc `numbers.size()` sẽ lập tức làm sập chương trình ngay tại runtime do bộ ảo hóa Java không thể tham chiếu dữ liệu.
2. Lỗi giá trị không xác định (NaN): Nếu danh sách truyền vào không bị null nhưng lại rỗng (`numbers.isEmpty()`), giá trị `numbers.size()` sẽ bằng 0. Phép tính toán `(double) sum / 0` trong Java với số thực sẽ không ném ra ArithmeticException như số nguyên mà sẽ trả về giá trị `Double.NaN` (Not a Number). Điều này làm sai lệch hoàn toàn logic tính toán của các hàm sử dụng kết quả phía sau.

Phần 2: Mã nguồn Java đã khắc phục lỗi an toàn

public class AverageCalculator {
    public static double calculateAverage(java.util.List<Integer> numbers) {
        // KIỂM CHỨNG (Verify): Chặn hoàn toàn trường hợp null hoặc rỗng trước khi xử lý
        if (numbers == null || numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách số nguyên đầu vào không được null hoặc rỗng.");
        }

        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        
        // Đảm bảo an toàn tuyệt đối cho phép chia
        return (double) sum / numbers.size();
    }
}

Phần 3: Bộ kịch bản kiểm thử JUnit 5 (Test Cases) để xác minh dữ liệu

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;
import java.util.Arrays;
import java.util.ArrayList;
import java.util.List;

public class AverageCalculatorTest {

    @Test
    public void testCalculateAverage_Success() {
        // Trường hợp dữ liệu chuẩn (Happy Path)
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(3.0, result, 0.001, "Giá trị trung bình của mảng từ 1-5 phải bằng 3.0");
    }

    @Test
    public void testCalculateAverage_NullInput_ThrowsException() {
        // Kiểm chứng trường hợp biên dữ liệu bị Null
        List<Integer> numbers = null;
        assertThrows(IllegalArgumentException.class, () -> {
            AverageCalculator.calculateAverage(numbers);
        }, "Phải ném ra IllegalArgumentException khi đầu vào là null");
    }

    @Test
    public void testCalculateAverage_EmptyList_ThrowsException() {
        // Kiểm chứng trường hợp biên danh sách trống rỗng
        List<Integer> numbers = new ArrayList<>();
        assertThrows(IllegalArgumentException.class, () -> {
            AverageCalculator.calculateAverage(numbers);
        }, "Phải ném ra IllegalArgumentException khi danh sách trống");
    }
}