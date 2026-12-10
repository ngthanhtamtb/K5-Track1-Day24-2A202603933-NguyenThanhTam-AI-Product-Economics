# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Dừng** triển khai ShopViết ở gói giá 99.000 đồng/tháng (gồm 300 việc, vượt 300 đồng/việc) theo kênh quảng cáo hiện tại, vì LTV ÷ CAC cơ sở chỉ đạt 1,2 lần và dự án hết tiền ngay tháng 5 (NPV âm 5.591,2 triệu đồng).

- **1 việc:** Viết 1 mô tả sản phẩm theo giọng văn gian hàng hoặc soạn 1 câu trả lời đánh giá của khách mua trên sàn TMĐT.
- **Lý do chính:** Chi phí mỗi việc rất rẻ (52 đồng) và biên gộp cao (89,5%), nhưng người bán nhỏ rời bỏ nhanh (15%/tháng, ở lại 6,7 tháng) và chi phí có khách cao (700.000 đồng), khiến bán thêm khách càng đốt tiền nhanh hơn.
- **Hướng xử lý:** Cắt giảm quảng cáo mạng xã hội, chỉ thử nghiệm lại nếu chuyển sang bán kèm qua sàn để hạ CAC xuống dưới 360.582 đồng hoặc bán gói năm để giảm tỷ lệ rời bỏ.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 52 đ | Sheet 1, B24 |
| Biên lợi nhuận gộp | 89,5% | Sheet 4, C7 |
| LTV ÷ CAC | 1,2 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 0,37 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 5,6 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 11,2 tháng | Sheet 4, D12 |
| NPV 24 tháng | -5.591,2 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -6.128,2 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 5 | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất (Sheet 5, B66):** `Chi phí có một khách tăng` — khi CAC tăng 20%, NPV giảm thêm 2.306,2 triệu đồng (xuống -7.897,4 triệu) và hết tiền sớm hơn ở tháng 4. Biến này dễ biến động do cạnh tranh quảng cáo mạng xã hội cho tệp người bán nhỏ.
- **Luật xử lý:** NẾU chi phí có một khách vượt 360.582 đồng hoặc doanh thu bình quân dưới 218.661 đồng/khách/tháng TRONG 2 tháng liên tiếp trên ít nhất 100 khách, THÌ dừng toàn bộ quảng cáo mạng xã hội và chuyển sang thử nghiệm bán kèm qua sàn để giảm CAC. KHÔNG THÌ không giảm giá gói 99.000 đồng hay mở gói không giới hạn để kéo khách.
- **Mức cảnh báo theo dõi hằng tuần:** Theo dõi CAC (mục tiêu tối đa 360.582 đồng) và doanh thu bình quân/khách/tháng (mục tiêu tối thiểu 218.661 đồng) cùng tỷ lệ rời bỏ (15%/tháng) do trưởng nhóm tăng trưởng và tài chính phụ trách.


## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
