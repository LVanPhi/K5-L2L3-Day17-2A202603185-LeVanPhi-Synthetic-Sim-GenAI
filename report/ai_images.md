# Ảnh sinh bằng AI

- **Model / công cụ:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (Hugging Face `diffusers`) chạy trên Google Colab (T4 GPU), sử dụng `DPMSolverMultistepScheduler`, kích thước ảnh `768×432` (tỷ lệ 16:9 tương đồng với lô CARLA), `num_inference_steps=30`, `guidance_scale=7.5`, `seed=2026..2055`.

- **Prompt (ghi các prompt đã dùng):**
  - **Negative prompt dùng chung cho cả 5 nhóm:**
    `cartoon, anime, 3d render, painting, illustration, blurry, deformed, extra limbs, distorted car, floating vehicle, aerial view, top down, text, watermark, hud`
  - **G1 — Trẻ em xuất hiện từ sau xe buýt đang đỗ (6 prompt):**
    1. `realistic dashcam photo, Vietnamese residential street daytime, child with backpack stepping out from behind a parked city bus, car in distance, natural lighting`
    2. `realistic dashcam photo, Hanoi tree-lined street afternoon, small child emerging from behind a parked yellow red bus on the right, parked car, motorbikes`
    3. `realistic dashcam photo, Vietnamese town avenue, child crossing road near front edge of a parked white bus, oncoming sedan car, shopfronts`
    4. `realistic dashcam photo, Vietnamese street near school, child stepping out from behind parked bus bumper, pedestrian on sidewalk, silver car ahead`
    5. `realistic dashcam photo, two-lane Vietnamese neighborhood street morning, child peeking out from behind parked blue bus, white car in left lane`
    6. `realistic dashcam photo, Vietnamese urban street overcast day, child walking out past a stopped city bus onto crosswalk, cars behind`
  - **G2 — Đêm mưa, người băng qua đường (6 prompt):**
    1. `realistic dashcam photo, Hanoi street at night, heavy rain streaks, pedestrian with umbrella crossing crosswalk, wet road reflections, car taillights`
    2. `realistic dashcam photo, Vietnamese city street at night during downpour, two pedestrians in raincoats crossing road, wet asphalt reflections, headlights`
    3. `realistic dashcam photo, Hanoi intersection at night, heavy rain, pedestrian crossing in front of stopped bus, cars waiting at traffic light, wet street`
    4. `realistic dashcam photo, Vietnamese avenue at night pouring rain, person in yellow raincoat hurrying across wet street, motorbike riders and car ahead`
    5. `realistic dashcam photo, wet Hanoi boulevard at night, visible rain drops, glowing streetlights reflected on road, pedestrian crossing, SUV and bus ahead`
    6. `realistic dashcam photo, dark rainy Vietnamese street at night, pedestrian holding dark umbrella crossing road, oncoming car headlights glare on wet asphalt`
  - **G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ (6 prompt):**
    1. `realistic dashcam photo, narrow Vietnamese residential alley daytime, cars parked along right side, people walking on lane, motorbikes near shopfronts`
    2. `realistic dashcam photo, narrow Hanoi alley bright daylight, white sedan parked on left blocking half lane, woman walking with bags, motorbikes`
    3. `realistic dashcam photo, tight Vietnamese neighborhood street daytime, silver car and small van parked on sides, three pedestrians walking on road`
    4. `realistic dashcam photo, narrow Vietnamese urban alley sunny morning, black SUV parked on right curb, person stepping out behind SUV, another pedestrian ahead`
    5. `realistic dashcam photo, narrow Vietnamese market alley daytime, parked cars along edge, shoppers walking near road, motorbike rider passing slowly`
    6. `realistic dashcam photo, narrow Vietnamese alley daytime, parked cars and motorbikes along houses, pedestrians walking both directions, overhead power lines`
  - **G4 — Sương mù hoặc ngược sáng (6 prompt):**
    1. `realistic dashcam photo, Vietnamese suburban road in dense morning fog, low visibility, city bus and two cars ahead with taillights, pedestrian on right roadside`
    2. `realistic dashcam photo, northern Vietnamese highway in thick fog, misty trees, passenger bus and sedan driving ahead in fog, person standing on left shoulder`
    3. `realistic dashcam photo, Vietnamese road facing harsh low sunset backlight glare, silhouettes of city bus and cars ahead, pedestrian on roadside`
    4. `realistic dashcam photo, Vietnamese provincial road in heavy fog at dawn, headlights in thick mist, white van and bus ahead, two pedestrians on right curb`
    5. `realistic dashcam photo, Vietnamese avenue at dusk with strong blinding oncoming headlights glare, bus and cars ahead, pedestrian waiting on right roadside`
    6. `realistic dashcam photo, Vietnamese city road in dense grey fog, bus and hatchback car partially obscured by mist, person walking near curb`
  - **G5 — Giờ tan tầm đông đúc (6 prompt):**
    1. `realistic dashcam photo, crowded Hanoi city street evening rush hour, city bus, several cars, many motorbike riders, pedestrians crossing intersection`
    2. `realistic dashcam photo, busy Vietnamese boulevard morning rush hour, blue city bus merging right, bumper to bumper cars, motorbikes and pedestrians on curb`
    3. `realistic dashcam photo, congested Vietnamese intersection 5pm rush hour, two buses, sedans and taxis, pedestrians crossing zebra crosswalk`
    4. `realistic dashcam photo, crowded Vietnamese city street late afternoon rush hour, passenger bus ahead, multiple cars, dense motorbikes and pedestrians at bus stop`
    5. `realistic dashcam photo, heavy rush hour traffic wide Vietnamese street at sunset, brake lights on cars and bus ahead, motorbikes weaving, pedestrians on roadside`
    6. `realistic dashcam photo, packed Hanoi avenue rush hour dusk, red city bus, cars in adjacent lanes, crowd of motorbike riders and pedestrians near corner`

- **Số ảnh sinh ra:** 30 ảnh (6 ảnh/nhóm G1–G5) · **Số ảnh đã loại:** 6 ảnh · **Số ảnh giữ lại:** 24 ảnh (đủ 5 nhóm, mỗi nhóm ≥ 4 ảnh).

  | Nhóm | Sinh | Loại | Giữ | Ảnh bị loại & lý do |
  |---|:---:|:---:|:---:|---|
  | G1 | 6 | 1 | 5 | `g1_05.png` (ô tô đỗ ở giữa biến dạng nặng lẫn vào tán cây) |
  | G2 | 6 | 1 | 5 | `g2_02.png` (đường đêm trống, không có người/xe rõ ràng) |
  | G3 | 6 | 1 | 5 | `g3_06.png` (ngõ trống, không có ô tô và người ở quá xa < 20 px) |
  | G4 | 6 | 2 | 4 | `g4_04.png`, `g4_05.png` (bị hiệu ứng phơi sáng dài vệt đèn, không đúng góc dashcam) |
  | G5 | 6 | 1 | 5 | `g5_05.png` (nhiều xe máy bị biến dạng bánh/thân chồng lấn nặng) |
  | **Tổng** | **30** | **6** | **24** | Đã gán nhãn trong `ai_images/boxes.xml`: **142 box** (`90 person`, `42 car`, `10 bus`, `73 occluded`) |

- **Lỗi thường gặp ở ảnh AI:**
  1. **Khó tuân thủ đồng thời nhiều ràng buộc không gian phức tạp:** Với nhóm G1, SD v1.5 thường bỏ sót một trong các thành phần chính khi prompt đòi hỏi quan hệ vị trí chính xác ("trẻ em ló ra từ phía sau xe buýt đang đỗ") — một số ảnh chỉ có người đi bộ/xe máy mà mất xe buýt (`g1_01`, `g1_02`), hoặc có xe buýt và trẻ em nhưng tách rời nhau (`g1_04`, `g1_06`). Tương tự, với nhóm G4 sương mù dày (`g4_02`, `g4_06`), model vẽ nền sương mù rất tốt nhưng hay bỏ quên xe buýt/người đi bộ nêu trong prompt.
  2. **Biến dạng hình học ở vật thể nhỏ và chi tiết người/xe:** Khuôn mặt và chân tay người đi xe máy/đi bộ ở khoảng cách trung bình dễ bị nhòe hoặc dư chi (`g1_02`, `g3_03`, `g5_01`); ô tô hoặc xe máy khi xếp dày đặc đôi khi bị dính bánh, méo kính lái hoặc sai tỷ lệ (`g1_05`, `g5_05`), chữ trên biển số/biển hiệu bị vô nghĩa.
  3. **Trôi phong cách khỏi ảnh camera hành trình thực tế:** Khi prompt có các từ khóa như `headlights`, `dusk`, `glare` trong nhóm G4, SD v1.5 dễ sinh ảnh phơi sáng dài (long-exposure light trails như `g4_04`, `g4_05`) hoặc góc máy sát mặt đường (`g4_03`) thay vì góc dashcam gắn ở độ cao ~1,6 m.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Ảnh AI hơn ảnh CARLA ở:**
    - **Tính chân thực về ánh sáng, thời tiết và chất liệu:** Ảnh đêm mưa (`g2_01`, `g2_04`, `g2_05`, `g2_06`) thể hiện rõ vệt mưa rơi, ánh đèn neon/đèn pha loang trên mặt đường ướt; ảnh sương mù (`g4_01`, `g4_02`, `g4_06`) và ngược sáng hoàng hôn (`g4_03`) tự nhiên hơn hẳn hiệu ứng mưa 42 / sương 12 mờ nhạt và lỗi mặt đường phản chiếu ô vuông của lô CARLA.
    - **Bối cảnh Việt Nam và độ đa dạng đối tượng:** Có đầy đủ đặc trưng giao thông Việt Nam mà CARLA Town03 không có: ngõ hẹp nhà ống và dây điện chằng chịt (`G3`), dòng xe máy đông đặc giờ tan tầm (`G5`), trẻ em đeo ba lô, người cầm ô/mặc áo mưa, cùng nhiều chủng loại ô tô/xe buýt/xe van đa dạng thay vì lặp lại 1 mẫu Fuso Rosa và 1 nhân vật kaki duy nhất.
    - **Không bị lỗi xuyên vật thể kiểu game engine** (như cây đâm xuyên xe buýt hay trụ hầm cắt đôi xe ở CARLA).
  - **Ảnh AI kém ảnh CARLA ở:**
    - **Không có nhãn ground-truth tự động:** Phải tự lọc ảnh hỏng và gán nhãn 2D thủ công (`ai_images/boxes.xml`), tốn công hơn và không có sẵn mask pixel-level (instance/semantic segmentation) hay chỉ số `visibility` chính xác như CARLA.
    - **Khó kiểm soát chính xác hình học, camera và kịch bản hiếm:** Không thể khóa chính xác thông số camera (cao 1,6 m, pitch −5°, FOV 90°), khoảng cách 10–12 m hay ép đúng kịch bản hiếm "trẻ em ló ra 50% từ sau đầu xe buýt" theo chuỗi frame liên tục; tỷ lệ ảnh phải loại bỏ do biến dạng hoặc sai prompt khá cao (6/30 ảnh = 20%).
  - **Kết luận phối hợp:** Hai nguồn dữ liệu bổ trợ cho nhau — CARLA phù hợp để kiểm soát chặt kịch bản hiếm/nguy hiểm và sinh nhãn pixel tự động số lượng lớn (sau khi sửa collision, đa dạng nhân vật và lọc nhãn nhiễu), còn ảnh AI phù hợp để bù khoảng trống miền dữ liệu (domain gap) về bối cảnh Việt Nam, thời tiết khắc nghiệt và mật độ xe máy phức tạp.
