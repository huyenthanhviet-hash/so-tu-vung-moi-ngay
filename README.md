# Sổ từ vựng mỗi ngày

Bản sao mã nguồn của website học từ vựng IELTS, phiên bản 11/12/2026 · 12:00.

Link đang dùng: http://localhost:8000 (chạy máy chủ cục bộ theo hướng dẫn bên dưới)

## Trong thư mục có gì

| Tệp hoặc thư mục | Nội dung |
|---|---|
| `index.html` | Toàn bộ giao diện và chức năng của trang (HTML, CSS, JavaScript trong một tệp) |
| `lessons.json` | Danh sách sách và bài học: tên bài, sách, mục con (Listening Test 1, Reading Test 1, 2), số từ |
| `lessons/*.json` | Từ vựng của từng bài: từ, loại từ, phiên âm Anh Mỹ, nghĩa, ghi chú, từ đồng nghĩa, ví dụ và bản dịch, câu gốc trong bài đọc, đoạn, từ khó (`h`), chủ động hay thụ động (`a`) |
| `packs/*.json` | Từ vựng của 7 cuốn sách mới, mỗi cuốn một tệp, chia theo Unit: English Vocabulary/Phrasal Verbs/Idioms/Collocations in Use Intermediate, Destination B1, B2, C1 & C2 |
| `readings/*.json` | Bài đọc, bài nghe, bài viết mẫu và bài nói mẫu song ngữ của từng bài, chia theo đoạn |

Các bài hiện có (ngoài 7 cuốn sách trong `packs/`, tổng cộng 333 Unit và khoảng 6.400 từ, cụm từ):

- Cambridge Vocabulary for IELTS: Bài 20 · The Arts
- IELTS Academic 20, Listening Test 1: Part 2 · Edelman Pottery; Part 3 · Loneliness
- IELTS Academic 20, Reading Test 1: The kākāpō; Reintroducing elms to Britain; How stress affects our judgement
- IELTS Academic 20, Reading Test 2: Manatees; Procrastination; Invasion of the Robot Umpires
- IELTS Writing Task 2: Wealth, health and happiness; Teenagers and technology in learning; Recruitment: innovation vs. teamwork; Contacting intelligent life in space
- IELTS Speaking Part 2: Describe a city you like to visit · Hanoi
- IELTS Speaking Part 1, 2, 3 và SPEAKING IELTS FIGHTER: từ vựng theo chủ đề, câu hỏi và câu trả lời mẫu song ngữ
- English Idioms in Use · Advanced: 60 Unit, 480 thành ngữ

## Tiến độ học không nằm trong file này

Mức nhớ, lịch ôn, từ gắn sao, từ đã sửa hoặc đã xóa và checklist được lưu theo tài khoản Claude của bạn, không nằm trong mã nguồn. Khi mở trang ở link trên, tiến độ vẫn còn nguyên.

## Mở thử trên máy tính

Cần cài Python. Mở cửa sổ lệnh trong thư mục này rồi chạy:

```
python -m http.server 8000
```

Sau đó mở trình duyệt vào `http://localhost:8000`.

Khi chạy ngoài Claude, các phần dùng tài khoản Claude sẽ không hoạt động: đồng bộ tiến độ giữa các thiết bị, tra nghĩa từ bất kỳ trong Reading và nhận giọng nói. Tiến độ khi đó chỉ lưu trong trình duyệt của máy đang dùng. Các phần còn lại vẫn dùng bình thường: thẻ ghi nhớ, trắc nghiệm, điền từ, ghép cặp, nghe và viết, Việt → Anh, danh sách từ, bài đọc song ngữ và phát âm.

Không mở trực tiếp `index.html` bằng cách bấm đúp, vì trình duyệt sẽ chặn việc đọc các tệp `.json`.

## Thay đổi trong bản 11/12

- Sửa thanh thẻ bị cắt chữ (“Học qua Speakin”): trên máy tính các thẻ tự xuống dòng.
- Thẻ mới **★ Từ gắn sao**: lộ trình 6 bước cho từng từ gắn sao, số lần trả lời, dạng bài đã làm, lần ôn tới, số lượt ôn còn thiếu và ngày dự kiến thuộc, lịch 14 ngày.
- Thẻ mới **🎮 Trò chơi**: Bắn chữ và Zombie tấn công, 10/15/20 từ mỗi ván, có gợi ý (dùng gợi ý thì từ về “Chưa nhớ”), bảng từ sau mỗi ván.
- Thêm 7 cuốn sách. Câu bài tập điền từ trong sách được dùng làm câu cho dạng Điền từ vào câu; câu nào đáp án không khớp thì bỏ qua.
