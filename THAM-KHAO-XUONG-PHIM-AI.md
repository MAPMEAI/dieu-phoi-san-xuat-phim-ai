# THAM KHẢO — Cơ chế xưởng phim AI tự động (nguồn ngoài, đã gỡ mọi tên riêng)
Tỷ gửi tham khảo 04/12/2026, lệnh "tham khảo đi". Chỉ lấy CƠ CHẾ hay áp cho app của mình, không lấy lời quảng cáo, không ghi tên người/đơn vị/tên miền của bên nguồn.

## Cơ chế lấy áp cho app Điều Phối Sản Xuất Phim AI (Gehihi + Muse)

1. **Sổ cái trạng thái dự án — 1 người ghi duy nhất**: chỉ Điều phối viên được ghi sổ cái → chống 2 trợ lý cùng gửi trùng 1 cảnh, chống rối trạng thái khi chạy dài nhiều giờ/ngày. (Khớp chốt "lưu trạng thái ngoài khung chat" của mình.)
2. **Phiếu phân cảnh 8 mục** cho mỗi ca việc: (1) tổ phụ trách (2) tài liệu cần xem — chỉ mở đúng trang hướng dẫn của khâu đó, không ôm cả tủ (3) hồ sơ phim — đường dẫn thư mục (4) yêu cầu cảnh quay + chế độ duyệt đã khóa (5) đạo cụ đầu vào: file âm thanh, ảnh mẫu nhân vật, cửa sổ trình duyệt được phép (6) tiêu chuẩn đầu ra: nơi đặt file + thông số khung hình/âm lượng (7) điểm dừng an toàn: khi nào xong ca, thao tác cấm tự làm (8) biên bản bàn giao: đạt/hỏng + mã kiểm tra file.
3. **Chia phim**: trường đoạn 15 giây → cú máy 6–10 giây, mỗi cảnh 1 hành động rõ ràng, nối mượt tư thế sang cảnh kế tiếp. (Của mình: clip Muse 10 giây, 1 hành động chính — khớp.)
4. **Thiết kế tách rời**: nhân vật / đạo cụ / bối cảnh vẽ riêng trên phông trắng rồi mới ghép — nhân vật tay trống, đạo cụ (khăn, sổ tay) vẽ riêng một tờ, sang cảnh sau không bị dính đạo cụ trên tay.
5. **Kho tư liệu dùng lại**: phục trang, bối cảnh, giọng đọc đã làm đẹp từ tập trước cất kho, tập sau lấy ra dùng tiếp, không vẽ lại từ đầu. (Mở rộng Character Bible thành kho tư liệu toàn dự án.)
6. **Animatic duyệt từng hồi**: ghép tranh phân cảnh + thoại nháp thành bản xem thử đúng thời lượng, duyệt hồi nào mới quay thật hồi đó; hoặc chế độ duyệt tự động chạy thẳng tới bản cuối. Hai chế độ duyệt phải cho chọn ngay từ đầu dự án.
7. **Gửi quay tuần tự, có khóa chống trùng**: mỗi đợt tối đa 6 cảnh, quay tuần tự từng cảnh (xong cảnh trước mới gửi cảnh sau), tránh nghẽn máy chủ giờ cao điểm. → Con số tham khảo cho chia lô: ≤6 cảnh/lượt.
8. **Chỉ quay lại cảnh lỗi**: cảnh đạt cất kho khóa sổ ngay; đợt 5 cảnh đạt 4 thì chỉ quay đúp 1 cảnh hỏng — tiết kiệm 80–90% hạn mức. (Khớp cổng hậu kỳ của mình.)
9. **QA độc lập, không tin lời tự khen của tool gen** — 4 vòng kiểm tra:
   - V1 Trên giấy: tổng thời lượng khớp từng giây; không quá 6 cảnh/cuộn; diễn tả bằng hành động cơ thể cụ thể, cấm chữ chung chung ("buồn", "cô đơn"); khóa máy đứng yên ở cảnh có chữ viết; an toàn hình ảnh trẻ em.
   - V2 Soi diễn xuất & hình: mặt + màu áo giữ nguyên giữa các cảnh không; tay đúng 5 ngón; có bóng người thừa lọt khung không; khung cuối còn mượt tới giây chót không.
   - V3 Soi chữ tiếng Việt: đủ dấu (ư, ơ, ờ, ữ...), không ô vuông lỗi font; lề thoáng; phụ đề không đè mặt; nhịp chữ vừa tầm đọc.
   - V4 Hòa âm & chiếu kiểm toàn cuốn: độ lớn âm thanh chuẩn (thoại nổi trên nhạc/nền), khoảng lặng đúng ý đồ, đếm đủ khung hình theo thời lượng × fps, giải mã thử đầu→cuối không vết xước.
10. **Mẹo chữ trên phim**: lúc quay, giấy/biển trong cảnh giữ TRẮNG TINH; hậu kỳ mới in chữ tiếng Việt đúng font/dấu lên — tránh chữ AI méo mó.
11. **Bàn giao**: bản Master sạch (không đóng cứng phụ đề, để lưu trữ/xuất đa ngữ) + bản 1080p chuẩn hóa âm lượng để đăng ngay; trước bàn giao chiếu kiểm toàn cuốn + đối chiếu dung lượng file.
12. **Ca thợ ngắn, giải tán ngay**: agent phụ làm ca ngắn xong giải tán, dữ liệu nặng để ở "bàn thợ", điều phối viên chỉ cầm biên bản mỏng → giữ tỉnh táo để chạy đường dài. (Áp cho Gehihi: làm theo lô nhỏ, hồ sơ trạng thái luôn mỏng gọn.)
13. **Quyết định chủ quyền thuộc về người**: chốt câu chuyện + cái kết, chọn nhạc, duyệt chi phí phát sinh, xem bản hoàn chỉnh trước công chiếu — máy không tự quyết các mục này.

## Khác biệt khi áp cho mình
- Bên nguồn: gen video bằng trình duyệt web + dựng bằng phần mềm dựng phim phổ thông, chạy bằng các gói thuê bao AI.
- Bên mình: Gehihi điều phối + viết prompt → Muse gen video 10s → mang clip về Gehihi hậu kỳ/QC. Mọi cơ chế trên giữ nguyên, chỉ thay khâu gen bằng Muse và khâu dựng bằng hậu kỳ tại Gehihi.
