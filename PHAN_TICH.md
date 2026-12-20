# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(text)` | `text: str` | `str` đã bỏ khoảng trắng hai đầu và chuyển thành chữ hoa | `" kh001 "` thành `"KH001"`. Khoảng trắng ở giữa được giữ nguyên. |
| `PromoBook.__init__()` | Không cần đối số ngoài `self` | Trả `None`, tạo hai bảng rỗng cho từng sổ | Sổ mới chưa có mã hoặc cặp đã dùng nào. |
| `add_code(code, max_uses)` | `code: str`, `max_uses: int` | `str`, ví dụ `Đã thêm mã XANH50 (2 lượt)` | Trùng sau chuẩn hóa trả `Mã đã tồn tại: XANH50`. Với mã mới và số lượt dưới 1, trả `Số lượt không hợp lệ: 0` nếu nhập 0. |
| `use(customer, code)` | `customer: str`, `code: str` | `str`, ví dụ `Áp dụng XANH50 cho KH001 (còn 1 lượt)`. Cùng khách vẫn có thể dùng mã khác. | Tùy lý do, trả `Mã không tồn tại: TET2026`, `KH001 đã dùng mã XANH50` hoặc `Mã XANH50 đã hết lượt`. Viết khác kiểu vẫn được nhận diện sau chuẩn hóa. |
| `remaining(code)` | `code: str` | `int` là số lượt còn lại, kể cả `0` khi hết lượt | Trả `-1` nếu mã chưa được tạo, kể cả khi lần thêm trước đó bị từ chối. |

Mỗi lần gọi trả về một giá trị. Khi xử lý 100.000 yêu cầu, ta đếm số thông báo theo từng loại để kiểm tra kết quả tổng hợp ở mục 6.

## 2. Chạy tay use của kịch bản

Ba lệnh thêm mã ban đầu chỉ tạo được `XANH50` với 2 lượt. Tập đã dùng ban đầu rỗng.
Đoạn chạy thử trong tệp có 5 lệnh `use`. Dòng 6 là phép thử bổ sung sau 5 lệnh gốc, không thay đổi đầu ra của chương trình mẫu.

| Lệnh | Lượt còn lại XANH50 | Các cặp (khách, mã) đã dùng sau lệnh | Thông báo |
|---|---|---|---|
| 1. `use("KH001", "XANH50")` | 1 | `{(KH001, XANH50)}` | Áp dụng XANH50 cho KH001 (còn 1 lượt) |
| 2. `use("kh001", " xanh50")` | 1 | `{(KH001, XANH50)}` | KH001 đã dùng mã XANH50 |
| 3. `use("KH002", "XANH50")` | 0 | `{(KH001, XANH50), (KH002, XANH50)}` | Áp dụng XANH50 cho KH002 (còn 0 lượt) |
| 4. `use("KH003", "XANH50")` | 0 | `{(KH001, XANH50), (KH002, XANH50)}` | Mã XANH50 đã hết lượt |
| 5. `use("KH003", "TET2026")` | 0 | `{(KH001, XANH50), (KH002, XANH50)}` | Mã không tồn tại: TET2026 |
| 6. `use("KH001", "XANH50")` (bổ sung) | 0 | `{(KH001, XANH50), (KH002, XANH50)}` | KH001 đã dùng mã XANH50 |

## 3. Thiết kế dữ liệu, khóa tuple

- `_remaining` là `dict[str, int]` ánh xạ mã đã chuẩn hóa tới số lượt còn lại. Giữ cả mã có giá trị 0 để phân biệt với mã chưa tồn tại.
- `_used` là `set[tuple[str, str]]` lưu các cặp `(customer, code)` đã áp dụng thành công. Cả hai thành phần đều đã chuẩn hóa.

Tuple gồm hai chuỗi có thể băm được vì cả tuple và hai chuỗi đều bất biến và hỗ trợ băm. Hai cặp chỉ bằng nhau khi cả khách và mã tương ứng đều trùng. Chẳng hạn, `("KH1", "A")` khác `("KH1", "B")` và khác `("KH2", "A")`. Dùng tuple cũng phân biệt được `("AB", "C")` với `("A", "BC")` dù nối trực tiếp cả hai đều ra `"ABC"`.

Với độ dài mã giới hạn, tra cứu trong hai bảng băm mất O(1) trung bình. Với mỗi mã, số lượt còn lại cộng số cặp đã dùng mã đó luôn bằng số lượt ban đầu. Mỗi lần thành công giảm một lượt và thêm đúng một cặp mới. Mọi nhánh từ chối đều trả về trước khi ghi dữ liệu.

## 4. Thứ tự kiểm tra

Sau khi chuẩn hóa, `use` kiểm tra lần lượt mã có tồn tại, cặp đã dùng có trong tập, rồi số lượt có bằng 0. Điều kiện từ chối đầu tiên quyết định thông báo.

Ở dòng 6, KH001 đã dùng XANH50 và XANH50 cũng vừa hết lượt. Kiểm tra cặp trước cho kết quả `KH001 đã dùng mã XANH50`. Nếu kiểm tra số lượt trước, kết quả sẽ là `Mã XANH50 đã hết lượt`. Cả hai cách đều giữ 0 lượt nhưng cách thứ hai làm tăng nhầm số yêu cầu bị từ chối vì hết lượt.

## 5. Chi phí nếu dùng list

Giả sử mỗi mã lưu một danh sách khách theo thứ tự thành công. Để kiểm tra khách đã dùng chưa, ta duyệt từ đầu đến khi tìm thấy hoặc hết danh sách. Với dữ liệu của `test_100000_luot`, khách thứ `i` có số hiệu `i % 80000`, tính từ `i = 0`.

| Nhóm yêu cầu | Số phép so sánh mã khách |
|---|---:|
| 60.000 khách đầu đều mới, danh sách tăng dần | 0 + 1 + … + 59.999 = 1.799.970.000 |
| 20.000 khách mới tiếp theo phải được kiểm tra trước khi báo hết lượt | 20.000 × 60.000 = 1.200.000.000 |
| 20.000 khách đầu quay lại, tìm thấy lần lượt ở vị trí 1 đến 20.000 | 1 + 2 + … + 20.000 = 200.010.000 |
| **Tổng** | **3.199.980.000** |

Như vậy cần khoảng **3,2 tỷ phép so sánh**. Nếu số khách mới thành công tăng tỉ lệ với số yêu cầu n, tổng thời gian tìm tuyến tính có thể lên đến O(n²).

## 6. Bộ dữ liệu thử

### 6.1. Kịch bản riêng với ba khách

Chạy từ trên xuống trên một sổ mới. KH01 thử lại khi vẫn còn một lượt, KH02 dùng lượt cuối, sau đó KH03 thử dùng mã.

| Đầu vào | Dự đoán trước khi chạy | Kết quả chạy thật |
|---|---|---|
| `add_code("HE", 2)` | Đã thêm mã HE (2 lượt) | Đã thêm mã HE (2 lượt) |
| `use("KH01", "HE")` | Áp dụng HE cho KH01 (còn 1 lượt) | Áp dụng HE cho KH01 (còn 1 lượt) |
| `use(" kh01 ", "he")` | KH01 đã dùng mã HE | KH01 đã dùng mã HE |
| `use("KH02", "HE")` | Áp dụng HE cho KH02 (còn 0 lượt) | Áp dụng HE cho KH02 (còn 0 lượt) |
| `use("KH03", "HE")` | Mã HE đã hết lượt | Mã HE đã hết lượt |

Cả 5 thông báo đều khớp dự đoán. Lần thử lại của KH01 vẫn để dành lượt cuối cho KH02. Khi kết thúc, tập đã dùng chỉ gồm `("KH01", "HE")` và `("KH02", "HE")`.

### 6.2. Bộ thử bao phủ năm bẫy

Các dòng 1–10 chạy tuần tự trên một sổ mới. Dòng 11 dùng sổ riêng với mã `TET` có 60.000 lượt và thứ tự khách như mục 5.

| STT | Bẫy | Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---:|---|---|---|---|
| 1 | 3 | `add_code(" a ", 1)` | Đã thêm mã A (1 lượt) | Đã thêm mã A (1 lượt) |
| 2 | 4 | `add_code("A", 9)`, `remaining(" a ")` | Mã đã tồn tại: A, 1 | Mã đã tồn tại: A, 1 |
| 3 | 4 | `add_code("C", 0)`, `remaining("C")` | Số lượt không hợp lệ: 0, -1 | Số lượt không hợp lệ: 0, -1 |
| 4 | 4 | `add_code("D", -2)`, `remaining("D")` | Số lượt không hợp lệ: -2, -1 | Số lượt không hợp lệ: -2, -1 |
| 5 | 3 | `use(" kh1 ", "a")` | Áp dụng A cho KH1 (còn 0 lượt) | Áp dụng A cho KH1 (còn 0 lượt) |
| 6 | 1, 2 | `use("KH1", "A")`, `remaining("A")` | KH1 đã dùng mã A, 0 | KH1 đã dùng mã A, 0 |
| 7 | 2 | `use("KH2", "A")`, `remaining("A")` | Mã A đã hết lượt, 0 | Mã A đã hết lượt, 0 |
| 8 | 3 | `use("KH1", " c ")` | Mã không tồn tại: C | Mã không tồn tại: C |
| 9 | 1 | `add_code("B", 2)` | Đã thêm mã B (2 lượt) | Đã thêm mã B (2 lượt) |
| 10 | 1 | `use("KH1", "B")` | Áp dụng B cho KH1 (còn 1 lượt) | Áp dụng B cho KH1 (còn 1 lượt) |
| 11 | 5 | 100.000 lần gọi `use` với 80.000 khách | 60.000 thành công, 20.000 hết lượt, 20.000 đã dùng, còn 0 lượt, dưới 2 giây | 60.000 thành công, 20.000 hết lượt, 20.000 đã dùng, còn 0 lượt, 0,106 giây |

Cả 11 dòng đều khớp dự đoán. Thời gian ở dòng 11 đo bằng `perf_counter()` từ lúc tạo sổ đến khi thu đủ 100.000 thông báo, trước khi đếm kết quả. Thời gian có thể thay đổi giữa các lần chạy.

## 7. Độ phức tạp

Gọi m là số mã, u là số cặp đã dùng, c là độ dài mã khuyến mãi, k là độ dài mã khách và n là độ dài chuỗi đưa vào `normalize`. Giả sử số lượt là số nguyên có kích thước cố định. Bảng tính cả chi phí xử lý chuỗi. Cột bộ nhớ phụ tính vùng nhớ tạm của mỗi lần gọi, tách riêng dữ liệu lưu lâu dài trong sổ.

| Hàm | Thời gian trung bình | Bộ nhớ phụ | Lý do |
|---|---|---|---|
| `normalize` | O(n) | O(n) | Quét chuỗi, cắt khoảng trắng ở hai đầu và tạo chuỗi in hoa. |
| `__init__` | O(1) | O(1) | Tạo một dict rỗng và một set rỗng. |
| `add_code` | O(c) | O(c) | Chuẩn hóa, băm mã và tạo thông báo. Có tối đa một lần thêm vào dict. |
| `use` | O(k + c) | O(k + c) | Chuẩn hóa hai chuỗi, băm khóa và tạo thông báo. Số phép tra và cập nhật bảng băm là hằng số. |
| `remaining` | O(c) | O(c) | Chuẩn hóa mã, băm và tra một lần trong dict. |

Khi độ dài các mã có giới hạn cố định, mỗi phương thức của sổ tốn **O(1) thời gian trung bình và O(1) bộ nhớ phụ**. Chi phí chèn được tính trung bình qua nhiều lần thêm vì đôi lúc bảng băm phải mở rộng. Nếu nhiều khóa va chạm, một lần tra có thể phải xét đến O(m) phần tử trong dict hoặc O(u) phần tử trong set.

Sổ lưu m mục trong dict và u cặp trong set, nên cần **O(m + u)** bộ nhớ với độ dài mã giới hạn. Nếu tính cả chuỗi có độ dài thay đổi, cần cộng thêm tổng độ dài các chuỗi được giữ lại. Danh sách 100.000 thông báo do đoạn kiểm thử tạo riêng.
