# Prompt cho Astra đối chiếu repo và lập Plan triển khai MeMap

Hãy đọc tài liệu nghiệp vụ, đối chiếu với mã nguồn MeMap và lập Plan triển khai. **Giai đoạn này chỉ phân tích và lên kế hoạch, chưa code.**

Repo:
`D:\MeMap\memap-org-all-repo`

Tài liệu:
`D:\MeMap\memap-org-all-repo\docs\business\MEMAP_FEATURES_BUSINESS_REQUIREMENTS.md`

## 1. Phạm vi

- Dùng tám nhóm chức năng F01–F08 trong tài liệu làm phạm vi nghiệp vụ gốc.
- Mục 11 là các chi tiết chưa chốt. Không tự biến giả định thành quyết định đã được tôi xác nhận.
- Mục 12 là đề xuất tùy chọn. Để riêng, **không đưa vào phạm vi bắt buộc, điều kiện nghiệm thu hoặc phụ thuộc bắt buộc** nếu chưa được tôi đồng ý.
- Không chuyển những chức năng vốn thuộc DOCX gốc thành tùy chọn chỉ vì khó triển khai.
- Giữ thiết kế vừa đủ để đáp ứng yêu cầu; chưa tự bổ sung chức năng, quy trình hoặc microservice mới.

## 2. Đối chiếu repo

Đọc hướng dẫn repo nếu có, sau đó kiểm tra các thành phần frontend, backend, dữ liệu và cấu hình liên quan.

Với từng nhóm F01–F08, xác định:

- Đã có phần nào có thể tái sử dụng?
- Phần nào có nhưng chưa đáp ứng đúng nghiệp vụ?
- Phần nào còn thiếu?
- Phần nào chưa đủ bằng chứng để kết luận?

Dẫn đường dẫn file và vị trí mã nguồn quan trọng để giải thích nhận định. Phân biệt rõ chức năng được mô tả trong docs, chức năng có mã xử lý và chức năng đã được kiểm chứng hoạt động. Không coi việc có giao diện hoặc endpoint là bằng chứng toàn bộ luồng đã hoàn thiện.

## 3. Lập Plan

Trình bày các phần sau:

1. **Hiện trạng:** bảng đối chiếu F01–F08 và khoảng thiếu so với yêu cầu.
2. **Điểm cần chốt:** các câu hỏi nghiệp vụ thực sự ảnh hưởng đến thiết kế. Với điểm chưa có câu trả lời, ghi rõ giả định tạm thời và ảnh hưởng; vẫn lập kế hoạch cho phần có thể xác định.
3. **Hướng thiết kế:** luồng sử dụng, quyền truy cập, dữ liệu cần bổ sung/thay đổi và cách tích hợp với thành phần đang có. Chưa cần viết mã.
4. **Các giai đoạn triển khai:** sắp xếp theo phụ thuộc, chỉ rõ mục tiêu và kết quả sử dụng được sau mỗi giai đoạn.
5. **Đầu việc cụ thể:** gắn với F01–F08, thành phần/file dự kiến tác động, phần tái sử dụng, phụ thuộc và tiêu chí hoàn tất.
6. **Dữ liệu và môi trường:** nhu cầu chuyển dữ liệu cũ, dữ liệu demo, service/cấu hình cần thiết; đặc biệt lưu ý thay chỉnh sửa realtime bằng quản lý phiên bản mà vẫn giữ khả năng chỉnh sửa, lưu và dữ liệu hiện có.
7. **Kiểm thử và nghiệm thu:** các luồng chính, kiểm tra quyền và hồi quy cần thực hiện khi triển khai.
8. **Đề xuất tùy chọn:** nếu cần nhắc tới mục 12, đặt ở phần riêng và ghi rõ chưa đưa vào phạm vi triển khai.

Nêu rủi ro hoặc đánh đổi khi chúng ảnh hưởng trực tiếp đến yêu cầu. Không tự đặt ngưỡng điểm, lịch nhắc, cách duyệt thành viên hoặc quy tắc học tập mà tài liệu chưa chốt.

## 4. Giới hạn của lượt làm việc này

Chỉ đọc, phân tích và trả Plan trong chat. Chưa sửa mã nguồn, cấu hình, dữ liệu; chưa chạy migration, seed hoặc thay đổi trạng thái các service. Chưa triển khai bất kỳ đầu việc nào cho đến khi tôi duyệt Plan.
