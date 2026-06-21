1. Phân tích lý do prompt thô dễ bỏ sót lỗi
   Prompt chung chung như "Mã này bị lỗi gì?" thường không hiệu quả với các lỗi logic biên (off-by-one errors hoặc logic sai lệch tinh vi) vì các lý do sau:

Thiếu ngữ cảnh cụ thể: AI có xu hướng kiểm tra cú pháp (syntax) và các lỗi rõ ràng. Khi code chạy được, không báo lỗi compile, AI có thể giả định code đúng nếu không được hướng dẫn tìm kiếm lỗi logic cụ thể.
Thiếu dữ liệu kiểm thử (Test Case): Không có ví dụ đầu vào/đầu ra cụ thể, AI không có cơ sở để so sánh hành vi thực tế với hành vi mong đợi.
Không định hướng vai trò: Nếu không giao vai trò chuyên gia (như Code Auditor), AI sẽ trả lời ở mức độ tổng quát, bỏ qua các chi tiết kỹ thuật sâu như vòng lặp lồng nhau hay độ phức tạp thuật toán.
Logic sai tinh vi: Trong đoạn code trên, lỗi nằm ở việc j bắt đầu từ i thay vì i + 1. Điều này khiến phần tử tự so sánh với chính nó (arr[i] == arr[i] luôn đúng) và trả về ngay lập tức. Đây là lỗi logic, không phải lỗi cú pháp, nên cần prompt phải "bắt" AI tập trung vào luồng thực thi (execution flow).

2. Nội dung Prompt tối ưu mới

Bạn hãy đóng vai trò là một Code Auditor chuyên nghiệp, chuyên về kiểm tra logic và tối ưu hóa hiệu năng cho mã nguồn Java.

Hãy phân tích đoạn mã sau đây tìm hàm `findDuplicate`:

```java
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}
```

AI Response:
```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    /**
     * Tìm phần tử trùng lặp đầu tiên trong mảng sử dụng HashSet.
     * Độ phức tạp thời gian: O(N)
     * Độ phức tạp không gian: O(N)
     *
     * @param arr Mảng số nguyên cần kiểm tra
     * @return Phần tử trùng lặp đầu tiên, hoặc null nếu không có
     */
    public static Integer findDuplicate(int[] arr) {
        // Xử lý trường hợp mảng null hoặc rỗng
        if (arr == null || arr.length < 2) {
            return null;
        }

        Set<Integer> seen = new HashSet<>();

        for (int num : arr) {
            // Nếu số đã tồn tại trong tập hợp, đây là phần tử trùng lặp đầu tiên
            if (seen.contains(num)) {
                return num;
            }
            // Thêm số vào tập hợp để kiểm tra ở các lần lặp tiếp theo
            seen.add(num);
        }

        // Nếu không tìm thấy phần tử trùng lặp
        return null;
    }

    // Test case minh họa
    public static void main(String[] args) {
        int[] testArray1 = {1, 2, 3, 4}; // Không có trùng lặp
        int[] testArray2 = {1, 2, 3, 2, 4}; // Trùng lặp là 2

        System.out.println("Test 1 (Không trùng): " + findDuplicate(testArray1)); // Kết quả: null
        System.out.println("Test 2 (Trùng lặp): " + findDuplicate(testArray2));   // Kết quả: 2
    }
}
```