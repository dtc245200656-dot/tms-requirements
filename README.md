# tms-requirements
# TMS – Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án

- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Nhóm:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (lập kế hoạch ban đầu kết hợp Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu

- **NEED** → Milestone  
  Ví dụ: `NEED-01 – Tự động hóa đăng ký môn`
- **FEAT** → Issue loại Epic, gắn label `feature`
- **UC** → Issue gắn label `use-case`
- **SUPL** → Issue gắn label `non-functional`

### Trạng thái yêu cầu

| Cột trên Projects | Ý nghĩa |
| --- | --- |
| Backlog | Chưa được ưu tiên cho sprint hiện tại |
| In Analysis | BA đang phân tích |
| Specified | Đã có acceptance criteria |
| In Development | Developer đang phát triển |
| In Review | QA đang kiểm thử |
| Done | Đã hoàn thành và merge |

### Traceability

- Mỗi issue UC có task list liên kết tới FEAT và NEED tương ứng.
- Mỗi Pull Request (PR) cần nhắc tới ít nhất một issue liên quan.

### Liên kết nhanh

- [Kanban Board](DÁN_LINK_KANBAN_BOARD_VÀO_ĐÂY)
- [Issue Templates](DÁN_LINK_ISSUE_TEMPLATES_VÀO_ĐÂY)
