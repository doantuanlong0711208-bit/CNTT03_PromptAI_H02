# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 07
- **Họ tên:** Đoàn Tuấn Long
- **Lớp:** CNTT03
- **Link repository Pha2:** https://github.com/doantuanlong0711208-bit/CNTT03_PromptAI_H02.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt vé vào cổng ra JSON

**KET QUA AI**

```text
[
  {
    "loai_ve": "VECH",
    "ngay_choi": "2026-12-20",
    "nguoi_lon": 2,
    "tre_em": 1,
    "loai_tu": "nho",
    "ghi_chu": null
  },
  {
    "loai_ve": "VECN",
    "ngay_choi": "2027-01-03",
    "nguoi_lon": 3,
    "tre_em": 0,
    "loai_tu": null,
    "ghi_chu": "Một người đang bó bột tay"
  },
  {
    "loai_ve": "VEVIP",
    "ngay_choi": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "loai_tu": "lon",
    "ghi_chu": "Một bạn đi xe lăn"
  }
]
```

**Link trò chuyện:** https://share.gemini.google/vKB0apsUgsY0

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
1. **Tiền vé người lớn:**

* Số lượng: 8 người lớn.
* Đơn giá vé cả ngày (VECN): 250.000 đồng/vé.
* Phép tính: $8 \times 250.000 = 2.000.000$ đồng.

2. **Tiền vé trẻ em:**

* Nhóm trẻ cao từ 1 m đến 1,4 m: có 4 trẻ (cao 1,05 m; 1,15 m; 1,2 m và 1,3 m), áp dụng mức giá 60% giá vé người lớn.
* Đơn giá mỗi vé trẻ em: $250.000 \times 60\% = 150.000$ đồng.
* Thành tiền 4 trẻ em: $4 \times 150.000 = 600.000$ đồng.


* Nhóm trẻ cao dưới 1 m: có 2 bé, được miễn phí ($2 \times 0 = 0$ đồng).
* Tổng tiền vé trẻ em: $600.000 + 0 = 600.000$ đồng.

3. **Tiền vé (trước giảm giá):**

* Tổng tiền vé người lớn và trẻ em: $2.000.000 + 600.000 = 2.600.000$ đồng.

4. **Giảm giá đoàn:**

* Đoàn có 8 người lớn (đạt điều kiện từ 8 người lớn trở lên) nên được giảm 10% trên tổng tiền vé.
* Số tiền được giảm: $2.600.000 \times 10\% = 260.000$ đồng.
* Tiền vé sau giảm giá: $2.600.000 - 260.000 = 2.340.000$ đồng.

5. **Phụ thu:**

* Số lượng thuê: 6 áo phao.
* Đơn giá: 40.000 đồng/chiếc (không áp dụng giảm giá).
* Phép tính: $6 \times 40.000 = 240.000$ đồng.

6. **Tổng tiền:**

* Tổng thanh toán = Tiền vé sau giảm + Phụ thu: $2.340.000 + 240.000 = 2.580.000$ đồng.

[RESULT: 2.580.000 dong]
```

**Link trò chuyện:** https://share.gemini.google/hBeyTylUf81G

### b) Kiểm tra kết quả AI

Đúng

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{
"loai_su_co": "dong_khu_choi",
"so_khach": 4,
"so_khu_bi_dong": 2,
"tom_tat": "Khách hàng 4 người khiếu nại khu trượt nước chính và khu sóng nhân tạo đóng cả ngày mà không báo trước."
}
```

**Link trò chuyện:** https://share.gemini.google/quDiRygGtT9V

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| --- | --- | --- | --- |
| **Đúng thông tin (50%)** | 3.5 / 5.0 | **- Lỗi (thiếu điều kiện áp dụng & cần đối chiếu chính sách chuẩn):** *"Vé chiều bên em 150k thôi ạ"*, *"Mưa mà đóng cửa thì bên em hoàn tiền mặt 100% cho chị nha."* <br>

<br> **- Lý do sai:** Chưa nêu rõ khung giờ áp dụng của vé chiều và chưa xác minh phương thức/điều kiện hoàn tiền theo quy định chuẩn của công viên (nhiều quy định chỉ bảo lưu vé hoặc hoàn tiền khi đóng cửa toàn bộ khu vực theo khung giờ quy định, không tự ý cam kết "hoàn tiền mặt 100%" nếu sai chính sách). | "Dạ hiện tại giá vé buổi chiều (áp dụng từ [Khung giờ chuẩn]) là 150.000 VNĐ/vé ạ. Trong trường hợp khu vui chơi phải tạm đóng cửa do thời tiết xấu, bên em sẽ áp dụng chính sách [hoàn tiền / bảo lưu vé theo đúng quy định chuẩn] cho mình ạ." |
| **Đầy đủ (30%)** | 1.5 / 3.0 | **- Lỗi (thiếu lời mời chốt đơn):** *"Cần gì ới em nhé!"* <br>

<br> **- Lý do sai:** Đã trả lời được 2 ý hỏi về giá vé và chính sách khi trời mưa nhưng bỏ sót bước mời khách cung cấp ngày đi chơi và số lượng vé để hỗ trợ đặt chỗ. | "Chị dự định đi vào ngày nào và cần đặt bao nhiêu vé để em hỗ trợ kiểm tra và giữ vé cho mình ạ?" |
| **Giọng điệu (20%)** | 0.5 / 2.0 | **- Lỗi (dùng từ ngữ suồng sã, thiếu chuyên nghiệp):** *"Hello chị!"*, *"150k thôi ạ, mát rượi luôn."*, *"...nha. Cần gì ới em nhé!"* <br>

<br> **- Lý do sai:** Sử dụng tiếng lóng và khẩu ngữ thân mật quá mức (*"Hello"*, *"150k"*, *"mát rượi luôn"*, *"nha"*, *"ới em"*), làm giảm tính chuyên nghiệp trong giao tiếp chăm sóc khách hàng. | "Dạ em chào chị ạ!" / "150.000 VNĐ" / "...ạ. Nếu cần thêm thông tin, chị cứ nhắn lại để em hỗ trợ ngay ạ!" |
| **TỔNG ĐIỂM** | **5.5 / 10** |  |  |
```

**Link trò chuyện:** https://share.gemini.google/SYheotRje4TJ
