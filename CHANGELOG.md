# Lịch sử phiên bản BGTube

## v0.7.0

### Tính năng mới & Cải tiến
- **Hỗ trợ Android Auto trên màn hình ô tô**:
  - Giao diện Trang chủ thiết kế riêng cho màn hình xe hơi với lưới video 16:9 cỡ lớn, đầy đủ các mục **Trang chủ**, **Lịch sử**, **Danh sách phát**, **Offline**, công tắc **Ẩn Shorts**, hàng **Chip chủ đề** và **Tìm kiếm** (hỗ trợ giọng nói).
  - **5 chế độ khung phát video linh hoạt** (**Toàn màn hình**, **Trái**, **Phải**, **Trên**, **Dưới**) chuyển đổi mượt mà không tải lại video, kèm thanh điều khiển **HUD cỡ lớn dễ bấm** (thanh tua dày, `-10s/+10s`, tốc độ, chất lượng, hẹn giờ tắt, tự phát tiếp, tự ẩn sau 6 giây) và nút **`✕ Đóng`** thoát trình phát về Trang chủ.
  - **Hỗ trợ Coolwalk chạy song song Google Maps**: giữ thẻ điều khiển **BGTube** ở ô bên phải khi dẫn đường và đồng bộ phím điều khiển trên vô lăng.
  - **Chế độ Trẻ em (Kid Mode) đầy đủ trên ô tô**: bật nhanh trên thanh trên cùng, hiển thị thời gian xem còn lại, lọc kênh cho phép & khóa tìm kiếm đồng bộ với điện thoại, màn hình khóa hết giờ/giờ ngủ và bàn phím **PIN phụ huynh 6 số** cỡ lớn.
- **Tự động bỏ qua đoạn Nhà tài trợ**:
  - Tự động tua qua đoạn quảng cáo nhà tài trợ trong video (mặc định bật, có công tắc bật/tắt trong **Cài đặt**), **giữ nguyên hoàn toàn phần intro và đoạn mở đầu MV ca nhạc**.
  - Hiển thị **vạch màu xanh lá** đánh dấu đoạn nhà tài trợ trực tiếp trên thanh tiến trình (Điện thoại, Android TV, Ô tô và Android Auto), kèm nút **`Hoàn tác`** trên thông báo để quay lại ngay nếu muốn xem tiếp.
  - Hỗ trợ nhận diện thêm các **chương video (Chapters)** có tiêu đề *Nhà tài trợ / Tài trợ / Sponsor* cho các video Việt Nam chưa có dữ liệu cộng đồng.
- **Làm sạch trải nghiệm mở app lần đầu & Lọc nội dung an toàn**:
  - Chủ động hiển thị **Trang chủ sạch theo chủ đề của BGTube** ở lần mở đầu tiên sau khi cài mới (khi chưa đăng nhập), tự quay về trang chủ bình thường từ lần mở thứ 2 trở đi và không ảnh hưởng người dùng nâng cấp; bổ sung tùy chọn **"Luôn dùng Trang chủ sạch BGTube"** trong Cài đặt.
  - Bật mặc định **Ẩn Shorts** cho người dùng cài mới (giữ nguyên cài đặt của người dùng cũ) và tăng cường lọc Shorts trên Android TV / ô tô.
  - Bổ sung tùy chọn **Lọc nội dung an toàn** (mặc định bật cho cài mới, có công tắc bật/tắt trong Cài đặt) giúp hạn chế video nhạy cảm/18+.
- **Mặc định chặn mục Chơi game (Playables)**:
  - Ẩn và ngăn mở kho mini-game trực tuyến bên trong ứng dụng trong khi vẫn xem video Gaming bình thường (mặc định bật, có công tắc bật/tắt trong Cài đặt).
- **Sửa lỗi Phụ đề (CC) & Hình trong hình (PiP)**:
  - Khắc phục triệt để lỗi bấm đổi ngôn ngữ phụ đề hoặc bật dịch tự động bị tự tắt (*"Subtitles/CC turned off"*).
  - Khắc phục lỗi video bị dừng ngay khi thu nhỏ ra PiP và lỗi bấm Phát lại chỉ chạy vài giây rồi tự dừng; đảm bảo bấm **`X`** đóng PiP dừng sạch và vẫn tôn trọng hết giờ Chế độ Trẻ em / hẹn giờ tắt / phát trên ô tô.

## v0.6.2

### Tính năng mới & Cải tiến
- **Nâng cấp toàn diện quản lý & giao diện Danh sách phát (Playlist)**:
  - Hỗ trợ **đổi tên danh sách phát** và **sắp xếp lại thứ tự bài** trong Chi tiết Playlist (bật chế độ *Sắp xếp* để kéo-thả hoặc bấm nút lên/xuống tiện lợi trên màn hình ô tô/tablet).
  - Nâng cấp hộp thoại **+ Thêm video vào playlist**: chọn/bỏ chọn trực tiếp tại chỗ không nhấp nháy, giữ nguyên vị trí cuộn, có ô tìm kiếm và lọc nhanh (*Tất cả / Đã lưu / Đã tải*).
  - Hiển thị **ảnh bìa đại diện từ bài đầu tiên** cho từng Playlist (bao gồm thẻ Playlist trên Android TV).
  - Đồng bộ giao diện Sáng/Tối gọn gàng hơn cho các bảng hàng đợi khi đang phát (1 hàng điều khiển gọn, nút **Thu gọn** trên màn hình dọc) và tự cập nhật hàng đợi đang phát khi chỉnh sửa trong Thư viện.
- **Sửa lỗi lưu nhầm tiêu đề khi bấm Lưu video nhanh**: Tự động lấy đúng tiêu đề video từ trang phát và tự phục hồi tiêu đề thật cho các video từng lưu thiếu tên khi mở xem lại.

## v0.6.1

### Tính năng mới & Cải tiến
- **Chống giật video trên TV Box & máy đời cũ**: Tự động nhận diện phần cứng để chặn các định dạng video không có giải mã phần cứng (như AV1), đồng thời bổ sung công tắc **Ưu tiên H.264** kèm chú thích chi tiết trong **Cài đặt → Chất lượng video**.
- **Hỗ trợ kênh thử nghiệm (Beta) song song**: Cho phép cài đặt và nhận cập nhật riêng cho bản BGTube Beta song song cùng bản chính thức trên cùng thiết bị.

## v0.6.0

### Tính năng mới & Cải tiến
- **Giao diện mới gọn đẹp hơn trên cả Nền sáng & Nền tối**: Làm mới toàn bộ mục **Cài đặt**, **Thư viện đã lưu** và **Thống kê** giúp nhìn thoáng, rõ chữ và dễ thao tác hơn.
- **Bật/tắt nhanh ngay đầu Cài đặt**: Thêm 4 nút tiện ích (*Giao diện tối, Ẩn Shorts, Tự động PIP, Hẹn giờ tắt*) và sắp xếp lại các mục cài đặt gọn gàng, dễ tìm hơn.
- **Nâng cấp tạo Biểu tượng màn hình chính**: Gọn trong 1 màn hình, hỗ trợ **phóng to, thu nhỏ và kéo chỉnh vị trí ảnh** trực tiếp khi chọn ảnh mới.
- **Thêm nút Chia sẻ dưới video**: Bấm là gửi nhanh link video sang Zalo, Messenger, Facebook... hoặc sao chép link ngay lập tức; sắp xếp 4 nút thao tác gọn thành 2 hàng cân đối trên điện thoại.
- **Xem video mượt mà, gọn mắt hơn**: Bấm vào link video hoặc kênh bất kỳ sẽ mở thẳng trong BGTube; xem **Mô tả** và **Bình luận** rõ ràng hơn.

## v0.5.0

### Tính năng mới & Cải tiến
- **Hỗ trợ Android TV / Google TV (chung 1 tệp APK cho Điện thoại, Ô tô/Tablet và TV)**:
  - Tự động nhận diện TV (hoặc bật thủ công trong **Cài đặt → Giao diện Android TV (5 nút)**) với giao diện tối ưu cho màn hình lớn, điều khiển gọn bằng remote 5 nút, hỗ trợ tìm kiếm giọng nói và đầy đủ **Chế độ Trẻ em (BGTube Kid)**.
- **Cải tiến giao diện mã PIN 6 số**:
  - Phân màu trực quan từng bước khi đổi mã PIN (**Vàng cam**: mã cũ · **Xanh dương**: mã mới · **Xanh lá**: xác nhận mã mới) và làm gọn bàn phím số dễ nhìn, dễ bấm hơn.

## v0.4.1

### Sửa lỗi & cải tiến
- **Khắc phục lỗi nút Phát/Tạm dừng giữa video không phản hồi sau khi quay lại từ màn hình chính**:
  - Sửa triệt để tình trạng khi tắt chế độ tự động PIP, vuốt ra màn hình chính để phát nền rồi mở lại ứng dụng thì nút Phát/Tạm dừng giữa video bị kẹt và bấm không có tác dụng.
  - Tự động đồng bộ lại trạng thái trình phát ngay khi trở về màn hình xem video để thao tác tạm dừng và phát tiếp luôn phản hồi tức thì.

## v0.4.0

### Tính năng mới nổi bật
- **Chế độ Trẻ em (BGTube Kid)** ngay đầu menu **Cài đặt**:
  - Tạo, chỉnh sửa và xóa nhiều hồ sơ riêng cho từng bé (tên gọi, năm sinh, biểu tượng đại diện) hoàn toàn riêng tư trên thiết bị.
  - Hỗ trợ 2 chế độ lọc độc lập: **Kênh cho phép** (chỉ xem video trong các kênh phụ huynh đã chọn, có sẵn danh sách kênh gợi ý theo độ tuổi, giao diện trang chủ riêng và danh sách xem tiếp an toàn) và **Chặn theo kênh** (tìm kiếm hoặc dán link để chặn sạch kênh không mong muốn khỏi Trang chủ, tìm kiếm và danh sách đề xuất).
  - Hỗ trợ **chặn video đích danh** (ưu tiên chặn cao nhất), chặn video ngắn (Shorts), giới hạn thời gian xem mỗi ngày và **Nhật ký & Thống kê xem của bé** theo Ngày / 7 ngày / 28 ngày.
  - Bảo vệ bật/tắt bằng **mã PIN 6 số**, kèm cơ chế hỗ trợ đặt lại mã PIN khi quên mật khẩu.
- **Sao lưu & Khôi phục toàn bộ dữ liệu (`.bgtube`)** trong **Cài đặt → Bộ nhớ & Hiệu năng**:
  - Sao lưu gọn toàn bộ video đã lưu, danh sách phát, lịch sử xem/tìm kiếm, thống kê, hồ sơ & danh sách kênh Trẻ em, cài đặt và biểu tượng màn hình chính vào 1 tệp duy nhất mà không cần tài khoản đăng nhập.
  - Hỗ trợ **Sao lưu ra tệp** hoặc **Sao lưu & Chia sẻ ngay** (gửi qua Zalo, Drive, máy mới hoặc màn hình ô tô), tùy chọn đặt **mật khẩu bảo vệ**.
  - Khi khôi phục, hiển thị bảng xem trước đầy đủ nội dung bản sao lưu để chọn **Gộp dữ liệu** hoặc **Ghi đè toàn bộ** (yêu cầu mã PIN phụ huynh khi chế độ Trẻ em đang bật).
- **Tạo biểu tượng màn hình chính tùy chỉnh (Shortcut)** trong **Cài đặt**:
  - Chọn ảnh bất kỳ từ thiết bị, đặt tên hiển thị tùy ý, xem trước trực tiếp (căn vừa hoặc lấp đầy khung) và ghim/cập nhật lối tắt mở ứng dụng ngay ngoài màn hình chính.

### Nâng cấp trải nghiệm xem video & Thuyết minh
- **Nâng cấp Thuyết minh video tải cuốn chiếu thông minh & giọng đọc tự nhiên hơn**:
  - Nạp nhanh đoạn mở đầu để phát gần như ngay lập tức, tự động tải nối tiếp mượt mà theo tiến độ xem; khi tua đến đoạn chưa tải sẽ tự tạm dừng kèm thanh tiến độ gọn để tải nhanh vùng quanh mốc tua rồi phát tiếp đúng vị trí; tua lùi phát lại ngay lập tức.
  - Cải thiện chất lượng giọng đọc tự nhiên hơn: lọc từ đệm ngập ngừng, chuyển đổi đơn vị/ký hiệu sang văn nói, ngắt nghỉ lấy hơi hợp lý, cắt khoảng lặng thừa và hạ/nâng âm lượng nền êm ái; hỗ trợ chọn **Giọng Nữ**, **Giọng Nam** chất lượng cao hoặc **Giọng Online**.
- **Hộp thoại Cài đặt phát video gọn gàng & đồng bộ tốc độ phát hai chiều**:
  - Gom menu bánh răng trình phát thành một hộp thoại căn giữa màn hình đồng nhất cho cả menu chính và các menu con (**Chất lượng**, **Tốc độ phát**, **Phụ đề**, **Bản âm thanh**), có nút quay lại ngay trong từng menu con.
  - Đồng bộ tốc độ phát hai chiều giữa trình phát và bảng **Cài đặt tốc độ** của BGTube (hỗ trợ cả tốc độ tùy chỉnh như `2.5×`).
- **Tối ưu giao diện màn hình ngang & màn hình xem video**:
  - Tinh chỉnh bố cục gọn đẹp khi xoay ngang (điện thoại, máy tính bảng, màn hình ô tô) cho chế độ Trẻ em, màn hình xem chia đôi (hỗ trợ vuốt xuống thu nhỏ ngay cột phát), tìm kiếm, mini-player và hộp thoại nhập mã PIN phụ huynh không cần cuộn.
  - Ẩn gọn các nút/thẻ quảng bá thừa, hiển thị rõ tên kênh cạnh ảnh đại diện và ẩn hoàn toàn video ngắn (Shorts) trên Trang chủ, trang xem, trang kênh và tìm kiếm khi bật **Ẩn video ngắn (Shorts)**.
- **Hoàn thiện phát danh sách Video đã lưu & quay về Trang chủ**:
  - Giữ cố định bố cục danh sách phát khi chuyển bài, tự động thoát hàng đợi cũ khi mở video khác, hỗ trợ xem đầy đủ danh sách kết hợp (Mix/Playlist) và quay về Trang chủ tức thì không phải tải lại từ đầu.

### Hiệu năng, bộ nhớ & sửa lỗi
- **Quản lý Bộ nhớ & Hiệu năng** trong **Cài đặt**:
  - Thêm tùy chọn **Tự dọn bộ nhớ đệm (> 100 MB)** (mặc định bật), hiển thị dung lượng bộ nhớ đệm hiện tại và nút **Dọn bộ nhớ đệm ngay** an toàn (không mất video đã tải, lịch sử hay cài đặt).
  - Tối ưu mạnh RAM/CPU khi sử dụng dài ngày, tăng độ mượt cuộn danh sách, tải ảnh thu nhỏ nhẹ băng thông hơn và rút gọn dung lượng bộ cài.
- **Màn hình thông báo mất mạng thân thiện**:
  - Hiển thị giao diện thông báo đồng bộ Sáng/Tối khi mất kết nối kèm nút **Thử lại** (tự tải lại khi có mạng), mở nhanh **Thư viện** offline và nút **Xem chi tiết** khi cần.
- **Sửa lỗi & hoàn thiện nhỏ**:
  - Khắc phục Trang chủ bị trống ở lần cài đặt đầu tiên (hiển thị ngay video gợi ý kèm thanh chủ đề 1 chạm).
  - Tự động mở bàn phím ngay khi chạm biểu tượng tìm kiếm.
  - Sửa lỗi nút Phát/Tạm dừng giữa màn hình không phản hồi sau khi thu nhỏ và mở lại video.
  - Bổ sung hộp thoại giải thích rõ ràng trước khi xin quyền Thông báo cho thanh điều khiển phát trên màn hình khóa.

## v0.3.0

### Tính năng & cải tiến mới
- **Giao diện Cài đặt mới, gọn đẹp và dễ dùng bằng 1 tay**: Sắp xếp lại theo từng nhóm rõ ràng với nút bật/tắt trực quan, thao tác thoải mái ở nửa dưới màn hình.
- **Điều khiển phát nhạc tiện lợi trên màn hình khóa & tai nghe**: Hiển thị tên video, ảnh bìa cùng các nút chuyển bài trước/sau, tạm dừng ngay trên thanh thông báo, màn hình khóa, tai nghe Bluetooth và phím vô lăng.
- **Tự dừng khi rút tai nghe**: Tự động tạm dừng ngay khi rút tai nghe hoặc ngắt Bluetooth, tránh phát bất ngờ ra loa ngoài.
- **Vuốt chỉnh sáng/âm lượng & Khóa chạm toàn màn hình**: Khi xem toàn màn hình, vuốt dọc bên trái để chỉnh độ sáng, bên phải để chỉnh âm lượng; thêm nút khóa chạm để tránh bấm nhầm khi nằm xem hoặc đưa trẻ nhỏ xem.
- **Chủ động bật/tắt theo nhu cầu**: Thêm mục **Điều khiển & Thông báo** trong Cài đặt để bạn tùy ý bật/tắt từng tính năng trên.
- **Xem nhanh điểm mới & Lịch sử phiên bản**: Hiện tóm tắt tính năng mới 1 lần sau khi cập nhật và cho phép xem lại lịch sử các phiên bản ngay trong Cài đặt.
- **Không còn phát chồng tiếng với ứng dụng khác**: Tự động tạm dừng gọn gàng khi bạn mở nhạc/video ở ứng dụng khác hoặc khi có cuộc gọi đến.

## v0.2.1

### Thay đổi chính
- **Khắc phục lỗi phát nền mượt mà hơn**:
  - Sửa lỗi thanh tiến trình video bị phát lại từ `0s` khi ẩn ứng dụng về màn hình chính, giữ mạch phát liền mạch khi chuyển nền và mở lại ứng dụng.
- **Tùy chọn Chất lượng video trong Cài đặt**:
  - Thêm mục chọn **Chất lượng video** trong **Cài đặt**, cho phép chọn giữa **Tự động (Mặc định)** theo trình phát hoặc **Ưu tiên độ nét cao (tới 1080p)** theo tốc độ mạng.

## v0.2.0

### Tính năng chính
- **Chế độ PIP (Hình trong hình) & Tự động PIP**:
  - Xem video dưới dạng cửa sổ nổi hệ thống (PIP) và tùy chọn **Tự động PIP** khi vuốt ra màn hình chính trong **Cài đặt**.
- **Hẹn giờ tắt thông minh**:
  - Hẹn giờ dừng phát trong **Cài đặt** theo đếm ngược giờ/phút, chọn khung giờ cụ thể, hoặc tự động dừng khi hết video hiện tại / hết 1 vòng playlist.
- **Tự động xoay ngang khi Fullscreen**:
  - Tự động xoay ngang màn hình khi nhấn toàn màn hình ngay cả khi điện thoại đang khóa xoay dọc, và tự khôi phục về hướng cũ khi thoát.
- **Thuyết minh video**:
  - Thêm tính năng **Thuyết minh** trong **Cài đặt**: kiểm tra ngôn ngữ gốc của video, ưu tiên chuyển sang bản âm thanh/phụ đề sẵn có hoặc dịch và đọc qua Android Text-to-Speech mặc định.
- **Tải phụ đề (CC) cho video**:
  - Cho phép tải phụ đề theo ngôn ngữ gốc hoặc ngôn ngữ khác trong **Cài đặt**, đi kèm trình đọc/chỉnh sửa dạng vuốt đọc có bật/tắt mốc thời gian và sao chép nhanh.
- **Chọn ngôn ngữ phụ đề & âm thanh trong trình phát**:
  - Hiển thị lại tùy chọn chọn ngôn ngữ phụ đề và bản âm thanh ngay trong menu bánh răng của trình phát video.
- **Bảng xếp hạng trên Trang chủ**:
  - Thêm nút **Bảng xếp hạng** ngay bên phải nút **Tất cả** trên Trang chủ, mặc định mở tab **Thịnh hành** để xem nhanh các bảng xếp hạng video và bài hát nổi bật.
- **Tùy chọn Ẩn Short**:
  - Thêm nút bật/tắt **Ẩn Short** trong **Cài đặt** để ẩn video ngắn và các mục liên quan trên Trang chủ.
- **Thống kê xem & nghe**:
  - Theo dõi lượt xem, tổng thời gian xem/nghe, khung giờ xem thường xuyên và biểu đồ trực quan theo **Ngày / Tuần / Tháng / Năm** trong **Cài đặt**.
- **Cải tiến Thư viện đã lưu & nút Lưu video**:
  - Hỗ trợ chọn tất cả, xóa nhiều mục cùng lúc và xác nhận trước khi xóa trong **Thư viện đã lưu**; chỉ kích hoạt nút **Lưu video** ở thanh điều hướng dưới khi đang mở xem một video cụ thể.

## v0.1.0

### Tính năng chính
- **Xem video không quảng cáo & Phát nhạc nền tiết kiệm dung lượng**:
  - Xem video mượt mà không bị quảng cáo làm gián đoạn; tiếp tục nghe khi tắt màn hình hoặc chuyển sang ứng dụng khác, điều khiển nhanh ngay trên thanh thông báo.
  - Khi phát nhạc trong nền, tự động chuyển sang chế độ tiết kiệm dữ liệu (ngừng tải hình ảnh) và hiện hình mượt mà trở lại khi mở lại ứng dụng; tự động nhận diện chuyển đổi Wi-Fi / 4G / 5G để phục hồi luồng phát ổn định.
- **Chế độ Chỉ nghe ngay dưới trình phát**:
  - Thêm nút **Chỉ nghe (Bật/Tắt)** ngay bên phải nút **Lặp 1 bài** dưới video đang phát. Khi bật, hình video mờ dần rồi chuyển mượt sang ảnh thumbnail để chỉ phát âm thanh; tự động khôi phục chất lượng video khi tắt.
- **Tự động điều chỉnh chất lượng video theo tốc độ mạng**:
  - Tự phát hiện tốc độ mạng khi xem bình thường để ưu tiên đẩy chất lượng lên đến **1080p** trên kết nối nhanh hoặc tự cân chỉnh phù hợp để phát mượt, hạn chế giật lag.
- **Thu nhỏ màn hình phát**:
  - Vuốt xuống để thu gọn video thành cửa sổ nổi mà vẫn tiếp tục phát liên tục ở cả màn hình dọc và ngang; dễ dàng tạm dừng, phát lại, đóng hoặc chạm để mở to lại.
- **Xem tiếp & Tự động nhớ đoạn đang xem**:
  - Tự động lưu lịch sử và đúng mốc thời gian đang xem dở, hiển thị ngay mục *Xem tiếp* ở Trang chủ để phát lại đúng đoạn trước đó.
- **Chế độ Ô tô / Máy tính bảng**:
  - Giao diện màn hình ngang thiết kế to rõ, dễ bấm khi lái xe hoặc dùng trên màn hình lớn; hỗ trợ bật lặp lại một bài, xem đầy đủ phần mô tả và bình luận ngay khi đang phát.
- **Tùy chỉnh tốc độ, âm thanh & Giao diện Sáng/Tối**:
  - Nâng cấp mục **Tốc độ** với các nút chọn nhanh (`0.5×`, `0.75×`, `1×`, `1.25×`, `1.5×`, `1.75×`, `2×`, `2.5×`) bố trí tách biệt dễ bấm, đồng bộ hai chiều với thanh trượt; tự khóa mờ khi chưa chọn video.
  - Chuyển đổi linh hoạt chế độ Sáng/Tối; tùy chỉnh tông giọng, âm sắc (EQ), xem lời bài hát và tùy chọn bật/tắt **Hiển thị CPU / RAM** trong menu **Công cụ** (mặc định tắt).
- **Tải Video / Nhạc & Nghe không cần mạng**:
  - Tải nhanh video hoặc bản nhạc về máy, đồng thời thêm được các tệp nhạc/video có sẵn trên điện thoại thông qua mục **Thư viện** trên thanh điều hướng.
  - Tạo và quản lý danh sách phát cá nhân để nghe lại mọi lúc khi không có mạng; hỗ trợ phát lần lượt, ngẫu nhiên, lặp 1 bài, tua nhanh 10 giây, nhớ vị trí đang nghe và chuyển bài nhanh.
- **Tìm kiếm nhanh 1 chạm & Quyền riêng tư**:
  - Gợi ý sẵn các chủ đề nghe nhanh (*Nhạc Chill Lái Xe*, *Nhạc Remix Ô Tô*, *Nhạc Không Lời*), gợi ý từ khóa tức thì và lưu lịch sử tìm kiếm.
  - Không cần đăng nhập tài khoản — toàn bộ dữ liệu và lịch sử xem đều được lưu riêng tư ngay trên thiết bị của người dùng (xem chi tiết tại mục **Thông tin** trong **Công cụ**).
- **Tối ưu hiệu năng & bộ nhớ**:
  - Nâng cao tốc độ tải thông tin video, tối ưu RAM và độ mượt giao diện khi phát liên tục trong thời gian dài.
