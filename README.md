# thuc-don-tuan

Skill cho Claude Code: dán danh sách đồ đang có trong bếp, nhận lại thực đơn T2–CN (Sáng/Trưa/Tối) cho 3 người kiểu cơm nhà miền Bắc, kèm danh sách cần mua thêm ít nhất có thể cho buổi chợ CN.

- Bữa tối 1–2 món mặn + rau + canh. Trưa ngày thường nấu buổi sáng (1 mặn + 1 canh), đánh dấu 🍱: 2 hộp mang đi + 1 suất ở nhà.
- Cân đối dinh dưỡng: đủ đạm, rau, tinh bột, chất béo mỗi ngày; đạm xoay vòng; cá ≥ 2 bữa/tuần.
- Xếp đồ tươi dùng trước, đồ đông lạnh và củ quả dùng sau.
- Lưu lịch sử vào `~/thuc-don/<năm>-W<tuần>.md` để tuần sau không lặp.

## Cài đặt

Cách 1, cài dạng plugin (trong Claude Code):

```
/plugin marketplace add ShinjiLucifer/thuc-don-tuan
/plugin install thuc-don-tuan@thuc-don-tuan
```

Cách 2, copy thẳng skill:

```
git clone https://github.com/ShinjiLucifer/thuc-don-tuan
cp -r thuc-don-tuan/skills/thuc-don-tuan ~/.claude/skills/
```

## Dùng

```
/thuc-don-tuan
- 2 túi thịt lợn (đông lạnh), 1 túi thịt bò, 1 con gà, 10 trứng, 2 bìa đậu phụ
- rau muống (sắp hỏng), bí xanh, 1 bắp cải, cà rốt
- mì tôm, bún khô
```

Gọi mà không kèm danh sách đồ thì Claude sẽ hỏi lại.

Muốn đổi luật (số người, ai mang cơm hộp, ngày đi chợ…) thì sửa `skills/thuc-don-tuan/SKILL.md`.
