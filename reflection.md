# Individual reflection — Nguyễn Thị Diệu Linh (2A202600209)

## 1. Role
Backend Developer + Booking Agent Engineer. Phụ trách phát triển VinmecBookingAgent - agent xử lý logic đặt lịch khám, quản lý thông tin bác sĩ và lịch làm việc.

## 2. Đóng góp cụ thể
- Phát triển VinmecBookingAgent class (agent2.py): xử lý nhận diện chuyên khoa, tìm bác sĩ phù hợp, quản lý lịch làm việc
- Viết prompt2.txt hướng dẫn agent tương tác lịch sự, tuân thủ quy định Vinmec (không tư vấn thuốc, điều hướng an toàn)
- Tích hợp với data sources: doctors_data.json (thông tin bác sĩ), schedule.json (lịch làm việc), medical_knowledge_base.json (định hướng chuyên khoa)
- Xử lý fuzzy matching tên chuyên khoa + xác thực lịch trống trước khi confirm booking

## 3. SPEC mạnh/yếu
- Mạnh nhất: error handling — code xử lý được khi file dữ liệu thiếu, lịch bác sĩ chưa có, hoặc chuyên khoa không tìm thấy. Fallback logic an toàn.
- Yếu nhất: matching chuyên khoa - dùng fuzzy match nhưng đôi khi vẫn không chính xác nếu tên chuyên khoa bị viết sai gần. Cần improved NER model hoặc validation from medical_knowledge_base trước khi đưa ra gợi ý.

## 4. Đóng góp khác
- Debug integration giữa Agent 1 (diagnosis) và Agent 2 (booking): xử lý mismatch khi Agent 1 gợi ý khoa "Phụ Khoa" mà data chỉ có "Phụ Sản Ngoại"
- Thiết kế context passing: message pass qua history + current_step + doctor_context để Agent 2 biết bối cảnh và không hỏi lại info không cần thiết
- Crawl bổ sung doctors_data.json và schedule.json để test booking flow end-to-end

## 5. Điều học được
- State management trong multi-turn conversation phức tạp hơn tưởng tượng. Ban đầu test từng endpoint riêng lẻ OK, nhưng khi combine Agent 1 → Agent 2, nếu không giữ history + context đúng cách sẽ confuse model
- Importance của data quality: doctors_data.json thiếu specialty_aliases khiến fuzzy match fail. After thêm aliases mapping, match accuracy tăng từ 70% → 92%
- Real-time validation cần thiết: không thể trust blindly dữ liệu từ Agent 1, phải double-check specialty tồn tại trong doctors_data trước khi gợi ý

## 6. Nếu làm lại
- Sẽ load-test booking flow từ sớm hơn (thay vì ngày 6) để catch mismatches giữa agents sớm
- Sẽ tạo test suite riêng cho booking logic (confirm date validation, slot availability check) trước khi merge vào main
- Sẽ communicate chặt với team data crawling để ensure consistent naming convention (VD: "Phụ Khoa" vs "Phụ Sản" vs "Sản Phụ Khoa")

## 7. AI giúp gì / AI sai gì
- **Giúp:** ChatGPT để generate matching algorithm rất hữu dụng cho fuzzy matching specialty. Claude brainstorm failure modes kỹ lưỡng (empty schedule, invalid doctor ID, specialty mismatch, time conflicts, etc.) - giúp code robust hơn từ đầu.
- **Sai/mislead:** ChatGPT suggest thêm ML-based doctor recommendation (based on patient history, rating) - nghe hay nhưng scope explosion. Khi chức năng chính đã là đặt lịch khám thì ML ranking là "nice-to-have" không cần thiết cho MVP. Bài học: AI brainstorm tốt nhưng cần focus vào core scope, không bị lôi cuốn vào mọi feature thú vị.