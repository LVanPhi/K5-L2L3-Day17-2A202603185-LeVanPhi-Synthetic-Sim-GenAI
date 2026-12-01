# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ảnh chập tối trên đại lộ rộng nhiều làn, mặt đường bóng ướt nhưng hầu như không thấy hạt mưa rơi hay sương mù (mưa 42, sương 12 chưa thể hiện rõ so với S-01). Xe buýt đỗ chắn ngang vuông góc qua cả vạch vàng đôi lẫn làn trắng, bánh trước trông hơi lơ lửng thiếu bóng tiếp đất sát mặt đường; chỉ có 1 người đi bộ chính (`person #3`) bước ngay phía trước thân xe buýt và hoàn toàn không thấy xe con hay người đi bộ nào khác dù kịch bản S-01 yêu cầu tới 40 xe và 20 người.
- Nhận xét nhãn: Box và mask của `bus #1` (`579×242`, `vis=0.986`) và `person #3` (`42×128`, `vis=1.0`) ôm sát vật thể, chính xác; phần gương chiếu hậu nhô ra bên phải làm box xe buýt rộng thêm một khoảng trống nhỏ ở góc trên/dưới phải. Có tới 14 đối tượng ẩn (`vis=0.0`) bị che hoàn toàn phía sau hoặc ngoài khung nên giữ lọc bỏ là hợp lý; không có vật thể nhìn thấy bị thiếu nhãn.
- Cần cải thiện kịch bản: Bật hiệu ứng hạt mưa/vũng nước (`precipitation` lên 60–75, thêm `wetness`/vệt mưa trên kính), đặt xe buýt lệch góc tự nhiên (15°–45° thay vì chắn ngang 90° trên đường thẳng), kiểm tra tiếp đất của bánh xe, và đưa người đi bộ bước dần từ mép sau/trước xe buýt để tạo ca che khuất một phần thay vì luôn lộ 100%.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi bố trí vật lý nghiêm trọng — thân cây trên dải phân cách đâm xuyên thẳng qua phần đuôi xe buýt, bánh sau bị lún vào bó vỉa còn đầu xe buýt sát rạt tường chắn bê tông bên phải. Chỉ có `person #3` (cùng mẫu nhân vật áo quần kaki như ảnh 01) đứng sát bánh trước xe buýt, đường vắng hoàn toàn dù có tới 39 đối tượng khác trên bản đồ không lọt vào khung hình; mưa và sương vẫn rất mờ nhạt so với S-01.
- Nhận xét nhãn: Mask của `bus #1` (`659×271`, `vis=0.938`) tách khá sạch phần thân và tán cây đâm xuyên qua xe, còn `person #3` (`48×145`, `vis=1.0`) khớp sát người. Tuy nhiên, vì cả ảnh bị lỗi xuyên vật thể nặng (không tồn tại ngoài đời thực), nên loại ảnh này khỏi tập huấn luyện chính dù nhãn pixel đúng.
- Cần cải thiện kịch bản: Thêm bước kiểm tra va chạm (collision check) và giới hạn vị trí spawn xe buýt trong lòng đường có đủ bề rộng (tránh đoạn đường hẹp sát tường chắn và dải phân cách có cây); đồng thời đa dạng hóa mẫu blueprint người đi bộ.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bối cảnh ngã tư thoáng có đèn tín hiệu và cột đèn đường, xe buýt nằm chắn ngang ở giữa giao lộ khá hợp lý hơn các đoạn đường hẹp, nhưng mặt đường chỉ hơi ẩm bóng và gần như không thấy mưa rơi hay sương. Người đi bộ vẫn là cùng 1 mẫu nhân vật bước ngay trước xe buýt (không bị che khuất), hoàn toàn thiếu xe con phía trước và xe chạy nền như S-01 mô tả (chỉ có 5 đối tượng ẩn ngoài khung).
- Nhận xét nhãn: Cả `bus #1` (`569×240`, `vis=0.987`) và `person #3` (`40×120`, `vis=0.999`) đều có mask và bbox chính xác, không sót vật thể nào trong khung hình; phần gương phải của xe buýt tiếp tục làm box dư khoảng nền nhỏ bên phải.
- Cần cải thiện kịch bản: Tăng mật độ xe chạy gần camera tại khu vực giao lộ (spawn có điều kiện theo bán kính 15–40 m quanh ego vehicle thay vì rải ngẫu nhiên toàn bản đồ Town03) và thêm người đi bộ đang chờ hoặc băng qua từ phía sau đuôi xe buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Lặp lại đúng đoạn đường có dải phân cách trồng cây và tường chắn bê tông như ảnh 02. Đuôi xe buýt vẫn trèo qua bó vỉa dải phân cách và nằm ngay sau gốc cây bên trái; điểm cộng là xuất hiện thêm 1 xe con (`car #16`) rẽ từ nhánh phải vào nên bám sát hơn yêu cầu có xe khác của S-01. Người đi bộ `person #3` đứng sát mép dải phân cách phía trước bánh sau xe buýt, vẫn lộ 100% và lặp lại cùng mẫu nhân vật.
- Nhận xét nhãn: `bus #1` (`533×230`, `vis=0.926`) bị thân và tán cây che nhẹ góc trên-trái, mask loại bỏ phần cây rất gọn; `person #3` (`44×123`, `vis=1.0`) và `car #16` (`129×39`, `vis=1.0`) đều có box và mask sát đối tượng, nên giữ nguyên tất cả các nhãn này.
- Cần cải thiện kịch bản: Không lấy mẫu trùng lặp nhiều frame trên cùng đoạn đường có tường chắn bê tông; kiểm tra khoảng cách tối thiểu từ đuôi xe buýt tới bó vỉa/cây xanh (>= 1,5 m) để xe nằm gọn trên làn đường.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt nằm quá gần camera (`713×316`, chiếm phần lớn khung hình, gần hơn khoảng 10–12 m của S-01), đầu xe chĩa thẳng vào bồn hoa trên vỉa hè lát gạch bên phải trông rất bất hợp lý. Người đi bộ `person #3` đi ngay giữa đường trước thân xe buýt; phía xa bên phải sau đầu xe có một vật thể đỏ nhỏ (dạng ki-ốt/xe đậu xa) nhưng mờ, không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`46×156`, `vis=0.999`) gán sát, sạch. Tuy nhiên, `car #4` có box `77×5` px (`visible_pixels=55`, `vis=0.012`) chỉ là một vệt gầm xe mảnh 5 px lộ ra dưới gầm xe buýt, mắt thường gần như không nhận ra là ô tô — cần lọc bỏ nhãn `car #4` khỏi tập train để tránh nhiễu false positive.
- Cần cải thiện kịch bản: Đặt ngưỡng hậu xử lý lọc bỏ mọi đối tượng có `visibility < 0.1` hoặc chiều cao/rộng box `< 15–20 px`; đồng thời ràng buộc khoảng cách camera–xe buýt đúng dải 10–18 m và tránh vị trí sát bồn hoa/quảng trường.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường tối hơn nhẹ so với các ảnh trước, bên phải là nhà dân có hàng rào thấp, bên trái là tường chắn bê tông; xe buýt đỗ chắn ngang đường với đầu xe hướng thẳng vào hàng rào nhà dân rất thiếu tự nhiên. Không có bất kỳ xe con nào khác trong tầm nhìn (`hid=10`), chỉ có 1 người đi bộ quen thuộc đi trước bánh trước xe buýt, mặt đường bóng nhẹ nhưng không thấy giọt mưa.
- Nhận xét nhãn: `bus #1` (`628×255`, `vis=0.985`) và `person #3` (`44×138`, `vis=1.0`) được gán box và mask chính xác, không có đối tượng thừa hay sót nhãn.
- Cần cải thiện kịch bản: Thay vì đặt xe buýt vuông góc với lề đường trước nhà dân, nên cho xe buýt đỗ dọc hoặc hơi chéo làn đường tại điểm dừng/ngã ba; tăng thêm xe chạy ngược chiều và ánh đèn pha để khung cảnh đêm mưa chân thực hơn.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Bối cảnh phố có tòa nhà gạch đỏ bên phải và dải phân cách bên trái, mật độ tốt hơn trung bình lô nhờ có thêm 1 ô tô (`car #12`) chạy ngược chiều bên trái và 1 ô tô (`car #7`) bị chắn ngay sau xe buýt. Dù vậy, xe buýt vẫn nằm vuông góc bất thường với vạch mũi tên làn đường, đầu xe sát vỉa hè tòa nhà; người đi bộ `person #3` vẫn đi phía trước xe buýt (lộ hoàn toàn) và chưa thấy rõ hiệu ứng mưa/sương.
- Nhận xét nhãn: `bus #1` (`554×228`, `vis=0.986`), `person #3` (`38×119`, `vis=1.0`) và `car #12` (`207×71`, `vis=0.935`, cắt nhẹ ở rìa trái) đều sát và đáng tin cậy. Riêng `car #7` (`82×18`, `vis=0.183`, `885 px`) chỉ lộ phần cản dưới và gầm xe nằm lọt giữa hai bánh xe buýt — mức `visibility` thấp và hình dạng không đặc trưng của ô tô, nên cân nhắc lọc bỏ (hoặc đánh dấu `ignore/occluded` khi huấn luyện detector 2D).
- Cần cải thiện kịch bản: Giữ mật độ xe tương tự ảnh này nhưng dịch vị trí `car #7` lệch sang một bên để lộ ít nhất 30–50% thân xe (tạo ca che khuất có ích thay vì chỉ lộ gầm xe), và căn chỉnh góc xe buýt theo đúng hướng lưu thông hoặc rẽ tại giao lộ.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Sai lệch nghiêm trọng với kịch bản S-01 — cảnh diễn ra **bên trong đường hầm kín**, xe buýt đỗ chắn ngang cả hai làn hầm giữa trụ bê tông bên trái và tường gạch trắng bên phải (rất phi thực tế). Ngoài ra, dù ở trong hầm có mái che, mặt đường vẫn phản chiếu bóng loáng như ngoài trời mưa; người đi bộ `person #3` đi sát trụ hầm ngay trước đuôi xe buýt, ánh sáng đèn trần hầm sáng đều chứ không phải chập tối mặt trời −8°.
- Nhận xét nhãn: `bus #1` (`606×260`, `vis=0.986`) và `person #3` (`49×138`, `vis=1.0`) khớp tốt. Tuy nhiên, `car #2` (`38×9`, `px=185`, `vis=0.031`) chỉ là một dải mảnh 9 px ló ra phía sau gầm đuôi xe buýt (trùng đè một phần lên chân người đi bộ), không thể nhận diện bằng mắt — cần lọc bỏ nhãn `car #2`.
- Cần cải thiện kịch bản: Loại trừ hoàn toàn các waypoint nằm trong đường hầm/gầm hầm khi sinh kịch bản S-01 (trời mưa ngoài trời); đồng thời áp dụng bộ lọc `vis >= 0.15` và `min(w, h) >= 16 px` cho các nhãn tự động.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước tòa nhà trắng có nhiều cục nóng điều hòa bên phải; bánh trước xe buýt leo thẳng lên mép vỉa hè hướng vào tường nhà trông rất gượng ép. Khung cảnh trống trải, chỉ có xe buýt và 1 người đi bộ (`person #3`) bước trước đầu xe, không có xe con nào khác trong khung (`hid=6`), mặt đường phản chiếu ánh đèn nhưng thiếu hạt mưa và màn sương.
- Nhận xét nhãn: `bus #1` (`614×275`, `vis=0.988`) và `person #3` (`43×133`, `vis=1.0`) có mask và box ôm sát, không sót vật thể nào trong cảnh.
- Cần cải thiện kịch bản: Kiểm tra ranh giới vỉa hè (sidewalk boundary) để bánh xe buýt không trèo lên lề đường; tăng số lượng phương tiện và người đi bộ nền trong vùng FOV của camera.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư tối, bánh trước xe buýt đâm thẳng lên bãi cỏ ven đường và đầu xe hướng vào nhà dân bên phải. Mặt đường ở góc dưới-trái lộ rõ lỗi đồ họa phản chiếu hình đa giác/ô vuông loang lổ rất giả. Toàn cảnh chỉ có xe buýt và `person #3` đứng sát bánh sau, không có xe cộ nào khác (`hid=3`), không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`604×255`, `vis=0.980`) và `person #3` (`45×129`, `vis=1.0`) gán chính xác, không có đối tượng nhỏ hay thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc toàn bộ 4 bánh xe buýt phải nằm trên làn đường (`LaneType.Driving`), tránh spawn trên đoạn đường cong hẹp sát bãi cỏ; nâng chất lượng shader/reflection mặt đường hoặc điều chỉnh `puddle_level` để giảm lỗi mảng phản chiếu đa giác.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường ngoại ô có tường gạch đỏ hai bên, xe buýt chắn ngang đường với mũi xe sát gốc cây ven vỉa hè. Mặt đường tiền cảnh tiếp tục xuất hiện các mảng phản chiếu hình ô vuông chia lưới trông thiếu chân thực; mật độ giao thông gần như bằng 0 (chỉ có 1 đối tượng ẩn trên toàn khung, không có ô tô nào ngoài xe buýt) và không thấy rõ mưa/sương theo S-01.
- Nhận xét nhãn: `bus #1` (`544×239`, `vis=0.989`) và `person #3` (`38×115`, `vis=1.0`) đều có box/mask chuẩn xác, không bị sót nhãn.
- Cần cải thiện kịch bản: Đảm bảo luôn spawn tối thiểu 2–4 xe con và 2–5 người đi bộ trong phạm vi 50 m quanh vị trí chụp thay vì để cảnh trống trơn; chỉnh lại texture/wetness mặt đường để xóa vệt ô vuông.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố trước khu chung cư hiện đại bên phải, xe buýt ở rất gần camera (`680×302`) chắn gần hết chiều ngang khung hình và nằm đè lên cả vạch vàng đôi. Dù bản đồ có 34 đối tượng ẩn (`hid=34`), khung hình vẫn chỉ hiện đúng xe buýt và `person #3` đứng ngay trước bánh sau (lộ 100%, không bị che khuất); thiếu hoàn toàn xe con và hiệu ứng mưa rơi.
- Nhận xét nhãn: `bus #1` (`680×302`, `vis=0.978`) và `person #3` (`52×146`, `vis=1.0`) khớp sát, độ phân giải người đi bộ khá lớn và rõ nét; không có nhãn nhiễu.
- Cần cải thiện kịch bản: Tăng khoảng cách camera–xe buýt ra 12–18 m để xe buýt không che kín toàn bộ hậu cảnh (giúp các xe/người phía sau có cơ hội lọt vào khung hình), và đặt người đi bộ xuất hiện ở mép đầu/đuôi xe buýt thay vì giữa thân xe.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường có dải phân cách bên trái và tường chắn bê tông bên phải (giống ảnh 02, 04). Đầu xe buýt gần như đâm thẳng vào tường chắn (đèn pha rọi thành đốm sáng trắng gắt sát mặt tường), đuôi xe nhô ra dải phân cách. Phía sau xe buýt có hai xe con bị chắn gần hết nhưng người đi bộ `person #3` vẫn đi lộ thiên 100% phía trước xe; trời tối hơn nhẹ, mặt đường ướt nhưng vẫn không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`533×216`, `vis=0.989`) và `person #3` (`36×113`, `vis=1.0`) chuẩn xác. Có hai nhãn xe bị che nặng: `car #2` (`80×6`, `px=144`, `vis=0.028`) chỉ là vệt mỏng dưới gầm đuôi xe buýt nên **phải lọc bỏ**; còn `car #17` (`23×29`, `px=410`, `vis=0.265`) lộ một góc nhỏ đầu/đèn xe phía sau đuôi xe buýt — nằm sát ngưỡng khó nhận diện, có thể giữ làm ca che khuất nặng (gắn cờ `occluded`) hoặc lọc nếu chọn ngưỡng `vis >= 0.3`.
- Cần cải thiện kịch bản: Tránh lặp lại vị trí spawn sát tường chắn bê tông; không để xe buýt chắn vuông góc đâm đầu vào tường; lọc bỏ tự động các nhãn `vis < 0.1` như `car #2`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Gần như trùng hệt bối cảnh và bố cục với ảnh 04 (cùng đoạn đường tường bê tông + ngã rẽ phải, thậm chí cùng vị trí chiếc xe con đang rẽ phải ở rìa phải màn hình, chỉ đổi góc camera nhích nhẹ sang phải). Đuôi xe buýt tiếp tục trèo qua bó vỉa dải phân cách, `person #3` vẫn cùng mẫu nhân vật bước ngay trước thân xe; mật độ có thêm `car #14` nhưng vẫn rất thưa so với yêu cầu 40 xe/20 người.
- Nhận xét nhãn: `bus #1` (`615×263`, `vis=0.987`), `person #3` (`48×140`, `vis=1.0`) và `car #14` (`181×59`, `vis=0.968`, cắt nhẹ ở rìa phải) đều có box và mask rất sát, sạch, nên giữ cả 3 nhãn.
- Cần cải thiện kịch bản: Bổ sung kiểm tra khoảng cách tối thiểu giữa các vị trí chụp (spatial diversity >= 30–50 m giữa các mẫu) hoặc đổi nhiều bản đồ (`Town01`, `Town05`, `Town10HD`) để tránh sinh ảnh trùng góc máy như cặp 04–14.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lần thứ 4 lặp lại đoạn đường có dải phân cách bên trái và tường chắn bê tông bên phải (giống ảnh 02, 04, 13, 14). Bánh sau xe buýt lún vào bó vỉa dải phân cách ngay cạnh chân cột đèn, đầu xe hướng thẳng vào tường bê tông; dù có tới 41 đối tượng trên bản đồ (`hid=41`), trong khung hình vẫn chỉ thấy xe buýt và `person #3` đi sát bánh trước. Không thấy mưa rơi hay sương mù rõ rệt.
- Nhận xét nhãn: `bus #1` (`564×230`, `vis=0.981`) và `person #3` (`38×122`, `vis=0.999`) khớp sát mask và bbox, không có nhãn thừa hay thiếu.
- Cần cải thiện kịch bản: Chấm dứt việc lấy mẫu dày đặc trên trục đường tường bê tông này; điều chỉnh vị trí spawn các xe/người nền nằm trong hành lang tầm nhìn camera thay vì phía sau xe buýt bị che khuất hoàn toàn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường khu dân cư hẹp có ghế đá, thùng rác và hàng rào cây bên phải, nhà đá bên trái. Điểm tích cực hiếm hoi trong lô là xuất hiện **người đi bộ thứ hai (`person #7`)** với ngoại hình/trang phục khác (áo tối sát nách, quần tối) đứng trên vỉa hè phải. Tuy nhiên, xe buýt đỗ chắn kín toàn bộ mặt đường hẹp từ mép lề trái sang sát vỉa hè phải (không thể quay đầu hay đỗ như vậy ngoài thực tế), không có xe con nào và vẫn thiếu mưa rơi.
- Nhận xét nhãn: `bus #1` (`629×271`, `vis=0.978`), `person #3` (`48×145`, `vis=0.999`) và `person #7` (`53×187`, `vis=1.0`) đều có mask và box chính xác; box `bus #1` hơi chồng lên góc trên-trái box `person #7` do gương chiếu hậu xe buýt nhô ra sát người đứng trên vỉa hè, hoàn toàn chấp nhận được và nên giữ cả 3 đối tượng.
- Cần cải thiện kịch bản: Nhân rộng việc xuất hiện nhiều người đi bộ đa dạng trang phục/tư thế như `person #7` (đặc biệt thêm trẻ em, người cầm ô/đeo ba lô khi trời mưa), nhưng cho xe buýt đỗ dọc theo làn đường trên phố hẹp thay vì nằm ngang chắn tường-tới-tường.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường phố gần cầu vượt phía xa bên trái và tường gạch bên phải, xe buýt nằm gần camera (`656×298`) chắn ngang hai làn đường với đầu xe hướng thẳng vào tường gạch. Mặt đường tiền cảnh tiếp tục bị lỗi ô vuông phản chiếu loang lổ; mật độ cực thấp (`hid=1`, hoàn toàn không có ô tô khác), người đi bộ vẫn là cùng 1 mẫu đi ngay trước bánh sau xe buýt.
- Nhận xét nhãn: `bus #1` (`656×298`, `vis=0.984`) và `person #3` (`53×148`, `vis=1.0`) có nhãn mask/bbox chính xác, không sót vật thể.
- Cần cải thiện kịch bản: Đảm bảo có xe con chạy cùng/ngược chiều trong khung hình đúng như S-01; sửa vật liệu mặt đường ướt để không hiện lưới ô vuông, và thêm vệt mưa rơi rõ hơn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt nằm rất gần camera (`726×292`, kích thước lớn nhất lô), đuôi xe nhô hẳn sang vỉa hè bên trái còn mũi xe hướng vào hàng rào gỗ trắng bên phải, chắn kín tầm nhìn đường phố. Dù có 26 đối tượng ẩn (`hid=26`), không có bất kỳ xe hay người nào khác hiện diện ngoài `person #3` đang bước ở giữa đường (lộ 100%); mưa và sương gần như vô hình.
- Nhận xét nhãn: `bus #1` (`726×292`, `vis=0.986`) và `person #3` (`52×163`, `vis=1.0`) khớp sát đối tượng, không có nhãn nhiễu hay sót nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách tối thiểu giữa xe ego và xe buýt (10–15 m) để xe buýt không choán hết khung hình, đồng thời tránh đặt xe buýt đè vỉa hè trái và quay đầu vào hàng rào phải.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ rộng có đèn đỏ ở cả hai phía và dãy nhà gạch cổ điển; xe buýt nằm ngang trên vạch dừng/lối sang đường trông hợp lý hơn các đoạn đường hẹp (tựa tình huống xe buýt đang rẽ ngang giao lộ). Tuy vậy, đường vẫn vắng tanh không có xe con nào khác (`hid=4`), người đi bộ `person #3` đứng nghiêng hẹp ngay giữa thân xe buýt (lộ 100%, không bị che), và chưa thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`582×237`, `vis=0.988`) và `person #3` (`27×126`, `vis=1.0`) gán box và mask chính xác; chấm sáng đèn tín hiệu xanh sau kính xe buýt không gây nhầm lẫn nhãn.
- Cần cải thiện kịch bản: Tận dụng bối cảnh giao lộ rộng như ảnh này nhưng bổ sung thêm xe con đang dừng chờ đèn đỏ ở các nhánh, tăng thêm người đi bộ đang băng qua vạch kẻ đường (gồm cả người bị xe buýt che một phần) và tăng cường hiệu ứng mưa/sương.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh dưới gầm cầu vượt/đường sắt trên cao, đầu xe buýt sát rạt (gần như đâm vào) trụ bê tông lớn bên phải — gương chiếu hậu chĩa thẳng vào mặt trụ trông rất phi lý. Mật độ giao thông vẫn trống vắng (`hid=14` đều khuất), chỉ có `person #3` bước trước bánh trước xe buýt, mặt đường bóng ướt nhẹ nhưng không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`594×258`, `vis=0.986`) và `person #3` (`41×128`, `vis=1.0`) khớp sát, chính xác; không có đối tượng nhìn thấy nào bị sót.
- Cần cải thiện kịch bản: Kiểm tra khoảng trống phía trước đầu xe buýt (>= 3 m không có trụ cầu/tường) để loại bỏ các khung hình xe đâm sát trụ bê tông; bổ sung xe chạy dưới gầm cầu và người đi bộ đa dạng hơn.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ có cầu vượt phía sau, ánh sáng chập tối và mặt đường ẩm tương đối chân thực. Điểm sáng của ảnh là có chiếc `car #4` bật đèn pha đang ló ra từ phía sau đuôi xe buýt bên trái — rất đúng tinh thần ca che khuất nguy hiểm của S-01. Tuy nhiên, người đi bộ `person #3` vẫn đi lộ thiên 100% phía trước xe buýt và lặp lại cùng một mẫu nhân vật, hạt mưa vẫn chưa thấy rõ.
- Nhận xét nhãn: `bus #1` (`687×271`, `vis=0.985`), `person #3` (`54×154`, `vis=1.0`) và `car #4` (`129×77`, `vis=0.58`) đều gán chính xác — đặc biệt `car #4` là mẫu che khuất một phần rất tốt, **nên giữ**. Ngược lại, `car #2` (`6×2` px, `px=9`, `vis=0.001`) chỉ là 9 pixel vô hình cạnh bánh sau xe buýt — **bắt buộc phải lọc bỏ**.
- Cần cải thiện kịch bản: Áp dụng quy tắc lọc cứng (`visible_pixels < 100` hoặc `vis < 0.1` hoặc `min(w, h) < 15`) để loại sạch nhãn rác như `car #2`; áp dụng bố cục che khuất tương tự `car #4` cho cả người đi bộ (ló ra một nửa từ sau xe buýt).

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại rơi vào **bên trong đường hầm** (lặp bối cảnh hầm như ảnh 08), trái ngược với kịch bản trời đêm mưa ngoài trời S-01. Đuôi xe buýt bị trụ bê tông lớn bên trái che khuất/đè lên (`vis=0.862`), đầu xe quay vào tường hầm gạch trắng, tạo bố cục hoàn toàn phi thực tế; không có xe khác trong tầm nhìn (`hid=19`), người đi bộ `person #3` đi ngay trước bánh trước xe buýt.
- Nhận xét nhãn: Mask của `bus #1` (`552×249`, `vis=0.862`) cắt dọc rất sát theo mép nghiêng của trụ bê tông hầm, `person #3` (`44×137`, `vis=1.0`) ôm sát người. Dù nhãn khớp pixel, ảnh nên bị loại khỏi bộ dữ liệu S-01 vì xe buýt chắn ngang trong đường hầm là tình huống sai bối cảnh.
- Cần cải thiện kịch bản: Cấm spawn kịch bản trên các đoạn đường có mái che/đường hầm (`is_tunnel` hoặc raycast lên trời để đảm bảo đường ngoài trời); kiểm tra va chạm thân xe buýt với cột/tường.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Lặp lại khu vực gầm cầu vượt (tương tự ảnh 20), có ghế đá ven hàng rào bên trái và cửa kính mặt tiền tòa nhà bên phải. Bánh trước xe buýt leo thẳng lên vỉa hè phải sát cửa kính, chắn ngang toàn bộ con đường hẹp; toàn bộ bản đồ xung quanh gần như trống không (`hid=1`), chỉ có đúng xe buýt và `person #3` đi ở giữa đường, thiếu mưa và xe cộ nền.
- Nhận xét nhãn: `bus #1` (`683×282`, `vis=0.984`) và `person #3` (`49×153`, `vis=1.0`) có box/mask chuẩn xác, không thiếu hay thừa nhãn.
- Cần cải thiện kịch bản: Ràng buộc xe buýt không leo vỉa hè và chọn mặt đường đủ rộng cho kịch bản chắn ngang; tăng mật độ xe/người xung quanh camera để không bị trống cảnh như ảnh này.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi bố trí nặng nhất trong cả lô (cùng với ảnh 02) — cảnh diễn ra lần thứ 3 **trong đường hầm**, và **trụ bê tông lớn của hầm cắt xuyên ngang chia đôi thân xe buýt**! Người đi bộ `person #3` bước ngay sát mép trụ bê tông tối đen, ánh sáng hoàn toàn là đèn huỳnh quang trong hầm, không có xe cộ nào khác (`hid=1`) và sai hẳn bối cảnh đêm mưa S-01.
- Nhận xét nhãn: `bus #1` (`628×274`, `vis=0.66`) bị chia làm hai mảnh mask tách rời bởi trụ hầm nhưng vẫn dùng 1 bbox bao trùm cả phần trụ bê tông ở giữa — điều này dễ làm nhiễu mô hình detection nếu học đặc trưng cột bê tông nằm giữa thân xe buýt; `person #3` (`53×150`, `vis=1.0`) khớp sát. Nên loại bỏ hoàn toàn ảnh này.
- Cần cải thiện kịch bản: Bắt buộc bật kiểm tra va chạm 3D (bounding-box overlap check) với mọi kiến trúc tĩnh (trụ hầm, cây, tường) trước khi chụp frame và loại bỏ toàn bộ waypoint trong đường hầm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Một trong những ảnh bám sát kịch bản S-01 nhất về bối cảnh — giao lộ trời đêm tối có **vạch kẻ đường cho người đi bộ (zebra crossing)** rõ ràng ngay dưới chân `person #3`, đồng thời có chiếc `car #6` bật đèn pha ló đầu ra từ phía trước mũi xe buýt. Điểm trừ là mặt đường vẫn chưa thấy hạt mưa rơi rõ, xe buýt đỗ chắn ngang ngay sau vạch qua đường và người đi bộ vẫn lộ 100% phía trước xe buýt.
- Nhận xét nhãn: `bus #1` (`547×248`, `vis=0.987`), `person #3` (`33×117`, `vis=1.0`) và `car #6` (`57×36`, `vis=0.457`) đều gán chính xác — `car #6` là ca che khuất một phần rất giá trị nên **giữ lại**. Riêng `car #2` (`3×3` px, `px=7`, `vis=0.002`) chỉ là 7 pixel chấm nhỏ cạnh bánh sau xe buýt, hoàn toàn không thể nhìn thấy — **cần lọc bỏ**.
- Cần cải thiện kịch bản: Ưu tiên sinh nhiều frame tại khu vực có vạch qua đường như ảnh này, thêm người đi bộ đang bước từ phía sau xe buýt ra vạch kẻ đường, tăng hiệu ứng mưa rơi/đèn phản chiếu và lọc sạch các nhãn quá nhỏ (`< 15×15 px` hoặc `vis < 0.1`).

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Tiếp tục lặp lại khu vực gầm cầu vượt (rất giống ảnh 20 và 23), bánh trước xe buýt sát/chạm mép vỉa hè phải trước ngôi nhà tường gạch. Mặt đường tiền cảnh lộ vệt phản chiếu chia ô vuông giả; `person #3` đi ngay giữa thân xe buýt, chỉ có 1 chiếc xe con ở rất xa cuối đường bên trái và không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`654×279`, `vis=0.987`) và `person #3` (`48×146`, `vis=1.0`) khớp sát. Đặc biệt chú ý `car #4` ở xa bên trái: tuy có `vis=1.0` (không bị che) nhưng kích thước chỉ **`9×4` px** (`27 px`), quá nhỏ dưới ngưỡng 20×20 px — nếu giữ nguyên khi huấn luyện dễ gây khó học/false positive cho vật thể li ti, **nên lọc bỏ theo ngưỡng kích thước tối thiểu**.
- Cần cải thiện kịch bản: Kết hợp bộ lọc kích thước box (`w >= 16` và `h >= 16` hoặc diện tích `>= 250 px`) bên cạnh bộ lọc `visibility`; hạn chế lặp lại khu vực gầm cầu vượt và đưa xe nền lại gần hơn (20–50 m thay vì > 80 m).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lối vào hầm/đường dốc kẹp giữa bức tường tối đen lớn bên trái và tường chắn bê tông bên phải. Phần đuôi xe buýt bị cắt lẹm vào bức tường tối bên trái (`vis=0.797`), đầu xe đối diện sát tường bên phải khiến lối đi bị bịt kín vô lý. Ánh sáng rất tối ở nửa trái, `person #3` đứng sát mép tường tối gần bánh sau xe buýt, không có xe cộ khác (`hid=12`) và không thấy mưa.
- Nhận xét nhãn: `bus #1` (`492×243`, `vis=0.797`) bị tường trái che mất khoảng 20% đuôi xe, mask bám sát mép tường; `person #3` (`29×131`, `vis=1.0`) khớp chính xác. Tuy nhiên vì bố cục xe buýt bị kẹp/đâm vào tường hầm quá giả, ảnh này ít giá trị huấn luyện cho kịch bản đường phố thực tế.
- Cần cải thiện kịch bản: Loại bỏ các đoạn đường dốc cửa hầm hẹp khỏi danh sách vị trí spawn; kiểm tra bề rộng làn đường khả dụng phải lớn hơn chiều dài xe buýt cộng khoảng an toàn tối thiểu.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Lặp lại góc phố trước tòa chung cư cong bên phải giống ảnh 12. Điểm cộng là có thêm **người đi bộ thứ hai (`person #29`)** mặc áo kẻ ca-rô đi trên vỉa hè bên phải (ảnh thứ 2/30 có > 1 người), giúp cảnh tự nhiên hơn một chút. Dù vậy, vẫn hoàn toàn thiếu ô tô khác dù có tới 35 đối tượng ẩn (`hid=35`), xe buýt đỗ chắn ngang vạch vàng đôi, `person #3` vẫn đi lộ 100% ngay trước đầu xe buýt và thiếu hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`670×274`, `vis=0.980`), `person #3` (`53×152`, `vis=1.0`) và `person #29` (`40×92`, `vis=0.999`) đều có box và mask sát, sạch, không thiếu nhãn; nên giữ cả 3 đối tượng.
- Cần cải thiện kịch bản: Giữ mật độ nhiều người đi bộ đa dạng ngoại hình như ảnh này nhưng đặt một số người ở vị trí bị che khuất một phần bởi xe buýt hoặc đang chuẩn bị bước xuống lòng đường; tăng số xe con xuất hiện trong góc nhìn camera.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu vàng bên trái và đảo phân cách nhỏ; xe buýt đỗ chắn ngang sát rạt cột đèn tín hiệu kim loại bên phải (gương chiếu hậu chạm/xuyên vào thân cột đèn). Đường vắng không có xe con nào (`hid=10`), người đi bộ `person #3` vẫn đi phía trước bánh sau xe buýt (lộ 100%), mặt đường bóng nhẹ và không thấy mưa rơi hay sương mù.
- Nhận xét nhãn: `bus #1` (`598×245`, `vis=0.982`) và `person #3` (`40×131`, `vis=1.0`) có mask và bbox chính xác, tách gọn cột đèn phía sau gương xe buýt; không sót nhãn.
- Cần cải thiện kịch bản: Kiểm tra va chạm với cột đèn/biển báo ven đường trước khi đặt xe buýt; bổ sung xe đang dừng hoặc di chuyển qua giao lộ cùng hiệu ứng mưa rơi rõ ràng hơn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lần thứ **6/30** lặp lại đúng trục đường có dải phân cách bên trái và tường chắn bê tông bên phải (giống 02, 04, 13, 14, 15). Đầu xe buýt tiếp tục chĩa thẳng sát tường chắn bê tông với vệt đèn pha rọi chói lên mặt tường, đuôi xe nhô sang dải phân cách. Dù có 34 đối tượng ẩn (`hid=34`), chỉ thấy `person #3` đi sát bánh trước xe buýt và một vệt gầm xe phía sau; mưa và sương vẫn rất mờ nhạt so với S-01.
- Nhận xét nhãn: `bus #1` (`539×226`, `vis=0.985`) và `person #3` (`38×117`, `vis=1.0`) khớp chuẩn. Tuy nhiên, `car #2` (`81×11`, `px=428`, `vis=0.094`) chỉ là một dải hẹp 11 px dưới gầm đuôi xe buýt (không thể nhận dạng là ô tô từ ảnh RGB) — **cần lọc bỏ**.
- Cần cải thiện kịch bản: Chống lặp vị trí spawn trên bản đồ (không cho phép lấy mẫu trùng đoạn đường); cấm đặt xe buýt đâm đầu vào tường chắn; áp dụng ngưỡng lọc tự động `vis >= 0.15` và `h >= 16 px` cho mọi nhãn 2D.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Bố trí xe buýt thiếu tự nhiên và lỗi xuyên/va chạm vật thể:** 30/30 ảnh đều đặt đúng 1 mẫu xe buýt (`Mitsubishi Fuso Rosa` trắng-xanh) chắn vuông góc gần 90° ngay giữa đường; nhiều ảnh bị lỗi nghiêm trọng như cây đâm xuyên xe (ảnh 02), trụ hầm cắt đôi thân xe (ảnh 24), xe nằm chắn ngang bên trong đường hầm (ảnh 08, 22, 24), đuôi xe cắm vào tường (ảnh 27), bánh leo lên vỉa hè/bãi cỏ (ảnh 04, 09, 10, 15, 23) hoặc mũi xe sát rạt tường chắn/trụ cầu/cột đèn (ảnh 02, 13, 15, 20, 29, 30).
  2. **Thiếu hoàn toàn đa dạng nhân vật và thiếu tình huống che khuất người đi bộ:** 30/30 ảnh đều dùng duy nhất 1 mẫu người đi bộ chính (`person #3`, trang phục kaki) luôn bước ở **phía trước** thân xe buýt với `visibility ≈ 1.0` (chỉ 2/30 ảnh có thêm người đi bộ thứ hai trên vỉa hè là ảnh 16 và 28). Điều này làm mất đi mục tiêu cốt lõi của S-01 là huấn luyện phát hiện người bị xe buýt che khuất một phần khi bất ngờ bước ra.
  3. **Nền cảnh lặp lại, mật độ giao thông thưa và thời tiết/nhãn nhiễu chưa đạt:** Đoạn đường dải phân cách + tường chắn bê tông lặp 6/30 ảnh (02, 04, 13, 14, 15, 30), đường hầm lặp 3 lần (08, 22, 24), gầm cầu vượt lặp 3 lần (20, 23, 26). Có tới 21/30 ảnh không thấy chiếc ô tô nào trong khung dù S-01 yêu cầu tới 40 xe (đa số bị che `vis=0.0` sau xe buýt); mưa 42 và sương 12 gần như không thấy hạt mưa/sương (chỉ làm bóng mặt đường, thậm chí gây lỗi mảng phản chiếu ô vuông ở ảnh 10, 11, 17, 26). Về nhãn, có 7 đối tượng `car` là nhiễu quá nhỏ hoặc lộ vệt gầm dưới xe buýt (`vis < 0.1` ở ảnh 05, 08, 13, 21, 25, 30; hoặc kích thước `9×4` px ở ảnh 26) cần lọc bỏ.

- Tình huống còn thiếu:
  - **Người đi bộ bị che khuất một phần (visibility 0.2–0.7):** Người mới ló đầu/nửa thân từ phía sau đầu hoặc đuôi xe buýt, người băng qua giữa hai xe đang đỗ.
  - **Đa dạng đối tượng & bối cảnh thực tế (đặc biệt bối cảnh Việt Nam):** Trẻ em (dáng thấp, dễ khuất tầm nhìn), người lớn tuổi, người mặc áo mưa/cầm ô, người đi xe máy/xe đạp (tạo độ nhiễu giao thông thực tế), nhiều loại xe buýt/xe khách/ô tô con/xe tải khác nhau thay vì 1 mẫu Fuso Rosa duy nhất.
  - **Đa dạng góc tiếp cận, khoảng cách và điều kiện ánh sáng/thời tiết:** Xe buýt đỗ song song lề đường hoặc rẽ chéo 30°–60° (không chỉ 90°), khoảng cách xa hơn (15–30 m), mưa lớn thấy rõ vệt mưa & nước bắn, sương mù dày, ánh sáng ngược đèn pha/đèn đường chói lóa, ngõ hẹp và giờ tan tầm đông đúc.

- Đề xuất kịch bản cho lần chạy sau:
  - **Bản đồ & vị trí spawn:** Chạy trên nhiều bản đồ (`Town03`, `Town05`, `Town10HD`), lọc bỏ hoàn toàn waypoint trong đường hầm/cửa hầm (`is_tunnel`), kiểm tra va chạm 3D (collision check với cây, tường, trụ cầu, vỉa hè) và ép khoảng cách tối thiểu >= 40 m giữa các điểm chụp để chống lặp cảnh.
  - **Bố trí xe buýt & người đi bộ:** Đa dạng góc xe buýt (0° đỗ sát lề, 30°–60° rẽ giao lộ, chỉ giữ một tỉ lệ nhỏ chắn ngang 90° ở ngã tư rộng), khoảng cách camera–xe buýt ngẫu nhiên trong 10–25 m. Thay đổi ngẫu nhiên blueprint người đi bộ (độ tuổi, chiều cao, màu áo, thêm trẻ em) và tạo chuỗi frame theo thời gian khi người đi bộ bước dần từ phía sau xe buýt ra lòng đường (thu được đầy đủ mức `visibility` 0.2 → 0.5 → 0.8 → 1.0).
  - **Mật độ & thời tiết:** Spawn có kiểm soát 3–8 xe con và 3–6 người đi bộ trong vùng tầm nhìn 10–60 m trước camera (không để bị che hết phía sau xe buýt); tăng `precipitation` lên 60–85, `precipitation_deposits` 50–70, `fog_density` 25–45, đa dạng góc mặt trời (`sun_altitude_angle` từ −15° đêm hẳn đến 5° chạng vạng và ban ngày âm u) và thêm hiệu ứng giọt mưa/lóa đèn camera.
  - **Hậu xử lý nhãn tự động:** Lọc bỏ khỏi tập train các box có `visibility < 0.15` hoặc `min(w, h) < 16 px` (hoặc `visible_pixels < 150`), đồng thời gắn cờ `occluded = true` cho các đối tượng có `0.15 <= visibility < 0.7`.
