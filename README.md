# Tester Lab V16

Website học Manual Tester Intern: 18 bài chính, SQL/Git, 360 câu luyện tập, 5 Mini Test (20 trắc nghiệm + 5 tự luận mỗi đề), Final Test (50 + 10). Có ví dụ và 8 bài tự luyện theo tài liệu Kiến thức nền cho Manual Tester.

## Sử dụng
- Website: https://tester-lab.onrender.com/?v=16
- Học lý thuyết, luyện trắc nghiệm từng câu, ôn tự luận và làm bài kiểm tra.
- AI chấm tự luận theo thang 10, trả nhận xét và đáp án tham khảo. Nhập mã truy cập riêng; tùy chọn ghi nhớ phiên 30 ngày.
- Bài làm lưu trong bộ nhớ trình duyệt, không đồng bộ giữa thiết bị. V16 dùng bộ đề mới; tiến độ bài học được giữ, bài kiểm tra mới bắt đầu lại.

## Cấu trúc
- `index.html`: giao diện, ngân hàng kiến thức, câu hỏi, bài tập, SQL/Git/Jira mô phỏng.
- `ai-server.mjs`: Node.js HTTP API chấm bài qua Gemini; xác thực phiên, giới hạn yêu cầu và kiểm tra cấu trúc điểm.

## Chạy và triển khai
Cần Node.js 22 trở lên cho backend. Frontend là website tĩnh, không cần npm install. Có thể dùng máy chủ tĩnh để mở index.html; SQL cần tải sql.js từ CDN. Git/Jira trong web là mô phỏng, không kết nối Git/GitHub/Jira thật.

Trên Render:
1. Static Site: branch main, publish directory `.`, không cần build.
2. Web Service Node: build command `node --check ai-server.mjs`, start command `node ai-server.mjs`, health check `/healthz`.
3. Cấu hình Environment của Web Service: `GEMINI_API_KEY` (khóa Gemini của bạn), `GRADING_ACCESS_CODE` (mã riêng ít nhất 12 ký tự), tùy chọn `GEMINI_MODEL` (model được tài khoản hỗ trợ), `GRADING_SELF_TEST=0`.
4. Nếu triển khai tại URL khác, chỉnh `AI_URL` trong index.html và `origin` trong ai-server.mjs thành đúng URL backend/frontend tương ứng. Với frontend local, cần cấu hình origin phù hợp với máy chủ tĩnh local.
5. Kiểm tra `/healthz`, đăng nhập AI và chấm câu mẫu. Không đưa API key hoặc mật khẩu vào repository.

## Kiểm thử bản V16
Đã kiểm tra logic số lượng đề, ngân hàng MCQ không trùng nguyên câu, hiển thị bảng, 8 bài PDF, lưu trạng thái đề và tính điểm trong môi trường mô phỏng JS. Chưa kiểm thử toàn bộ AI live hoặc giao diện Safari iPhone. Hạn mức Gemini và độ trễ Render free phụ thuộc cấu hình; AI có thể chấm sai, nên đối chiếu yêu cầu và kết quả thực thi. Không nhập dữ liệu cá nhân hay bí mật vào bài làm gửi AI.
