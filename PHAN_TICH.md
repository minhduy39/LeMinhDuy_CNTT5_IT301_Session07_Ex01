# Phân tích lỗi: đếm và tìm bài hát trong danh sách phát

## 1. Chạy tay count() trên danh sách bốn bài

| Vòng lặp | current trước vòng | total sau vòng | current sau vòng |
|---|---|---|---|
| 1 | ZM001 | 1 | ZM002 |
| 2 | ZM002 | 2 | ZM003 |
| 3 | ZM003 | 3 | ZM004 |

Vòng lặp dừng khi `current` ở node `ZM004` (vì `ZM004.next` là `None`). Node `ZM004` **chưa** được đếm vì điều kiện `while current.next is not None` thoát ra trước khi thực hiện `total += 1` cho node cuối cùng.

## 2. Điều kiện đúng của vòng while trong count

Đổi điều kiện thành `while current is not None:` để duyệt và đếm cả node cuối cùng, sau đó tiến tới `None` rồi mới dừng.

## 3. Vì sao empty.count() báo AttributeError? Sau khi sửa còn lỗi không?

Với danh sách mới tạo (`empty = Playlist()`), `self.head` là `None`, nên `current` cũng là `None`. Khi đánh giá điều kiện `while current.next is not None`, Python cố truy cập thuộc tính `.next` trên `None` (`NoneType`) và báo `AttributeError: 'NoneType' object has no attribute 'next'`.

Sau khi đổi điều kiện thành `while current is not None:`, khi `current` là `None`, điều kiện vòng lặp đánh giá thành `False` ngay lập tức mà không truy cập `.next`, trả về `0` và không còn lỗi.

## 4. Trong find, biến nào bị dời đi? Sau find("ZM003"), head trỏ tới node nào?

Trong `find`, biến `self.head` đang bị gán lại (`self.head = self.head.next`) sau mỗi vòng lặp không khớp mã.

Sau `playlist.find("ZM003")`, vòng lặp đi qua `ZM001` (vị trí 0), `ZM002` (vị trí 1) và dừng tại `ZM003` (vị trí 2), nên `self.head` đang trỏ tới node `ZM003`.

## 5. Các node ZM001, ZM002 còn trong bộ nhớ không? Còn đi tới được không?

Các node `ZM001` và `ZM002` vẫn còn tồn tại trong heap bộ nhớ của Python (chừng nào chưa bị bộ thu gom rác thu hồi), nhưng **không còn đi tới được từ `playlist.head`** vì tham chiếu từ `self.head` đã bị dời sang `ZM003` và danh sách liên kết đơn chỉ đi theo chiều `.next` từ `head` về `tail`.

## 6. Vì sao find("ZM999") trả về 2? Khi không tìm thấy phải trả về gì?

Trước đó, `find("ZM003")` đã dời `self.head` tới `ZM003`, nên danh sách còn lại chỉ gồm `ZM003 -> ZM004 -> None` (2 node). Khi gọi `find("ZM999")`, `position` bắt đầu từ `0`, tăng lên `1` sau `ZM003`, tăng lên `2` sau `ZM004`, rồi vòng lặp kết thúc khi `self.head` thành `None` và câu lệnh `return position` cuối hàm trả về `2`.

Khi không tìm thấy mã bài, `find` phải trả về `None`.

## 7. Vòng lặp của find viết lại với biến current

```python
current = self.head
position = 0
while current is not None:
    if current.value == code:
        return position
    current = current.next
    position += 1
return None