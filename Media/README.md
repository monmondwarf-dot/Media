# Đội agent quản lý kênh cá nhân — Claude Code

## Cấu trúc
```
kenh-ca-nhan/
├── CLAUDE.md                  ← Channel Manager (vai trò của phiên Claude Code chính)
├── channel/
│   ├── profile.md             ← ĐIỀN ĐẦU TIÊN: hồ sơ kênh
│   ├── ideas-bank.md          ← ngân hàng ý tưởng
│   ├── calendar.md            ← lịch nội dung + trạng thái
│   ├── tasks.md               ← bảng giao việc
│   └── lessons.md             ← bài học tích lũy
├── content/<ngày>-<slug>/     ← mỗi video: research, script, visual, metadata, review
├── data/
│   ├── analytics/             ← BẠN đặt file CSV/XLSX xuất từ YouTube/TikTok Studio vào đây
│   └── comments/              ← BẠN dán/xuất bình luận vào đây
├── reports/                   ← strategy, weekly, analytics, community
└── .claude/
    ├── agents/                ← 6 agent con
    └── skills/                ← 10 skill
```

## Cài đặt
1. Giải nén, mở terminal trong thư mục `kenh-ca-nhan`, chạy `claude`.
2. Gõ `/agents` để kiểm tra 6 agent con đã được nhận.
3. Điền `channel/profile.md` (hoặc nói với Claude: *"Bắt đầu khởi động kênh"*, Manager sẽ hỏi bạn từng phần).

> Nếu thêm/sửa file agent hoặc skill khi Claude Code đang chạy, hãy khởi động lại phiên để nạp lại.

## Câu lệnh thường dùng
| Bạn gõ | Việc xảy ra |
|---|---|
| `Bắt đầu khởi động kênh` | Hỏi thông tin → chiến lược → kế hoạch tuần 1 |
| `/channel-strategy` | Lập/điều chỉnh chiến lược quý |
| `/weekly-planning` | Lên kế hoạch tuần và giao việc |
| `/content-review content/2026-12-05-abc` | Duyệt nội dung một video |
| `/weekly-report` | Báo cáo tuần |
| `Tìm thêm 10 ý tưởng cho pillar X` | Manager giao research-agent |
| `Viết kịch bản cho video abc` | Manager điều phối research → script → review |
| `Tôi vừa quay xong video abc` | Manager giao visual + SEO song song |
| `Phân tích video abc sau 48h` | Manager giao analytics-agent (cần file trong data/analytics/) |

## Lưu ý
- **Subagent không gọi được subagent khác.** Manager phải là phiên chính, vì vậy vai trò Manager nằm trong `CLAUDE.md`, không nằm trong `.claude/agents/`.
- Agent không xem được video và không đăng nhập vào nền tảng. Bạn cung cấp số liệu và bình luận bằng file xuất, và tự đăng video.
- Lần đầu agent dùng web search, ghi file hay chạy Python, Claude Code sẽ hỏi quyền. Bạn có thể chọn cho phép luôn những quyền bạn thấy ổn (lưu trong `.claude/settings.local.json`).
- Muốn đổi model cho agent: sửa dòng `model:` trong file agent (`opus` / `sonnet` / `haiku` / `inherit`).
- Muốn thêm agent (ví dụ Editor dựng video, Sponsorship): copy một file trong `.claude/agents/`, sửa `name`, `description`, nội dung, rồi thêm vào bảng "Đội ngũ" trong `CLAUDE.md`.
