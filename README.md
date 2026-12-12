# NIHONGO LEARNING SYSTEM

Hệ thống học **Từ vựng – Ngữ pháp – Kanji – Chia thể – Xây dựng câu tiếng Nhật** dành cho người Việt (JLPT N5–N1), định hướng **Mobile-first · Responsive · Offline-first · Data-driven**.

## Cấu trúc dự án

- `AI/` — Bộ 13 tài liệu Audit, Kiến trúc, Database, API, Learning/Conjugation Engine, Offline Sync, Testing và Roadmap.
- `shared/` (`@nihongo/shared`) — Nguồn chân lý chung cho TypeScript types, mã từ loại (POS) & bảng màu chuẩn, hằng số JLPT, trạng thái học và cấu hình ẩn/hiện.
- `backend/` (`@nihongo/backend`) — Node.js + Express + TypeScript + MySQL (`Router → Controller → Service → Repository → Model`), DTO validation (Zod), JWT Auth & RBAC, SQL migration runner.
- `frontend/` (`@nihongo/frontend`) — React + TypeScript/TSX + Vite + Tailwind CSS + PWA (`vite-plugin-pwa`) + IndexedDB (`Dexie`).

## Cài đặt nhanh (Phase 0 Foundation)

```bash
# 1. Cài dependencies cho toàn bộ workspaces
npm install

# 2. Cấu hình môi trường backend
cp .env.example backend/.env
# Cập nhật DB_USER / DB_PASSWORD / JWT secrets trong backend/.env

# 3. Tạo database MySQL (hoặc dùng Docker Compose dự phòng)
# Local MySQL: CREATE DATABASE IF NOT EXISTS nihongo_learning CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
# Hoặc Docker: docker compose up -d

# 4. Chạy migration
npm run db:migrate
# -- CREATE DATABASE IF NOT EXISTS nihongo_learning CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;


# 5. Kiểm tra chất lượng
npm run typecheck
npm run lint
npm run test
npm run build

# 6. Chạy development (backend :4000 + frontend :5173)
npm run dev
```

## Ghi công nguồn dữ liệu (License)

Nguồn dữ liệu JLPT chính dự kiến nhập ở Phase 1 là **OpenJLPT** (`https://github.com/evanclan/OpenJLPT`, giấy phép **CC BY-SA 4.0**), cùng các nguồn upstream theo `NOTICE.md` (JMdict & KANJIDIC2 từ EDRDG, danh sách JLPT cộng đồng của Jonathan Waller, câu ví dụ Tatoeba).
# hocmoi
