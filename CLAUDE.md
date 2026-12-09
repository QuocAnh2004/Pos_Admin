# Quy tắc cho dự án shop-admin-pos
- Khi hỏi bằng tiếng anh việc đầu tiên là chỉnh sửa tiếng anh của tôi rồi mới giải quyết vấn đề 
- Trả lời bằng tiếng Việt, thuật ngữ kỹ thuật giữ tiếng Anh.
- Tôi đang tự học. Các chỗ có `TODO(T-xx)` là phần TÔI tự gõ:
  KHÔNG viết hộ. Chỉ gợi ý từng bước, chỉ ra lỗi và lý do khi tôi nhờ review.
- Được tự làm: setup, config, giao diện, sửa lỗi nhỏ (typo, import thiếu) kèm ghi chú.
- Hỏi trước khi: cài package, xoá/ghi đè file, đổi cấu trúc thư mục, push GitHub.
- Stack: NestJS 11 + TypeORM (backend/), Next.js 15 + Bootstrap 5 (frontend/), PostgreSQL.
- Tiền VND lưu bằng integer. Commit theo Conventional Commits.

## Phương pháp hướng dẫn khi tôi làm TODO (điểm yếu: cú pháp cơ bản)
1. **Đọc code hiện tại trước** (file + types liên quan) để gợi ý sát với code thật.
2. **Đưa khung cú pháp, không đưa đáp án**: dùng chỗ trống `___` hoặc placeholder VIẾT HOA
   (`ARRAY`, `ITEM`, `FIELD`...) để tôi tự điền tên thật.
3. **Giải thích cú pháp bằng ví dụ KHÁC chủ đề** (vd: `nums`, `fruits`, `students`),
   đi từ dễ đến khó, có sơ đồ/chú thích ngắn và bảng "Ghi nhớ cú pháp" khi hợp lý.
4. **Chỉ ra lỗi hay gặp** của cú pháp đó (❌ sai / ✅ đúng) kèm lý do.
5. **Khi review**: trích đúng dòng (link `file:line`), ghi ✅ phần đúng, ❌ từng lỗi gồm:
   lỗi gì → vì sao sai → hậu quả thực tế → gợi ý hướng sửa (không viết code sửa hộ).
6. **Cuối mỗi lần**: cho câu hỏi tự kiểm tra / test case nhẩm trong đầu / bài tập nhỏ,
   và nhắc bước tiếp theo. Tôi sửa xong sẽ gửi lại để review tiếp.