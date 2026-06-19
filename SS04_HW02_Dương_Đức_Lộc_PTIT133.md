### Nội dung Prompt sau khi tối ưu

Bạn là một Java Debugger có kinh nghiệm chuyên sâu về phân tích Stack Trace và xử lý lỗi Runtime trong Java.

**Mục tiêu:**
Phân tích nguyên nhân gây ra lỗi NullPointerException trong chương trình dưới đây, xác định Root Cause và đề xuất cách sửa chữa an toàn nhất theo nguyên tắc OOP.

**Ngữ cảnh:**

Mã nguồn:

```java
import java.util.List;

public class UserManager {

    private List<String> users; // Lỗi: Danh sách chưa được khởi tạo (null)

    public void addUser(String user) {
        users.add(user); // Dòng gây lỗi NullPointerException
    }
}
```

Stack Trace:

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)
```

**Ràng buộc:**

1. Giải thích rõ Root Cause của lỗi dựa trên Stack Trace.
2. Chỉ ra chính xác dòng mã gây lỗi.
3. Đề xuất cách sửa chữa an toàn nhất bằng cách khởi tạo danh sách bằng ArrayList.
4. Không làm mất tính bao đóng (Encapsulation) của lớp.
5. Không thay đổi mục đích nghiệp vụ của lớp UserManager.

**Định dạng đầu ra:**

1. Phân tích Stack Trace.
2. Giải thích Root Cause.
3. Đề xuất hướng sửa.
4. Cung cấp mã nguồn Java hoàn chỉnh sau khi sửa trong khối code markdown.

### Đoạn mã nguồn Java hoàn chỉnh và an toàn

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {

    private final List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        users.add(user);
    }

    public List<String> getUsers() {
        return new ArrayList<>(users);
    }
}
```

**Giải thích ngắn gọn:**

* `users` được khởi tạo trong constructor bằng `new ArrayList<>()`, nên không còn giá trị `null`.
* Thuộc tính vẫn để `private`, đảm bảo tính bao đóng.
* `getUsers()` trả về một bản sao (`new ArrayList<>(users)`) thay vì trả trực tiếp danh sách nội bộ, tránh mã bên ngoài chỉnh sửa trạng thái của đối tượng.
