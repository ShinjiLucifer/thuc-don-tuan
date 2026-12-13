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
- 2 túi thịt lợn (đông lạnh), 1 túi thịt bò, 1 con gà, 10 trứng, 2 bìa đậu phụ
- rau muống (sắp hỏng), bí xanh, 1 bắp cải, cà rốt
- mì tôm, bún khô
Có món ghét / có khách / ngày nào ăn ngoài thì ghi thêm.
```

Ghi chú `(đông lạnh)`, `(sắp hỏng)` là tuỳ chọn. Món không ghi chú thì tự đoán theo loại đồ.

Mặc định làm đủ T2–CN của **tuần bắt đầu từ T2 kế tiếp** (hôm nay là T2 thì là tuần này). Chỉ làm một phần tuần khi người dùng nói rõ, ví dụ "từ T4".

## 2. Đọc lịch sử

Tìm file mới nhất trong `~/thuc-don/` (Windows: `%USERPROFILE%\thuc-don\`). Có thì đọc để:
- tránh lặp y hệt thực đơn tuần trước, tránh dồn loại đạm tuần trước ăn nhiều;
- tránh trùng món tối CN tuần trước với món trưa T2 tuần này.

Chưa có file nào thì bỏ qua bước này.

## 3. Luật lên thực đơn

**Người ăn**
- 3 người lớn, không dị ứng, không ăn kiêng (trừ khi người dùng ghi khác).
- **Sáng (mọi ngày):** cả 3 ăn ở nhà. Món nhanh, ≤ 15 phút: xôi, bánh mì, mì/bún/phở nấu nhanh, cháo, trứng, khoai…
- **Trưa T2–T6:** nấu riêng **buổi sáng**, đủ 3 suất: 2 người mang cơm hộp, 1 người ăn ở nhà cùng món đó. Mâm trưa gọn: **cơm + 1 món mặn + 1 canh** (hết canh thì thay bằng 1 món rau).
- **Trưa T7, CN:** cả 3 ăn ở nhà, nấu đủ mâm như bữa tối.
- **Tối:** 1–2 món mặn + 1 món rau + 1 canh, nấu vừa đủ 3 suất, không nấu dư.

**Bữa trưa nấu buổi sáng (T2–T6)**
- Sáng phải nấu cả bữa sáng lẫn bữa trưa, nên món trưa phải nhanh, khoảng 30 phút: rim, rang, xào, kho nhanh, rán, chiên bằng nồi chiên; canh nấu nhanh (rau, bí, cà chua, đậu).
- Món cần ướp hoặc sơ chế thì ghi vào "Chuẩn bị trước" cho tối hôm trước.
- Món trưa mang hộp phải để được đến trưa và hâm lại vẫn ngon. Tránh cá nhiều xương và rau lá luộc dễ úng.
- Không trùng món mặn với bữa tối ngay trước hay ngay sau đó.

**Cân đối dinh dưỡng** (được lặp món, nhưng phải cân)
- Mỗi ngày đủ 4 nhóm: đạm, rau, tinh bột, chất béo. Bữa trưa và tối nào cũng có rau (canh rau, canh bí… tính là rau).
- Đạm xoay vòng: heo, gà, bò, cá/tôm, trứng, đậu phụ. Cá hoặc hải sản ≥ 2 bữa/tuần.
- Không quá 2 bữa chính liền nhau cùng một loại thịt. Không lặp y hệt món mặn chính 2 ngày liền.
- Món chiên rán ≤ 3 bữa/tuần. Có luộc, hấp, canh để cân lại.
- Không tính kcal.

**Đồ tươi** (đi chợ 1 lần vào CN)
- 2–3 ngày đầu: rau lá, cá/tôm tươi, đậu phụ, đồ ghi "(sắp hỏng)".
- Giữa và cuối tuần: củ quả để lâu (bí, su su, cà rốt, bắp cải, khoai, bầu), trứng, đồ đông lạnh.
- Món dùng đồ đông lạnh thì ghi "rã đông từ tối hôm trước".

**Bếp**: bếp nấu, nồi cơm điện, nồi chiên không dầu. Không có lò nướng.

**Cách đếm lượng**
- Người dùng ghi đồ theo **đơn vị đã chia sẵn**, ví dụ "2 túi thịt lợn, 1 túi thịt bò, 1 con gà, 10 trứng". Đếm đúng theo đơn vị đó, không quy ra gram.
- Mặc định **1 túi thịt hoặc cá = 1 món mặn cho 3 người**, dùng hết trong 1 lần nấu. Không chia 1 túi cho nhiều bữa. Riêng 1 con gà thì được chia 2 món (ví dụ nửa rang, nửa luộc), ghi rõ "chia đôi gà" trong phần chuẩn bị.
- Trứng khoảng 4–6 quả/món, đậu phụ 2–3 bìa/món, rau 1–2 bó/món.
- Người dùng ghi chú khác (ví dụ "túi bò nhỏ, nửa bữa") thì làm theo ghi chú.

## 4. Mua thêm ít nhất

- Làm món từ đồ có sẵn trước. Chỉ mua khi thiếu nhóm dinh dưỡng, thiếu lượng cho cả tuần, hoặc thiếu rau tươi cho cuối tuần.
- Gạo và gia vị cơ bản (mắm, muối, dầu ăn, đường, hạt nêm, tiêu, hành tỏi khô) coi như nhà luôn có, trừ khi người dùng nói đã hết.
- Ghi đồ cần mua bằng **cùng loại đơn vị** người dùng dùng (túi, con, quả, bìa, bó), kèm lượng gợi ý mua ngoài chợ cho 1 túi, ví dụ "1 túi tôm (~300g)".
- **Trước khi chốt, đếm lại**: với mỗi loại đạm, đếm số món dùng nó trong tuần (mỗi món 1 túi) rồi so với số túi đang có. Thiếu thì đổi món hoặc đưa phần thiếu vào danh sách mua. Thừa thì ghi vào "Còn dư cuối tuần".
- Không cần mua gì thì ghi rõ "Không cần mua thêm".

## 5. Trả kết quả trong chat

Dùng đúng khung này:

```markdown
## Thực đơn tuần T2 DD/MM – CN DD/MM

| Thứ | Sáng | Trưa | Tối |
|---|---|---|---|
| T2 | … | 🍱 <mặn> · <canh> | <mặn> · <rau> · <canh> |
| … | | | |
| T7 | … | <mặn> · <rau> · <canh> | … |
| CN | … | … | … |

🍱 = nấu buổi sáng, 2 hộp mang đi + 1 suất ăn ở nhà.

### Chuẩn bị trước
- Tối T2: rã đông túi … (trưa T3), ướp …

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
