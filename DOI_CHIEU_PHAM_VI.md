# Đối chiếu phạm vi Zenford với bản HTML

Ưu tiên chốt cách giao link phòng học và thu tiền định kỳ với VNS, sau đó bổ sung bước duyệt đổi gói. Những điểm thiếu dễ thấy nhất khi dùng thử là mục tiêu ngày của gói Cơ bản, khoảng ngày dự kiến đạt và luồng làm đủ bài đánh giá đầu vào.

## Căn cứ và mức độ kiểm tra

Kiểm tra ngày 24/11/2026 trên index.html tại phiên bản 1d33e9f. SRS-00 §1.4 dẫn Hợp đồng khung VNS/CIT/KHD/01/11/26 ngày 03/11/2026 và Phụ lục 1. Thứ tự ưu tiên là hợp đồng và phụ lục đã ký, Bảng mô tả chi tiết nghiệp vụ, sơ đồ TL02, rồi SRS. Thư mục có bộ hồ sơ thiết kế; chưa tìm thấy bản hợp đồng và phụ lục đã ký để xác minh độc lập. SRS-00 gọi 1B và 1C là dự thảo. Các kết luận dưới đây đối chiếu với phạm vi được ghi lại trong bộ hồ sơ.

Đã đối chiếu toàn bộ 614 mã màn hình với UX-02 và SRS-07. Cả 614 mã có trong danh mục, thuộc 54 module. Khi xét theo thứ tự bộ định tuyến thực sự chọn, 33 mã mở 23 màn của bản khách hàng, 90 mã gọi hàm dựng dành riêng hoặc được ánh xạ trực tiếp, 174 mã dùng mẫu theo tác vụ và 317 mã dùng bảng bản ghi chung. Các nhóm này mô tả cách hiển thị. Ví dụ, một bảng danh sách có thể đáp ứng yêu cầu tra cứu, trong khi cùng kiểu bảng sẽ thiếu thao tác nếu yêu cầu là lập phiếu.

Đây là kiểm tra độ khớp của giao diện và một số hành vi có thể thử. KH-01 §2.2 thống kê 540 yêu cầu chức năng và 772 tiêu chí nghiệm thu cho phần triển khai. Việc đối chiếu toàn bộ mã màn hình không xác nhận từng tiêu chí đã đạt. Mock HTML hoạt động trong phiên và khởi tạo lại khi tải lại. Tích hợp thật, phân quyền máy chủ, gửi thông báo thật, ghi sổ và lưu dữ liệu bền vững cần môi trường triển khai để nghiệm thu.

## Điểm vượt hoặc lệch phạm vi đã mô tả

### Link phòng học do hệ thống cấp và gửi

Chọn “Vào phòng học”. Màn hình ghi “Phòng: Google Meet” và hẹn mở link lúc 19:15, đồng thời gửi qua Zalo. HV-20 cũng thông báo sẽ gửi link. Đây là hành vi giao diện hứa với học viên; nút hiện chỉ báo trạng thái. [HV-03 · Vào lớp](index.html#HV-03)

**Căn cứ.** SRS-00 §3.2 mục 2, §3.3 và OI-00-01. VNS tự quản lý phòng họp và link. Lịch lớp, tài liệu, nhắc giờ và điểm danh do giáo viên thực hiện vẫn thuộc phạm vi.

**Đề xuất.** Sửa lời hứa thành hướng dẫn nhận link riêng từ Zenford. Nếu cần hệ thống tạo, lưu hoặc phân phối link phòng, xin xác nhận thay đổi phạm vi.

### Tự động thu tiền khi gia hạn

Công tắc “Tự gia hạn bằng thẻ” thay đổi được theo ngôn ngữ và hứa nhắc trước kỳ thu. Bản mẫu chỉ đổi trạng thái công tắc, không giữ thông tin thẻ hay trừ tiền. [HV-19 · Gói và học phí](index.html#HV-19)

**Căn cứ.** SRS-00 §3.3, sơ đồ 4; SRS-02 OI-M13-01. Phương án SRS dùng gói có thời hạn và đơn hoặc link thanh toán mới. Thu tiền định kỳ bằng thẻ là yêu cầu đang mở.

**Đề xuất.** Giữ luồng gia hạn chủ động qua đơn/QR. Đánh dấu công tắc là đề xuất chờ duyệt hoặc bỏ khỏi bản dùng để chốt phạm vi.

### Học viên tự đổi hình thức học ngay giữa kỳ

Chọn một ngôn ngữ, đổi hình thức và xác nhận. Hàm paySample cập nhật gói đang dùng ngay. Giao diện tính chênh lệch theo số ngày còn lại, không thu lý do hoặc chuyển người duyệt. [HV-19 · Đổi hình thức](index.html#HV-19)

**Căn cứ.** SRS-02 FR-M13-14 và SRS-00 §3.3. Đổi gói có trong phạm vi, kèm yêu cầu có lý do, duyệt, lưu trước/sau và điều chỉnh quyền cùng các khoản liên quan.

**Đề xuất.** Cho người học gửi yêu cầu và xem số tiền dự kiến. Chỉ áp dụng quyền lợi sau bước duyệt. Đối chiếu cách tính với loại gói cụ thể.

## Chức năng còn thiếu hoặc mới thể hiện một phần

### Mục tiêu tự học hằng ngày của gói Cơ bản

Mã màn hình mở Hôm nay của luồng AI. Học viên thấy đồng hồ tuần 186/210 phút nhưng không đặt được mục tiêu ngày, xem lịch 30 ngày hay bật nhắc giữ chuỗi tại đây. [SCR-M11-11 · Mục tiêu hôm nay](index.html#SCR-M11-11)

**Căn cứ.** SRS-03 FR-M11-05 và SCR-M11-11. Bản nháp khách hàng yêu cầu bỏ chuỗi ngày trong khu học và dùng đồng hồ tuần.

**Đề xuất.** Chốt quy tắc riêng cho gói Cơ bản và luồng AI. Nếu khách muốn bỏ chuỗi cho cả hai, ghi nhận thay đổi FR-M11-05.

### Ngày đạt mục tiêu và tính lại lộ trình

Có 12 khối, bằng chứng, lý do chậm và lịch sử. Mốc hiện tại là một tháng cố định (08/2027). Hoàn tất luyện tập có thể tăng đồng hồ tuần nhưng không tạo khoảng dự kiến mới trên màn này. [HV-06 · Lộ trình](index.html#HV-06)

**Căn cứ.** SRS-06 FR-M38-05, BR-M38-09, FR-M46-01/02. Mô hình yêu cầu khoảng sớm nhất–muộn nhất tính từ tiến độ thật và lời giải thích đây là ước tính.

**Đề xuất.** Minh họa hai đầu khoảng ngày, một lần tính lại khi đủ dữ liệu và trạng thái chưa đủ dữ liệu.

### Đánh giá đầu vào đến khi giáo viên xác nhận

Mở thẳng phần Viết 4/4. Phần Nói hiển thị ba bản ghi mẫu; nộp bài hiện kết quả dự kiến A2. Người dùng không thể bắt đầu từ phần trắc nghiệm rồi làm đủ bốn phần trong cùng lượt. Bài kiểm tra nhanh trên website là luồng riêng. [HV-23 · Đánh giá đầu vào](index.html#HV-23)

**Căn cứ.** SRS-06 FR-M38-01 và SCR-M38-01. Bài theo ngôn ngữ, khung trình độ và khối năng lực có các phần trắc nghiệm, nghe, nói và viết.

**Đề xuất.** Thêm lượt bắt đầu mới, dừng/làm tiếp, nộp bài và theo dấu kết quả từ chờ chấm đến xác nhận.

### Check-in của lớp hiện tại và báo cáo của giáo viên

Gửi bốn câu cho cô Lan làm thay đổi độ sẵn sàng ở HV-03. Báo cáo giáo viên SCR-M42-07 lại dùng trạng thái bài café của lớp ENG-A2-07. Hoàn tất check-in này chưa cho phép kiểm tra hồ sơ vừa gửi ở phía giáo viên. [HV-02 · Check-in trước buổi](index.html#HV-02)

**Căn cứ.** SRS-06 FR-M42-05/06. Giáo viên cần thấy tiến độ và báo cáo của đúng lớp trước buổi học.

**Đề xuất.** Dùng cùng mã lớp, buổi và học viên cho hai đầu; giữ bài café thành ví dụ riêng.

### Giao diện tiếng Anh và quản lý tài khoản

Chọn English chỉ đổi lựa chọn và hiện thông báo rằng bản mẫu dùng tiếng Việt. Tuyến SCR-M02-04 cũng mở màn này, có tùy chọn riêng tư nhưng thiếu đổi mật khẩu và danh sách thiết bị để đăng xuất từ xa. [HV-21 · Hồ sơ và cài đặt](index.html#HV-21)

**Căn cứ.** SRS-00 §3.1 quy định giao diện Việt/Anh và khung dịch cho năm ngôn ngữ. SRS-01 FR-M02-03 và SCR-M02-04 mô tả hồ sơ và phiên đăng nhập.

**Đề xuất.** Tách ngôn ngữ giao diện khỏi ngôn ngữ đang học. Thêm trạng thái phiên mẫu và quy trình đổi thông tin cần xác minh.

### Thu học phí và hóa đơn

Xác nhận thanh toán mẫu thêm một dòng lịch sử. Nút tải hóa đơn chỉ hiện thông báo. Luồng cửa hàng có giỏ hàng, đơn thử và cấp học liệu trong phiên. [HV-19 · Gia hạn thử](index.html#HV-19)

**Căn cứ.** SRS-02 M13, CT-01. Thanh toán qua cổng, đối soát, hoàn tiền, trả góp và hóa đơn là các nghiệp vụ trong phạm vi sản phẩm.

**Đề xuất.** Trong mock, minh họa ít nhất một lần thanh toán thất bại, một lần đối soát và hóa đơn tương ứng. Chức năng cổng thật thuộc giai đoạn triển khai.

### Cấu hình AI và vòng duyệt học thuật

Đã có chọn nhà cung cấp/mô hình, chạy lại bước, trả về sửa và duyệt thủ công. So sánh hiện dựa vào hàng lịch sử phiên bản. Chưa có đủ chọn hai lần chạy, so nội dung đầu ra và chi phí từng lần theo thiết kế. SCR-M04-01 dùng bảng bản ghi chung. [SCR-M17-06 · So sánh bản chạy](index.html#SCR-M17-06)

**Căn cứ.** SRS-04 FR-M17-21/23, SCR-M17-06; SRS-01 FR-M04-04/05 và SCR-M04-01.

**Đề xuất.** Thêm hai đầu ra mẫu để so, chi phí, lựa chọn bản dùng và trạng thái kiểm tra kết nối mẫu.

### Tuyển dụng và phiên bản tiêu chí

Có điểm, trích dẫn CV và quyết định của HR. Bộ tiêu chí dùng phiên bản cố định; người thử chưa thể tạo bản trọng số mới, kích hoạt rồi chấm lại để so với kết quả cũ. [SCR-M29-03 · Tiêu chí lọc CV](index.html#SCR-M29-03)

**Căn cứ.** SRS-05 FR-M29-02/03, SCR-M29-03.

**Đề xuất.** Cho chỉnh trọng số, kiểm tra tổng 100%, lưu phiên bản và chạy lại trên cùng một CV mẫu.

### Phân quyền quản trị

Trang dùng bảng tìm/lọc và xem hồ sơ. Chưa thể đi qua quy trình gán hoặc gỡ vai trò có phạm vi dữ liệu, rồi thử cảnh báo khi gỡ quản trị viên cuối. [SCR-M02-07 · Tài khoản và vai trò](index.html#SCR-M02-07)

**Căn cứ.** SRS-01 FR-M02-06/07 và SCR-M02-07.

**Đề xuất.** Minh họa một thay đổi quyền được phép và một thao tác bị chặn, kèm lịch sử thay đổi.

### Phiếu thu chi kế toán

Tuyến lập phiếu hiện bảng bản ghi dùng chung. Có dữ liệu để xem, nhưng chưa có đủ mẫu nhập chứng từ và chuỗi gửi duyệt → ghi sổ → lập phiếu đảo trên cùng một phiếu. [SCR-M22-02 · Lập phiếu thu chi](index.html#SCR-M22-02)

**Căn cứ.** SRS-02 M22, SCR-M22-02.

**Đề xuất.** Cho nhập một phiếu mẫu và theo dõi chứng từ, người duyệt, sổ quỹ trước/sau.

### Chấm công trên trình duyệt điện thoại

Màn hình hiển thị bảng tìm/lọc. Chưa thể vào ca, ra ca và nhập ghi chú làm từ xa bằng các điều khiển chuyên dụng được mô tả. [SCR-M32-01 · Chấm công](index.html#SCR-M32-01)

**Căn cứ.** SRS-05 M32 và SCR-M32-01; SRS-00 §3.3, OI-M32-01. Chấm công bằng web trên điện thoại thuộc phạm vi.

**Đề xuất.** Dựng luồng vào/ra ca bằng dữ liệu thử và phản ánh thay đổi vào lịch sử trong tuần.

## Chi tiết từ bản khách hàng cần xác nhận

### Chính sách học lại và hoàn học phí khi đạt sớm

HV-06 và HV-19 nói người học được học lại một lần và hoàn học phí trả trước chưa dùng nếu đạt sớm, kèm chứng chỉ. Đây là một lời hứa với khách hàng. [HV-06 · Cam kết của Zenford](index.html#HV-06)

**Căn cứ.** SRS-01 M03 có cấu hình chính sách và SRS-02 FR-M13-10 có quy trình hoàn tiền. Những mục này không đủ để xác nhận nguyên văn điều kiện được hưởng trong mock.

**Đề xuất.** Xin phiên bản chính sách VNS phê duyệt, ngày hiệu lực và cách tính hoàn trước khi dùng lời hứa trong báo giá hoặc nghiệm thu.

### Biểu phí và ngưỡng vận hành

Bốn mức phí từ 390.000 đến 3.990.000 ₫/tháng, giảm 5% hoặc 10% và 99.000 ₫ cho 300 phút Zen là dữ liệu mẫu. HV-03 cũng nêu mốc đổi/hủy trước 24 giờ. [HV-19 · Bảng học phí](index.html#HV-19)

**Căn cứ.** Bản HTML khách hàng và cấu hình giá/quyền lợi M13, quy định lớp M39. Khả năng cấu hình đã được mô tả; bộ hồ sơ hiện có chưa xác nhận các giá trị này là điều khoản đã ký.

**Đề xuất.** Giữ nhãn minh họa cho tới khi có bảng giá và chính sách lớp được duyệt. Không đưa giá mẫu vào tổng giá trị hợp đồng phần mềm.

## Các giới hạn trách nhiệm còn lại

Phụ lục 1 mục 6 được tóm tắt tại SRS-00 §3.2. Ngoài hạng mục phòng họp nêu trên, mục này loại trừ app di động gốc, quản lý chi nhánh/phòng vật lý và chuyển nội dung cũ. Nhập Excel theo mẫu vẫn thuộc phương án bàn giao. Phí dịch vụ bên thứ ba, sản xuất nội dung thật, hồ sơ pháp lý và ngân sách/vận hành quảng cáo có phân công riêng cho VNS. Công cụ soạn bằng AI, mẫu nội dung minh họa, giao diện thanh toán hoặc giao diện web chạy trên điện thoại tự thân không chứng minh CIT nhận các đầu việc bị loại trừ. Bảo trì theo điều khoản hợp đồng; KH-01 §2.3 tách phần dài hạn sau bảo hành.

## Phụ lục kiểm kê theo module

Cột cuối dẫn tới một ví dụ sử dụng bảng chung trong module. Số lượng này giúp chọn màn để kiểm tra tiếp.

| Module | Số mã màn | Dùng bảng chung | Ví dụ để kiểm tra |
| --- | ---: | ---: | --- |
| M01 · Nền tảng kỹ thuật | 24 | 12 | [SCR-M01-01 · Giám sát hàng đợi và tác vụ nền](index.html#SCR-M01-01) |
| M02 · Tài khoản & Phân quyền | 9 | 4 | [SCR-M02-06 · Danh sách tài khoản](index.html#SCR-M02-06) |
| M03 · Cấu hình hệ thống | 14 | 10 | [SCR-M03-02 · Phòng ban, chức danh](index.html#SCR-M03-02) |
| M04 · Cấu hình AI & lớp kết nối nhà cung cấp | 11 | 10 | [SCR-M04-01 · Nhà cung cấp & khóa API](index.html#SCR-M04-01) |
| M05 · Nhật ký hoạt động | 3 | 2 | [SCR-M05-01 · Nhật ký hoạt động](index.html#SCR-M05-01) |
| M06 · Hạ tầng, Bảo mật & Dữ liệu cá nhân | 15 | 8 | [SCR-M06-04 · Danh sách yêu cầu dữ liệu cá nhân](index.html#SCR-M06-04) |
| M07 · Đăng ký & xét duyệt dịch vụ bên thứ ba | 5 | 5 | [SCR-M07-01 · Sổ dịch vụ bên thứ ba](index.html#SCR-M07-01) |
| M08 · Website & Landing page | 18 | 4 | [SCR-M08-13 · Quản lý nội dung website](index.html#SCR-M08-13) |
| M09 · Lộ trình dự kiến trên website | 5 | 1 | [SCR-M09-04 · Ước tính lộ trình trong hồ sơ lead](index.html#SCR-M09-04) |
| M10 · Gói cơ bản · Cửa hàng & sản phẩm số | 19 | 5 | [SCR-M10-10 · Danh mục sản phẩm](index.html#SCR-M10-10) |
| M11 · Gói cơ bản · Khóa tự học | 17 | 6 | [SCR-M11-01 · Danh sách khóa tự học](index.html#SCR-M11-01) |
| M12 · Bộ bài tập 4 kỹ năng (dùng chung) | 16 | 10 | [SCR-M12-01 · Ngân hàng câu hỏi](index.html#SCR-M12-01) |
| M13 · Ghi danh, gói học & thanh toán | 18 | 11 | [SCR-M13-06 · Gói học và quyền lợi](index.html#SCR-M13-06) |
| M14 · Cổng học viên · phần chung | 14 | 2 | [SCR-M14-03 · Bộ chuyển gói, lộ trình](index.html#SCR-M14-03) |
| M15 · Cổng phụ huynh · phần chung | 14 | 6 | [SCR-M15-04 · Học phí & công nợ](index.html#SCR-M15-04) |
| M16 · Xưởng học thuật | 21 | 9 | [SCR-M16-02 · Khung chương trình](index.html#SCR-M16-02) |
| M17 · AI sản xuất nội dung học tập | 14 | 6 | [SCR-M17-01 · Danh sách mẫu tác vụ học thuật](index.html#SCR-M17-01) |
| M18 · Marketing AI | 38 | 30 | [SCR-M18-01 · Danh sách chiến dịch](index.html#SCR-M18-01) |
| M19 · Khách hàng tiềm năng (Lead) | 12 | 5 | [SCR-M19-01 · Danh sách lead](index.html#SCR-M19-01) |
| M20 · Khách hàng & Bán hàng | 14 | 10 | [SCR-M20-01 · Danh sách khách hàng](index.html#SCR-M20-01) |
| M21 · CTV, Affiliate & Hoa hồng | 22 | 19 | [SCR-M21-03 · Khách của tôi](index.html#SCR-M21-03) |
| M22 · Tài chính, Kế toán | 13 | 11 | [SCR-M22-01 · Danh sách phiếu thu chi](index.html#SCR-M22-01) |
| M23 · Chatbot tư vấn trên website | 8 | 2 | [SCR-M23-05 · Danh sách kịch bản chatbot website](index.html#SCR-M23-05) |
| M24 · Chatbot Facebook Messenger | 6 | 2 | [SCR-M24-01 · Danh sách fanpage kết nối](index.html#SCR-M24-01) |
| M25 · AI gọi điện tư vấn | 9 | 5 | [SCR-M25-03 · Danh sách kịch bản cuộc gọi](index.html#SCR-M25-03) |
| M26 · Chăm sóc & Vận hành học viên | 18 | 6 | [SCR-M26-01 · Học viên mới & checklist tiếp nhận](index.html#SCR-M26-01) |
| M27 · Bàn giao & Phối hợp liên phòng ban | 9 | 6 | [SCR-M27-01 · Danh sách phiếu bàn giao](index.html#SCR-M27-01) |
| M28 · Nhân sự | 6 | 5 | [SCR-M28-01 · Danh sách nhân sự](index.html#SCR-M28-01) |
| M29 · Tuyển dụng AI | 8 | 1 | [SCR-M29-05 · Bộ câu hỏi và rubric phỏng vấn](index.html#SCR-M29-05) |
| M30 · Đào tạo nhân sự AI | 8 | 6 | [SCR-M30-01 · Lộ trình đào tạo theo vị trí](index.html#SCR-M30-01) |
| M31 · Chatbot AI chăm sóc khách | 6 | 3 | [SCR-M31-01 · Kho kiến thức](index.html#SCR-M31-01) |
| M32 · Chấm công & Ca làm | 6 | 3 | [SCR-M32-01 · Chấm công](index.html#SCR-M32-01) |
| M33 · Bảng lương | 8 | 5 | [SCR-M33-01 · Khoản lương và công thức](index.html#SCR-M33-01) |
| M34 · Báo cáo & Điều hành | 5 | 2 | [SCR-M34-02 · Danh mục báo cáo](index.html#SCR-M34-02) |
| M35 · Trợ lý CEO | 6 | 2 | [SCR-M35-02 · Đi sâu chỉ số](index.html#SCR-M35-02) |
| M36 · Kiểm thử & phát hành | 5 | 4 | [SCR-M36-01 · Phiên bản & ghi chú phát hành](index.html#SCR-M36-01) |
| M37 · Thí điểm, Nghiệm thu & Bàn giao | 10 | 5 | [SCR-M37-02 · Nhóm thí điểm & KPI](index.html#SCR-M37-02) |
| M38 · Đánh giá đầu vào & Hồ sơ năng lực | 9 | 4 | [SCR-M38-04 · Lộ trình cá nhân và lớp gợi ý](index.html#SCR-M38-04) |
| M39 · Lớp mở & Vận hành lớp | 8 | 4 | [SCR-M39-01 · Lịch lớp mở](index.html#SCR-M39-01) |
| M40 · AI Tutor dùng chung | 9 | 5 | [SCR-M40-03 · Lịch sử phiên AI](index.html#SCR-M40-03) |
| M41 · Màn học tương tác với AI (nhân vật & đa phương tiện) | 12 | 4 | [SCR-M41-08 · Tóm tắt phiên học của con](index.html#SCR-M41-08) |
| M42 · Vòng học · Pre-class | 8 | 1 | [SCR-M42-06 · Theo dõi Pre-class theo lớp](index.html#SCR-M42-06) |
| M43 · Vòng học · In-class | 5 | 2 | [SCR-M43-04 · Ca chuyển từ giáo viên](index.html#SCR-M43-04) |
| M44 · Vòng học · Post-class | 10 | 6 | [SCR-M44-01 · Post-class: Kế hoạch kèm](index.html#SCR-M44-01) |
| M45 · Trải nghiệm học hằng ngày | 13 | 2 | [SCR-M45-11 · Tiến bộ lớp](index.html#SCR-M45-11) |
| M46 · Lộ trình dự kiến · tính lại khi học | 7 | 1 | [SCR-M46-06 · Báo cáo độ chính xác ước tính](index.html#SCR-M46-06) |
| M47 · Cổng học viên · luồng AI | 9 | 0 | — |
| M48 · Cổng phụ huynh · luồng AI | 8 | 4 | [SCR-M48-02 · Lịch học và điểm danh](index.html#SCR-M48-02) |
| M49 · Chatbot phụ huynh | 8 | 3 | [SCR-M49-03 · Lịch sử trò chuyện](index.html#SCR-M49-03) |
| M50 · Cổng giáo viên | 22 | 15 | [SCR-M50-03 · Danh sách lớp](index.html#SCR-M50-03) |
| M51 · Quản lý chất lượng giáo viên | 8 | 7 | [SCR-M51-01 · Xác nhận chuyên môn giáo viên](index.html#SCR-M51-01) |
| M52 · Chăm sóc học viên · luồng AI | 7 | 5 | [SCR-M52-01 · Cảnh báo nguy cơ bỏ học](index.html#SCR-M52-01) |
| M53 · Thí điểm & nghiệm thu luồng học với AI | 11 | 7 | [SCR-M53-01 · Bộ kịch bản kiểm thử vòng học](index.html#SCR-M53-01) |
| M54 · Hạ tầng riêng cho luồng AI | 6 | 4 | [SCR-M54-01 · Giám sát hạ tầng luồng AI](index.html#SCR-M54-01) |

## Tài liệu dùng để đối chiếu

- [SRS-00 · Tong quan va quy uoc chung](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/01_Dac_ta_yeu_cau/Zenford_SRS-00_Tong_quan_va_quy_uoc_chung.docx>)
- [SRS-01 · Nen tang quan tri ban giao](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/01_Dac_ta_yeu_cau/Zenford_SRS-01_Nen_tang_quan_tri_ban_giao.docx>)
- [SRS-02 · Website ban hang tai chinh](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/01_Dac_ta_yeu_cau/Zenford_SRS-02_Website_ban_hang_tai_chinh.docx>)
- [SRS-03 · Goi co ban cong hoc vien phu huynh](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/01_Dac_ta_yeu_cau/Zenford_SRS-03_Goi_co_ban_cong_hoc_vien_phu_huynh.docx>)
- [SRS-04 · Xuong hoc thuat Marketing AI](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/01_Dac_ta_yeu_cau/Zenford_SRS-04_Xuong_hoc_thuat_Marketing_AI.docx>)
- [SRS-05 · Chatbot AI goi dien van hanh noi bo](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/01_Dac_ta_yeu_cau/Zenford_SRS-05_Chatbot_AI_goi_dien_van_hanh_noi_bo.docx>)
- [SRS-06 · Luong hoc voi AI](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/01_Dac_ta_yeu_cau/Zenford_SRS-06_Luong_hoc_voi_AI.docx>)
- [SRS-07 · Sitemap va danh muc man hinh](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/01_Dac_ta_yeu_cau/Zenford_SRS-07_Sitemap_va_danh_muc_man_hinh.docx>)
- [SRS-08 · Phu luc chung](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/01_Dac_ta_yeu_cau/Zenford_SRS-08_Phu_luc_chung.docx>)
- [CT-01 · Dac ta cong thuc tien](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/01_Dac_ta_yeu_cau/Zenford_CT-01_Dac_ta_cong_thuc_tien.docx>)
- [KH-01 · Ke hoach trien khai](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/04_Ke_hoach_va_nghiem_thu/Zenford_KH-01_Ke_hoach_trien_khai.docx>)
- [KH-03 · Kich ban nghiem thu](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/04_Ke_hoach_va_nghiem_thu/Zenford_KH-03_Kich_ban_nghiem_thu.docx>)
- [UX-02 · Wireframe và danh mục màn hình](<Zenford_Ho_so_Giai_doan_1_v1.0-20261124T044003Z-1-001/Zenford_Ho_so_Giai_doan_1_v1.0/02_Trai_nghiem_nguoi_dung/Zenford_UX-02_Wireframe.html>)
- [Bản giao diện học viên do khách hàng cung cấp](<Cổng học viên Zenford - nháp1.html>)
- [Danh mục màn hình trong bản HTML](index.html#danh-muc)
