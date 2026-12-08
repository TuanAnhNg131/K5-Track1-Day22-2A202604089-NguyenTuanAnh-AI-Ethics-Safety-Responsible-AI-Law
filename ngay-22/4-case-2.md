# 4 · Case study 2 — Xe thử nghiệm tự lái Uber ATG đâm tử vong người đi bộ tại Tempe, Arizona (2018)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Uber Advanced Technologies Group (Uber ATG) · xe thử nghiệm Volvo XC90 trang bị Hệ thống lái tự động đang phát triển (ADS) |
| 2. Thời gian, địa điểm / bối cảnh | Ngày 18/03/2018 (khoảng 21:58) · Tempe, Arizona, Mỹ · thử nghiệm xe tự lái trên đường công cộng có 1 tài xế giám sát an toàn (safety operator) ngồi sau vô lăng |
| 3. AI được dùng để làm gì | Nhận diện vật thể trên đường, phân loại đối tượng, dự đoán quỹ đạo và tự động điều khiển xe di chuyển trong quá trình chạy thử nghiệm |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra: xe thử nghiệm tự lái của Uber ATG đâm tử vong người đi bộ Elaine Herzberg khi nạn nhân đang dắt xe đạp băng qua đường ngoài vạch kẻ; hệ thống ADS phát hiện nạn nhân từ trước nhưng liên tục phân loại sai, tính năng phanh khẩn cấp tự động bị vô hiệu hóa, và tài xế giám sát bị phân tâm bởi điện thoại cá nhân nên không kịp can thiệp |
| 5. Số liệu có nguồn | 1 người đi bộ tử vong trong vụ va chạm ngày 18/03/2018 tại Tempe, Arizona [1] <br> 5,6 giây trước va chạm là thời điểm hệ thống ADS phát hiện người đi bộ lần đầu nhưng liên tục phân loại sai (vật thể không xác định, phương tiện, xe đạp) và không dự đoán đúng quỹ đạo cắt ngang [1] <br> Khoảng 1 giây trước va chạm tài xế giám sát mới ngước nhìn lên đường và chỉ bắt đầu đánh lái 0,02 giây trước va chạm do mất tập trung nhìn điện thoại cá nhân [1] |
| 6. Nguồn | [1] "Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian, Tempe, Arizona, March 18, 2018 (Highway Accident Report HAR-19/03)" · National Transportation Safety Board (NTSB) · 19/11/2019 · https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR1903.pdf |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo báo cáo NTSB HAR-19/03 [1]): xe thử nghiệm Uber ATG đâm tử vong 1 người đi bộ; hệ thống ADS phát hiện nạn nhân 5,6 giây trước va chạm nhưng liên tục phân loại sai; Uber đã tắt hệ thống phanh khẩn cấp tự động (AEB) nguyên bản của Volvo và phần mềm ADS không có chức năng phanh khẩn cấp tự động; tài xế giám sát bị phân tâm bởi điện thoại và chỉ nhìn lên khoảng 1 giây, đánh lái 0,02 giây trước va chạm; NTSB kết luận nguyên nhân chính là sự mất tập trung của tài xế giám sát và các yếu tố góp phần gồm văn hóa an toàn yếu kém của Uber ATG. **Nhận định của tôi:** mô hình "con người giám sát 100%" sẽ sụp đổ khi hệ thống tắt hết chốt an toàn tự động (AEB) mà lại không có cơ chế kỹ thuật hiệu quả để ngăn tài xế chủ quan hay mất tập trung. **Chưa có bằng chứng:** chi tiết thuật toán học máy hoặc mã nguồn nội bộ gây lỗi phân loại và tỷ lệ xảy ra lỗi phân loại tương tự trên toàn bộ số km thử nghiệm của Uber ATG không được trích đầy đủ trong phạm vi tóm tắt sự cố này. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Trong khoảng 5,6 giây trước va chạm khi hệ thống ADS phát hiện người đi bộ dắt xe đạp băng qua đường ngoài vạch kẻ, liên tục đổi nhãn phân loại và không kích hoạt phanh khẩn cấp tự động trong khi tài xế giám sát đang nhìn điện thoại |
| 2. Stakeholder bị ảnh hưởng | Người đi bộ Elaine Herzberg (không phải người dùng sản phẩm); gia đình nạn nhân; tài xế giám sát an toàn (safety operator); người tham gia giao thông xung quanh tại Tempe; Uber ATG và cộng đồng phát triển xe tự lái |
| 3. Failure mode | Tin AI quá mức (Over reliance) — có căn cứ: NTSB xác định tài xế giám sát bị chủ quan trước tự động hóa (automation complacency), nhìn điện thoại và chỉ ngước lên khoảng 1 giây trước va chạm [1] <br> Không chuyển người (Escalation failure) — có căn cứ: Uber tắt AEB nguyên bản của xe và ADS không tự phanh khẩn cấp khi va chạm cận kề, dựa hoàn toàn vào tài xế nhưng thiếu cơ chế cảnh báo hoặc giám sát để đảm bảo chuyển quyền điều khiển kịp thời [1] |
| 4. Layer bắt đầu lỗi | Safety system và Giao diện (UX) / giám sát vận hành (có căn cứ từ NTSB [1]: vô hiệu hóa AEB nguyên bản của Volvo, không có phanh khẩn cấp trên ADS và thiếu giám sát tài xế mất tập trung). Giả thuyết bổ sung: Model (nhận thức), vì nguồn [1] ghi nhận phần mềm liên tục phân loại sai người đi bộ trong 5,6 giây nhưng không công bố kiến trúc mô hình chi tiết. |
| 5. Harm xảy ra là gì? | Người đi bộ: tử vong tại hiện trường (đã xảy ra) [1]. Gia đình nạn nhân: mất mát người thân và tổn thương tinh thần không thể bù đắp (đã xảy ra, suy ra trực tiếp từ tử vong trong [1]). Tài xế giám sát: đối mặt trách nhiệm pháp lý và tổn hại tâm lý (nguy cơ/hệ quả kéo theo). Người tham gia giao thông xung quanh: nguy cơ va chạm tương tự khi thử nghiệm xe tự lái thiếu chốt an toàn (nguy cơ). Uber ATG: bị điều tra liên bang, chỉ trích nặng nề về văn hóa an toàn và tổn hại uy tín (đã xảy ra) [1]. |
| 6. Harm lens | Injury / loss of life (tổn hại thể chất nghiêm trọng nhất — tử vong) · Safety & accountability failure (lỗi an toàn và trách nhiệm quản trị) |
| 7. Severity | Nghiêm trọng: nguồn [1] xác nhận vụ va chạm gây tử vong cho 1 người đi bộ (hậu quả tối đa, không thể đảo ngược) |
| 8. Scale | 1 người đi bộ tử vong trực tiếp trong sự cố ngày 18/03/2018 tại Tempe, Arizona [1]; số trường hợp suýt va chạm khác trong toàn chương trình thử nghiệm không có số liệu tổng hợp ở phần này |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Báo cáo NTSB HAR-19/03 [1] xác nhận rõ hậu quả tử vong (Severity: Nghiêm trọng) và quy mô 1 nạn nhân trực tiếp trong sự cố (Scale). Vì đây là báo cáo điều tra một vụ tai nạn đơn lẻ, không công bố xác suất xảy ra hay tần suất lặp lại trên tổng số km thử nghiệm nên Probability và Frequency ghi "Chưa đủ dữ liệu để đánh giá". |
