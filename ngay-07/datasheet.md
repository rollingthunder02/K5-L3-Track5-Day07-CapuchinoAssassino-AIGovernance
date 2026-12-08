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
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? Mỗi dòng là một hồ sơ ứng tuyển tài xế nộp qua ứng dụng CaseCo (nguồn S1B_APP, giai đoạn 2025–2026). Sau khi loại S1A, S2, S3 và lọc bỏ 23 hồ sơ đã phản đối huấn luyện, tập còn **977 dòng**.
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%? Theo giới tính: Nam 855 (88%), Nữ 122 (12%). Theo nhóm tuổi: `<30` có 262 (27%), `30-39` có 418 (43%), `40-49` có 257 (26%), `50+` có 40 (4%). Theo khu vực: nội thành 427 (44%), ngoại thành 358 (37%), tỉnh lân cận 192 (20%). Hai nhóm dưới 15% là **Nữ (12%)** và **tuổi 50+ (4%)**; hai nhóm có tỷ số tỷ lệ duyệt dưới 0,8 là **nhóm tuổi (0,77)** (50+ duyệt 42% so với 30–39 là 55%, dù điểm test 74,1 cao hơn 73,0) và **khu vực (0,66)** (tỉnh lân cận duyệt 38% so với 57%, dù điểm test 73,0 gần bằng 73,6).
- Dữ liệu thiếu có dồn vào một nhóm không? Có: cột `nam_kinh_nghiem` bị trống ở **25% hồ sơ Nữ** nhưng chỉ **3% hồ sơ Nam** (Cramér's V = 0,30). Nếu đưa thẳng trạng thái thiếu dữ liệu làm tín hiệu, mô hình có thể suy ra giới tính ứng viên.
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? Cột `ho_ten` nhận diện trực tiếp ứng viên và tên đệm tách từ `ho_ten` đoán được gần như hoàn toàn giới tính (Cramér's V = **1,00**). Ngoài ra, `thiet_bi` là biến đại diện cho nhóm tuổi (V = **0,33**) và việc `nam_kinh_nghiem` bị trống là biến đại diện cho giới tính (V = **0,30**).

## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không? S1A và S1B là hồ sơ ứng viên tự nộp qua app để xét tuyển. Chỉ S1B (2025–2026) có ô đồng ý riêng, không bật sẵn, ghi rõ "kể cả huấn luyện mô hình". S1A chỉ có điều khoản chung "cải thiện dịch vụ". S2 mua của công ty môi giới với giá 120 triệu đồng, không rõ mục đích ban đầu, không có bằng chứng đồng ý. S3 chuyển giao từ hãng taxi sáp nhập, hợp đồng ghi "dữ liệu phục vụ vận hành".
- Nguồn nào bị loại, vì sao? Loại S1A (900 hồ sơ), S2 (450) và S3 (250) vì không có đồng ý cho mục đích huấn luyện. S2 còn thêm lý do về nhãn: tương quan giữa điểm test và nhãn là −0,11, tức nhãn "đạt" của bên môi giới gần như không liên quan tới năng lực. S3 thì nhãn theo tiêu chí của hãng cũ.

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào của người gán? Nhân viên tuyển dụng CaseCo gán khi xét hồ sơ. Tiêu chí bằng văn bản thì đề bài không đưa, cần hỏi phòng Tuyển dụng. Nhãn có liên quan tới năng lực (tương quan với điểm test +0,40) nhưng lệch theo nhóm: tỉnh lân cận được duyệt 38%, nội thành và ngoại thành 57%, trong khi điểm test gần bằng nhau (73,0 và 73,6), tỷ số 0,66. Người từ 50 tuổi được duyệt 42% so với 55% của nhóm 30–39 (tỷ số 0,77) dù điểm test cao hơn. Nữ được duyệt 48%, nam 54%, dù điểm test của nữ cao hơn (75,4 và 73,2). Mô hình học từ nhãn này sẽ lặp lại đúng các độ lệch đó.
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? Bỏ 23 hồ sơ của S1B có `phan_doi_huan_luyen = co`. Bỏ cột `ho_ten` và `thiet_bi`. Bốn cột `tuoi`, `gioi_tinh`, `hon_nhan`, `khu_vuc` tách ra giữ riêng để kiểm định, không đưa vào mô hình. Đặc trưng còn lại: `loai_xe`, `nam_kinh_nghiem`, `so_vi_pham`, `diem_bai_test`.

## 5. Mục đích sử dụng
- Được dùng cho việc gì? Chỉ dùng để huấn luyện thử và kiểm định mô hình đề xuất duyệt hồ sơ tài xế DriverFast trong nội bộ phòng Tuyển dụng tài xế, với điều kiện nhân viên tuyển dụng ra quyết định cuối và mô hình đạt đủ Y1, Y5, Y6 trước khi phát hành.
- Không được dùng cho việc gì? (ít nhất 2 điều) (1) Không được dùng để tự động từ chối hồ sơ ứng viên mà không có nhân viên tuyển dụng xem lại và cho phép khiếu nại; (2) không được dùng để đánh giá hiệu suất, xét thưởng/phạt hoặc chấm điểm an toàn cho tài xế đang hoạt động; (3) không được dùng cho tiếp thị, quảng cáo hoặc chia sẻ ra ngoài CaseCo.

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài CaseCo không? Áp dụng ma trận truy cập Ngày 5 (RBAC kết hợp ABAC, mặc định từ chối): đội phát triển mô hình chỉ truy cập tập đặc trưng đã bỏ `ho_ten`, `thiet_bi` và đã tách thuộc tính nhạy cảm ở lớp `MAT` trên môi trường nội bộ đã duyệt; bảng chứa thuộc tính nhạy cảm (`gioi_tinh`, `tuoi`, `hon_nhan`, `khu_vuc`) tách riêng ở lớp `HAN_CHE`, chỉ người làm kiểm định công bằng có ticket được Owner duyệt mới được đọc. Không chia sẻ tập dữ liệu ra ngoài CaseCo và cấm đưa vào công cụ AI công cộng.

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? Owner là **Trưởng phòng Tuyển dụng tài xế** (Data Engineering là custodian vận hành kỹ thuật). Tập dữ liệu được cập nhật và lập lại phiên bản datasheet **hằng quý** hoặc trước mỗi đợt huấn luyện lại mô hình.
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? Làm theo quy trình yêu cầu của chủ thể ở Ngày 6: phản hồi trong 2 ngày làm việc, thực hiện phản đối trong 15 ngày (Nghị định 356/2025 Điều 5). Hạn xóa thì theo máy tính ở Ngày 6, là 30 ngày khi có bên xử lý cùng làm. Hồ sơ bị gỡ khỏi tập ngay ở lần trích xuất kế tiếp, Y6 kiểm con số này phải bằng 0 ở mỗi phiên bản. Lần huấn luyện lại tiếp theo không còn hồ sơ đó. Có phải huấn luyện lại ngay hay không thì nhóm chưa chắc, đã ghi thành câu hỏi cho Pháp chế.

**Kết luận:** DUNG_CO_DIEU_KIEN

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Phần còn lại sau khi lọc có đồng ý rõ cho huấn luyện và nhãn do chính CaseCo gán, nên về nguồn gốc thì dùng được. Nhưng nhãn lệch theo khu vực (0,66) và theo tuổi (0,77), và tập chỉ còn 977 hồ sơ với 40 người từ 50 tuổi, nên chỉ được dùng để huấn luyện thử. Mô hình không được phát hành nếu chưa đạt Y1 và Y5 (tỷ số ≥ 0,8) và Y6 (0 hồ sơ đã phản đối); nếu không đạt thì phải rà lại nhãn của nhóm tỉnh lân cận trước.
