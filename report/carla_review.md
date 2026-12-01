# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh ngã tư chập tối đúng mức mặt trời −8°, mặt đường ướt phản chiếu ánh đèn nhưng không thấy hạt mưa rơi hay sương mù rõ theo mức mưa 42/sương 12 của S-01. Xe buýt nằm chắn ngang vạch vàng đôi giữa đường, hơi tạo cảm giác lơ lửng nhẹ ở gầm; người đi bộ băng ngang ngay trước thân xe. Khung hình hoàn toàn vắng xe con phía trước và xe chạy tự do (14 đối tượng trong cảnh đều khuất khỏi camera).
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm rất sát từng chi tiết (kể cả gương chiếu hậu xe buýt). Không có đối tượng nhìn thấy bị sót nhãn; toàn bộ 14 `car` trong `objects.json` đều có `bbox_xywh: null` nên đã được loại khỏi ảnh.
- Cần cải thiện kịch bản: Thêm particle hạt mưa và sương mờ thực tế hơn, kiểm tra lại tiếp xúc bánh xe buýt với mặt đường, và ép tối thiểu 1–2 xe con chạy tự do xuất hiện trong trường nhìn (FOV 90°) thay vì để khuất hết.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Sai lệch vật lý nghiêm trọng so với S-01: phần đuôi xe buýt đâm xuyên thẳng qua thân cây và leo lên vỉa hè trái, trong khi đầu xe hướng sát vào bức tường xám bên phải (không hợp lý để xe chạy ngang qua). Người đi bộ đứng gần đầu xe buýt; mặt đường bóng ướt nhưng thiếu hạt mưa và không có bất kỳ xe con nào khác trong khung hình (39 đối tượng còn lại đều bị khuất).
- Nhận xét nhãn: `bus #1` (`vis=0.94`) bị tán lá và thân cây che một phần ở góc trên bên trái nhưng mask và box vẫn ôm chính xác phần xe nhìn thấy; `person #3` (`vis=1.00`) chuẩn xác. Có 39 đối tượng `null` không hiện diện trong khung hình.
- Cần cải thiện kịch bản: Bổ sung kiểm tra va chạm (collision check) và khoảng trống hai bên lòng đường trước khi spawn xe buýt chắn ngang để tránh đâm xuyên cây hoặc đối đầu sát tường; bổ sung xe chạy tự do vào đoạn đường này.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Khung cảnh ngã tư rộng có đèn giao thông và tòa nhà ở nền sau khá tự nhiên về bố cục giao lộ, tuy nhiên mặt đường chỉ hơi ẩm bóng chứ không thấy mưa rơi rõ như yêu cầu mưa 42. Xe buýt đứng chắn ngang vạch kẻ đường, người đi bộ ở giữa lòng đường trước thân xe; vẫn thiếu xe con phía trước và các phương tiện khác xung quanh.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát khít viền vật thể, không bị lem sang nền hay thiếu nhãn vật nào nhìn thấy. 5 đối tượng còn lại trong metadata đều `null`.
- Cần cải thiện kịch bản: Tăng xác suất spawn xe đang dừng chờ đèn đỏ hoặc xe con ở làn kế cận trong ngã tư để đúng mật độ tối đa 40 xe của S-01, đồng thời đa dạng hóa trang phục/dáng người đi bộ thay vì lặp lại cùng một nhân vật.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Lặp lại đúng đoạn đường tường xám và vỉa hè trái như ảnh 02 (`097fbf54.png`), lần này camera lùi lại nên thân cây đứng trước đuôi xe buýt thay vì đâm xuyên, nhưng phần đuôi xe vẫn nằm chèn lên vỉa hè trái và đầu xe sát tường phải. Người đi bộ lại đứng sát mép vỉa hè bên trái gần bánh sau thay vì băng ngang giữa lòng đường; điểm tốt là đã có 1 xe con đỏ chạy ở nhánh đường bên phải. Mặt đường bóng ướt nhưng thiếu hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.93`) bị thân cây và tán lá che nhẹ nhưng mask tách rất tốt phần thân xe còn lại; `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`) đều chính xác, không sót vật thể nào.
- Cần cải thiện kịch bản: Ràng buộc vị trí người đi bộ băng qua đường nằm trên lòng đường phía trước xe buýt (không đứng sát lề vỉa hè), tránh spawn xe buýt chắn ngang những đoạn đường hẹp có tường chắn sát hai bên, và thay đổi vị trí bản đồ để giảm trùng cảnh.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt xuất hiện ở khoảng cách gần hơn 10–12 m của S-01 (chiếm gần hết chiều ngang ảnh), phần đầu xe chạm/đè sát vào chậu hoa trên vỉa hè lát gạch bên phải còn bánh sau hơi hẫng nhẹ so với mặt đường. Có người đi bộ băng ngang ở giữa, mặt đường bóng mờ nhưng thiếu hạt mưa. Ở góc xa bên phải dưới cầu kính có thấp thoáng một xe buýt đỏ nhỏ, nhưng phía trước gần camera không có xe con.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát. Đáng chú ý có `car #4` chỉ lộ một dải gầm rất mảnh dưới thân xe buýt (`bbox_xywh: [444, 295, 77, 5]`, 55 pixel, `vis=0.012`) — nhãn này nên **lọc bỏ** vì diện tích quá nhỏ và gần như không có đặc trưng hình ảnh của ô tô; ngoài ra xe buýt đỏ ở rất xa bên phải không có nhãn (do ở quá xa/ngoài phạm vi ghi nhãn).
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc hậu kỳ (`min_visible >= 0.05` hoặc `min_area`) để loại bỏ các ca bị che 99% như `car #4`; lùi camera hoặc giữ khoảng cách xe buýt đúng 10–12 m và không đặt xe chạm chậu hoa/vỉa hè.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường có tường bê tông bên trái và dãy nhà có hàng rào thấp bên phải; đầu xe buýt áp rất sát vào hàng rào/vỉa hè bên phải, người đi bộ đứng phía trước đầu xe bên phải. Không thấy xe con phía trước hay xe khác xung quanh, mặt đường có độ phản chiếu ẩm nhưng thiếu hiệu ứng mưa rơi.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) rõ ràng, bám sát ranh giới vật thể, không có nhãn rác hay bỏ sót đối tượng nào trong khung hình.
- Cần cải thiện kịch bản: Mở rộng không gian spawn xe buýt tại các ngã tư thoáng thay vì sát hàng rào/tường nhà, bổ sung xe cộ xung quanh và tạo thêm người đi bộ phụ khuất sau xe buýt đúng mô tả tùy chọn của S-01.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ảnh đạt khá tốt ý đồ có xe khác của S-01: bên trái có một xe con xanh đậm đang chạy/đỗ sát phần lề phẳng, và phía sau gầm xe buýt có thêm một xe con nữa bị che khuất phần lớn. Tuy nhiên bánh sau xe buýt hơi chớm lên mép vỉa hè trái, đầu xe sát tòa nhà gạch đỏ bên phải, và vẫn thiếu hiệu ứng hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, cắt gọn tại mép trái ảnh) đều bám sát. Riêng `car #7` (`vis=0.18`, `bbox_xywh: [428, 283, 82, 18]`) chỉ lộ phần gầm và lốp dưới bụng xe buýt, giao chồng lên box của `person #3` — có thể **cân nhắc lọc** hoặc giữ kèm cờ `occluded` làm mẫu khó (hard occlusion) vì vẫn thấy rõ hai bánh và cản gầm.
- Cần cải thiện kịch bản: Cho xe `car #7` xuất hiện ở vị trí lộ thân xe nhiều hơn (ví dụ ló phần đầu/đuôi ra khỏi xe buýt thay vì bị che toàn bộ phần trên), và giữ khoảng cách xe buýt không đè vỉa hè.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Không khớp với bối cảnh "đêm mưa" của S-01 vì xe được spawn trong đường hầm kín có đèn huỳnh quang sáng rõ và không thể có mưa, dù sàn hầm vẫn bóng loáng như ướt nước. Xe buýt nằm kẹt ngang hết bề rộng lòng đường hầm, đuôi gần chạm cột hầm bên trái và đầu sát tường gạch trắng bên phải (phi thực tế). Không có xe nào chạy tự do lộ rõ ngoại trừ một khe nhỏ dưới gầm xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát. Tuy nhiên `car #2` (`vis=0.03`, `bbox_xywh: [240, 286, 38, 9]`, 185 pixel) chỉ lộ đúng một vệt rất nhỏ dưới đuôi xe buýt và bị chân người đi bộ che sát bên — nên **lọc bỏ** vì gần như không nhận diện được là ô tô.
- Cần cải thiện kịch bản: Loại trừ các đoạn đường hầm (tunnel) khỏi danh sách spawn của kịch bản S-01 (đêm mưa ngoài trời), và lọc bỏ các nhãn `car` có `visibility < 0.05` hoặc chiều cao dưới 15 px.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Bối cảnh trước tòa nhà trắng có dàn nóng điều hòa bên phải, đèn chiếu sáng ban đêm khá rõ nhưng thiếu hạt mưa và sương mờ. Bánh trước xe buýt leo hẳn lên vỉa hè cao bên phải, khiến góc đặt xe buýt thiếu tự nhiên; người đi bộ băng ngang trước phần đầu xe, không có xe con phía trước hay phương tiện khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) được gán box và mask chính xác, ôm sát phần bánh xe và gương chiếu hậu, không có lỗi sót hay thừa nhãn.
- Cần cải thiện kịch bản: Đặt điều kiện chỉ cho xe buýt dừng/di chuyển trong phạm vi mặt đường nhựa (road lane), không cho bánh xe leo lên vỉa hè (sidewalk), và bổ sung thêm xe con chạy phía trước.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong qua khu nhà dân ngoại ô khá tối so với các khung hình trung tâm, mặt đường có vệt bóng ẩm nhưng vẫn không thấy mưa rơi. Bánh trước xe buýt leo lên thảm cỏ vỉa hè bên phải trước ngôi nhà gỗ; người đi bộ lại đi sát phía bánh sau bên trái. Không có xe khác trong ảnh.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chính xác, không bị ảnh hưởng bởi nền tối; không có vật thể bị bỏ sót.
- Cần cải thiện kịch bản: Tránh spawn xe buýt nằm vắt ngang đoạn cua hẹp làm đầu xe lao lên bãi cỏ, đồng thời điều chỉnh vị trí người đi bộ ra chính giữa hướng nhìn trước xe buýt và tăng mật độ giao thông nền.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng có hàng rào gạch và cây bên phải, nhưng nền mặt đường nhựa lộ rõ các mảng ô vuông texture lặp lại trông thiếu chân thật; không thấy mưa hay sương rõ. Đầu xe buýt đâm chớm lên vỉa hè cỏ bên phải, người đi bộ ở phần giữa xe, và hoàn toàn thiếu xe con phía trước cũng như xe chạy tự do.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) bám sát ranh giới vật thể, không phát hiện lỗi gán nhãn hay thiếu nhãn.
- Cần cải thiện kịch bản: Giảm hiện tượng lặp texture mặt đường (hoặc tăng hạt mưa/vũng nước đa dạng hơn), giữ xe buýt nằm gọn trên mặt đường, và bổ sung thêm 1–2 xe con cùng người đi bộ thứ hai ở bối cảnh này.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bối cảnh phố giữa các tòa chung cư có ánh sáng đèn đường hài hòa, xe buýt đặt sát camera hơn bình thường (khoảng cách gần hơn 10–12 m của S-01, đầu xe hơi sát tòa nhà bên phải nhưng chưa leo hẳn lên vỉa hè). Người đi bộ băng ngang ngay trước bánh sau bên trái, vẫn là cùng một nhân vật cũ và không có xe con nào khác (34 đối tượng trong cảnh đều `null`).
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box ôm sát, dù màu quần của người đi bộ hơi tiệp màu với bánh xe buýt phía sau nhưng segmentation vẫn tách bạch chuẩn xác.
- Cần cải thiện kịch bản: Giữ đúng cự ly camera 10–12 m đến xe buýt, đổi đa dạng model người đi bộ (tuổi tác, trang phục sáng/tối) và kéo một số xe chạy tự do lại gần vùng giao lộ thay vì để toàn bộ bị khuất.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lại lặp lại đoạn đường có bức tường gạch xám bên phải; đèn pha xe buýt chiếu gắt thẳng vào mặt tường ở cự ly rất gần trong khi đuôi xe buýt leo qua dải phân cách sang làn bên trái. Phía sau đuôi xe buýt có ló một phần đầu xe con ở làn bên trái, mặt đường ẩm bóng nhưng thiếu hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chính xác. `car #17` (`vis=0.27`, `bbox_xywh: [222, 235, 23, 29]`, 410 px) lấp ló một phần đầu xe ở mép trái đuôi xe buýt — nên **giữ lại** làm ca bị che khuất một phần vì vẫn thấy rõ đầu xe và đèn; ngược lại `car #2` (`vis=0.03`, `80×6 px`, 144 px) chỉ lộ một vệt mỏng dưới gầm đuôi xe buýt — nên **lọc bỏ**.
- Cần cải thiện kịch bản: Không đặt xe buýt xoay ngang hướng đầu thẳng vào tường cao, lọc bỏ các nhãn `car` có `visibility < 0.05`, và hạn chế sinh nhiều frame ở cùng một đoạn tường xám lặp lại.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh gần như trùng khớp với ảnh 02 và 04 (cùng bức tường xám bên phải và dải phân cách trái), nhưng ở đây đuôi xe buýt leo hẳn lên dải phân cách bên trái còn phía trước đầu xe có một xe con màu đỏ chạy khá tự nhiên. Mặt đường phản xạ ánh đèn nhưng vẫn không thấy mưa rơi hay sương mù rõ.
- Nhận xét nhãn: Cả `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`, phần đuôi/lốp hơi chớm vào vùng viền đầu xe buýt nên vis 0.97) đều được gán box và mask chính xác, không sót đối tượng nào.
- Cần cải thiện kịch bản: Giảm tần suất lấy mẫu tại cùng một vị trí bản đồ Town03 để tránh lặp nền cảnh, và chỉnh tọa độ spawn xe buýt dịch sang phải một chút để bánh sau không trèo lên dải phân cách.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường tường xám và dải phân cách bên trái; lần này bánh sau xe buýt lún/cắt nhẹ vào mép dải phân cách, còn đầu xe sát tường phải. Người đi bộ đứng lệch hẳn sang bên phải gần đầu xe buýt, và không có chiếc xe con nào xuất hiện trong khung hình (dù `objects.json` ghi nhận tới 41 đối tượng `null` bị khuất).
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) được vẽ sát đúng phần hiển thị trên mặt đường, không có nhãn thừa hoặc thiếu.
- Cần cải thiện kịch bản: Chỉnh độ cao Z hoặc kiểm tra va chạm với gờ dải phân cách để bánh xe không bị lún vào vỉa hè, tăng sự đa dạng vị trí đường phố và mật độ xe cộ xuất hiện trong tầm nhìn camera.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đoạn đường hai làn có hàng rào cây, ghế đá và thùng rác bên phải; bánh trước xe buýt hơi chớm lên mép vỉa hè phải. Điểm tích cực là có thêm người đi bộ thứ hai (nữ mặc áo xanh đứng trên vỉa hè phải) tạo thêm bối cảnh người thật, tuy nhiên người này đứng lộ hoàn toàn trên vỉa hè bên phải chứ không phải tình huống "người khuất sau xe buýt" như S-01 mong muốn. Vẫn thiếu xe con và hạt mưa.
- Nhận xét nhãn: Nhãn cho `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) đều ôm rất sát, không bị nhầm lẫn hay sót nhãn; lưu ý hộp nhãn của `person #7` hơi chạm nhẹ mép gương chiếu hậu của xe buýt.
- Cần cải thiện kịch bản: Bố trí thêm người đi bộ phụ di chuyển phía sau hoặc lấp ló từ phía đuôi/đầu xe buýt để tạo ca che khuất tự nhiên theo S-01, đồng thời đặt xe buýt thu gọn trong lòng đường hai làn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng cạnh cầu vượt thép, mặt đường thấy rất rõ lưới ô vuông texture lặp lại và thiếu hạt mưa. Xe buýt đặt hơi chéo sát lề phải, người đi bộ ở gần bánh sau bên trái; khung hình hoàn toàn trống không có xe con nào khác (chỉ có đúng 1 đối tượng `null` trong file).
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) bám sát phần hiển thị của xe và người, không có lỗi nhãn hay thiếu đối tượng.
- Cần cải thiện kịch bản: Tăng số lượng xe chạy tự do (S-01 cho phép tới 40 xe nhưng ảnh này hầu như trống trơn), cải thiện chất lượng vân mặt đường và thêm hiệu ứng mưa rơi để che bớt cảm giác giả của nền nhựa đường.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Con đường hai bên có hàng cây công viên và hàng rào gỗ trắng; xe buýt đứng khá gần camera (`726×292 px`), bánh sau leo hẳn lên vỉa hè lát gạch bên trái trong khi đầu xe chạm sát mép vỉa hè phải do lòng đường hẹp hơn chiều dài xe buýt. Người đi bộ ở giữa lòng đường trước xe buýt, không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát chính xác, không có đối tượng thừa hoặc bị bỏ sót.
- Cần cải thiện kịch bản: Không chọn các đoạn đường hai làn quá hẹp để đặt xe buýt xoay ngang 90°, hoặc đặt xe buýt hơi nghiêng góc 45–60° để vừa khớp lòng đường mà vẫn tạo góc che khuất tầm nhìn hợp lý.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Một trong những ảnh có vị trí xe buýt hợp lý nhất: ngã tư rộng có đèn giao thông đỏ, xe buýt nằm gọn trên mặt đường không leo vỉa hè hay đâm vật cản. Tuy nhiên người đi bộ lại đi thẳng mặt hướng về phía camera thay vì băng ngang từ trái sang phải (hoặc ngược lại) trước xe buýt; vẫn thiếu xe con và hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, chiều rộng mảnh `27×126 px` do quay mặt trực diện) đều rất sát và chính xác.
- Cần cải thiện kịch bản: Ràng buộc hướng di chuyển (yaw) của người đi bộ sao cho vuông góc với trục đường/song song thân xe buýt để đúng động tác băng qua đường, và bổ sung xe cộ dừng chờ đèn đỏ ở ngã tư.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu vượt thép, đầu xe buýt đâm trực diện và áp sát vào trụ bê tông cầu vượt bên phải, bánh trước nằm sát mép vỉa hè chân trụ — tình huống phi thực tế. Người đi bộ ở phần đầu xe, không có xe con nào xung quanh, mặt đường hơi ướt nhưng thiếu mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát phần nhìn thấy (phần gương và đầu xe sát trụ cột cầu được tách ranh giới khá chuẩn). Không có vật thể nào bị bỏ sót.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách an toàn tới các vật cản tĩnh (trụ cầu, cột đèn, tường) khi đặt xe buýt chắn ngang đường, đồng thời tăng số lượng phương tiện xung quanh.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư dưới gầm cầu vượt có bố cục khá hợp lý: xe buýt nằm trọn trong giao lộ, có một xe con xanh đậm bật đèn pha đang chạy tới ở phía sau đuôi xe buýt bên trái (bị xe buýt che một phần), tạo đúng tình huống giao thông phức tạp. Tuy nhiên vẫn thiếu hạt mưa rơi và sương mờ rõ theo S-01.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, bị đuôi xe buýt che gần một nửa thân sau) là các nhãn rất tốt và nên **giữ lại**. Ngược lại, `car #2` (`vis=0.001`, `bbox_xywh: [307, 294, 6, 2]`, đúng 9 pixel) là nhiễu siêu nhỏ ngay sát gót chân người đi bộ — bắt buộc phải **lọc bỏ**.
- Cần cải thiện kịch bản: Cài đặt bộ lọc hậu kỳ loại bỏ các đối tượng có diện tích quá nhỏ (dưới ~20×20 px hoặc `vis < 0.05`) như `car #2`, và tăng thêm hiệu ứng thời tiết mưa đêm.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Tương tự ảnh 08, kịch bản lại spawn trong đường hầm kín sáng đèn, không phù hợp yêu cầu "đêm mưa" ngoài trời (sàn hầm phản chiếu bóng nước vô lý). Phần đuôi xe buýt bị cột bê tông lớn bên trái che khuất một phần và đầu xe sát tường gạch trắng bên phải. Không có xe khác.
- Nhận xét nhãn: `bus #1` bị cột hầm che khuất góc đuôi (`vis=0.86`) nhưng box và mask vẫn bám đúng phần nhìn thấy bên phải trụ hầm (nhãn này có thể **giữ** nếu xét riêng bài toán che khuất, dù bối cảnh sai kịch bản); `person #3` (`vis=1.00`) chính xác.
- Cần cải thiện kịch bản: Cấm spawn các frame của kịch bản S-01 (trời mưa/chập tối) bên trong khu vực đường hầm của Town03.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường dưới cầu vượt thép (cảnh gần giống ảnh 20 nhưng lùi vị trí ra đoạn có ghế đá bên trái và cửa kính tòa nhà bên phải), bánh trước xe buýt leo lên vỉa hè bên phải rất sát mặt tiền nhà. Người đi bộ ở giữa đường, không có xe con hay phương tiện nào khác, thiếu mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) ôm sát phần nhìn thấy, không có nhãn thừa hay thiếu.
- Cần cải thiện kịch bản: Không đặt xe buýt chắn ngang sát mặt tiền tòa nhà/vỉa hè hẹp, đa dạng hóa góc đường thay vì lặp lại các đoạn dưới cầu vượt, và bổ sung xe chạy tự do.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi va chạm nghiêm trọng nhất trong cả lô: xe buýt trong đường hầm đâm **xuyên thẳng qua trụ cột bê tông khổng lồ** ở giữa ảnh, khiến thân xe buýt bị chia cắt làm hai mảnh rời nhau; người đi bộ đứng ngay sát mặt cột trong vùng tối gầm hầm rất khó nhìn ở ảnh gốc. Ngoài ra môi trường hầm sai với kịch bản đêm mưa và không có xe nào khác.
- Nhận xét nhãn: Về mặt kỹ thuật mô phỏng, `bus #1` (`vis=0.66`) vẫn tạo đúng một box lớn bao trùm hai nửa xe buýt ở hai bên trụ cột (mask tách đúng phần cột bê tông ở giữa), nhưng vì vật thể bị cột cắt xuyên phi vật lý nên ảnh này **nên loại bỏ** khỏi tập train/eval để tránh gây nhiễu cho mô hình. `person #3` (`vis=1.00`) đúng vị trí nhưng rất tối trên RGB.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm khỏi vùng spawn và bắt buộc kiểm tra va chạm 3D (bounding-box overlap với static mesh) trước khi ghi nhận frame.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Khung cảnh ngã tư tối hơn các ảnh khác, có vạch kẻ trắng cho người đi bộ (crosswalk) ở phía trước rất hợp ngữ cảnh, có ánh đèn pha xe buýt và một xe con đỏ ló ra ở phía đầu xe buýt bên phải. Tuy nhiên xe buýt lại đỗ chắn phía sau vạch người đi bộ còn người đi bộ băng ở mép trên vạch; không thấy hạt mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, lộ nửa đầu xe phía trước bên phải xe buýt) là bộ nhãn chất lượng, nên **giữ lại**. Riêng `car #2` (`vis=0.002`, `bbox_xywh: [294, 283, 3, 3]`, 7 pixel) là một chấm xanh siêu nhỏ ngay cạnh bánh sau xe buýt — cần **lọc bỏ**.
- Cần cải thiện kịch bản: Tự động lọc bỏ mọi nhãn có diện tích hoặc `visibility` cực nhỏ như `car #2`; tăng nhẹ độ sáng đèn đường/đèn xe hoặc thêm hiệu ứng hạt mưa để tăng tính chân thật của cảnh đêm mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường dưới cầu vượt thép gần giống ảnh 20 và 23, bánh trước xe buýt leo lên mép vỉa hè bên phải; có một chiếc xe con ở tít phía xa bên trái dưới gầm cầu vượt nhưng rất mờ nhỏ, ngoài ra không có xe gần, thiếu hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chính xác. Điểm cần lưu ý là `car #4` (`vis=1.00`, `bbox_xywh: [113, 230, 9, 4]`, 27 pixel) tuy không bị che khuất nhưng kích thước chỉ `9×4 px` (nhỏ hơn ngưỡng nhận diện ~20×20 px) — nên **lọc bỏ** theo ngưỡng diện tích tối thiểu.
- Cần cải thiện kịch bản: Dùng bộ lọc `min_area_px2` để loại các xe quá xa nhỏ như `car #4`, đặt xe con chạy tự do ở cự ly gần hơn, và tránh lặp góc dưới cầu vượt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Xe được đặt ở đoạn đường dốc cửa hầm: một bức tường tối đen lớn choán 1/3 khung hình bên trái che khuất phần đuôi xe buýt, còn đầu xe buýt sát tường bên phải. Người đi bộ đứng sát góc tối bên trái ngay vùng hắt sáng của đèn pha nên phần thân trên gần như chìm vào nền tối; không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) được gán box/mask chuẩn theo phần nhô ra bên phải bức tường; `person #3` (`vis=1.00`) đúng hình dáng dù trên ảnh RGB rất tối và khó phân biệt bằng mắt thường.
- Cần cải thiện kịch bản: Tránh đặt camera ở đoạn dốc cửa hầm nơi tường chắn làm tối và che khuất một mảng lớn khung hình; đảm bảo ánh sáng đèn pha/đèn đường đủ nhận diện người đi bộ.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố giữa khu nhà cao tầng, bánh trước xe buýt chạm nhẹ lên mép vỉa hè bên phải; người đi bộ chính băng ngang sát đầu xe buýt. Có thêm một người đi bộ thứ hai mặc áo kẻ caro đứng trên vỉa hè bên phải (giúp đa dạng hóa nhân vật hơn, nhưng không đứng khuất sau xe buýt như mô tả S-01). Không có xe con nào xuất hiện (35 đối tượng `null`).
- Nhận xét nhãn: Cả `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`) đều có box và mask rất sát, tách rõ chi tiết cơ thể người thứ hai trên vỉa hè.
- Cần cải thiện kịch bản: Đưa thêm người đi bộ phụ di chuyển ở vùng phía sau xe buýt để tạo ca che khuất khó, và bổ sung xe con di chuyển trong tầm nhìn camera thay vì để ẩn hết 35 xe.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có cột đèn giao thông xanh/đỏ phía xa và đảo giao thông bên trái; tuy nhiên đầu xe buýt vẫn tiến sát đến mức bánh trước chạm vỉa hè và sát trụ đèn bên phải. Người đi bộ ở giữa đường trước thân xe, không có xe con nào xung quanh, mặt đường chỉ ẩm bóng chứ thiếu mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) ôm sát và chính xác, không sót hay dư nhãn nào.
- Cần cải thiện kịch bản: Canh lại vị trí xe buýt vào giữa phần đường rộng của giao lộ để tránh áp sát trụ đèn/vỉa hè, tăng mật độ xe chạy qua ngã tư và thêm hiệu ứng mưa rơi thực tế.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đoạn đường tường xám bên phải và dải phân cách trái giống các ảnh 02, 04, 13, 14, 15; đèn pha xe buýt chiếu thẳng sát bức tường phải còn phần đuôi chèn sát mép dải phân cách trái. Mặt đường bóng ẩm nhưng không có mưa rơi rõ, phía sau đuôi xe buýt có một phần bánh xe con bị che gần hết.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn xác. Riêng `car #2` (`vis=0.09`, `bbox_xywh: [295, 278, 81, 11]`, 428 px) chỉ lộ một dải rất mảnh ở phần gầm/bánh xe phía dưới đuôi xe buýt — nên **lọc bỏ** (hoặc đánh dấu ngưỡng `min_visible >= 0.10`) vì không đủ thông tin hình dáng ô tô.
- Cần cải thiện kịch bản: Loại bỏ các vị trí spawn hướng đầu xe buýt sát tường cao và lặp cảnh ở đoạn tường xám; áp dụng ngưỡng lọc `min_visible` cho các xe bị che khuất quá 90% dưới gầm xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Lỗi đặt vị trí và va chạm của xe buýt (spawn/physics):** Có tới hơn một nửa số ảnh bị lỗi xe buýt leo vỉa hè/dải phân cách (`04`, `07`, `09`, `10`, `11`, `14`, `15`, `16`, `18`, `23`, `26`, `28`, `29`), đâm sát tường/trụ cầu/chậu hoa (`02`, `05`, `06`, `13`, `20`, `30`), kẹt ngang trong hầm chui (`08`, `22`), hoặc thậm chí xuyên thẳng qua thân cây (`02`) và trụ bê tông (`24`).
  2. **Mật độ giao thông, đa dạng người và thời tiết chưa đạt kịch bản S-01:** Kịch bản yêu cầu tối đa 40 xe, 20 người và có xe con phía trước, nhưng phần lớn ảnh chỉ có đúng 1 xe buýt và 1 người đi bộ (các xe khác hầu hết bị ẩn ở trạng thái `bbox_xywh: null` hoặc chỉ lộ 3–81 px gầm xe dưới xe buýt như `car #2`, `car #4`, `car #7` ở các ảnh `05`, `07`, `08`, `13`, `21`, `25`, `30`). Người đi bộ chính ở cả 30/30 ảnh đều dùng đúng 1 model mặc đồ bảo hộ vàng nâu, thiếu hẳn các ca người khuất sau xe buýt; thời tiết chỉ làm mặt đường bóng loáng (ngay cả trong đường hầm) mà thiếu hạt mưa và sương mờ rõ rệt.
  3. **Trùng lặp bối cảnh và xuất hiện nhãn nhiễu cực nhỏ:** Một số góc đường trong Town03 bị lặp lại nhiều lần (đoạn tường xám + dải phân cách ở 6 ảnh `02`, `04`, `13`, `14`, `15`, `30`; đoạn dưới cầu vượt thép ở 4 ảnh `20`, `21`, `23`, `26`; đoạn hầm chui ở 4 ảnh `08`, `22`, `24`, `27`). Đồng thời dữ liệu nhãn tự động còn sót các bounding box siêu nhỏ/bị che trên 90% (`car #2` 7–9 px ở `21`, `25`; `car #4` 55 px ở `05` và 27 px ở `26`) cần bộ lọc hậu kỳ loại bỏ.

- Tình huống còn thiếu:
  - **Bối cảnh đường phố Việt Nam thực tế:** Toàn bộ ảnh đều mang kiến trúc phương Tây/Mỹ của Town03; thiếu hẳn nhà ống, ngõ hẹp, xe máy/xe đạp và người lái xe hai bánh (rất phổ biến tại Việt Nam).
  - **Ca nguy hiểm và đa dạng đối tượng:** Thiếu trẻ em/người già bước ra từ phía sau xe buýt đang đỗ, thiếu tình huống người đi bộ ló ra một nửa từ sau đuôi hoặc đầu xe buýt (`occlusion` thực tế của người), thiếu cảnh giờ tan tầm đông đúc nhiều lớp phương tiện đan xen.
  - **Điều kiện thời tiết & ánh sáng phức tạp:** Thiếu mưa to thực sự kèm vệt nước bắn/nhòe kính lái, sương mù dày làm giảm tầm nhìn xa, và hiện tượng ngược sáng / lóa đèn pha ban đêm.

- Đề xuất kịch bản cho lần chạy sau:
  - **Ràng buộc vùng và va chạm khi spawn:** Loại bỏ đường hầm (tunnel) và các đoạn đường hai làn hẹp sát tường cao khỏi vùng sinh dữ liệu đêm mưa; kiểm tra collision 3D với cây, cột cầu, cột đèn, vỉa hè để đảm bảo xe buýt nằm hoàn toàn trên mặt đường nhựa.
  - **Kiểm soát phân bố đối tượng trong tầm nhìn camera:** Ép ít nhất 1–3 xe chạy tự do nằm trong vùng FOV phía trước/xung quanh xe buýt (không bị che hoàn toàn), đa dạng hóa blueprint người đi bộ (độ tuổi, trang phục tối/sáng, góc đi ngang) và thêm 1 người đi bộ phụ ló ra từ phía sau xe buýt ở một tỷ lệ frame nhất định.
  - **Hiệu ứng thời tiết & bộ lọc nhãn hậu kỳ:** Bật particle hạt mưa, tăng mật độ sương nhẹ/ánh sáng phản chiếu tự nhiên hơn; đồng thời áp dụng quy tắc lọc hậu kỳ loại bỏ nhãn có diện tích `< 20×20 px` hoặc `visibility < 0.05` (và loại các frame có vật thể bị xuyên/cắt bởi trụ cột như `ba18d40f.png`).
