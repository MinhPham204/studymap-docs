# UC25 — Quản lý tài liệu học tập theo node

```mermaid
sequenceDiagram
    autonumber
    actor Teacher as Teacher
    participant Editor as memap-frontend Editor
    participant Hocuspocus as Hocuspocus/Yjs
    participant Roadmap as roadmap-service
    participant Storage as storage-service
    participant Learner as Learner/roadmap reader

    Teacher->>Editor: Chọn Topic hoặc Resource node
    Teacher->>Editor: Thêm/sửa/gỡ/sắp thứ tự tài liệu
    Editor->>Storage: Upload file (nếu tài liệu là file)
    Storage-->>Editor: fileId và access URL
    Editor->>Hocuspocus: Lưu node.resources trong Draft
    Hocuspocus->>Roadmap: Đồng bộ node document và checkpoint
    Roadmap-->>Editor: Xác nhận checkpoint bền vững
    Editor-->>Teacher: Draft đã lưu; người học vẫn thấy Published cũ

    Teacher->>Editor: Chủ động Publish checkpoint đã lưu
    Editor->>Roadmap: POST /api/roadmap/{roadmapId}/publish
    Roadmap-->>Editor: Published hiện hành đã thay nguyên tử
    Learner->>Roadmap: GET /api/roadmap/{roadmapId}/published
    Roadmap-->>Learner: Published nodes[].resources
    Learner->>Storage: Mở/tải file theo quyền hiện hành
    Storage->>Roadmap: Kiểm tra quyền file theo Draft/Published/evidence
    Roadmap-->>Storage: Cho phép hoặc từ chối
    Storage-->>Learner: Nội dung file hoặc lỗi quyền
```

Danh mục Resources đầu roadmap là phép chiếu chỉ đọc của Published hiện hành, nhóm theo node. Từ danh mục chọn node để điều hướng; chỉnh sửa diễn ra ở editor. Các endpoint REST legacy `/api/roadmap/{roadmapId}/resources` không còn được cung cấp.
