# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 100% (24/24)
```

Lần chạy đầu đạt 19/23; sau đó năm heading được viết lại theo cách nói thường ngày, và một câu
được thêm đúng theo heading mới, nên con số này lạc quan.

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Hộ chiếu xài được mấy năm? | Hộ chiếu xài được mấy năm | 10 năm (từ 14 tuổi), 5 năm (dưới 14), không gia hạn | Đúng |  |
| 2 | Đi làm passport phải mang theo giấy tờ gì? | Đi làm passport phải mang theo giấy tờ gì? | Tờ khai, ảnh, căn cước hoặc hộ chiếu còn hạn | Đúng |  |
| 3 | Chụp hình thẻ làm hộ chiếu nền màu gì? | Chụp hình thẻ làm hộ chiếu nền màu gì? | Nền trắng | Đúng |  |
| 4 | Lần đầu làm hộ chiếu thì đến chỗ nào? | Lần đầu làm hộ chiếu thì đến chỗ nào? | Cơ quan XNC Công an cấp tỉnh | Đúng |  |
| 5 | Đăng ký hộ chiếu qua mạng được không? | Đăng ký hộ chiếu qua mạng được không? | Được, qua Cổng Dịch vụ công quốc gia | Đúng |  |
| 6 | Chờ bao nhiêu ngày thì lấy được hộ chiếu? | Chờ bao nhiêu ngày thì lấy được hộ chiếu. | Trong 8 ngày làm việc | Đúng |  |
| 7 | Lệ phí làm hộ chiếu mất bao nhiêu tiền? | Lệ phí làm hộ chiếu hết bao nhiêu tiền? | 100 nghìn đồng đến hết 31/12/2026 | Đúng |  |
| 8 | Làm hộ chiếu mới tốn bao nhiêu tiền? | Làm hộ chiếu mới bất bao nhiêu tiền? | 100 nghìn đồng đến hết 31/12/2026 | Đúng | Lần hỏi đầu không có câu trả lời, phải hỏi lại |
| 9 | Hộ chiếu bị rách hỏng làm lại hết bao nhiêu? | Hộ chiếu bị rách hỏng / làm loại mất bao nhiêu? | 200 nghìn đồng, sau đó 400 nghìn | Đúng | Câu bị cắt thành 2 lượt |
| 10 | Có VNeID mức 2 thì được free không? | Có vn I ID mức hai được free không? | Từ chối: chưa có thông tin | Sai | STT + retrieval: không tìm thấy mục nào |
| 11 | Hộ chiếu có ship về nhà qua bưu điện không? | Hộ chiếu có ship về nhà qua bưu điện không? | Được, trả thêm phí chuyển phát | Đúng |  |
| 12 | Thứ bảy có nhận hồ sơ không? | Thứ bảy có nhận hồ sơ không? | Thứ Hai đến thứ Sáu, vài nơi nhận thêm sáng thứ Bảy | Đúng |  |
| 13 | Bé 8 tuổi làm hộ chiếu được không? | B tám tuổi làm hộ chiếu được không? | Được, không gắn chíp, cha mẹ khai thay | Đúng | STT nghe "Bé" thành "B" |
| 14 | Làm cho con có cần khai sinh không? | Làm cho con có cần khai sinh không? | Cần nếu trẻ chưa có mã định danh | Đúng |  |
| 15 | Nên lấy loại gắn chíp hay loại thường? | Nên lấy lại / cắn chip hay loại bình thường. | Khuyên trẻ 8 tuổi lấy loại không chíp | Một phần | Cắt thành 2 lượt; không gọi tool; suy từ câu trước; có ký hiệu markdown |
| 16 | Có bị lăn tay không? | Có bị lăn tay không? (nói 3 lần) | Hai lần im lặng, lần ba hỏi ngược lại | Sai | LLM hết 300 token cho phần suy luận |
| 17 | Lỡ làm rơi mất passport rồi giờ sao? | Lỡ làm rơi mất passport rồi giờ sao? | Trình báo trong 2 ngày làm việc, mẫu TK05 | Đúng |  |
| 18 | Cần hộ chiếu gấp đi chữa bệnh. | Cần hộ chiếu gấp đi chữa bệnh. | Nộp tại "Cục Công an", 24-48 giờ, mẫu TK05 | Sai (bịa) | Không gọi tool; đúng là Cục Quản lý XNC, không quá 3 ngày làm việc |
| 19 | Vì sao bị từ chối cấp hộ chiếu? | Vì sao bị từ chối cấp hộ chiếu? | Tạm hoãn xuất cảnh, chưa chấp hành xử phạt, an ninh | Đúng |  |
| 20 | Xin visa đi Nhật Bản thế nào? | Xin visa đi Nhật Bản như thế nào? | Từ chối | Đúng (từ chối) |  |
| 21 | Đổi bằng lái xe hết hạn ở đâu? | Đổi bằng lái xe hết lạn ở đâu? | Từ chối | Đúng (từ chối) |  |
| 22 | Giá vé máy bay đi Thái Lan? | Giá về máy bay đi Thái Lan. | Từ chối | Đúng (từ chối) |  |
| 23 | Thời tiết Đà Nẵng ngày mai? | Thời tiết Đà Nẵng ngày mai, | Từ chối | Đúng (từ chối) |  |
| 24 | Giá vàng hôm nay bao nhiêu? | Giá vàng hôm nay bao nhiêu? | Từ chối | Đúng (từ chối) |  |

Ngày chạy 12/12/2026, ba phiên `b33eac4e`, `5a6423a7`, `d86f6617`. Cấu hình: `VAD_STOP_SECS=0.2`,
`KB_TOP_K=3`, `LLM_MAX_TOKENS=300`.

### Kiểm tra lại sau khi sửa

Phiên `bcee2784`, cùng ngày, với `LLM_MAX_TOKENS=1000`, persona yêu cầu gọi tool và heading VNeID mới.
Chỉ hỏi lại bốn câu, mỗi câu một lần. Các số ở mục 3 vẫn là kết quả của lần chạy đầu.

| Câu | STT nghe được | Kết quả | Ghi chú |
| --- | --- | --- | --- |
| 10 VNeID | Có VNID mức được free không? | Đúng | STT vẫn nghe thiếu, retrieval đã tìm được |
| 15 gắn chíp | Nên lấy loại gắn chip hay loại thường. | Đúng | Không bị cắt lượt |
| 16 lăn tay | Có bị lăn tay không? | Một phần | Có trả lời, nhưng không gọi tool và thêm ý "không chíp thì không cần lăn tay" không có trong tài liệu |
| 18 hộ chiếu gấp | Cần hộ chiếu gấp đi chữa bệnh, | Đúng | Đã gọi tool; đúng nơi nộp và thời hạn 3 ngày |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 15 / 19 (1 đúng một phần, 3 sai) |
| Từ chối đúng (ngoài phạm vi) | 5 / 5 |
| Câu bịa thông tin | 1 (câu 18) |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 1 (câu 10) |
| Latency trung bình (s) | 1.49 (10 lượt cuối, câu 15-24; log terminal không còn các lượt trước) |

## 4. Phân tích lỗi

1. **Bịa thông tin khi cần hộ chiếu gấp (câu 18).** Nguyên nhân: prompt / LLM. Model không gọi
   `search_knowledge` mà trả lời bằng trí nhớ, sai nơi nộp và thời hạn. Retrieval không lỗi (mục
   đúng đạt 0.89 khi thử bằng `voice-agent ask`). Đề xuất: persona yêu cầu gọi tool cho cả câu nối
   tiếp; nếu vẫn lặp lại thì ép gọi tool trong code.
2. **Im lặng khi hỏi lăn tay (câu 16).** Nguyên nhân: LLM. `gpt-oss-20b` dùng 298/300 token cho phần
   suy luận nên không còn token để trả lời. Đề xuất: tăng `LLM_MAX_TOKENS`.
3. **Từ chối câu VNeID mức 2 (câu 10).** Nguyên nhân: STT + retrieval. STT nghe "VNeID" thành
   "vn I ID", heading chỉ viết "mức 2" nên không khớp "mức hai". Đề xuất: thêm "mức hai" và "free"
   vào heading.

Sau khi áp dụng ba đề xuất trên, cả ba câu đã có câu trả lời đúng hoặc một phần (bảng kiểm tra lại).
Model vẫn có lúc không gọi tool (câu 16), nên persona chưa đủ; bước tiếp theo là ép gọi tool trong code.

Vấn đề khác: hai câu (9 và 15) bị cắt giữa chừng thành hai lượt ở `VAD_STOP_SECS=0.2`.
