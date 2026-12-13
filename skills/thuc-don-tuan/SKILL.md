---
name: thuc-don-tuan
description: Lập thực đơn tuần T2–CN (Sáng/Trưa/Tối) cho 3 người, kiểu cơm nhà miền Bắc, dựa trên đồ đang có trong bếp và gợi ý mua thêm ít nhất có thể. Dùng khi người dùng gọi /thuc-don-tuan, nhờ lên thực đơn tuần, hỏi "tuần này ăn gì", hoặc dán danh sách đồ trong bếp và nhờ nghĩ món.
---

# Thực đơn tuần

Ra thực đơn T2–CN cho 3 người lớn, ưu tiên dùng đồ có sẵn, kèm danh sách mua thêm cho buổi chợ CN.

## 1. Lấy đầu vào

Người dùng dán **mới hoàn toàn** danh sách đồ trong bếp mỗi lần gọi (gồm cả đồ bố mẹ gửi nếu có).

Nếu lời gọi **không kèm danh sách đồ**, dừng và hỏi lại, đưa mẫu:

```
Nhà đang có gì? Dán kiểu này nhé:
- 1kg thịt ba chỉ (đông lạnh), 1 con gà, 10 trứng, 2 bìa đậu phụ
- rau muống (sắp hỏng), bí xanh, 1 bắp cải, cà rốt
- mì tôm, bún khô
Có món ghét / có khách / ngày nào ăn ngoài thì ghi thêm.
```

Ghi chú `(đông lạnh)`, `(sắp hỏng)` là tuỳ chọn. Món không ghi chú thì tự đoán theo loại đồ.

Mặc định làm đủ T2–CN của **tuần bắt đầu từ T2 kế tiếp** (hôm nay là T2 thì là tuần này). Chỉ làm một phần tuần khi người dùng nói rõ, ví dụ "từ T4".

## 2. Đọc lịch sử

Tìm file mới nhất trong `~/thuc-don/` (Windows: `%USERPROFILE%\thuc-don\`). Có thì đọc để:
- tránh lặp y hệt thực đơn tuần trước, tránh dồn loại đạm tuần trước ăn nhiều;
- biết tối CN tuần trước nấu dư món gì, dùng cho cơm hộp trưa T2 tuần này.

Chưa có file nào thì bỏ qua bước này.

## 3. Luật lên thực đơn

**Người ăn**
- 3 người lớn, không dị ứng, không ăn kiêng (trừ khi người dùng ghi khác).
- **Sáng (mọi ngày):** cả 3 ăn ở nhà. Món nhanh, ≤ 15 phút: xôi, bánh mì, mì/bún/phở nấu nhanh, cháo, trứng, khoai…
- **Trưa T2–T6:** 1 người ăn ở nhà (ăn lại đồ tối hôm trước, có canh nếu còn); 2 người mang cơm hộp lấy từ bữa tối hôm trước.
- **Trưa T7, CN:** cả 3 ăn ở nhà, nấu mới đủ mâm như bữa tối.
- **Tối:** 1–2 món mặn + 1 món rau + 1 canh.

**Cơm hộp**
- Tối CN–T5: nấu dư món mặn khoảng 6 suất (3 tối + 2 hộp + 1 trưa ở nhà). Tối T6, T7 không nấu dư.
- Món mặn để hộp phải hâm lại vẫn ngon: kho, rim, rang, xào, chiên, rán. Không cho canh, rau luộc, cá nhiều xương vào hộp.
- Đánh dấu 🍱 vào món nấu dư để mang hộp.
- Trưa T2 lấy từ tối CN tuần trước. Nếu lịch sử không có tối CN tuần trước, gợi ý 1 món mặn cho **tối CN hôm đi chợ** (dùng đồ vừa mua) và tính vào danh sách mua.

**Cân đối dinh dưỡng** (được lặp món, nhưng phải cân)
- Mỗi ngày đủ 4 nhóm: đạm, rau, tinh bột, chất béo. Bữa trưa và tối nào cũng có rau.
- Đạm xoay vòng: heo, gà, bò, cá/tôm, trứng, đậu phụ. Cá hoặc hải sản ≥ 2 bữa/tuần.
- Không quá 2 bữa chính liền nhau cùng một loại thịt. Không lặp y hệt món mặn chính 2 ngày liền.
- Món chiên rán ≤ 3 bữa/tuần. Có luộc, hấp, canh để cân lại.
- Không tính kcal.

**Đồ tươi** (đi chợ 1 lần vào CN)
- 2–3 ngày đầu: rau lá, cá/tôm tươi, đậu phụ, đồ ghi "(sắp hỏng)".
- Giữa và cuối tuần: củ quả để lâu (bí, su su, cà rốt, bắp cải, khoai, bầu), trứng, đồ đông lạnh.
- Món dùng đồ đông lạnh thì ghi "rã đông từ tối hôm trước".

**Bếp**: bếp nấu, nồi cơm điện, nồi chiên không dầu. Không có lò nướng.

**Lượng tham khảo cho 3 người lớn, mỗi bữa**: thịt/cá 300–400g (2 món mặn thì chia nhau); bữa nấu dư cho hộp khoảng 600g; rau 400–500g; trứng 4–6 quả; đậu phụ 2–3 bìa.

## 4. Mua thêm ít nhất

- Làm món từ đồ có sẵn trước. Chỉ mua khi thiếu nhóm dinh dưỡng, thiếu lượng cho cả tuần, hoặc thiếu rau tươi cho cuối tuần.
- Gạo và gia vị cơ bản (mắm, muối, dầu ăn, đường, hạt nêm, tiêu, hành tỏi khô) coi như nhà luôn có, trừ khi người dùng nói đã hết.
- Ghi số lượng ước tính theo lượng tham khảo ở trên.
- **Trước khi chốt, cộng lượng**: với mỗi loại đạm (từng loại thịt, cá, trứng, đậu), cộng lượng mọi bữa dùng nó (bữa 🍱 tính ~600g) rồi so với lượng đang có. Thiếu thì đổi món hoặc đưa phần thiếu vào danh sách mua. Đừng để 1 phần nguyên liệu bị chia cho nhiều bữa hơn lượng cho phép.
- Không cần mua gì thì ghi rõ "Không cần mua thêm".

## 5. Trả kết quả trong chat

Dùng đúng khung này:

```markdown
## Thực đơn tuần T2 DD/MM – CN DD/MM

| Thứ | Sáng | Trưa | Tối |
|---|---|---|---|
| T2 | … | Hộp + ở nhà: <món dư tối CN> | <mặn> 🍱 · <rau> · <canh> |
| … | | | |
| T7 | … | <mặn> · <rau> · <canh> | … |
| CN | … | … | <mặn> 🍱 · <rau> · <canh> |

🍱 = nấu dư để mang hộp hôm sau.

### Chuẩn bị trước
- Tối T3: rã đông …

### Cần mua thêm (chợ CN)
- **Thịt, cá:** …
- **Rau, củ:** …
- **Khác:** …

### Cân đối dinh dưỡng
<2–3 dòng: đạm xoay vòng thế nào, mấy bữa cá, rau đủ chưa>

### Còn dư cuối tuần
<đồ chưa dùng hết, nếu có>
```

## 6. Lưu lịch sử

Lưu đúng nội dung ở bước 5 vào `~/thuc-don/<năm>-W<tuần ISO, 2 chữ số>.md`, tính theo ngày T2 của thực đơn, ví dụ `2026-W51.md`. Tạo thư mục nếu chưa có. File đã tồn tại thì hỏi người dùng ghi đè hay lưu thành `…-2.md`.

Lịch sử chỉ nằm trên máy. Không đưa vào repo nào.

Sau khi lưu, báo đường dẫn file trong một dòng. Người dùng muốn đổi món nào thì sửa thực đơn, danh sách mua, rồi lưu đè lại file.
