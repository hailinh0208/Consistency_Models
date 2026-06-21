# Bài tập: Lựa chọn Consistency Model cho ứng dụng Mạng xã hội

> **Tình huống:** Thiết kế một ứng dụng mạng xã hội đơn giản gồm 5 tính năng: Đăng ký/Đăng nhập, Cập nhật Profile, Đăng bài viết, Bình luận, và Bộ đếm Like.

---

## 1. Đưa ra câu trả lời dựa trên khung tư duy: 5 câu hỏi cho mỗi tính năng

1. **Có ràng buộc duy nhất / bất biến phải luôn đúng không?** (username không trùng, không bán quá tồn kho) → thường là **Strong**.
2. **Nếu đọc nhầm dữ liệu cũ thì hậu quả tệ đến đâu?** Mất tiền / sai bảo mật → **Strong**. Chỉ xảy ra vấn đề về việc hiển thị → **Eventual**.
3. **Người dùng có cần thấy ngay thay đổi của *chính mình* không?** → **Read-your-writes**.
4. **Có quan hệ nhân–quả giữa các thao tác cần giữ đúng thứ tự không?** → **Causal**.
5. **Lượng ghi (write) lớn cỡ nào?** Rất lớn → nghiêng về store kiểu eventual để dễ scale.

---

## 2. Phân tích từng tính năng

### 2.1. Đăng ký / Đăng nhập

| Mục | Nội dung |
|---|---|
| **Mô hình** | Strong Consistency |
| **Công nghệ** | PostgreSQL / MySQL (ACID, ràng buộc `UNIQUE`) |

**Giải thích sự đánh đổi:**
Tính năng này dính cả câu hỏi 1 và 2. Username phải **duy nhất** — nếu hai người cùng đăng ký một username trên hai node khác nhau mà hệ thống chỉ eventual, cả hai có thể cùng thành công rồi mới phát hiện trùng. Ràng buộc duy nhất đòi hỏi các node phối hợp, tức là Strong. Ngoài ra đây còn là vấn đề **bảo mật**: khi đổi mật khẩu, mật khẩu cũ phải ngừng hiệu lực *ngay lập tức ở mọi nơi*; đọc credential cũ là một lỗ hổng. Vì vậy ta chấp nhận độ trễ cao hơn để đổi lấy tính đúng đắn tuyệt đối.

---

### 2.2. Cập nhật Profile (tên, ảnh đại diện)

| Mục | Nội dung |
|---|---|
| **Mô hình** | Read-your-writes (biến thể, nghiêng eventual) |
| **Công nghệ** | PostgreSQL + read replicas cho metadata; ảnh đại diện lưu trên Object Storage (S3/MinIO) + CDN |

**Giải thích sự đánh đổi:**
Nếu người *khác* thấy avatar cũ của bạn trễ vài giây thì có sao không? → Hoàn toàn vô hại. Nhưng nếu *chính bạn* vừa đổi avatar mà tải lại trang vẫn thấy ảnh cũ thì sao? → Trông như lỗi, rất khó chịu. Vậy ta không cần Strong, chỉ cần **Read-your-writes**: bản thân thấy ngay, người khác eventual. Cách làm thực tế: sau khi user vừa ghi, cho session của họ đọc từ primary (hoặc cache đã cập nhật) trong một khoảng ngắn thay vì đọc từ replica có thể còn cũ.

---

### 2.3. Đăng bài viết (Post)

| Mục | Nội dung |
|---|---|
| **Mô hình** | Read-your-writes cho tác giả, lan truyền Eventual cho người theo dõi |
| **Công nghệ** | PostgreSQL + replicas (quy mô nhỏ) hoặc Cassandra (quy mô rất lớn) |

**Giải thích sự đánh đổi:**
Khi đăng bài, bạn cần thấy nó xuất hiện ngay trên trang của mình (read-your-writes). Nhưng việc người theo dõi thấy bài trễ vài giây là *bản chất* của feed mạng xã hội. Không có ràng buộc duy nhất, không liên quan tiền bạc, nên cái giá của vài giây trễ gần như bằng 0. Ta cố tình *không* chọn Strong để đổi lấy độ trễ ghi thấp và khả năng mở rộng. Bài viết gần như chỉ thêm-mới (append-only) nên rất hợp với các store kiểu eventual khi cần scale lớn.

---

### 2.4. Bình luận (Comment)

| Mục | Nội dung |
|---|---|
| **Mô hình** | Causal Consistency (kèm Eventual cho lan truyền) |
| **Công nghệ** | PostgreSQL (khóa ngoại `post_id`) hoặc Cassandra (mô hình theo partition key = `post_id`) |

**Giải thích sự đánh đổi:**
Về cơ bản comment giống post — lan truyền eventual là ổn. Nhưng có một quan hệ **nhân–quả** bắt buộc giữ đúng (câu 4): bình luận không được hiện ra *trước* bài viết mà nó thuộc về, và một reply không được hiện trước comment gốc. Nếu ai đó thấy reply "Đồng ý!" mà không thấy comment gốc thì vô nghĩa. Nếu để comment trong cùng store quan hệ với post (có khóa ngoại), thì DB tự đảm bảo "post tồn tại trước comment".

---

### 2.5. Bộ đếm Like (Like Count)

| Mục | Nội dung |
|---|---|
| **Mô hình** | Eventual Consistency |
| **Công nghệ** | Cassandra (counter column) hoặc Redis (`INCR`) rồi định kỳ ghi xuống DB chính |

**Giải thích sự đánh đổi:**
Không ai bận tâm bài viết hiện 1.000 hay 1.001 like trong vài giây — con số tức thời chính xác là *không quan trọng*. Quan trọng hơn: like là tác vụ **ghi cực nhiều** (bài viral nhận hàng nghìn like/giây). Bắt Strong sẽ giết chết hiệu năng và tính sẵn sàng. Cứ để con số hội tụ dần, xấp xỉ là đủ.

**Điểm tinh tế:** Nên tách tính năng làm hai phần với yêu cầu khác nhau:
- **Tổng số like** → Eventual (như trên).
- **"Tôi đã like bài này chưa"** (trạng thái của riêng tôi) → Read-your-writes, để khi bấm tym thì trái tim đỏ lên *ngay* cho chính mình.

Ngoài ra, thao tác like nên **idempotent** (bấm hai lần = một like) để khi đồng bộ không bị đếm trùng.

---

## 3. Bảng tổng kết

| Tính năng | Mô hình | Lý do cốt lõi | Công nghệ |
|---|---|---|---|
| Đăng ký / Đăng nhập | **Strong** | Username duy nhất + bảo mật credential, không được đọc stale | PostgreSQL (ACID, UNIQUE) |
| Cập nhật Profile | **Read-your-writes** | Chính chủ phải thấy ngay; người khác trễ chút vô hại | Postgres + replica; ảnh lên S3/CDN |
| Đăng bài viết | **Read-your-writes** (lan truyền eventual) | Tác giả thấy ngay; follower trễ vài giây là bản chất feed | Postgres+replica (nhỏ) / Cassandra (lớn) |
| Bình luận | **Causal** (+ eventual) | Comment phải hiện sau post; reply sau comment gốc | Postgres (khóa ngoại) / Cassandra theo post_id |
| Đếm Like | **Eventual** | Đếm xấp xỉ là đủ; ghi cực nhiều, cần scale & sẵn sàng | Cassandra counter / Redis INCR |
