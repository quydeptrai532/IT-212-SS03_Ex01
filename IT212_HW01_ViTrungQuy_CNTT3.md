1. Đáp án lựa chọn
Phương án B là đáp án chính xác và tối ưu nhất.

2. Phân tích chi tiết tại sao Phương án B tối ưu nhất
Phương án B đã vận dụng xuất sắc và đầy đủ mô hình 5 thành phần cốt lõi (Role - Goal - Context - Constraint - Format) để điều hướng AI. Sự xuất hiện cụ thể của từng thành phần như sau:

Role (Vai trò): "Hãy đóng vai trò là một Java Developer chuyên nghiệp."

Tác dụng: Thiết lập chuyên môn cho AI. Khi được gán vai trò này, AI sẽ tự động áp dụng các tiêu chuẩn code (Clean Code, nguyên tắc SOLID, cách cấu trúc code của một kỹ sư có kinh nghiệm) thay vì viết code sơ sài như người mới học.

Goal (Mục tiêu): "Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."

Tác dụng: Xác định rõ ràng và trực diện hành động mà AI cần thực hiện (tạo class nào, hàm nào để làm gì).

Context (Bối cảnh): "Dự án sử dụng Spring Boot 3.x và Java 17."

Tác dụng: Cung cấp môi trường công nghệ. Điều này cực kỳ quan trọng vì Spring Boot 3.x có những thay đổi lớn so với 2.x (ví dụ: chuyển từ javax sang jakarta), và Java 17 hỗ trợ các cú pháp mới (như record, var, text blocks). Có bối cảnh, AI sẽ sinh code tương thích hoàn toàn, không bị lỗi phiên bản.

Constraint (Ràng buộc): "Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."

Tác dụng: Giới hạn không gian sáng tạo của AI, bắt buộc AI phải sử dụng đúng tên hàm, đúng tên Exception và đúng thư viện mà hệ thống hiện tại của bạn đang quy định, giúp code sinh ra có thể ghép nối (tích hợp) ngay vào dự án mà không cần sửa lại tên biến hay logic.

Format (Định dạng): "Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."

Tác dụng: Quy định cách AI trả về kết quả. Nhờ vậy, AI sẽ không luyên thuyên giải thích dông dài mà tập trung xuất ra một khối code chuẩn, đồng thời giải thích trực tiếp trong code bằng tiếng Việt theo đúng yêu cầu.

3. Phân tích tại sao các phương án còn lại chưa đạt chuẩn
Phương án A
"Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

Các thành phần bị thiếu: Thiếu hoàn toàn Role, Context, Format và một phần lớn Constraint.

Hệ quả:

Vì không có Context (phiên bản Java/Spring Boot), AI có thể sinh ra code cũ (Java 8, Spring Boot 2.x) dẫn đến lỗi thời.

Vì không có Constraint chi tiết, AI sẽ tự bịa ra cách kiểm tra email hoặc tự đặt tên Exception chung chung (như RuntimeException, IllegalArgumentException thay vì DuplicateEmailException).

Thiếu Format khiến AI có thể trả lời bằng tiếng Anh, không có chú thích, hoặc sinh ra định dạng lộn xộn khó đọc.

Phương án C
"Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

Các thành phần bị thiếu: Thiếu Role, Context (chỉ nói Spring Boot chung chung), thiếu một số Constraint quan trọng (như mã hóa mật khẩu) và Format chưa chi tiết (không yêu cầu chú thích tiếng Việt).

Hệ quả:

Sự thiếu hụt Constraint về mật khẩu sẽ dẫn đến một lỗ hổng bảo mật nghiêm trọng: AI có thể lưu mật khẩu dạng plain-text (chữ trắng) vào thẳng Database.

Không có Role, chất lượng code trả về chỉ ở mức cơ bản, có thể thiếu các annotation quan trọng của Spring (như @Service, @Transactional, @Autowired).

Dù có Format nhưng quá sơ sài, người dùng sẽ phải tự đọc hiểu code hoặc mất thêm một lượt prompt để yêu cầu AI giải thích lại bằng tiếng Việt.
