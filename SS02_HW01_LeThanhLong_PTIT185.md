# BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

## Đáp án lựa chọn: C

## Phân tích

Phương án C là lựa chọn tối ưu nhất vì sử dụng đúng công cụ cho từng loại công việc, giúp tận dụng tối đa khả năng quản lý ngữ cảnh (Context Window) và giảm thiểu việc chuyển đổi ngữ cảnh (Context Switching).

* Đối với việc viết tài liệu API Guide, Web Chat có thế mạnh về xử lý ngôn ngữ tự nhiên, trình bày nội dung và diễn giải nghiệp vụ nên phù hợp để phác thảo tài liệu Markdown nhanh chóng.
* Đối với việc tái cấu trúc lớp Book trên nhiều tệp tin liên quan (Book.java, BookService.java, BookController.java, BookRepository.java), Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) có khả năng phân tích toàn bộ mã nguồn, hiểu mối quan hệ giữa các tệp và thực hiện cập nhật đồng bộ trên phạm vi dự án. Điều này giúp giảm rủi ro bỏ sót các thành phần phụ thuộc.
* Đối với việc sửa lỗi cú pháp nhỏ, Trợ lý lập trình tiêu chuẩn (Inline Assistant) ngay trong IDE là lựa chọn nhanh nhất vì có thể sửa trực tiếp tại vị trí lỗi mà không cần rời khỏi môi trường phát triển.

Nhờ sử dụng công cụ phù hợp với từng nhiệm vụ, lập trình viên giảm được thời gian sao chép dữ liệu giữa các ứng dụng, duy trì ngữ cảnh làm việc liên tục và nâng cao năng suất phát triển phần mềm.

## Nhược điểm của phương án A

Phương án A sử dụng Web Chat cho mọi tác vụ nên phát sinh rất nhiều lần sao chép mã nguồn giữa IDE và trình duyệt. Điều này làm tăng chi phí chuyển đổi ngữ cảnh, mất thời gian và dễ xảy ra sai sót khi bỏ sót hoặc cập nhật không đầy đủ các tệp liên quan.

Ngoài ra, Web Chat không có khả năng truy cập trực tiếp toàn bộ dự án nên việc refactor đồng bộ nhiều tệp phụ thuộc lẫn nhau sẽ kém hiệu quả và dễ gây lỗi.

## Nhược điểm của phương án B

Phương án B sử dụng Inline Code Assistant cho tất cả công việc. Công cụ này rất phù hợp với việc hoàn thiện mã nguồn hoặc sửa lỗi cục bộ, nhưng không phải lựa chọn tốt nhất cho việc viết tài liệu API vì khả năng xử lý và trình bày nội dung dài thường hạn chế hơn Web Chat.

Bên cạnh đó, Inline Assistant thường chỉ có ngữ cảnh cục bộ quanh tệp hoặc đoạn mã đang mở, nên việc phân tích và cập nhật đồng bộ nhiều tệp trong toàn bộ dự án sẽ không hiệu quả bằng các Agentic/Repository-wide Assistant có khả năng hiểu toàn bộ mã nguồn.
