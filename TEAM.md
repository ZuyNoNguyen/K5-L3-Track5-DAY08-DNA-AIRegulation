# TEAM · Track 5 · Day 08

- **Tên nhóm:** DNA
- **Lớp:** K5-L3
- **Nhóm đọc chéo ma trận nghĩa vụ của chúng tôi:** F4 

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 8 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @ZuyNoNguyen | Nguyễn Khánh Duy | 2A202603575 | TV1: Chu trình 1 (`ngay-08/bac-eu.csv`), Lab 8 Ma trận nghĩa vụ (`ngay-08/ma-tran.csv`, `ket-qua/ma-tran-nghia-vu.md`) |
| 2 | @ninhtrinhdev | Trịnh Ngọc Ninh | 2A202603996 | TV2: Chu trình 2 (`ngay-08/so-sanh.csv`), Ca biên (`ngay-08/tranh-luan.md`), Capstone (`capstone/khung-ai/xep-loai-rui-ro.csv`) |
| 3 | @Danh1126 | Nguyễn Duy Anh | 2A202603796 | TV3: Chu trình 3 (`ngay-08/nist.csv`), Ghi chép (`ngay-08/lab-8.md`), Charter (`capstone/van-hanh/charter-v0.md`), QA tổng hợp |

## Vai trong ba chu trình và Lab 8

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to thẻ tình huống, đối chiếu tóm tắt luật, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-08/lab-8.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · EU AI Act | @ZuyNoNguyen | @ninhtrinhdev | @Danh1126 |
| Chu trình 2 · Luật AI Việt Nam | @ninhtrinhdev | @Danh1126 | @ZuyNoNguyen |
| Chu trình 3 · NIST AI RMF | @Danh1126 | @ZuyNoNguyen | @ninhtrinhdev |
| Lab 8 | @ZuyNoNguyen (`ma-tran.csv`), @ninhtrinhdev (`tranh-luan.md`), @Danh1126 (`lab-8.md`) | @ninhtrinhdev | @Danh1126 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @ZuyNoNguyen

- Việc đã làm: Đảm nhận vai Người gõ ở Chu trình 1 (`ngay-08/bac-eu.csv`) và xây dựng Ma trận nghĩa vụ 10 hệ thống AI của CaseCo (`ngay-08/ma-tran.csv`), chạy script kiểm định sinh ra `ket-qua/ma-tran-nghia-vu.md`.
- Điều học được: Luật AI áp dụng theo nơi đầu ra hệ thống được sử dụng và mục đích sử dụng chứ không theo trụ sở hay công nghệ; cùng một hệ thống tuyển dụng/quản lý tài xế có thể xếp Rủi ro cao theo EU AI Act (Phụ lục III điểm 4) nhưng xếp mức Thấp theo Luật 134/2025/QH15 do chưa thuộc danh mục QĐ 33/2026.

### @ninhtrinhdev

- Việc đã làm: Điền Chu trình 2 (`ngay-08/so-sanh.csv`): xếp S1–S3 theo EU AI Act và Luật 134/2025, kèm căn cứ và mã nghĩa vụ. Viết lập luận hai phía cho hai ca biên SafeScore và phát hiện gian lận (`ngay-08/tranh-luan.md`). Xếp loại rủi ro cho 7 hệ thống AI trong danh mục (`capstone/khung-ai/xep-loai-rui-ro.csv`). Chạy `kiem_so_sanh.py` và `kiem_xep_loai.py` để tự kiểm.
- Điều học được: Ca biên phụ thuộc vào giả định. SafeScore và phát hiện gian lận chỉ là rủi ro cao theo Phụ lục III điểm 4(b) nếu tài xế được coi là người lao động, nên kết luận phải ghi rõ giả định và đi kèm câu hỏi cho Pháp chế.

### @Danh1126
- Việc đã làm: Xếp 8 hoạt động vào NIST AI RMF (`ngay-08/nist.csv`), viết ghi chép nhóm (`ngay-08/lab-8.md`) và điền mục Tuân thủ pháp luật về AI trong Charter (`capstone/van-hanh/charter-v0.md`).
- Điều học được: Cách áp dụng khung NIST AI RMF theo từng giai đoạn và lý do hai luật xếp rủi ro khác nhau tùy theo phạm vi thị trường, mục đích sử dụng và danh mục quy định.