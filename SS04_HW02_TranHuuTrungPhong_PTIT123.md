## BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

### 1. Nội dung Prompt sau khi tối ưu (Áp dụng cấu trúc 5 thành phần cốt lõi)
> **Prompt tối ưu:** "Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger) dày dặn kinh nghiệm. Tôi đang chạy thử nghiệm một lớp Java quản lý người dùng và gặp lỗi sập chương trình. Dưới đây là mã nguồn và đoạn Stack Trace thực tế từ Console:
> 
> *Mã nguồn:*
> ```java
> import java.util.List;
> public class UserManager {
>     private List<String> users;
>     public void addUser(String user) {
>         users.add(user);
>     }
> }
> ```
> *Stack Trace:*
> `Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null at UserManager.addUser(UserManager.java:7)`
> 
> Nhiệm vụ của bạn là giải thích ngắn gọn nguyên nhân gốc rễ (Root Cause) dựa trên dấu vết lỗi trên. Sau đó, hãy sửa đổi lại mã nguồn Java đảm bảo an toàn tuyệt đối, khởi tạo danh sách bằng `ArrayList` nhưng phải giữ vững tính bao đóng (Encapsulation) của lập trình hướng đối tượng. Trình bày kết quả dưới dạng khối mã nguồn sạch kèm chú thích tiếng Việt."

---

### 2. Đoạn mã nguồn Java hoàn chỉnh và an toàn do AI sinh ra sau khi chạy thử nghiệm

```text
User: [Thiết lập prompt hệ thống gồm 5 thành phần cốt lõi kèm mã nguồn và Stack Trace]

AI: Chào bạn, tôi đã phân tích lỗi hệ thống dựa trên Stack Trace bạn cung cấp. Dưới đây là báo cáo gỡ lỗi và giải pháp xử lý mã nguồn an toàn:

### 1. Nguyên nhân gốc rễ (Root Cause)
Lỗi `java.lang.NullPointerException` xảy ra tại dòng số 7 (`users.add(user);`) trong lớp `UserManager`. Nguyên nhân là do thuộc tính `private List<String> users;` mới chỉ được khai báo kiểu dữ liệu mà chưa được khởi tạo (giá trị mặc định là `null`). Khi phương thức `addUser` cố gắng gọi hành vi `.add()` trên một đối tượng `null`, JVM lập tức chặn lại và ném ra ngoại lệ để bảo vệ bộ nhớ.

### 2. Mã nguồn Java hoàn chỉnh, an toàn đã được sửa đổi

Để khắc phục lỗi này, chúng ta sẽ khởi tạo danh sách bằng `ArrayList` ngay trong Constructor để đảm bảo tính bao đóng (Encapsulation) - không cho phép các lớp bên ngoài tự ý can thiệp hay ghi đè lên cấu trúc danh sách, đồng thời bổ sung kiểm tra dữ liệu biên đầu vào.

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {
    // Thuộc tính private để bảo vệ tính bao đóng của dữ liệu
    private List<String> users;

    // Constructor đảm bảo danh sách luôn được khởi tạo khi đối tượng UserManager ra đời
    public UserManager() {
        this.users = new ArrayList<>();
    }

    /**
     * Thêm người dùng mới vào hệ thống một cách an toàn
     */
    public void addUser(String user) {
        // Kiểm tra dữ liệu biên đầu vào để tránh thêm phần tử null hoặc chuỗi rỗng
        if (user == null || user.trim().isEmpty()) {
            throw new IllegalArgumentException("Tên người dùng không được null hoặc rỗng.");
        }
        
        // Luồng chạy an toàn vì 'users' đã được khởi tạo trong Constructor
        this.users.add(user);
    }

    /**
     * Cung cấp một bản sao (Read-only view) của danh sách để đọc dữ liệu an toàn, 
     * ngăn chặn lớp bên ngoài phá vỡ cấu trúc danh sách nội bộ.
     */
    public List<String> getUsers() {
        return new ArrayList<>(this.users);
    }
}