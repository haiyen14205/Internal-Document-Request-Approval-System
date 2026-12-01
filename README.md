# 📋 DỰ ÁN: XÂY DỰNG HỆ THỐNG QUẢN LÝ QUY TRÌNH PHÊ DUYỆT VĂN BẢN VÀ ĐỀ NGHỊ NỘI BỘ

| Thông tin chung | Chi tiết |
| :--- | :--- |
| **Học phần** | Đồ án chuyên ngành `IT6133` |
| **Đơn vị** | Trường Công nghệ Thông tin và Truyền thông – Đại học Công nghiệp Hà Nội (HaUI) |
| **Giảng viên hướng dẫn** | ThS. Giang Thành Trung |
| **Nhóm thực hiện** | Nhóm 2 – Lớp `20261IT6133002` |
| **Vai trò đảm nhận** | Business Analyst (BA) / Project Management Support |

---

## 1. Tổng quan dự án (Project Overview)

Dự án **Xây dựng Hệ thống quản lý quy trình phê duyệt văn bản và đề nghị nội bộ** hướng đến số hóa và quản lý tập trung quy trình tạo lập, gửi, luân chuyển và phê duyệt văn bản, đề nghị trong các cơ quan, doanh nghiệp.

Trong thực tế, quy trình phê duyệt thường được thực hiện thông qua giấy tờ, email hoặc các công cụ rời rạc như Word, Excel, dẫn đến khó khăn trong việc theo dõi tiến độ, kiểm soát người xử lý, lưu trữ lịch sử và hạn chế tình trạng hồ sơ bị thất lạc hoặc chậm trễ. Hệ thống được đề xuất nhằm giải quyết những bất cập trên thông qua việc xây dựng quy trình phê duyệt linh hoạt theo từng loại văn bản, đề nghị và cấp bậc quản lý.

### 🔹 Các nghiệp vụ chính bao gồm:
* **Quản lý văn bản và đề nghị:** Quản lý danh mục loại đề nghị như nghỉ phép, mua sắm, tạm ứng, đăng ký công tác, tờ trình...
* **Tạo và gửi đề nghị:** Hỗ trợ tạo đề nghị theo biểu mẫu, lưu nháp, đính kèm tài liệu, cập nhật và hủy đề nghị.
* **Quản lý quy trình phê duyệt:** Thiết lập luồng phê duyệt theo từng loại đề nghị, hỗ trợ nhiều bước và phân công người xử lý theo vai trò.
* **Xử lý phê duyệt:** Cho phép người có thẩm quyền phê duyệt, từ chối hoặc yêu cầu bổ sung, chỉnh sửa thông tin.
* **Theo dõi và tra cứu:** Cập nhật trạng thái, tìm kiếm hồ sơ và lưu trữ lịch sử xử lý, ý kiến phê duyệt.
* **Thông báo và thống kê:** Thông báo khi hồ sơ thay đổi trạng thái; cung cấp Dashboard và báo cáo tình hình xử lý theo phòng ban, loại đề nghị và thời gian.

> 🎯 **Mục tiêu:** Xây dựng hệ thống hỗ trợ quản lý quy trình phê duyệt nhiều cấp một cách tập trung, minh bạch và có khả năng truy vết; đồng thời nâng cao hiệu quả xử lý công việc và hỗ trợ nhà quản lý theo dõi, đánh giá tình hình hoạt động của đơn vị.

---

## 2. Công nghệ sử dụng (Technology Stack)

* **Mô hình kiến trúc:** MVC (Model – View – Controller)
* **Nền tảng phát triển:** `.NET 8.0`
* **Ngôn ngữ lập trình:** `C#`
* **ORM:** Entity Framework Core (Code First)
* **Giao diện:** Razor Views, HTML5, CSS3, Bootstrap 5
* **Cơ sở dữ liệu:** Microsoft SQL Server
* **Công cụ phát triển:** Microsoft Visual Studio 2022, SQL Server Management Studio (SSMS)
* **Quản lý mã nguồn:** Git & GitHub

---

## 3. Cấu trúc tài liệu dự án (Project Documentation)

Báo cáo đồ án được tổ chức thành các nội dung chính:

1. **Chương 1 – Khảo sát hệ thống:** Khảo sát nghiệp vụ hiện tại, xác định các vấn đề tồn tại, phân tích yêu cầu và đề xuất giải pháp hệ thống mới.
2. **Chương 2 – Phân tích hệ thống:** Xây dựng biểu đồ Use Case, đặc tả các chức năng và mô hình hóa tương tác giữa người dùng với hệ thống.
3. **Chương 3 – Thiết kế & Cài đặt:** *(Đang thực hiện)*
