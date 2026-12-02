# Hợp đồng metrics vận hành Admin

Change: `admin-p1-operations-catalog-support-and-observability`.

Mỗi endpoint dưới đây chỉ dành cho ADMIN, trả số đếm từ service sở hữu dữ liệu, có `asOf` và `status`. Các số liệu dashboard không lấy từ số hàng của trang list.

| Service | GET | Chỉ số và nguồn |
| --- | --- | --- |
| Profile | `/profile/admin/operations/metrics` | User theo trạng thái; invitation PENDING chưa hết hạn và EXPIRED (gồm PENDING đã quá hạn); email delivery có lastError khác null từ bảng bền vững (đang retry hoặc lỗi gửi). |
| Roadmap | `/roadmap/api/admin/operations/metrics` | Roadmap chưa xóa theo PUBLIC/khác PUBLIC; Excel import job FAILED từ collection bền vững. |
| Storage | `/storage/file/admin/operations/metrics` | Tổng usedStorage, maxStorage, fileCount và số roadmap chưa có quota từ `roadmap_storage`. |
| Payment | `/payment/api/v1/admin/operations/metrics` | Payment order PENDING và REVIEW_REQUIRED từ collection order. |

Envelope Profile/Roadmap/Storage dùng trường `result`; Payment dùng `data`. Tất cả đều có thể bao bởi gateway. Chỉ số lỗi job được đánh dấu không khả dụng tại Payment và Storage vì hiện không có persistent job ledger ở hai service này; không được hiển thị thành 0.

## Đáp ứng lỗi từng nguồn

Frontend gọi bốn service độc lập. Lỗi một request không che các nguồn còn lại; mỗi thẻ hiển thị trạng thái và thời điểm nhận dữ liệu riêng. Các thẻ hỗ trợ dùng URL filter phù hợp để mở danh sách nguồn.

## Giới hạn số liệu

- Invitation pending là trạng thái PENDING có thời điểm hết hạn sau thời điểm chụp. Expired gồm status EXPIRED và PENDING có expiresAt trước thời điểm chụp; list API đã dùng cùng quy tắc cho hai filter.
- Roadmap private count gộp mọi scope khác PUBLIC; filter PRIVATE trong màn tìm kiếm dùng cùng quy tắc.
- Storage quota là tổng counter theo roadmap. File dùng chung có thể được tính trong attribution của nhiều roadmap; đây là quota ledger, không phải kích thước unique vật lý của object.
- Payment không giữ lịch sử chạy reconciliation như một job record; REVIEW_REQUIRED là trạng thái order bền vững, còn số lỗi job trả UNAVAILABLE.
