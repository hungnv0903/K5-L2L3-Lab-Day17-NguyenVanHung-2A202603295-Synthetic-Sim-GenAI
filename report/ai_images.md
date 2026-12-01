# Ảnh sinh bằng AI

- Model / công cụ:
  - **Lô ban đầu (40 ảnh, giữ 2 ảnh ở G1):** `stable-diffusion-v1-5/stable-diffusion-v1-5` chạy trên Google Colab (T4 GPU, độ phân giải `768×432`, `28` bước suy luận, `guidance_scale=7.5`, tuân thủ giấy phép CreativeML OpenRAIL-M).
  - **Lô bổ sung & nâng chất lượng (23 ảnh, giữ cả 23 ảnh):** `gemini-3.1-flash-image` (tỷ lệ `16:9` dashcam POV, xuất PNG) cho toàn bộ 5 nhóm **G2** (`5` ảnh), **G3** (`5` ảnh), **G4** (`5` ảnh), **G5** (`5` ảnh) và `3` ảnh của **G1** (`g1_03.png`–`g1_05.png`).

- Prompt (ghi các prompt đã dùng):
  - **Nhóm Stable Diffusion v1.5** (dùng chung `negative_prompt`: `"distorted limbs, warped wheels, duplicate objects, extra heads, illustration, cartoon, anime, aerial view, watermark, unreadable large text"`):
    - **G1:** `"Realistic forward-facing dashcam photo, Vietnamese residential street, stationary city bus at curb, child stepping out from behind the parked bus, natural proportions"`
    - **G2:** `"Realistic forward-facing dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing road in front of headlights, wet asphalt reflections"`
    - **G3:** `"Realistic forward-facing dashcam photo, narrow Vietnamese alley in daytime, parked cars on side, pedestrians walking and motorbike riders ahead"`
    - **G4:** `"Realistic forward-facing dashcam photo, Vietnamese road in dense morning fog and backlight glare, bus and cars ahead, person on roadside"`
    - **G5:** `"Realistic forward-facing dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians crossing"`
  - **Nhóm bổ sung bằng `gemini-3.1-flash-image`** (khung hình 16:9 góc nhìn dashcam ngang tầm kính lái, không text overlay/timestamp/watermark, các đối tượng tách rõ để gán box):
    - **G1 (`g1_03`–`g1_05`):** Phố dân cư Việt Nam ban ngày, xe buýt thành phố đỗ sát lề đường và trẻ em bước/chạy ra từ phía sau xe buýt, kèm xe con hoặc người đi xe máy xung quanh.
    - **G2 (`g2_01`–`g2_05`):** Phố Hà Nội ban đêm trời mưa nhìn qua kính lái có cần gạt nước, người đi bộ mặc áo mưa/cầm ô băng qua vạch kẻ đường trước ánh đèn pha, đường ướt phản chiếu và có ô tô/xe buýt phía trước.
    - **G3 (`g3_01`–`g3_05`):** Ngõ/phố hẹp Việt Nam ban ngày với nhà ống, hàng quán, dây điện, 1–2 ô tô đỗ ven đường, người đi bộ và người đi xe máy lưu thông rõ nét.
    - **G4 (`g4_01`–`g4_05`):** Đường phố Việt Nam trong điều kiện sương mù buổi sáng (`3` ảnh) và ngược sáng mặt trời gắt (`2` ảnh), thấy rõ xe buýt, ô tô phía trước và người đứng/đi bộ bên đường.
    - **G5 (`g5_01`–`g5_05`):** Đường phố/ngã tư Việt Nam giờ tan tầm đông đúc nhìn từ kính lái ô tô, có xe buýt, nhiều ô tô xếp hàng, người đi xe máy và người đi bộ qua đường.

- Số ảnh sinh ra: **63 ảnh** (`40` ảnh từ Stable Diffusion v1.5 — 8 ảnh/nhóm; cộng `23` ảnh sinh bổ sung bằng `gemini-3.1-flash-image`). Số ảnh giữ lại: **25 ảnh** (đủ 5 nhóm `G1`–`G5`, mỗi nhóm **5 ảnh**; đã loại **38 ảnh** từ lô SD 1.5 do lỗi biến dạng, sai góc nhìn, thiếu đối tượng hoặc kém sắc nét so với bản thay thế).

- Lỗi thường gặp ở ảnh AI:
  - **Từ khóa thời tiết lấn át và làm biến mất đối tượng (SD 1.5):** Toàn bộ `8/8` ảnh G4 ban đầu chỉ sinh ra đường rừng sương mù trống trơn (không có xe buýt, ô tô hay người nào); toàn bộ `8/8` ảnh G2 bị hiệu ứng phản chiếu mặt đường ướt kéo góc camera xuống sát vũng nước, nhòe bokeh và mất người đi bộ băng qua đường.
  - **Sai góc nhìn và bệt đám đông (SD 1.5):** Ở nhóm G5 giờ tan tầm, nhiều ảnh bị chuyển thành góc nhìn từ trên cao (flycam/cầu vượt) và đám đông hòa thành khối bệt không thể tách box từng người.
  - **Biến dạng hình học & ghép dính vật thể (SD 1.5):** Xe ô tô bị dính liền vào đuôi xe buýt (`g1_03` cũ), bánh xe lơ lửng giữa ngõ (`g3_03` cũ), bàn chân người biến dạng hoặc sinh thiếu chủ thể (`g1_02`, `g1_07` cũ không có trẻ em).
  - **Nhiễu chi tiết nhỏ & chữ viết (`gemini-3.1-flash-image`):** Dù bố cục và ánh sáng rất thật, một số biển hiệu cửa hàng hoặc biển số xe ở xa vẫn bị sai chính tả tiếng Việt/ký tự nhòe, và các phương tiện/người ở rất xa cần bỏ qua khi gán nhãn (`< 20×20 px`).

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Ảnh AI hơn CARLA:**
    - **Đúng bối cảnh và giao thông Việt Nam:** Tái hiện tự nhiên ngõ hẹp, nhà ống, hàng quán, xe máy đông đúc, xe buýt nội đô Việt Nam và nhiều độ tuổi (có trẻ em bước ra từ sau xe buýt) — những tình huống lô CARLA `Town03` hoàn toàn thiếu.
    - **Ánh sáng, thời tiết và vật lý tự nhiên hơn:** Thể hiện tốt hạt mưa trên kính lái, ánh đèn pha phản chiếu trên đường ướt, sương mù làm mờ dần hậu cảnh và ánh nắng ngược sáng; không mắc các lỗi phi vật lý kiểu simulator như xe buýt leo vỉa hè, đâm xuyên cây/cột bê tông hay kẹt ngang đường hầm như lô CARLA.
  - **Ảnh AI kém CARLA:**
    - **Không có nhãn ground-truth tự động:** Phải tự gán nhãn thủ công toàn bộ **25 ảnh** với **248 bounding box** (`137 person`, `86 car`, `25 bus`, trong đó có `66` box `occluded` và `1` box `truncated` trong `ai_images/boxes.xml`), tốn công sức và dễ lệch ranh giới chủ quan ở cảnh đông đúc (`G5`).
    - **Thiếu dữ liệu đa kênh và độ chính xác hình học:** Không có sẵn instance/semantic segmentation mask, depth map hay chỉ số `visibility` tính theo pixel chính xác như CARLA; không điều khiển được chính xác khoảng cách mét (`10–12 m`), góc pitch hay tọa độ từng tác nhân bằng thông số số học.
    - **Cần khâu kiểm duyệt thủ công cao:** Mô hình tạo sinh có thể bỏ sót vật thể trong prompt hoặc gây ảo giác biến dạng nên bắt buộc phải sinh dư và lọc bỏ nhiều ảnh hỏng trước khi dùng.
