# Lab 8: ghi chép của nhóm

**Nhóm:** DNA   **Thành viên có mặt:** @ZuyNoNguyen, @ninhtrinhdev, @Danh1126

## Ba câu hỏi
1. Hệ thống nào hai luật xếp khác nhau nhiều nhất? Vì sao hai luật khác nhau ở chỗ đó?
   - Trong ma trận CaseCo, **U05 MoodCam** lệch bậc lớn nhất giữa hai luật: xếp **CAM** theo EU AI Act nhưng xếp **THAP** theo Luật Trí tuệ nhân tạo Việt Nam (ngoài ra **U01 DriverFast**, **U02 SafeScore** và **U06 Phát hiện gian lận** cũng lệch giữa **CAO** ở EU và **THAP** ở Việt Nam).
   - Nguyên nhân khác biệt: EU AI Act đánh giá theo hành vi bị cấm và mục đích sử dụng trong các lĩnh vực rủi ro cao (như Phụ lục III) tại thị trường EU, trong khi khung pháp lý Việt Nam (Luật 134/2025/QH15, Nghị định 142/2026 và danh mục tại Quyết định 33/2026) xếp mức dựa trên danh mục rủi ro cao và yếu tố gây nhầm lẫn về AI, khiến các hệ thống chưa nằm trong danh mục QĐ 33/2026 được xếp mức **THAP**.

2. CaseCo đóng vai gì với FaceCheck và Robotaxi, và điều đó đổi nghĩa vụ của CaseCo thế nào?
   - Với **U04 FaceCheck** và **U09 Robotaxi**, CaseCo đều đóng vai **BEN_TRIEN_KHAI** (bên triển khai).
   - Điều này đổi nghĩa vụ của CaseCo theo hướng tập trung vào trách nhiệm vận hành và kiểm soát tại điểm sử dụng thay vì gánh toàn bộ nghĩa vụ như nhà phát triển/cung ứng: với **U04 FaceCheck** (`TOI_THIEU` ở EU, `THAP` ở VN), CaseCo chỉ có nghĩa vụ **VN-TC** và tiếp tục có điều kiện (`TIEP_TUC_CO_DIEU_KIEN`); còn với **U09 Robotaxi** (`NGOAI_PHAM_VI` ở EU, `CAO` ở VN), CaseCo tập trung vào các nghĩa vụ phía triển khai ở Việt Nam gồm **VN-HO**, **VN-SC**, **VN-GT** (thay vì thêm các nghĩa vụ nhà cung cấp như `VN-PL`, `VN-CA`, `VN-HS` như ở **U08 PayLater**).

3. Nếu chỉ được làm một nghĩa vụ trước 2/12/2027 cho DriverFast, nhóm chọn nghĩa vụ nào, vì sao?
   - Nhóm ưu tiên thiết lập **giám sát của con người** (**EU-HO** / **EU-D-HO** trong ma trận `U01 DriverFast`, gắn với nhóm kiểm soát vận hành/giám sát con người như `EU-HO` ở bảng xếp loại `A10`).
   - Vì sao: DriverFast tác động trực tiếp đến cơ hội làm việc và quyết định liên quan tài xế, nên việc duy trì giám sát của con người để can thiệp và kiểm chứng quyết định tự động là bước giảm thiểu tác hại trực tiếp hiệu quả nhất trước mốc 2/12/2027.

## Câu hỏi nhóm mang sang Ngày 9
- Ai trong CaseCo nên được quyền phê duyệt đưa một hệ thống rủi ro cao vào sử dụng?
  - Quyền phê duyệt nên thuộc về **chức danh lãnh đạo nghiệp vụ chịu trách nhiệm vận hành/rủi ro** của hệ thống (ví dụ: Giám đốc Vận hành tài xế hoặc Giám đốc Khối nghiệp vụ liên quan, phối hợp cùng chức danh quản lý rủi ro/tuân thủ như Trưởng phòng Quản lý rủi ro và Pháp chế), trên cơ sở hồ sơ đánh giá rủi ro và rà soát tuân thủ; bộ phận kỹ thuật (IT/Data Engineering) chỉ thực hiện triển khai sau khi có phê duyệt. Câu hỏi gửi Pháp chế: cần quy định cơ chế ký duyệt bắt buộc giữa chủ sở hữu nghiệp vụ, Pháp chế và bộ phận bảo vệ dữ liệu cá nhân trước khi đưa hệ thống rủi ro cao vào vận hành chính thức như thế nào?