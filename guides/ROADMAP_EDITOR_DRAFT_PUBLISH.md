# Hướng dẫn Draft và Published roadmap

Giao diện dùng một Draft riêng cho giáo viên và một Published hiện hành cho học sinh. Draft autosave qua Hocuspocus/Yjs; chỉ thao tác **Publish** mới thay nội dung học sinh đang thấy. Allocation của lớp liên kết `roadmapId`, vì vậy mọi lớp đang dùng roadmap cùng đọc Published hiện hành.

## Soạn và lưu Draft

1. Mở **Edit Draft** để sửa graph và attachment Quiz/Assignment/Flashcard.
2. Theo dõi trạng thái lưu: `Saving Draft…` là còn thay đổi đang đồng bộ; `Saved` nghĩa là server đã xác nhận checkpoint; `Draft save failed` cần giữ editor mở và thử lại.
3. Draft độc lập với Published. Học sinh không thấy chỉnh sửa chưa Publish.
4. Dùng **Nhân bản** để tạo roadmap độc lập từ Published hiện hành hoặc Draft đã lưu. Đặt tên cho roadmap mới; thao tác không sao chép lớp, placement, deadline, kết quả hoặc tiến độ.

## Publish

1. Bấm **Publish** và xác nhận. Server chụp checkpoint bền vững, kiểm tra graph/attachment, tạo diff và thay Published hiện hành.
2. Nếu Published đã có patch tài nguyên sau khi Draft bắt đầu, kiểm tra từng attachment xung đột. Chọn giữ tài nguyên Published hiện hành hoặc chủ động dùng tài nguyên Draft. Nếu có lần Publish khác hoặc không đủ dữ liệu để so sánh, server từ chối để giáo viên tải lại và xem xét lại.
3. Lỗi checkpoint, validation hoặc xung đột không thay Published. Khi publish thành công, các allocation đang dùng roadmap thấy nội dung mới ở lần đọc kế tiếp.
4. Publish không lưu snapshot đầy đủ của roadmap cũ để chọn/khôi phục. Kết quả Quiz/Assignment cũ giữ snapshot riêng; lịch sử legacy chỉ hiển thị thông tin còn lưu thật.

## Thay hoạt động

- Dùng **Content library** để chọn hoặc nhân bản Quiz/Assignment/Flashcard. Tài nguyên đã phát hành được khóa chỉnh sửa; muốn sửa thì tạo asset độc lập với ID mới.
- Giao diện thư viện có thể nhân bản tài nguyên, xem Draft/Published/placement đang dùng và xác nhận thay asset tại một vị trí. Thay Published chung ảnh hưởng các allocation kế thừa attachment đó; giáo viên có thể chọn từng allocation để thay riêng khi cần. Allocation đang có override riêng không bị âm thầm ghi đè.
- Class detail có panel gắn Quiz/Assignment từ thư viện hoặc tạo riêng tại cấp roadmap/node. Khi Draft bỏ node đang có placement, Editor yêu cầu xử lý từng placement bằng cách chuyển sang một node còn tồn tại trong Published mới hoặc gỡ placement khỏi màn học sinh; quyết định được lưu cùng Publish. Asset và evidence cũ vẫn được giữ.
- Giáo viên có thể yêu cầu Quiz/Assignment làm lại cho học sinh được chọn; Quiz chỉ vượt giới hạn attempt khi có yêu cầu đang chờ và Assignment tạo submission round mới, giữ nguyên bài cũ. Học sinh và giáo viên xem được lịch sử lượt cũ/mới, trạng thái và lý do redo cạnh activity.
- `Create here` saves the asset and Draft attachment in the same transaction. Replacing a Published attachment uses expected state/CAS; inherited classes or per-allocation overrides are handled separately, and redo/notifications go only to affected destinations.

## Version legacy

`roadmapVersionId` và version history chỉ được giữ để đọc dữ liệu cũ. Không dùng chúng để giao roadmap mới, chuyển lớp hoặc khôi phục graph cũ. Allocation mới và cũ đều đọc Published hiện hành. Khi lịch sử legacy thiếu bằng chứng, hiển thị nguồn legacy và không suy diễn nội dung snapshot. Bài làm cũ tiếp tục được xem từ snapshot/result thật đã lưu, không cần mở lại toàn bộ graph cũ.
