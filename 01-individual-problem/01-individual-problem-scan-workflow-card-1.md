# 01 — Individual Problem Scan

## Scan rộng


| #   | Lăng kính          | Problem quan sát được                                     | Ai đang đau?                                  | Dấu hiệu thật                                                   |
| --- | ------------------ | --------------------------------------------------------- | --------------------------------------------- | --------------------------------------------------------------- |
| 1   | Tốn thời gian      | Check các kênh thông tin (zalo, fb,..) hằng ngày          | mọi người                                     | ngày nào cũng sẽ có tin nhắn có thể không liên quan, quan trọng |
| 2   | Lặp lại            | Suy nghĩ bữa tiếp theo ăn gì                              | mọi người                                     | Lặp lại ngày                                                    |
| 3   | Tốn thời gian      | so sánh các giá tiền của sản phẩm giốn nhau trước khi mua | những người hay mua hàng                      | tùy thời gian cho mỗi sp                                        |
| 4   | Pain từ người khác | chia tiền, gom tiền mỗi khi mua đồ chung                  | người mua chung, share chung...               | tính tiền chia, chụp bill                                       |
| 5   | AI có thể tốt hơn  | kiểm tra mail                                             | cá nhân, những người liên hệ..                | có nhiều mail rác, quảng cáo,...                                |
| 6   | AI có thể tốt hơn  | tìm kiếm thông tin mỗi ngày                               | mọi người                                     | tìm kiếm một sản phẩm, thông tin, tài liệu từ nhiều nguồn       |
| 7   | Lặp lại            | viết, lưu trữ các thông tin cần thiết                     | những người có nhiều thứ cần ghi nhớ, lưu trữ | có lưu trữ nhưng không hiệu quả                                 |
| 8   | AI có thể tốt hơn  | Lên kế hoạch học tập, đi chơi,...                         | mọi người                                     | khi chuẩn bị làm gì đó mà chưa có kế hoạch cụ thể               |
| 9   | Lặp lại            | quà sinh nhật, các ngày đặc biệt                          | các mối quan hệ                               | Lặp lại hằng năm                                                |
| 10  | Lặp lại            | Quản lý tài chính, chi tiêu                               | mọi người                                     | mỗi ngày khi có thu,chi tiền cho những thứ xung quanh           |


## Top 3


| Rank | Problem                      | Vì sao chọn                                                 | Điều còn chưa chắc                                            |
| ---- | ---------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------- |
| 1    | Check, lọc kênh thông tin    | Tốn thời gian mỗi ngày                                      | Khó định nghĩa cái nào quan trọng, khó lấy thông tin từ fb,zl |
| 2    | suy nghĩ bữa tiếp theo ăn gì | vì nhiều người khá là khó để chọn và mất thời gian suy nghĩ | những người khó ăn kiểu không thích cái này không ăn cái kia  |
| 3    | Quản lý tài chính            | lặp lại nhiều, rõ ràng, dễ check khi có gì đó               | làm sao để lấy thông tin chuyển khoản,                        |


## Problem Card #1 — Weekly Report

**Problem 1 câu:**  
Mỗi ngày người dùng mất khoảng thời gian (có thể ít , nhiều) tùy người  để lục lại lịch sử banking, ví điện tử, chụp bill nhằm nhập dữ liệu vào file/app quản lý tài chính, dẫn đến việc lười cập nhật và file bị bỏ xó sau 1-2 tuần.

**Actor:**  
Người muốn quản lý tài chính cá nhân một cách kỷ luật nhưng bận rộn, không có thời gian nhiều

**Thời điểm / bối cảnh:**  
Cuối ngày sau khi đi làm về, hoặc cuối tuần khi check lại chi tiêu

**Current workflow:**

```text
1. Mở app ngân hàng xem lịch sử biến động số dư.
2. Tìm lại các bill giấy hoặc ảnh chụp bill ăn uống, mua sắm gom trong ngày.
3. Mở file Google Sheets hoặc app quản lý chi tiêu 
4. Gõ thủ công từng số tiền, ngày tháng
5. Tự phân loại danh mục hóa đơn
6. Kiểm tra lại xem tổng số dư trên file có khớp với số dư thực tế trong tài khoản không.
```

**Bottleneck:**  
Việc nhập tay từng dòng dữ liệu từ nhiều nguồn gây cảm giác nhàm chán, tốn thời gian và dễ gõ sai số liệu.

**Impact:**  
Mất thời gian ít nhiều tùy theo mỗi người. tổng lại 1 tuần cũng mấ khá nhiều thời gian cho 1 cá nhân nếu hay giao dịch. Do quá chán với việc nhập tay, nhiều người dùng bỏ cuộc sau tuần đầu tiên, dẫn đến việc chi tiêu quá đà mà không rõ lý do.

**Success metric:**  
Giảm tổng thời gian cập nhật xuống còn vài phút 1 ngày, tỷ lệ duy trì thói quen ghi chép tăng lên đáng kể.

**Non-AI alternative:**  
có thể dùng app tự phân loại 

**AI hypothesis:**  
AI đóng vai trò trích xuất dữ liệu chạy ngầm: Tự động quét (parse) ảnh chụp bill hoặc sao kê biến động số dư, tự động phân loại danh mục chi tiêu một cách thông minh dựa trên context. Người dùng chỉ cần ấn "Xác nhận".

**Quick gut:**  
Workflow.

### Draft current workflow

```text
1 Check biến động số dư/App ngân hàng
2 Tìm và gom bill
3 Mở file Sheets/App
4 Nhập tay dữ liệu
5 Tự phân loại danh mục
6 Check khớp số dư
```

### Draft future workflow

```text
1 Chụp bill/Upload ảnh chụp số dư
2 AI tự động trích xuất dữ liệu + số tiền
3 AI tự động phân loại danh mục chi tiêu
4 Người dùng review nhanh + Lưu
```

## Problem Cards #2 và #3 — tóm tắt


| Card                         | Actor            | Bottleneck                                                            | Metric                | Quick gut        | Vì sao chưa chọn làm #1                                                    |
| ---------------------------- | ---------------- | --------------------------------------------------------------------- | --------------------- | ---------------- | -------------------------------------------------------------------------- |
| Check, lọc kênh thông tin    | Mọi người        | Phải lướt qua tin nhắn rác, group chat để tìm thông tin liên quan.    | 45 phút → 20 phút     | Workflow / Agent | rào cản khi lấy dữ liệu từ zl,                                             |
| Suy nghĩ bữa tiếp theo ăn gì | tất cả mọi người | mỗi khi đến bữa, tốn thời gian đứng phân vân hoặc lướt app đặt đồ ăn. | 15 phút → dưới 2 phút | Agent            | dữ liệu ngẫu hứng cao, nhiều lúc agent không biết khẩu vị của người cụ thể |


---

