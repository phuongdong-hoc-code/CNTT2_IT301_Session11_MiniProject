# PHÂN TÍCH VÀ THIẾT KẾ – MINI PROJECT VOLTGO STATION

- **Họ tên:** Hồ Phương Đông
- **Lớp:** CNTT2
- **Link repository:** https://github.com/phuongdong-hoc-code/CNTT2_IT301_Session11_MiniProject
- **Máy đo (CPU, hệ điều hành) và phiên bản Python:** x86_64 (4 vCPU), Linux 4.19.0, Python 3.11.2

## 1. Lựa chọn cấu trúc dữ liệu

| Chức năng | Cấu trúc đã chọn | Thao tác chính và Big-O | Lý do chọn | Phương án đã loại và vì sao |
|---|---|---|---|---|
| Hàng xe chờ (FR-01, FR-05) | `LinkedQueue` (danh sách liên kết đơn có `head`, `tail`, `_size`) | `enqueue` $O(1)$, `dequeue` $O(1)$, `size` $O(1)$ | Thêm vào cuối và lấy ở đầu đều $O(1)$ đúng nguyên tắc FIFO mà không cần dịch chuyển phần tử | `list` của Python vì `pop(0)` tốn $O(n)$ do phải dời toàn bộ phần tử còn lại về trước |
| Gọi xe luân phiên ưu tiên/thường (FR-06) | Hai `LinkedQueue` (`hang_uu_tien`, `hang_thuong`) + biến đếm `_lien_tiep` | `goi_xe` $O(1)$ | Tách biệt rõ hai mức ưu tiên và kiểm soát tối đa 3 xe ưu tiên liên tiếp bằng biến đếm trong $O(1)$ | Dùng một `list` chung rồi tìm hoặc sắp xếp lại mỗi lần gọi xe vì tốn $O(n)$ hoặc $O(n \log n)$ |
| Xe rời hàng chờ (FR-07) | Duyệt tuyến tính và cập nhật con trỏ trên `LinkedQueue` (`roi_hang`) | `roi_hang` $O(n)$ | Gỡ bỏ trực tiếp node đầu tiên khớp biển số (kể cả đầu, giữa, cuối) tại chỗ không cần cấp phát lại hàng mới | Dựng lại toàn bộ hàng đợi mới mỗi lần có xe rời hàng vì tốn thêm $O(n)$ bộ nhớ phụ |
| Lịch sạc có Hoàn tác, Làm lại (FR-03) | `list` (`ds_lich`) + hai `LinkedStack` (`_lich_su`, `_lam_lai`) | `push` $O(1)$, `pop` $O(1)$, `clear` $O(1)$ | Thao tác hoàn tác/làm lại mang tính LIFO tự nhiên; lưu delta `("dat", bs)` hoặc `("huy", bs, vi_tri)` rất gọn | Lưu toàn bộ bản sao `ds_lich.copy()` ở mỗi bước vì tốn $O(n)$ bộ nhớ cho mỗi thao tác |
| Danh sách 5 xe vừa gọi (FR-06) | `collections.deque(maxlen=5)` | `append` $O(1)$ | Khi vượt quá 5 xe, `deque` tự động loại bỏ xe cũ nhất ở đầu trong $O(1)$ | Dùng `list` kèm `pop(0)` khi độ dài > 5 vì không tối ưu về mặt cấu trúc hàng đợi giới hạn |
| Tính tiền theo bậc (FR-08) | Hàm đệ quy trên danh sách bậc giá `BANG_GIA` | `tien_sac` $O(k)$ với $k$ là số bậc giá | Giải quyết tự nhiên bài toán chia bậc nối tiếp, thoả mãn tuyệt đối yêu cầu không dùng vòng lặp | Dùng vòng lặp `for`/`while` cộng dồn từng bậc (bị cấm theo yêu cầu FR-08) |

## 2. Độ phức tạp các phương thức

| Phương thức | Big-O (xấu nhất) | Lý do (một câu) |
|---|---|---|
| LinkedQueue.enqueue | $O(1)$ | Chỉ tạo một `Node` mới, gắn vào `tail.next` (hoặc `head`/`tail` khi rỗng) và tăng `_size` lên 1. |
| LinkedQueue.dequeue | $O(1)$ | Lấy giá trị ở `head`, dời `head = head.next` (cập nhật `tail = None` nếu rỗng) và giảm `_size`. |
| LinkedQueue.roi_hang | $O(n)$ | Trường hợp xấu nhất phải duyệt qua toàn bộ $n$ node khi xe nằm ở cuối hàng hoặc không tồn tại. |
| LichSac.huy_lich | $O(n)$ | Tìm chỉ số `index()` và xoá phần tử `pop(vi_tri)` trên `list` kích thước $n$ đều mất thời gian tuyến tính $O(n)$. |
| LichSac.hoan_tac (thao tác huỷ) | $O(n)$ | Lấy thao tác từ `_lich_su` mất $O(1)$, nhưng chèn lại biển số vào `ds_lich.insert(vi_tri, bien_so)` phải dời tối đa $n$ phần tử. |
| TramSac.xe_den | $O(n)$ | Chuẩn hoá biển số và kiểm tra pin là $O(1)$, nhưng kiểm tra biển số trùng trên hai hàng đợi qua `to_list()` tốn $O(n)$. |
| TramSac.goi_xe | $O(1)$ | Kiểm tra điều kiện `_lien_tiep`, gọi `dequeue()` từ `LinkedQueue` và `append()` vào `deque(maxlen=5)` đều tốn hằng số thời gian. |

## 3. Số đo hiệu năng (chức năng 10 trên máy của bạn)

```text
       n | list.pop(0) (ms) | LinkedQueue (ms) | deque.popleft (ms)
-------------------------------------------------------------------
    5000 |              4.2 |              2.6 |                0.4
   10000 |              7.6 |              5.2 |                0.8
   20000 |             28.1 |             11.4 |                1.5
   40000 |            110.3 |             26.3 |                3.1
```

Khi `n` gấp đôi (từ `10.000` lên `20.000` và `40.000`), thời gian của `list.pop(0)` tăng khoảng **3,7 đến 3,9 lần** (xấp xỉ $2^2 = 4$ lần) vì mỗi lần gọi `pop(0)` tốn $O(n)$ để dời phần tử nên tổng chi phí cho $n$ lần là $O(n^2)$. Trong khi đó, thời gian của `LinkedQueue.dequeue()` và `deque.popleft()` chỉ tăng khoảng **2 lần** (tuyến tính $O(n)$ cho $n$ lần lấy phần tử) do mỗi thao tác lấy đầu hàng đều đạt $O(1)$. `deque` nhanh hơn `LinkedQueue` khoảng 7–8 lần nhờ được cài đặt hoàn toàn bằng C với mảng khối liên tiếp ít chi phí cấp phát đối tượng Python hơn. Vì vậy, trong thực tế sản xuất cho VoltGo nên ưu tiên `collections.deque` khi không cần xoá phần tử giữa bằng con trỏ, hoặc dùng `LinkedQueue` khi muốn tự kiểm soát cấu trúc nút liên kết thuần tuý ở mức học thuật.

## 4. Phân tích mã do AI sinh (ai_thong_ke.py)

| Hàm | Đúng/Sai với yêu cầu | Big-O | Giải thích |
|---|---|---|---|
| ai_tong_kwh | Đúng | $O(n)$ | Duyệt một vòng qua $n$ phần tử của `ds_phien` để cộng dồn `phien["kwh"]`; danh sách rỗng trả về `0`. |
| ai_bo_phien_xong | Sai | $O(n^2)$ | Gọi `ds_phien.remove(phien)` ngay trong vòng lặp `for` làm sai lệch chỉ số (bỏ sót phần tử `"xong"` đứng liền sau), đồng thời làm thay đổi trực tiếp danh sách gốc và tốn $O(n)$ cho mỗi lần `remove`. |
| ai_dem_luot | Đúng (nhưng chậm) | $O(n^2)$ | Kết quả đúng thứ tự xuất hiện đầu tiên, nhưng mỗi bước đều tạo list `[cap[0] for cap in ket_qua]` và gọi `ds_bien_so.count(bs)` tốn $O(n)$, dẫn tới tổng độ phức tạp $O(n^2)$. |
