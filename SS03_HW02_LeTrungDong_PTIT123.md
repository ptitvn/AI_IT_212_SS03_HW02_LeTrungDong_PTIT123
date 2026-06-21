# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

## 1. Nội dung Prompt sau khi tối ưu

```text
Role: Bạn hãy đóng vai là một Giảng viên Java giàu kinh nghiệm giảng dạy trực quan, có khả năng hệ thống hóa kiến thức phức tạp thành sơ đồ và bảng biểu dễ hiểu cho học viên.

Goal & Context: Tôi là một lập trình viên thực tập đang tìm hiểu về cơ chế hoạt động của Garbage Collection (GC) trong Java. Nhiệm vụ của bạn là đọc, phân tích tài liệu dưới đây để tóm tắt và hệ thống hóa kiến thức giúp tôi dễ dàng ghi nhớ và nắm bắt bản chất cốt lõi.

Tài liệu đầu vào:
"Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1). Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world)."

Constraint & Format: Hãy trình bày kết quả đầu ra theo cấu trúc nghiêm ngặt sau:
1. Một Bảng so sánh phân biệt rõ hai vùng bộ nhớ: Young Generation và Old Generation. Bảng phải có cấu trúc cột gồm: Tiêu chí so sánh | Young Generation | Old Generation. Các tiêu chí bắt buộc bao gồm: Các vùng con bên trong, Loại đối tượng lưu trữ, Điều kiện kích hoạt GC, Tốc độ thực thi của GC.
2. Một sơ đồ ASCII đơn giản minh họa trực quan "Vòng đời và đường đi của một đối tượng" từ lúc khởi tạo bằng từ khóa `new` cho tới khi được thăng cấp lên vùng Old Generation.
3. Toàn bộ câu trả lời sử dụng ngôn ngữ tiếng Việt, giải thích ngắn gọn, xúc tích, chuẩn thuật ngữ chuyên ngành.