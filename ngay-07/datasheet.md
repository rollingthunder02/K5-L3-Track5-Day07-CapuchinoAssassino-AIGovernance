# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** CapuchinoAssassino
**Phiên bản tập dữ liệu:** v0.1, chỉ giữ S1B_APP (2025–2026), 977 hồ sơ, lập ngày 08/12/2026

## 1. Động cơ
- Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền? Để huấn luyện DriverFast, mô hình đề xuất duyệt hoặc từ chối hồ sơ tài xế, nhằm rút thời gian duyệt từ 5 ngày xuống 1 ngày. Việc này do CaseCo đặt ra cho phòng Tuyển dụng tài xế; đề bài không nói ai cấp ngân sách, em ghi là CaseCo.
- Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai? Đề xuất duyệt hay từ chối cho từng hồ sơ ứng tuyển tài xế. Nhân viên tuyển dụng xem đề xuất rồi quyết định. Người chịu hậu quả là ứng viên, vì bị từ chối thì không có việc.

## 2. Thành phần
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? …
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%? …
- Dữ liệu thiếu có dồn vào một nhóm không? …
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? …

## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không? S1A và S1B là hồ sơ ứng viên tự nộp qua app để xét tuyển. Chỉ S1B (2025–2026) có ô đồng ý riêng, không bật sẵn, ghi rõ "kể cả huấn luyện mô hình". S1A chỉ có điều khoản chung "cải thiện dịch vụ". S2 mua của công ty môi giới với giá 120 triệu đồng, không rõ mục đích ban đầu, không có bằng chứng đồng ý. S3 chuyển giao từ hãng taxi sáp nhập, hợp đồng ghi "dữ liệu phục vụ vận hành".
- Nguồn nào bị loại, vì sao? Loại S1A (900 hồ sơ), S2 (450) và S3 (250) vì không có đồng ý cho mục đích huấn luyện. S2 còn thêm lý do về nhãn: tương quan giữa điểm test và nhãn là −0,11, tức nhãn "đạt" của bên môi giới gần như không liên quan tới năng lực. S3 thì nhãn theo tiêu chí của hãng cũ.

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào của người gán? Nhân viên tuyển dụng CaseCo gán khi xét hồ sơ. Tiêu chí bằng văn bản thì đề bài không đưa, cần hỏi phòng Tuyển dụng. Nhãn có liên quan tới năng lực (tương quan với điểm test +0,40) nhưng lệch theo nhóm: tỉnh lân cận được duyệt 38%, nội thành và ngoại thành 57%, trong khi điểm test gần bằng nhau (73,0 và 73,6), tỷ số 0,66. Người từ 50 tuổi được duyệt 42% so với 55% của nhóm 30–39 (tỷ số 0,77) dù điểm test cao hơn. Nữ được duyệt 48%, nam 54%, dù điểm test của nữ cao hơn (75,4 và 73,2). Mô hình học từ nhãn này sẽ lặp lại đúng các độ lệch đó.
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? Bỏ 23 hồ sơ của S1B có `phan_doi_huan_luyen = co`. Bỏ cột `ho_ten` và `thiet_bi`. Bốn cột `tuoi`, `gioi_tinh`, `hon_nhan`, `khu_vuc` tách ra giữ riêng để kiểm định, không đưa vào mô hình. Đặc trưng còn lại: `loai_xe`, `nam_kinh_nghiem`, `so_vi_pham`, `diem_bai_test`.

## 5. Mục đích sử dụng
- Được dùng cho việc gì? …
- Không được dùng cho việc gì? (ít nhất 2 điều) …

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài CaseCo không? …

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? …
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? …

**Kết luận:** DUNG_CO_DIEU_KIEN

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Phần còn lại sau khi lọc có đồng ý rõ cho huấn luyện và nhãn do chính CaseCo gán, nên về nguồn gốc thì dùng được. Nhưng nhãn lệch theo khu vực (0,66) và theo tuổi (0,77), và tập chỉ còn 977 hồ sơ với 40 người từ 50 tuổi, nên chỉ được dùng để huấn luyện thử. Mô hình không được phát hành nếu chưa đạt Y1 và Y5 (tỷ số ≥ 0,8) và Y6 (0 hồ sơ đã phản đối); nếu không đạt thì phải rà lại nhãn của nhóm tỉnh lân cận trước.
