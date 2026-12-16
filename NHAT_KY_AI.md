# NHẬT KÝ DÙNG AI – MINI PROJECT VOLTGO STATION

## 1. Các cuộc trò chuyện với AI (Phần 2)

| STT | Công cụ | Link chia sẻ | Dùng cho mục nào |
|---|---|---|---|
| 1 | Trợ lý AI lập trình | Phiên làm việc nội bộ (Phần 2) | Hỗ trợ hoàn thiện logic điều phối `tram_sac.py`, đệ quy `tien_sac.py`, đo hiệu năng `do_hieu_nang.py`, giao diện CLI `main.py` và rà soát sửa lỗi `ai_thong_ke.py` |

## 2. Giữ – sửa – loại bỏ (ai_thong_ke.py)

| Hàm | Quyết định (giữ / sửa / loại bỏ) | Dữ liệu thử chứng minh | Lý do |
|---|---|---|---|
| ai_tong_kwh | Giữ | `[]` → `0`; `[{"bien_so": "51K-111.11", "kwh": 10, "trang_thai": "xong"}, {"bien_so": "51K-222.22", "kwh": 20, "trang_thai": "dang_sac"}]` → `30` | Trả về đúng tổng kWh, không làm thay đổi dữ liệu gốc và đạt độ phức tạp $O(n)$. |
| ai_bo_phien_xong | Sửa (viết lại thành `bo_phien_xong`) | `[{"bien_so": "51K-111.11", "kwh": 10, "trang_thai": "xong"}, {"bien_so": "51K-222.22", "kwh": 20, "trang_thai": "xong"}, {"bien_so": "51K-333.33", "kwh": 15, "trang_thai": "dang_sac"}]` → hàm cũ trả cả `51K-222.22` (3 phần tử, còn 2 phần tử `"xong"` bị sót 1) và làm hỏng list truyền vào | Xoá phần tử trực tiếp trong lúc đang lặp khiến phần tử kế tiếp bị nhảy qua, vi phạm yêu cầu không sửa `ds_phien`, và đạt $O(n^2)$. Bản sửa `bo_phien_xong` dùng list comprehension tạo danh sách mới trong $O(n)$. |
| ai_dem_luot | Sửa (nếu đưa vào vận hành thực tế) | `["51K-111.11", "30A-222.22", "51K-111.11"]` → `[("51K-111.11", 2), ("30A-222.22", 1)]` | Kết quả đúng yêu cầu và giữ thứ tự xuất hiện đầu tiên, nhưng hiệu năng kém ($O(n^2)$) do gọi `ds_bien_so.count(bs)` và dựng list tạm bên trong vòng lặp; nên thay bằng bảng băm `dict` để đạt $O(n)$. |

## 3. Mã AI viết cho bạn ở Phần 2: một chỗ AI viết sai hoặc chưa đủ và cách bạn phát hiện

1. **Lỗi bỏ sót phần tử và sửa dữ liệu gốc trong `ai_bo_phien_xong`:**
   - **Đoạn mã có vấn đề:** vòng lặp `for phien in ds_phien: if phien["trang_thai"] == "xong": ds_phien.remove(phien)`.
   - **Dữ liệu thử làm lộ lỗi:** truyền danh sách có hai phiên `"xong"` đứng liên tiếp (`51K-111.11` và `51K-222.22`, rồi đến `51K-333.33` đang sạc). Khi phần tử ở chỉ số `0` bị `remove()`, phần tử `51K-222.22` trượt về chỉ số `0` nhưng bộ lặp lại tiến sang chỉ số `1` (`51K-333.33`), làm sót `51K-222.22` và làm biến dạng luôn danh sách gốc của người gọi.
   - **Cách sửa:** không xoá tại chỗ mà trả về danh sách mới `[phien for phien in ds_phien if phien.get("trang_thai") != "xong"]` (`bo_phien_xong`), vừa giữ nguyên `ds_phien`, giữ đúng thứ tự, vừa đạt $O(n)$.

2. **Kiểm tra trường hợp biên cho `TramSac.xe_den` và `TramSac.goi_xe`:**
   - **Trường hợp biên đã kiểm chứng:** (a) Truyền giá trị pin là số âm `"-1"`, vượt ngưỡng `"101"`, chuỗi thập phân `"15.5"`, hoặc `bool` (`True`/`False` trong Python vốn là lớp con của `int`) — đã bổ sung kiểm tra chặt `isinstance(pin_text, bool)` và phân tích chuỗi số nguyên để báo đúng `ValueError("Pin phải là số nguyên từ 0 đến 100")`; (b) Khi đã gọi 3 xe ưu tiên liên tiếp nhưng hàng thường đang trống, xe ưu tiên thứ 4 vẫn được gọi bình thường, và ngay khi có xe thường mới đến thì lượt tiếp theo chuyển sang gọi xe thường và đặt `_lien_tiep = 0`.
