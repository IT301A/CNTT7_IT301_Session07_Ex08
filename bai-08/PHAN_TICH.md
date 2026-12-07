
# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

Sau play_first(), current trỏ tới node ZM001.

Sau next_song(), current trỏ tới node ZM002.

prev_song() hiện tại sử dụng liên kết next nên current di chuyển tới node ZM003 thay vì lùi về ZM001.

## 2. Dòng lệnh cần sửa trong prev_song

Thay dòng:

self.current = self.current.next

Bằng:

self.current = self.current.prev

Vì prev là liên kết trỏ tới node đứng trước trong danh sách liên kết đôi.

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

Khi current đang ở ZM003, lệnh:

self.current = self.current.next

làm current nhận giá trị None vì ZM003 là node cuối cùng.

Sau đó chương trình truy cập current.value nên gây lỗi AttributeError: 'NoneType' object has no attribute 'value'.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

Phải kiểm tra biên trước khi dời current để tránh làm current thành None, mất vị trí bài đang phát và gây lỗi khi truy cập thuộc tính value.

Nếu không thể chuyển bài thì current phải giữ nguyên.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

Đang ở bài cuối:

self.current.next is None

Đang ở bài đầu:

self.current.prev is None

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

Với trình phát mới mở, current có giá trị None.

Khi gọi next_song(), code cũ truy cập self.current.next nên gây lỗi:

AttributeError: 'NoneType' object has no attribute 'next'

Lỗi xảy ra tại dòng:

self.current = self.current.next

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

Khi danh sách chưa có bài, head bằng None.

Code hiện tại gán current = head, sau đó truy cập current.value nên gây lỗi AttributeError.

Cần kiểm tra head trước khi gán current:

if self.head is None:
    return "Danh sách phát đang trống."

Nếu danh sách có bài thì gán current = head và trả về thông báo đang phát.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

| Phương thức | Big-O | Lý do |
|---|---|---|
| play_first() | O(1) | Truy cập trực tiếp head. |
| next_song() | O(1) | Truy cập trực tiếp current.next. |
| prev_song() | O(1) | Truy cập trực tiếp current.prev. |

Mỗi lần bấm nút trong danh sách liên kết đôi chỉ cần một số thao tác cố định nên có độ phức tạp O(1), dù danh sách có 3 hay 3.000 bài.

Nếu dùng danh sách liên kết đơn, nút Bài trước phải duyệt từ head để tìm node đứng trước current vì mỗi node chỉ có liên kết next. Trong trường hợp xấu nhất cần duyệt n node nên có độ phức tạp O(n).

## 9. Bảng trạng thái

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
| play_first() | None | ZM001 | Đang phát: ZM001 |
| next_song() | ZM001 | ZM002 | Đang phát: ZM002 |
| prev_song() | ZM002 | ZM001 | Đang phát: ZM001 |
| prev_song() | ZM001 | ZM001 | Đã ở bài đầu, không thể lùi. |
| next_song() ở ZM003 | ZM003 | ZM003 | Đã ở bài cuối, không thể chuyển tiếp. |

## Kết luận

Danh sách liên kết đôi cho phép di chuyển tiến và lùi bằng hai liên kết next và prev với độ phức tạp O(1).

Cần kiểm tra current và các vị trí biên trước khi di chuyển để tránh lỗi AttributeError và giữ nguyên bài đang phát khi không thể chuyển tiếp hoặc lùi.
