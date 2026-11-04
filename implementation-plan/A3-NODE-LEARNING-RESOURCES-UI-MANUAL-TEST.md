# A3 — kịch bản kiểm thử UI thủ công

Trạng thái lần apply: **NOT RUN**. Tệp này chuẩn bị để chủ dự án chạy sau; sự tồn tại của kịch bản không phải bằng chứng UI đã chạy.

## Chuẩn bị môi trường

- Dùng môi trường thử riêng với teacher, learner trong allocation, tài khoản ngoài lớp, và session ẩn danh.
- Tạo roadmap private có một node Resource và một allocation; tạo roadmap public riêng. Không dùng file hoặc dữ liệu thật.
- Chuẩn bị PDF, ảnh PNG, DOCX và URL HTTPS công khai; ghi lại `fileId`, `roadmapId`, node và allocation để đối chiếu.
- Mở DevTools Network và lưu các request/checkpoint/Publish cùng mã phản hồi.

## Teacher — editor Draft

1. Mở roadmap, chọn node Resource, mở **Add Resource**. Dùng Tab/Shift+Tab để đi qua nguồn file/URL, tiêu đề, kind, purpose, required và nút Upload/Add. Không dùng chuột; kiểm tra focus ring rõ và thứ tự focus hợp lý.
2. Thêm một PDF với `required=true`, `purpose=LESSON`; đợi trạng thái upload thành công. Thêm một URL HTTPS với `kind=REFERENCE`.
3. Sửa title inline và bỏ chọn Required. Đổi thứ tự hai tài nguyên bằng nút Move up/down; xác minh `order` đi theo thứ tự mới.
4. Gỡ URL khỏi Draft. Xác minh thay đổi đến Hocuspocus Draft/checkpoint, không có request ghi toàn bộ Draft qua REST. Tải lại trang trước Publish; xác minh title/required/order còn sau checkpoint.
5. Publish. Mở learner view và xác minh Published hiển thị PDF theo thứ tự mới; thay title thêm lần nữa trong Draft nhưng chưa Publish, xác minh learner vẫn thấy Published cũ.
6. Thử gỡ khỏi Draft tài nguyên đang có trong Published. Xác minh learner vẫn mở được Published hiện hành cho đến lần Publish kế tiếp.

## Learner, khách public và người ngoài

7. Với learner còn trong allocation của roadmap private, mở PDF Published và tải DOCX. Xác minh PDF/ảnh mở inline, DOCX tải xuống, URL ngoài mở tab mới và không chuyển qua storage.
8. Với khách ẩn danh, mở roadmap public và mở/tải file Published. Sau đó thử URL file chỉ nằm trong Draft; API phải từ chối và không trả bytes/metadata.
9. Với tài khoản ngoài roadmap private, thử access, download và info của Published file. Cả ba phải bị từ chối. Kiểm tra learner của allocation thứ hai không được truy cập file allocation thứ nhất nếu không phải thành viên.
10. Thu hồi membership allocation hoặc chuyển roadmap public thành private, refresh và thử lại. Quyền public phải bị thu hồi theo request kế tiếp.

## Giao diện và accessibility

11. Thử link HTTP không an toàn (`javascript:`), title rỗng, Upload khi chưa chọn file và lỗi mạng/quyền; xác minh có thông báo rõ và không ghi tài nguyên sai.
12. Chạy toàn bộ thao tác bằng keyboard; kiểm tra Escape đóng modal, focus không bị mất, checkbox có nhãn, nút đổi thứ tự có tên accessible và disabled ở đầu/cuối danh sách.
13. Kiểm tra màn rộng (>=1280px) và màn hẹp (360px), zoom 200%, loading/empty/error/denied. Không có tràn ngang hoặc control bị che.
14. Kiểm tra UI dùng Nunito và token/màu palette hiện có theo `memap-frontend/.github/instructions/typography.instructions.md` và `color-palette.instructions.md`; nội dung học dài dùng Noto Serif khi có renderer nội dung dài. Không chấp nhận màu/family tùy tiện, focus mờ hoặc chỉ phân biệt trạng thái bằng màu.

## Bằng chứng cần lưu

- Môi trường/version build và vai trò từng account (không lưu token/secret).
- Ảnh chụp editor/learner ở màn rộng và hẹp; kết quả keyboard/focus.
- Network request/response đã redact dữ liệu nhạy cảm; kết quả access/download/info cho allow/deny.
- Kết luận PASS/FAIL cho từng bước, lỗi baseline riêng. Chỉ đổi trạng thái tài liệu sang PASS sau khi người chạy thực hiện đủ các bước và lưu bằng chứng.
