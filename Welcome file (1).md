## Bước 1: Chỉ ra 3 điểm hạn chế của sơ đồ cũ

1.  **Không kiểm tra trạng thái đơn hàng trước khi cho đổi địa chỉ:** Vi phạm **Heuristic #5 (Phòng ngừa lỗi từ sớm)** và quy tắc nghiệp vụ. Người dùng vẫn bấm đổi địa chỉ được kể cả khi tài xế đã lấy hàng và đang đi giao, dễ gây lệch lộ trình hoặc không giao được.
    
2.  **Thiếu lối thoát / nút quay lại ở bước nhập địa chỉ mới:** Vi phạm **Heuristic #3 (Quyền kiểm soát và tự do của người dùng)**. Nếu khách lỡ bấm nhầm hoặc đổi ý muốn giữ địa chỉ cũ, luồng hiện tại không có đường thoát rõ ràng.
    
3.  **Nhánh báo lỗi khoảng cách bị cụt (`Địa chỉ không hợp lệ` rồi dừng hẳn):** Vi phạm **Heuristic #9 (Thông báo lỗi rõ ràng, có lối ra)**. Hệ thống không giải thích lý do vượt quá 5 km và không có mũi tên quay lại nhập địa chỉ khác, ép người dùng rơi vào nhánh cụt.
    

## Bước 2: Dựng User Flow hoàn chỉnh trên FigJam

Khi dựng trên **FigJam**, hãy dùng đúng 4 ký hiệu chuẩn:

-   **Oval:** Điểm bắt đầu / kết thúc (`Bắt đầu`,  `Kết thúc`,  `Cập nhật thành công`).
    
-   **Hình chữ nhật:** Bước thao tác hoặc xử lý hệ thống (`Xem đơn hàng`,  `Khóa đổi địa chỉ - Liên hệ tài xế/tổng đài`,  `Giữ nguyên địa chỉ cũ`,  `Nhập địa chỉ mới`,  `Cập nhật địa chỉ`).
    
-   **Hình thoi:** Điểm quyết định / kiểm tra điều kiện (`Tài xế đã lấy hàng chưa?`,  `Người dùng chọn Hủy/Quay lại?`,  `Khoảng cách <= 5 km?`).
    
-   **Mũi tên:** Hướng luồng đi và gắn nhãn rõ ràng trên các nhánh rẽ (`Rồi`,  `Chưa`,  `Có`,  `Không`,  `Quay lại`).
    

Plaintext

```
(Bắt đầu: Xem đơn hàng)
  |
  v
[Bấm Đổi địa chỉ]
  |
  v
<Tài xế đã lấy hàng chưa?>
  |-- Rồi --> [Khóa đổi địa chỉ & gợi ý gọi tài xế/tổng đài] --> (Kết thúc)
  |
  |-- Chưa
        |
        v
      [Nhập địa chỉ mới]
        |-- [Quay lại / Hủy] --> [Giữ nguyên địa chỉ cũ] --> (Kết thúc)
        |
        |-- [Xác nhận địa chỉ]
              |
              v
            <Khoảng cách <= 5 km?>
              |-- Không --> [Thông báo lỗi khoảng cách] --(Nhập lại)--> [Nhập địa chỉ mới]
              |
              |-- Có    --> [Cập nhật địa chỉ] --> (Cập nhật thành công)

```

## Bước 3: Thông báo lỗi khi địa chỉ mới cách 7,2 km

**Thông báo:**

> `Cách quán 7,2 km (vượt 5 km). Hãy chọn lại địa chỉ gần hơn.`

**Đếm ký tự:**  **61 ký tự** (tính cả dấu câu và khoảng trắng; đạt yêu cầu ≤80\le 80≤80 ký tự, nêu rõ 7,2 km, giải thích vượt giới hạn 5 km và hướng dẫn chọn lại).
