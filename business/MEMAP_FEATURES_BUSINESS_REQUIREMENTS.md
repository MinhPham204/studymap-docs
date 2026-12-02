# Nghiệp vụ các chức năng đề xuất cho MeMap

- Nguồn: `RecommendFeatures.docx` do chủ dự án cung cấp.
- Ngày cập nhật: 30/10/2026.
- Mục đích: diễn giải các chức năng trong DOCX để Astra phân tích hiện trạng và lập Plan triển khai.

## 1. Cách hiểu phạm vi

Các mục F01–F08 bên dưới giữ nguyên tám nhóm chức năng và các khả năng được nêu trong DOCX. Phần bổ sung chỉ giải thích người sử dụng, luồng thao tác và kết quả mong muốn. Đây là yêu cầu hướng tới, không phải xác nhận mọi chức năng đã có trong repo.

Các ý do người viết đề xuất thêm được đặt riêng ở mục 12, **không thuộc phạm vi bắt buộc**. Những chi tiết DOCX chưa xác định được ghi ở mục 11 để Astra nhận biết, không tự áp dụng mặc định. Riêng F05 đã được chủ dự án chốt mô hình mới ngày 28/10/2026: một Draft/một Published hiện hành, không triển khai history/compare/restore full graph trong luồng mới; quyết định này cũng điều chỉnh cách đối chiếu kết quả F06 thay cho so sánh full roadmap version.

Astra có thể đề xuất thứ tự triển khai dựa trên hiện trạng, nhưng cần phân biệt rõ chức năng trong DOCX với đề xuất thêm. Các mục đã có trong DOCX như highlight, nhóm học tập và so sánh báo cáo giữa các lớp vẫn thuộc phạm vi đề xuất gốc; không chuyển chúng thành tùy chọn chỉ vì khó triển khai hơn. Phần so sánh/khôi phục full version của F05 được điều chỉnh theo quyết định ở trên.

## 2. Vai trò và các khái niệm dùng chung

### 2.1. Vai trò

- **Giáo viên/người tạo roadmap:** xây dựng nội dung, tài nguyên, câu hỏi; quản lý và xuất bản roadmap trong phạm vi mình được cấp quyền.
- **Giáo viên phụ trách lớp:** tạo lớp, mời học sinh, giao nội dung, theo dõi kết quả và gửi thông báo cho lớp hoặc nhóm.
- **Học sinh/người học:** học theo roadmap, làm bài, lưu nội dung cá nhân và trao đổi trong Community.
- **Thành viên Community:** giáo viên hoặc học sinh tham gia đăng bài, đặt câu hỏi và trao đổi theo chủ đề.

Role giáo viên không tự cấp quyền chỉnh sửa roadmap của người khác hoặc xem mọi lớp. Quyền sử dụng cần đúng với roadmap, lớp và nội dung liên quan.

### 2.2. Khái niệm

- **Roadmap:** lộ trình gồm các node học tập và đường kết nối.
- **Node học tập:** đơn vị bài học/chủ đề; có thể chứa nội dung, tài nguyên và câu hỏi/bài tập liên quan. Node trang trí, nhãn và đường kết nối không phải bài học để tính tiến độ.
- **Lớp học:** nơi giáo viên tổ chức một nhóm học sinh và giao một hoặc nhiều roadmap.
- **Draft/Published hiện hành:** mỗi roadmap có một Draft độc lập và một Published đang được giao học; Publish thay Published hiện hành. Không có danh sách full Published version để lớp chọn/chuyển.
- **Roadmap nhân bản:** roadmap mới có tên và ID riêng, được tạo từ Published hiện hành hoặc Draft đã lưu của roadmap nguồn; quản lý và giao cho lớp độc lập với roadmap nguồn.
- **Nội dung dùng lại và placement:** Quiz/Assignment/Flashcard được lưu trong thư viện; placement gắn một asset vào roadmap/node dùng chung hoặc vào allocation riêng của lớp.
- **Chủ đề Community:** mục tiêu hoặc định hướng học tập, chẳng hạn “Trở thành Backend Engineer”; có nhiều roadmap và bài trao đổi liên quan.

## 3. F01 Quản lý tài nguyên học tập theo từng node

### 3.1. Mục tiêu

Từ một node, người học biết cần học tài liệu nào và có thể truy cập ngay tài liệu đó. Giáo viên quản lý được các tài nguyên phục vụ từng bài học.

### 3.2. Chức năng theo DOCX

- Gắn PDF, DOCX, hình ảnh, video, liên kết website và tài liệu tham khảo vào node.
- Phân loại tài nguyên theo loại và mục đích sử dụng.
- Xác định tài nguyên bắt buộc hoặc tham khảo.
- Sắp xếp thứ tự tài nguyên cần học.
- Theo dõi tài nguyên người học đã mở hoặc hoàn thành.
- Kiểm soát quyền truy cập tài nguyên theo roadmap.
- Hỗ trợ xem trước hoặc tải xuống tài liệu.

### 3.3. Luồng sử dụng

1. Giáo viên/người có quyền sửa mở roadmap và chọn node.
2. Thêm file hoặc liên kết; nhập thông tin để người học nhận biết tài nguyên.
3. Chọn loại, mục đích, bắt buộc/tham khảo và thứ tự học.
4. Lưu nội dung; tài nguyên đến người học theo trạng thái xuất bản và quyền của roadmap.
5. Người học mở node, xem danh sách tài nguyên và xem trước hoặc tải xuống.
6. Hệ thống ghi nhận trạng thái đã mở/hoàn thành tương ứng để phục vụ học tập và theo dõi tiến độ.

### 3.4. Làm rõ nghiệp vụ

- Tài nguyên bắt buộc là nội dung giáo viên yêu cầu người học thực hiện; tài nguyên tham khảo phục vụ tìm hiểu thêm.
- “Đã mở” không đồng nghĩa với “đã hoàn thành”. Cách xác định hoàn thành cần phù hợp với loại tài nguyên và yêu cầu học của node.
- Nếu định dạng không hỗ trợ xem trước, cần thông báo rõ và cho tải xuống khi được phép.
- Người không có quyền xem nội dung riêng tư của roadmap không được truy cập tài nguyên riêng tư đó.
- Thêm hoặc thay tài nguyên trong Draft không đổi Published đang học; thay trực tiếp nội dung Published phải có phạm vi và thông báo rõ theo F05.

**Kết quả mong muốn:** giáo viên tổ chức được tài nguyên theo node; người học truy cập được tài nguyên phù hợp và nhận biết việc cần học, đã mở, đã hoàn thành.

## 4. F02 Bookmark ghi chú và đánh dấu cần ôn tập

### 4.1. Mục tiêu

Giúp người học lưu nội dung quan trọng, ghi lại cách hiểu của mình và tìm lại những kiến thức cần ôn.

### 4.2. Chức năng theo DOCX

- Bookmark node hoặc tài nguyên quan trọng.
- Đánh dấu node là “Cần ôn lại”.
- Tạo ghi chú cá nhân trên node.
- Highlight hoặc lưu đoạn nội dung quan trọng.
- Xem danh sách node/tài liệu đã bookmark.
- Lọc theo trạng thái chưa học, đang học, cần ôn tập và đã hoàn thành.
- Tìm kiếm trong nội dung đã lưu.
- Ghi chú chỉ hiển thị cho chính người học tạo ghi chú.

### 4.3. Luồng sử dụng

1. Người học đang học một node, chọn bookmark, đánh dấu cần ôn, ghi chú hoặc lưu đoạn nội dung.
2. Hệ thống lưu thông tin cá nhân gắn với nội dung tương ứng.
3. Người học vào khu vực “My Learning/Nội dung đã lưu”.
4. Tìm kiếm hoặc lọc để chọn nội dung cần quay lại.
5. Mở bài học, tiếp tục học và sửa/xóa ghi chú hoặc bỏ dấu khi không còn cần.

Ví dụ: học sinh đang học “Java Stream API”, chưa phân biệt rõ `map()` và `flatMap()`, nên đánh dấu cần ôn và ghi chú câu hỏi của mình. Sau đó mở My Learning → Cần ôn lại để quay lại node này.

### 4.4. Làm rõ nghiệp vụ

- Bookmark là lưu để truy cập nhanh; “Cần ôn lại” thể hiện nhu cầu ôn tập. Hai dấu này có thể cùng tồn tại.
- Node đã hoàn thành vẫn có thể được đánh dấu cần ôn; thao tác này không tự xóa kết quả đã học.
- Ghi chú cá nhân khác với bình luận hoặc câu hỏi công khai. Không tự đưa ghi chú ra Community hay cho giáo viên xem vì họ sở hữu roadmap.
- Danh sách và tìm kiếm chỉ trả về nội dung cá nhân của người đang đăng nhập.
- Phạm vi highlight trên văn bản trong ứng dụng, file hay nguồn bên ngoài cần được xác định khi lập Plan; không tự hứa hỗ trợ mọi định dạng.

**Kết quả mong muốn:** người học quản lý được nội dung đã lưu và cần ôn; dữ liệu ghi chú giữ đúng tính riêng tư.

## 5. F03 AI tạo câu hỏi kiểm tra từ nội dung node

### 5.1. Mục tiêu và người sử dụng

Chức năng dành cho giáo viên, hỗ trợ tạo nội dung kiểm tra và ôn tập từ kiến thức trong node. Đây là chức năng tạo câu hỏi, không phải yêu cầu xây AI chấm bài.

### 5.2. Chức năng theo DOCX

AI có thể tạo:

- Câu hỏi trắc nghiệm lựa chọn — Multiple Choice.
- Câu hỏi đúng/sai — True/False.
- Câu trả lời ngắn — Short Answer.
- Flashcard.
- Câu hỏi theo các mức độ khó.
- Đáp án và giải thích đáp án.
- Liên kết câu hỏi với node nguồn.

Giáo viên phân biệt nội dung kiểm tra bắt buộc và không bắt buộc. Luồng duyệt là **Review → Edit → Approve → Publish**.

### 5.3. Luồng sử dụng

1. Giáo viên chọn node → Generate Knowledge Check.
2. Chọn loại câu hỏi/nội dung cần tạo và mức độ khó phù hợp.
3. AI phân tích nội dung node, trả về câu hỏi/flashcard cùng đáp án, giải thích và liên kết nguồn.
4. Giáo viên xem lại, sửa hoặc loại bỏ nội dung chưa phù hợp.
5. Giáo viên xác định phần bắt buộc/không bắt buộc, duyệt và xuất bản.
6. Người học tiếp cận nội dung đã được duyệt qua chức năng Quiz/Flashcard phù hợp đang có của MeMap.

### 5.4. Làm rõ nghiệp vụ

- Nội dung tạo ra phải dựa trên bài học của node được chọn, không chỉ dựa vào tên chủ đề chung.
- Kết quả AI là bản cần giáo viên xem lại; không tự xuất bản và không tự áp đặt yêu cầu bắt buộc cho học sinh.
- Nội dung bắt buộc tham gia vào yêu cầu hoàn thành bài học; nội dung không bắt buộc phục vụ luyện tập thêm. Mức bắt buộc áp dụng từng câu hay cả bài kiểm tra cần chốt theo mục 11, không tự giới hạn thành một cách hiểu mới.
- Không xây một hệ thống làm bài tách biệt chỉ dành cho câu hỏi AI. Tận dụng nghiệp vụ học tập và đánh giá hiện hữu khi phù hợp.
- Với Short Answer, so đáp án mẫu đã chuẩn hóa trước; câu không khớp được chấm nhị phân theo nghĩa bằng AI. Chấp nhận câu trả lời đúng nhưng chưa đầy đủ nếu có ít nhất một ý đúng có ý nghĩa và liên quan trực tiếp; đáp án mẫu là tham chiếu, không phải checklist. Chỉ sai lầm nghiêm trọng làm sai lệch kiến thức cốt lõi mới khiến câu mixed bị chấm sai. Correct nhận toàn bộ points, Incorrect nhận 0; feedback hỗ trợ và nhất quán.
- Nếu thiếu nội dung nguồn hoặc không tạo được câu hỏi, cần thông báo để giáo viên bổ sung/thử lại; không hiển thị như đã có câu hỏi hợp lệ.

**Kết quả mong muốn:** giáo viên tạo, duyệt và đưa được câu hỏi/flashcard từ node vào quá trình học tập.

## 6. F04 Quản lý lớp học và nhóm học tập

### 6.1. Mục tiêu

Giáo viên tổ chức học sinh thành lớp hoặc khóa học, phân phối roadmap và theo dõi hoạt động của lớp/nhóm.

### 6.2. Chức năng theo DOCX

- Tạo và quản lý lớp học riêng.
- Học sinh tham gia bằng lời mời, đường liên kết hoặc mã lớp.
- Gán một hoặc nhiều roadmap cho lớp.
- Đặt ngày bắt đầu, thời hạn và yêu cầu hoàn thành.
- Xem danh sách học sinh và trạng thái tham gia.
- Giao quiz, flashcard hoặc assignment cho cả lớp.
- Gửi thông báo cho lớp hoặc một nhóm học sinh.
- Phân nhóm học sinh trong cùng lớp.

Roadmap public được đưa vào Community để cộng đồng xem và trao đổi; dữ liệu lớp không tự trở thành nội dung công khai.

### 6.3. Luồng sử dụng

1. Giáo viên tạo lớp và nhập thông tin cần thiết.
2. Mời học sinh bằng hình thức được hỗ trợ.
3. Học sinh đăng nhập, tham gia lớp và xuất hiện trong danh sách thành viên.
4. Giáo viên gán roadmap, thiết lập lịch và yêu cầu học.
5. Giao quiz, flashcard hoặc assignment cho lớp; phân nhóm khi cần.
6. Học sinh học và làm bài trong lớp.
7. Giáo viên theo dõi tình hình, gửi thông báo cho cả lớp hoặc nhóm liên quan.

### 6.4. Làm rõ nghiệp vụ

- Chỉ người có quyền quản lý lớp mới quản lý thành viên, giao nội dung hoặc gửi thông báo thay mặt lớp.
- Nội dung lớp riêng tư được truy cập theo tư cách thành viên và quyền liên quan.
- Cùng một roadmap có thể được nhiều lớp sử dụng; danh sách học sinh, lịch giao và kết quả của từng lớp phải phân biệt được.
- Nhóm là cách tổ chức học sinh trong một lớp để theo dõi và trao đổi/giao nội dung phù hợp. DOCX chưa yêu cầu cơ chế một bài nộp hoặc một điểm chung cho cả nhóm.
- Các hình thức tham gia lớp phải thể hiện rõ ai đã tham gia và ai chưa tham gia. Có cần giáo viên duyệt yêu cầu tham gia hay không cần chốt, không mặc định thêm bước duyệt.
- Công khai roadmap không đồng nghĩa công khai danh sách lớp, bài nộp hoặc điểm học sinh.
- Quiz, Assignment và Flashcard gắn riêng lớp luôn thuộc một node của Published hiện hành thông qua allocation; thao tác này không sửa Draft hoặc Published dùng chung. Giáo viên chọn node và nhìn rõ allocation/lớp trước khi xác nhận.
- Khi roadmap được Publish lại, placement riêng lớp được đối chiếu với node hiện hành. Placement ở node không còn tồn tại cần được giáo viên xử lý rõ; không tự chuyển sang node khác hoặc làm mất bài làm cũ.
- Khi thay Quiz/Assignment đã giao, giáo viên chọn rõ allocation và học sinh cần làm lại rồi xác nhận riêng. Học sinh được thông báo nội dung đã thay và trạng thái cần làm lại; giáo viên và học sinh vẫn xem được lượt làm/nộp cũ trong đúng lớp.

**Kết quả mong muốn:** giáo viên có không gian quản lý lớp/nhóm, giao nội dung và theo dõi đúng học sinh của lớp.

## 7. F05 Phiên bản hóa và xuất bản roadmap

### 7.1. Mục tiêu

Giáo viên có thể cộng tác chỉnh sửa một Draft độc lập, đồng thời giữ nguyên Published hiện hành cho tới khi chủ động Publish. Mỗi roadmap có một Draft và một Published hiện hành; Publish thay nội dung Published, không tạo version history để chọn/chuyển/khôi phục. Allocation trỏ tới roadmap, còn bài làm đã tạo giữ snapshot nội dung và kết quả của chính nó.

### 7.2. Chức năng theo DOCX

- Phân biệt Draft, Published và Archived.
- Cho phép giáo viên cộng tác realtime trên Draft; tự lưu cập nhật vào Draft hiện hành, không ghi vào nội dung Published learner đang đọc.
- Publish Draft để thay Published hiện hành khi roadmap đã được công bố.
- Chỉ thay Published hiện hành khi giáo viên chủ động chọn Publish và hệ thống xác nhận checkpoint Draft đã được lưu bền vững.
- Lưu diff/event gọn của thay đổi để thông báo và audit; không lưu full graph history để chọn hoặc khôi phục.
- Áp dụng Publish ngay sau thao tác chủ động của giáo viên và khi checkpoint đã lưu; hẹn giờ tự động không thuộc phạm vi đã chốt.
- Thông báo khi roadmap được cập nhật.
- Sau Publish, allocation cùng roadmap đọc Published hiện hành; bài làm đã tạo giữ snapshot và kết quả cũ.

### 7.3. Luồng sử dụng

1. Giáo viên tạo hoặc mở Draft; các giáo viên có quyền cùng chỉnh sửa realtime qua Hocuspocus/Yjs.
2. Hệ thống tự lưu snapshot theo nhịp coalescing vào Draft hiện hành. Snapshot autosave cập nhật cùng Draft, không tạo version lịch sử.
3. Giáo viên xem trước và chọn Publish. Hệ thống chốt một checkpoint; chỉ khi roadmap-service xác nhận checkpoint đã được ghi bền vững vào Draft thì mới thay Published hiện hành nguyên tử từ đúng checkpoint đó.
4. Nếu checkpoint không được xác nhận trong thời hạn chờ, Publish thất bại rõ ràng và không xuất bản một snapshot cũ hơn. Có thể tiếp tục chỉnh sửa Draft; lần Publish sau dùng checkpoint mới.
5. Draft vẫn độc lập với Published. Chỉnh sửa Draft tiếp theo không làm thay đổi Published cho tới lần Publish tiếp theo.
6. Allocation tham chiếu `roadmapId`; tất cả lớp được giao roadmap dùng Published hiện hành sau khi Publish thành công. Nội dung riêng lớp lưu thành placement/override gắn allocation.
7. Attempt/submission lưu snapshot nội dung, allocation/roadmap identity và kết quả bất biến. Publish/patch không sửa bài cũ; chính sách redo là thao tác riêng, tường minh.
8. Hệ thống gửi thông báo in-app cho học sinh hiện còn thuộc allocation bị tác động; diff chỉ nêu thay đổi có bằng chứng, không tiết lộ đáp án hoặc dữ liệu lớp khác.

### 7.4. Làm rõ nghiệp vụ

- **Draft:** nội dung đang chuẩn bị/chỉnh sửa, chưa phải bản chính thức đang giao cho học sinh.
- Draft là bản làm việc mutable hiện hành. Hocuspocus/Yjs là writer duy nhất cho nội dung Draft; không cho REST whole-Draft save ghi cạnh tranh cùng graph.
- Autosave coalesce snapshot và cập nhật Draft hiện hành, không sinh version. Redis là hàng đợi truyền snapshot/checkpoint; checkpoint chỉ được xác nhận sau khi roadmap-service ghi Mongo thành công. Event đã lưu có thể được dọn theo retention; event pending phải được giữ để xử lý lại.
- **Published:** nội dung đã được giáo viên xuất bản để sử dụng trong học tập.
- Mỗi lần Publish thành công thay Published hiện hành từ checkpoint đã xác nhận. Retry cùng request/checkpoint phải idempotent; chỉ giữ publish event/diff cần cho audit và thông báo, không giữ full graph lịch sử.
- **Archived:** roadmap không còn được giao mới; không hàm ý lưu full Published history.
- Sửa bản nháp không được lập tức làm thay đổi bản học sinh đang sử dụng.
- Diff của một lần Publish dùng cho thông báo/audit cần nhận biết phần node, edge hoặc nội dung đã thay đổi; không phải công cụ xem lại/chọn snapshot cũ.
- Allocation mới và cũ tham chiếu roadmap, không pin/switch Published version trong luồng mới. `roadmapVersionId` ở legacy records được giữ nguyên để đọc; không suy đoán hay tái gán.
- Evidence giữ snapshot/kết quả của lần làm. Thay Published không sửa lịch sử attempt/submission; không tự chuyển trạng thái hoàn thành.
- Nếu giáo viên yêu cầu làm lại sau khi thay Quiz/Assignment, hệ thống ghi một yêu cầu riêng theo học sinh, allocation và hoạt động. Lượt làm/nộp mới gắn với nội dung mới; lượt cũ, điểm và nội dung snapshot cũ vẫn xem được. Quy tắc chọn lượt để tính điểm hoặc hoàn thành node tiếp tục chờ quyết định nghiệp vụ, không tự suy ra từ yêu cầu làm lại.
- Publish là thao tác chủ động, áp dụng sau khi checkpoint được ghi bền vững; không có lịch Publish tự động trong phạm vi đã chốt.
- Nếu Redis hoặc Mongo chưa xác nhận checkpoint, editor không báo checkpoint đã lưu và hệ thống không được Publish nội dung cũ như thể đó là nội dung mới nhất.
- Giáo viên có thể nhân bản Published hiện hành hoặc Draft đã lưu thành roadmap mới có tên/ID riêng. Roadmap nguồn, các allocation và bằng chứng học của nó không đổi.
- Thư viện là danh mục asset giáo viên chủ động chọn lưu để tái sử dụng; asset tạo trực tiếp ở Content Library được liệt kê ngay và chưa gắn vào node cho tới khi giáo viên chọn đích. Asset tạo thủ công tại nơi gắn mặc định chưa liệt kê: hệ thống ghi nhận attachment/placement trước rồi hỏi có lưu vào thư viện không; từ chối hoặc đóng hộp thoại vẫn giữ asset tại nơi gắn, và giáo viên có thể thêm vào thư viện từ node/class placement sau. Asset cũ thiếu cờ danh mục tiếp tục được tìm thấy. Bỏ asset khỏi thư viện chỉ đổi khả năng tìm để gắn mới, không xóa attachment, placement hoặc evidence. Sửa bài đang dùng bằng cách tạo bản sao có ID mới; giáo viên chọn rõ placement trong Draft, Published hiện hành hoặc allocation riêng lớp cần thay. Bản cũ và bài làm đã có vẫn giữ nguyên.
- Quiz, Assignment và Flashcard trong roadmap dùng chung đều gắn với node của Draft/Published. Class placement cũng gắn với node của Published và chỉ tác động allocation đã chọn. Quiz có thể được đánh dấu bắt buộc để xét điều kiện đi tiếp; Assignment không chặn đi tiếp nhưng chưa nộp làm hoạt động/node/roadmap chưa đầy đủ; Flashcard là tài liệu hỗ trợ tùy chọn và không tính vào tiến độ. C3 quyết định ngưỡng Quiz và công thức tiến độ; change placement không tự áp ngưỡng hoặc tự đặt công thức.
- Assignment hỗ trợ nộp văn bản hoặc tải tệp. Tệp chấp nhận PDF, DOC/DOCX, XLS/XLSX, tệp mã nguồn dạng văn bản và gói dự án nén theo allowlist của server; tối đa 10 MiB mỗi tệp. Tệp không được thực thi. Người nộp và giáo viên phụ trách allocation được đọc/tải bằng chứng theo quyền; học sinh khác/lớp khác không được truy cập.
- Sau khi Publish hoặc thay placement Published/riêng lớp thành công, hệ thống thông báo trong ứng dụng cho học sinh còn thuộc allocation bị tác động. Nội dung thay đổi chỉ nêu phần có bằng chứng và không lộ đáp án hoặc dữ liệu lớp khác.

**Kết quả mong muốn:** giáo viên quản lý được Draft độc lập và Published hiện hành; học sinh thấy bản mới sau Publish cùng thông báo rõ thay đổi, còn bài đã làm vẫn nguyên vẹn.

## 8. F06 Dashboard phân tích và cảnh báo tiến độ

### 8.1. Mục tiêu

Học sinh hiểu tình hình học của mình; giáo viên đánh giá tiến độ, kết quả và nhận biết học sinh cần hỗ trợ.

### 8.2. Nội dung theo DOCX

- Tỷ lệ hoàn thành node của từng học sinh, dựa trên các hoạt động như bài tập và quiz của bài học.
- Với bài học video có quiz, yêu cầu xem ít nhất **2/3 clip** trước khi được mở/làm quiz.
- Tiến độ trung bình lớp dựa trên tiến độ node.
- Thời gian học theo node hoặc nhóm chủ đề.
- Điểm quiz và assignment.
- Node có tỷ lệ bỏ dở cao.
- Câu hỏi có tỷ lệ trả lời sai cao.
- Học sinh không hoạt động trong một khoảng thời gian.
- So sánh kết quả giữa các lớp; đối chiếu các roadmap nhân bản hoặc giai đoạn trước/sau cập nhật khi có bằng chứng phù hợp.
- Xuất báo cáo CSV hoặc Excel.
- Gửi cảnh báo khi học sinh chậm tiến độ.

### 8.3. Luồng của học sinh

1. Mở dashboard cá nhân.
2. Xem tiến độ theo roadmap/node, điểm và yêu cầu còn thiếu.
3. Xem cảnh báo hoặc mốc học cần chú ý.
4. Chọn node/bài kiểm tra liên quan để tiếp tục học.

### 8.4. Luồng của giáo viên

1. Chọn lớp, allocation hoặc roadmap trong phạm vi có quyền theo dõi.
2. Xem tiến độ chung và kết quả từng học sinh.
3. Xác định node khó, câu hỏi sai nhiều, người ít hoạt động hoặc chậm tiến độ.
4. So sánh các lớp hoặc phạm vi nội dung/thời gian có bằng chứng khi cần và xuất báo cáo.
5. Theo dõi/gửi cảnh báo để học sinh biết cần thực hiện việc gì.

### 8.5. Làm rõ nghiệp vụ

- Cần xác định điều kiện hoàn thành node trước khi tính dashboard. Nếu node có quiz/bài tập bắt buộc, không chỉ dựa vào việc người học tự bấm “Done”.
- Tiến độ roadmap được hiểu là số node học tập đã hoàn thành trên tổng node học tập thuộc phạm vi đang theo dõi; không tính node trang trí hoặc edge.
- Đủ 2/3 thời lượng xem mới mở quiz video liên quan; việc mở quiz chưa đồng nghĩa đã hoàn thành bài học. Cách ghi nhận thời lượng xem cần được xác định trong Plan.
- Bài kiểm tra không bắt buộc không được vô tình trở thành điều kiện chặn hoàn thành. Điều kiện đạt, trọng số điểm nếu có và cách kết hợp quiz/assignment cần chốt ở mục 11.
- Học sinh chỉ xem kết quả của mình; giáo viên xem kết quả lớp/nội dung được phân quyền.
- “Chưa làm”, “đang làm” và “chờ chấm” cần phân biệt; bài chưa chấm không tự coi là điểm 0 hoặc bài đã đạt.
- Tiến độ trung bình lớp cần có cách tính nhất quán, thể hiện tập học sinh và phạm vi được tính.
- “Bỏ dở” và “không hoạt động” cần định nghĩa trước khi hiển thị cảnh báo; không tự ấn định số ngày hoặc ngưỡng chưa được chủ dự án chọn.
- Thời gian học là số liệu hoạt động được ghi nhận, không phải bằng chứng chắc chắn người học hiểu bài. Cách đo và giới hạn của số liệu cần thể hiện rõ.
- Khi so sánh phải ghi rõ lớp, roadmap, thời gian và nội dung bài làm; dùng snapshot/evidence cũ và publish event/diff đã lưu để giải thích thay đổi, không giả định có full Published graph cũ.
- Cảnh báo phải chỉ rõ việc còn thiếu hoặc mốc bị trễ. Kênh và thời điểm gửi chưa được DOCX chốt; không mặc định thêm email hoặc lịch nhắc cụ thể.

**Kết quả mong muốn:** cả học sinh và giáo viên có số liệu dễ hiểu, đúng phạm vi và đủ để biết bước học/hỗ trợ tiếp theo.

## 9. F07 Community theo chủ đề và mục tiêu

### 9.1. Mục tiêu

Xây dựng không gian chia sẻ roadmap và trao đổi kiến thức theo mục tiêu học tập. Ví dụ “Trở thành Backend Engineer” là chủ đề/mục tiêu; các roadmap là những lộ trình giúp đạt mục tiêu đó.

Cả giáo viên và học sinh đều có thể đóng góp. Học sinh không bị giới hạn chỉ bình luận dưới roadmap của giáo viên.

### 9.2. Nội dung trong một chủ đề

- Roadmap public do giáo viên chia sẻ.
- Bài chia sẻ/trao đổi học tập của thành viên.
- Câu hỏi riêng do học sinh hoặc giáo viên đăng.
- Câu trả lời và bình luận liên quan.

Đây là cách tổ chức nội dung để đáp ứng yêu cầu blog/trao đổi học tập trong DOCX; không kéo theo mạng xã hội hoặc nhắn tin riêng.

### 9.3. Luồng giáo viên chia sẻ roadmap

1. Chọn roadmap đã đủ điều kiện công khai.
2. Đưa roadmap vào Community theo chủ đề/mục tiêu phù hợp.
3. Thành viên xem roadmap và trao đổi nội dung học tập liên quan.
4. Thông tin lớp và kết quả học sinh vẫn giữ phạm vi riêng.

### 9.4. Luồng học sinh đăng câu hỏi riêng

1. Học sinh đăng nhập và chọn chủ đề phù hợp.
2. Chọn tạo câu hỏi/bài viết, nhập tiêu đề và nội dung vấn đề.
3. Có thể gắn roadmap hoặc node công khai liên quan; không bắt buộc phải có nguồn gắn kèm.
4. Đăng câu hỏi vào chủ đề.
5. Giáo viên và học sinh khác đọc, trả lời hoặc trao đổi thêm.
6. Người đăng quay lại xem phản hồi và tiếp tục thảo luận.

Ví dụ: trong chủ đề “Trở thành Backend Engineer”, học sinh có thể hỏi “Nên học SQL trước hay Spring Boot trước?” mà không cần sở hữu hoặc chọn một roadmap cụ thể.

### 9.5. Làm rõ nghiệp vụ

- Chủ đề là nơi tập hợp nội dung theo mục tiêu; roadmap là một loại nội dung bên trong chủ đề.
- Bài hỏi độc lập thuộc chủ đề và người đăng, không bắt buộc thuộc roadmap do giáo viên tạo.
- Quyền đặt câu hỏi và trao đổi dành cho cả hai vai trò, không chỉ giáo viên.
- Ghi chú riêng tư, bài nộp, điểm và tài liệu lớp riêng không được tự đưa ra Community.
- Chỉ nội dung được phép công khai mới hiển thị cho cộng đồng.
- Ai quản lý chủ đề, có duyệt bài hay không và ai được đọc khi chưa đăng nhập là chi tiết cần chốt; không tự bổ sung quy trình kiểm duyệt nhiều bước.

**Kết quả mong muốn:** Community vừa là nơi tìm roadmap theo mục tiêu, vừa là nơi học sinh và giáo viên chủ động đăng nội dung và trao đổi.

## 10. F08 Deadline cho từng node

### 10.1. Mục tiêu

Cho giáo viên đặt thời hạn học theo từng bài/node, giúp học sinh theo kịp lịch và làm cơ sở theo dõi chậm tiến độ.

### 10.2. Luồng sử dụng

1. Giáo viên đặt hoặc chỉnh deadline cho node trong phần nội dung được giao học.
2. Học sinh xem được node nào có hạn và thời hạn tương ứng.
3. Hệ thống đối chiếu trạng thái hoàn thành với deadline để hiển thị trong hạn/quá hạn.
4. Thông tin quá hạn phục vụ dashboard và cảnh báo ở F06.
5. Khi giáo viên đổi deadline, giao diện và phần theo dõi dùng mốc đã cập nhật.

### 10.3. Làm rõ nghiệp vụ

- Deadline là hạn hoàn thành một node, cần hiển thị rõ ngày/giờ áp dụng.
- Không mặc định mọi node đều phải có deadline nếu giáo viên chưa đặt.
- Cần phân biệt quá hạn với chưa đạt yêu cầu học tập: người học có thể đã đạt nhưng hoàn thành muộn.
- Khi cùng roadmap dùng ở nhiều lớp, cần xác định deadline thuộc nội dung dùng chung hay lịch giao riêng cho lớp; không tự đặt một mốc chung khiến mọi lớp bị ảnh hưởng ngoài ý muốn.
- Deadline của node và hạn nhận quiz/assignment cần thống nhất để học sinh biết mình còn được làm gì.
- DOCX chưa quy định hết hạn sẽ khóa học/khóa nộp hay chỉ cảnh báo, nên không tự chọn thay chủ dự án.
- Gia hạn riêng từng học sinh và deadline tự học cá nhân là đề xuất thêm ở mục 12, không phải yêu cầu bắt buộc của F08.

**Kết quả mong muốn:** node có thời hạn rõ ràng; học sinh biết lịch học và giáo viên theo dõi được tiến độ so với hạn.

## 11. Những chi tiết cần chốt khi Astra lên Plan

Các câu hỏi dưới đây dùng để hoàn thiện cách thực hiện yêu cầu gốc. Chúng không phải danh sách chức năng mới và không yêu cầu dừng mọi phân tích cho đến khi có đủ câu trả lời.

| Nội dung | Điểm cần làm rõ |
| --- | --- |
| Hoàn thành node | Đã nộp bài hay phải được chấm đạt? Quiz cần đạt mức nào? Nếu có nhiều hoạt động bắt buộc thì kết hợp ra sao? |
| Câu hỏi bắt buộc/không bắt buộc | Áp dụng cho từng câu hỏi, cả bài kiểm tra hay cả hai? Cách tính điểm và hoàn thành tương ứng? |
| Video và quiz | Hỗ trợ nguồn video nào, ghi nhận đủ 2/3 bằng cách nào? |
| Tài nguyên và highlight | Xác nhận hoàn thành tài liệu theo cách nào? Highlight ở nội dung nào/định dạng nào? |
| Tham gia lớp | Các cách mời/mã/liên kết được hỗ trợ ở lần triển khai đầu? Có cần giáo viên duyệt không? |
| Dashboard | Cách tính điểm tổng hợp khi làm nhiều lần, tiến độ trung bình, bỏ dở, không hoạt động và thời gian học? |
| Cảnh báo | Nhắc trong ứng dụng hay kênh khác; gửi khi nào và cho ai? |
| Community | Ai tạo/quản lý chủ đề, quyền đọc công khai và cách quản lý bài viết? |
| Deadline | Dùng lịch riêng cho lớp hay mốc chung, chỉ cảnh báo hay khóa sau hạn, liên hệ với hạn nộp bài ra sao? |

Không tự gán ngưỡng điểm, số ngày nhắc, số phút không hoạt động hoặc cơ chế duyệt thành yêu cầu đã được chủ dự án xác nhận. Nếu cần giả định để lên Plan, Astra ghi rõ giả định đó và ảnh hưởng của nó.

D17 đã chốt thông báo trong ứng dụng cho học sinh còn thuộc allocation bị tác động sau khi Publish hoặc patch thành công. Kênh và lịch nhắc khác chưa được chốt; câu hỏi cảnh báo chậm tiến độ ở bảng trên vẫn mở.

## 12. Đề xuất bổ sung tùy chọn không bắt buộc

Các ý dưới đây **không phải phần bổ sung bắt buộc cho tám nhóm trong DOCX**. Chỉ đưa vào phạm vi triển khai khi chủ dự án đồng ý; nếu chưa đồng ý thì để riêng, không lấy làm điều kiện phải hoàn thành tính năng gốc.

| Đề xuất thêm | Giá trị có thể mang lại |
| --- | --- |
| Gia hạn riêng cho từng học sinh | Hỗ trợ trường hợp cá nhân không theo kịp lịch chung |
| Mục tiêu/deadline cá nhân cho tự học | Hỗ trợ người học tự xây lịch riêng |
| Đánh dấu câu trả lời được chấp nhận/đã giải quyết | Giúp theo dõi câu hỏi Community |
| Thích, theo dõi bài/chủ đề và thông báo phản hồi | Tăng tương tác trong Community |
| Báo cáo vi phạm, quy trình kiểm duyệt chi tiết | Hỗ trợ quản lý Community khi mở rộng sử dụng |
| Quy trình duyệt thành viên bằng mã lớp, vai trò đồng giảng viên chi tiết | Phục vụ lớp đông hoặc nhiều người quản lý |
| Cơ chế nộp bài và tính điểm chung cho nhóm | Phục vụ hoạt động học nhóm ngoài việc phân nhóm đã có trong DOCX |
| Công cụ gợi ý đối chiếu kết quả cũ với nội dung mới sau Publish hoặc với lớp khác | Chỉ xem xét khi có quyết định riêng; quy tắc hiện tại không tự chuyển hoặc sửa progress/result cũ |
| Lịch nhắc cụ thể như trước hạn 24 giờ hoặc sau 7 ngày không hoạt động | Chỉ là lựa chọn cấu hình có thể xem xét; không phải mặc định đã chốt |
| Thống kê nâng cao theo lượt làm đầu/cuối/cao nhất hoặc dự báo nguy cơ bỏ học | Mở rộng phân tích ngoài các chỉ số cơ bản đã yêu cầu |

Các cách triển khai như phát hiện xung đột nhiều tab, chống gửi lặp, phương pháp đo video chi tiết, cơ chế chạy nền hoặc cách lưu snapshot là quyết định kỹ thuật cần cân nhắc theo repo. Không biến mọi cơ chế nâng cao thành nhóm chức năng sản phẩm mới. Plan vẫn phải bảo đảm các hành vi cơ bản như đúng quyền, lưu đúng nội dung và không làm sai kết quả học.

## 13. Đầu ra mong muốn từ Astra

Dựa vào tài liệu này và mã nguồn hiện tại, Astra lập Plan gồm:

1. Đối chiếu F01–F08: phần đã có, cần sửa và cần bổ sung; tránh xây lại phần dùng được.
2. Luồng sử dụng và dữ liệu cần có để đáp ứng từng chức năng.
3. Thay đổi frontend/backend và phụ thuộc dịch vụ hiện hữu; chưa cần tự tách thêm microservice.
4. Thứ tự triển khai hợp lý theo phụ thuộc, có thể chia giai đoạn nhưng giữ rõ phạm vi yêu cầu gốc.
5. Cách duy trì Draft realtime độc lập với Published hiện hành, Publish từ checkpoint đã lưu và giữ dữ liệu hiện có.
6. Những quyết định còn thiếu ở mục 11; phân biệt giả định với thông tin đã được xác nhận.
7. Cách kiểm chứng các luồng chính: giáo viên tạo/giao nội dung, học sinh học/làm bài, xem tiến độ, nhận cập nhật Published và trao đổi Community.
8. Để các ý ở mục 12 thành phần tùy chọn riêng, không mặc định tính vào khối lượng bắt buộc.

Mục tiêu của Plan là hoàn thiện những chức năng chủ dự án đã đề xuất với mức thiết kế vừa đủ, phù hợp với MeMap hiện tại.
