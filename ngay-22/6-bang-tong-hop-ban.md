# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Làm một mình 
- Thành viên và ngành: Nguyễn Tuấn Anh — Mobility / autonomous driving

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Mobility / autonomous driving (Nguyễn Tuấn Anh) | Cao (AI điều khiển phương tiện trên đường công cộng, tác động trực tiếp tính mạng người đi đường) | Injury / loss of life · Safety & accountability failure | Safety system và Giao diện (UX) / giám sát vận hành (có căn cứ ở case Uber ATG); giả thuyết: Safety system và Model (ở case Cruise) | Cao: cần safety operator hoặc remote operator có quyền dừng xe, không tắt chốt phanh khẩn cấp tự động (AEB) và phải kiểm định kỹ trước khi chạy |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Hiện mới có 1 ngành trong bảng là Mobility / autonomous driving ở mức High stakes **Cao** vì sai sót ảnh hưởng trực tiếp tới tính mạng và an toàn thể chất của người không dùng sản phẩm (cần bổ sung đối chiếu nếu ghép thêm ngành khác của bàn). | Cruise kéo lê người đi bộ tại San Francisco 2023 (Nguyễn Tuấn Anh — Mobility / autonomous driving); Uber ATG Tempe 2018 (Nguyễn Tuấn Anh — Mobility / autonomous driving) |
| Harm nào hay lặp lại? | Tổn hại thể chất nghiêm trọng (Injury / loss of life) đối với người đi bộ không phải người dùng sản phẩm, kèm theo hệ quả pháp lý và mất niềm tin quản trị (Accountability / trust loss) khi cơ chế báo cáo hoặc văn hóa an toàn yếu. | Cruise kéo lê người đi bộ tại San Francisco 2023 (Nguyễn Tuấn Anh — Mobility / autonomous driving); Uber ATG Tempe 2018 (Nguyễn Tuấn Anh — Mobility / autonomous driving) |
| Layer nào hay bắt đầu lỗi? | Lỗi thường xuất phát từ Safety system (tắt phanh khẩn cấp tự động hoặc thiếu chốt dừng hẳn sau va chạm) và lớp Giao diện / giám sát vận hành (thiếu kiểm soát tài xế mất tập trung); riêng lớp Model (nhận diện sai hoặc không phát hiện người dưới gầm xe) vẫn mang tính giả thuyết ở những chỗ nguồn chưa công bố kiến trúc. | Uber ATG Tempe 2018 (Nguyễn Tuấn Anh — Mobility / autonomous driving); Cruise kéo lê người đi bộ tại San Francisco 2023 (Nguyễn Tuấn Anh — Mobility / autonomous driving) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Ngành Mobility / autonomous driving cần cả guardrail kỹ thuật cứng (không được vô hiệu hóa hệ thống phanh khẩn cấp, bắt buộc dừng an toàn sau va chạm) lẫn cơ chế giám sát con người thực chất (chống mất tập trung cho tài xế giám sát và minh bạch dữ liệu với cơ quan quản lý) vì sai một lần có thể gây tử vong không thể sửa lại. | Uber ATG Tempe 2018 (Nguyễn Tuấn Anh — Mobility / autonomous driving); Cruise kéo lê người đi bộ tại San Francisco 2023 (Nguyễn Tuấn Anh — Mobility / autonomous driving) |
