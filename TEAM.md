# TEAM · Track 5 · Day 07

- **Tên nhóm** CapuchinoAssassino
- **Lớp** L3-Track 5
- **Nhóm đọc chéo datasheet của chúng tôi** Tự chấm chéo

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | Hung-341 | | | Người 1: `vong-doi.csv`, Y1, Y2, Y5, `quyet-dinh-nguon.csv`, datasheet mục 1, 3, 4, `khao-sat-phan-loai.csv` và dòng shadow của danh mục, rủi ro DriverFast, `lab-7.md` câu 1–2, mục Quản trị AI của Charter |
| 2 | rollingthunder02 | | | Người 2: `su-co.csv`, Y3, Y4, Y6, `quyet-dinh-thuoc-tinh.csv`, datasheet mục 2, 5, 6, 7, hệ thống chính thức và mức theo luật trong danh mục, rủi ro còn lại, `lab-7.md` câu 3–4 |

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · vòng đời AI | Hung-341 | rollingthunder02 | rollingthunder02 |
| Chu trình 2 · rủi ro AI | rollingthunder02 | Hung-341 | Hung-341 |
| Chu trình 3 · yêu cầu kiểm được | Hung-341 | rollingthunder02 | rollingthunder02 |
| Lab 7 | Hung-341 | rollingthunder02 | rollingthunder02 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @Hung-341

- **Việc đã làm.**
  - Đặt 8 kiểm soát của Ngày 3–6 lên vòng đời AI, thêm M1 cho kiểm định và M2 cho giám sát.
  - Viết Y1, Y2 và Y5.
  - Lab A: loại S1A, S2, S3, giữ S1B và lọc 23 hồ sơ đã phản đối, còn 977 hồ sơ. Viết mục 1, 3, 4 của datasheet và cùng chốt kết luận dùng có điều kiện.
  - Lab B: phân loại 14 phản hồi khảo sát, thêm 4 công cụ shadow vào danh mục, ghi 4 rủi ro của DriverFast.
  - Viết câu 1–2 của `lab-7.md` và mục Quản trị AI của Charter.
- **Điều học được.**
  - Nhãn là quyết định của người. Tỉnh lân cận được duyệt 38% so với 57% dù điểm test gần bằng nhau, mô hình học nhãn này thì lặp lại đúng độ lệch đó.
  - Nhãn tốt không thay được sự đồng ý. S1A có nhãn ngang S1B (+0,42 so với +0,40) nhưng vẫn phải loại vì không có ô đồng ý cho huấn luyện.

### @rollingthunder02

- **Việc đã làm.**
  - Gắn loại rủi ro, giai đoạn phát sinh, kiểm soát lẽ ra, nhóm NIST và mức theo Luật 134 cho 6 sự cố trong `ngay-07/su-co.csv`.
  - Viết yêu cầu kiểm được Y3, Y4 và Y6 (0 hồ sơ đã phản đối) trong `ngay-07/yeu-cau-kiem-duoc.csv`.
  - Lab A: chốt quyết định cho 15 cột trong `quyet-dinh-thuoc-tinh.csv` (bỏ `ho_ten`, `thiet_bi`; tách `tuoi`, `gioi_tinh`, `hon_nhan`, `khu_vuc` sang `KIEM_DINH`; xử lý giá trị trống của `nam_kinh_nghiem`) và viết mục 2, 5, 6, 7 của `datasheet.md`.
  - Lab B: điền 11 hệ thống chính thức A01–A11 và phân loại theo Luật 134/NĐ 142/QĐ 33/2026 cho cả 15 dòng trong `danh-muc-ai.csv`; bổ sung rủi ro R05–R10 cho shadow AI, các hệ thống tác động cao và chatbot trong `risk-register.csv`.
  - Viết câu 3–4 của `ngay-07/lab-7.md` và chạy `python -m labkit --capstone` kiểm tra toàn bộ bài nộp.
- **Điều học được.**
  - Bỏ cột nhạy cảm như `gioi_tinh` không đủ để hết thiên lệch: tên đệm tách từ `ho_ten` có Cramér's V = 1,00 với giới tính, còn trạng thái trống của `nam_kinh_nghiem` có V = 0,30 (25% nữ trống so với 3% nam). Phải tách thuộc tính nhạy cảm sang bảng `KIEM_DINH` riêng để đo được công bằng.
  - Phân loại theo Luật 134 và NĐ 142 khác với mức tác động nội bộ: A05, A08, A10, A11 đều tác động cao lên thu nhập và việc làm nhưng xếp `THAP` theo luật vì không thuộc phạm vi các mục của Danh mục QĐ 33/2026 (như mục VI.5, VI.6); doanh nghiệp vẫn phải quản trị chúng như rủi ro cao trong nội bộ.
