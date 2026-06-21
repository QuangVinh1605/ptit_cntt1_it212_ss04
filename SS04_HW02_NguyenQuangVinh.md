Prompt đã tối ưu:  
Bạn hãy đóng vai một chuyên gia gỡ lỗi Java (Java Debugger) cao cấp.

NGỮ CẢNH:
Tôi đang chạy thử nghiệm lớp `UserManager` để quản lý danh sách người dùng và gặp lỗi sập chương trình.

DỮ LIỆU ĐẦU VÀO:
1. Mã nguồn gây lỗi:
```java
import java.util.List;

public class UserManager {
    private List<String> users; // Lỗi: Danh sách chưa được khởi tạo (null)

    public void addUser(String user) {
        users.add(user); // Dòng gây lỗi NullPointerException
    }
}
```

AI response: 

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {
    // Sửa lỗi: Khởi tạo danh sách ngay khi khai báo để tránh null
    private List<String> users = new ArrayList<>();

    public void addUser(String user) {
        // Bây giờ users đã là một đối tượng ArrayList hợp lệ, không còn lỗi NullPointerException
        users.add(user);
    }

    // (Tùy chọn) Phương thức getter để truy cập danh sách nếu cần, đảm bảo tính bao đóng
    public List<String> getUsers() {
        return new ArrayList<>(users); // Trả về bản sao để bảo vệ dữ liệu bên trong
    }
}
```