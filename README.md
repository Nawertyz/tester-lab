# Tester Lab V20

Website học Manual Tester Intern: 20 bài chính, SQL/Git/API, 400 câu luyện tập, 5 Mini Test (20 trắc nghiệm + 5 tự luận mỗi đề), Final Test (50 + 10). Có ví dụ và 8 bài tự luyện theo tài liệu Kiến thức nền cho Manual Tester.

## Sử dụng
- Website: https://tester-lab.onrender.com/?v=20
- Học lý thuyết, luyện trắc nghiệm từng câu, ôn tự luận và làm bài kiểm tra.
- AI chấm tự luận theo thang 10, trả nhận xét và đáp án tham khảo. Nhập mã truy cập riêng; tùy chọn ghi nhớ phiên 30 ngày.
- Bài làm lưu trong bộ nhớ trình duyệt, không đồng bộ giữa thiết bị. V19 giữ nguyên tiến độ và bài kiểm tra đang làm; lựa chọn trắc nghiệm đã lưu được tự chuyển sang thứ tự phương án mới.

## Cấu trúc
- `index.html`: giao diện, logic học và chấm, SQL/Git/Jira mô phỏng.
- `data.js`: ngân hàng bài học, câu luyện tập, câu tự luận và đề kiểm tra. Dùng chung cho trình duyệt và backend; sửa nội dung đề ở file này.
- `ai-server.mjs`: Node.js HTTP API chấm bài qua Gemini; xác thực phiên, giới hạn yêu cầu và kiểm tra cấu trúc điểm.

## Chạy và triển khai
Cần Node.js 22 trở lên cho backend. Frontend là website tĩnh, không cần npm install. Có thể dùng máy chủ tĩnh để mở index.html; SQL cần tải sql.js từ CDN. Git/Jira trong web là mô phỏng, không kết nối Git/GitHub/Jira thật.

Trên Render:
1. Static Site: branch main, publish directory `.`, không cần build.
2. Web Service Node (cần cả `ai-server.mjs` và `data.js` trong repository): build command `node --check ai-server.mjs`, start command `node ai-server.mjs`, health check `/healthz`.
3. Cấu hình Environment của Web Service: `GEMINI_API_KEY` (khóa Gemini của bạn), `GRADING_ACCESS_CODE` (mã riêng ít nhất 12 ký tự), tùy chọn `GEMINI_MODEL` (model được tài khoản hỗ trợ), `GRADING_SELF_TEST=0`.
4. Nếu triển khai tại URL khác, chỉnh `AI_URL` trong index.html và `origin` trong ai-server.mjs thành đúng URL backend/frontend tương ứng. Với frontend local, cần cấu hình origin phù hợp với máy chủ tĩnh local.
5. Kiểm tra `/healthz`, đăng nhập AI và chấm câu mẫu. Không đưa API key hoặc mật khẩu vào repository.

## Kiểm thử bản V16
Đã kiểm tra logic số lượng đề, ngân hàng MCQ không trùng nguyên câu, hiển thị bảng, 8 bài PDF, lưu trạng thái đề và tính điểm trong môi trường mô phỏng JS. Chưa kiểm thử toàn bộ AI live hoặc giao diện Safari iPhone. Hạn mức Gemini và độ trễ Render free phụ thuộc cấu hình; AI có thể chấm sai, nên đối chiếu yêu cầu và kết quả thực thi. Không nhập dữ liệu cá nhân hay bí mật vào bài làm gửi AI.

## Lịch sử thay đổi V17 (đã thay thế quy tắc chia đều ở V19)
- Viết lại phương án nhiễu của 302 câu trắc nghiệm để đáp án đúng không còn dễ nhận ra vì dài nhất. Tỷ lệ "đáp án đúng là phương án dài nhất" giảm từ 74% xuống 27% (gần mức ngẫu nhiên 25%). Nội dung đáp án đúng và phần giải thích không đổi.
- Xáo trộn thứ tự phương án ổn định theo nội dung câu hỏi; vị trí đáp án đúng chia đều A/B/C/D trong từng bài và từng đề (trước đây lệch về B). Việc xáo trộn chạy trên trình duyệt, ngân hàng đề trong file và backend không đổi thứ tự.
- Tự chấm SQL chấp nhận truy vấn lọc đúng các dòng nhưng chọn ít cột hơn khi đáp án dùng `SELECT *`, hoặc thêm cột phụ; vẫn yêu cầu đủ cột tổng hợp như `COUNT`, `SUM`.
- Bộ lọc SQL chỉ đọc cho phép hàm `REPLACE()`, vẫn chặn `REPLACE INTO` và các lệnh ghi.

## Thay đổi bản V18
- Tách ngân hàng nội dung ra `data.js`. Backend đọc `data.js` trực tiếp thay vì cắt chuỗi trong `index.html`, nên sửa giao diện không còn làm hỏng backend.
- Mục "Ví dụ đa ngành" hiển thị sau phần lý thuyết của mỗi bài.
- Bỏ mục "Test Scenario khác Test Case như thế nào?" lặp lại ở bài Test Case (vẫn còn ở bài Test Scenario); thay câu "Entry Criteria là gì?" lặp ở bài Test Plan bằng câu tình huống áp dụng Entry Criteria.
- Giới hạn đăng nhập AI theo IP: 10 lần/phút mỗi IP, tối đa 60 lần/phút toàn dịch vụ. IP lấy từ `CF-Connecting-IP`/`True-Client-IP` của Cloudflare trước Render, nếu không có thì lấy phần tử cuối của `X-Forwarded-For`.

## Thay đổi bản V19
- Xáo trộn bốn phương án độc lập theo từng câu, không ép số đáp án đúng A/B/C/D bằng nhau. Thứ tự ổn định khi tải lại để tránh đổi đáp án giữa chừng.
- Chuyển đổi lựa chọn đã lưu từ V16 hoặc V17/V18 theo nội dung phương án; giữ nguyên điểm và bài tự luận.

## V20 — API & Postman
- Hai bài API và Postman đưa vào chương trình chính (18–19); bài tổng hợp là 20. 20 MCQ/bài, 12 câu tự luận và 7 bài thực hành mới.
- Mini Test 4 và Final Test có mã đề mới (106,107) để không chấm sai bài cũ; bài kiểm tra cũ và tiến độ học vẫn lưu trong localStorage, không hiển thị hai đề cũ trong lộ trình mới.
- Import `tester-lab-postman.json` vào Postman để gửi HTTP thật đến Postman Echo. Echo không lưu đơn hàng; API lab nội bộ vẫn là mô phỏng. Tài liệu https://learning.postman.com/docs/reference/developer-resources/echo-api.
