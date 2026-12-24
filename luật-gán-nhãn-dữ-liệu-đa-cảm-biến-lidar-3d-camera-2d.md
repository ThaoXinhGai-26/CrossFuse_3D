# LUẬT GÁN NHÃN DỮ LIỆU ĐA CẢM BIẾN (LiDAR 3D + CAMERA 2D)

Tài liệu chuẩn hóa quy tắc gán nhãn và kiểm tra chất lượng (QA) cho hệ thống **FusionLabel Studio**.

---

## 1. Nguyên tắc chung & Dữ liệu không hợp lệ

* **Quy tắc 2D / 3D:**
  * Thấy **3D (LiDAR)** nhưng không thấy trên **2D**: vẫn phải vẽ.
  * Thấy **2D** nhưng không có điểm mây **3D**: không vẽ *(ngoại lệ: xem mục Người đi bộ hoặc Rule Profile dự án)*.
* **Thu hồi / Dữ liệu không hợp lệ:**
  * Mục tiêu cần gán nhãn trong góc nhìn phía trước (`Cam 1`) bị mờ nghiêm trọng → đánh dấu **không hợp lệ (thu hồi)**.
  * Xuất hiện **mây vòng tròn** → **thu hồi**.
* **Độ che khuất (Occlusion):**
  * Xe bị che khuất **≤ 70%** (lộ ra trên 30%): gán nhãn từng chiếc một.
  * Xe bị che khuất **> 70%**: có thể không cần gán nhãn. Nếu hệ thống đã tự nhận diện sẵn → đánh dấu: `Không hợp lệ` + `Che khuất > 70%` + `CIPO 4`.
* **Điểm mây nhiễu:**
  * Nhiễu dọc: được phép chỉnh lại khung theo ảnh 2D.
  * Nhiễu xuất hiện liên tục qua nhiều frame: đưa các điểm nhiễu đó vào trong box.
  * Nhiễu chỉ xuất hiện 1–2 frame: bỏ qua.
  * Xe có điểm nhiễu ở sườn: căn góc hộp khớp với sườn xe, bỏ qua điểm nhiễu.
* **Xe ít điểm mây (thực hiện đúng 3 bước):**
  1. Gom trọn toàn bộ điểm mây vào trong box 3D trước.
  2. Tinh chỉnh box sao cho khớp nhất có thể với ảnh 2D.
  3. Đồng nhất độ lệch: các frame sau phải bám sát và giữ nguyên tỷ lệ/mức độ lệch giống frame trước đó.
* **Vạch làn đường:**
  * Ưu tiên vạch **màu trắng** hơn màu vàng.
  * Khi xe rẽ mà không có vạch đường: xác định làn theo hướng đầu xe.
  * Nếu xe thu thập dữ liệu (TTDL) đi từ ngã rẽ có vạch đường và không chuyển làn: tính làn theo vạch đường và quỹ đạo di chuyển của xe.

---

## 2. Xe tải & Xe lớn (Tải, chở hàng, rơ móoc, công trình)

* **Kích thước:**
  * Chiều rộng tối đa tất cả các loại xe tải là **2.7 m**. *Ngoại lệ:* hàng hóa bị nhô ra so với kích thước thật của xe thì lấy theo điểm mây thực tế.
  * Xe tải dài **> 16 m**: gán class `Rơ móoc` hoặc `Rơ móoc thùng container`.
* **Thuộc tính chở hàng (Cargo):**
  * **CHỈ** `Xe tải` và `Xe rơ móoc (không có thùng container)` mới được gán thuộc tính `Chở hàng = Có`.
  * Tất cả các loại xe khác (kể cả phần đầu xe) mặc định `Chở hàng = Không`.
* **Xe kéo / Rơ móoc:**
  * Xe kéo theo xe khác có thùng hàng sau giống thùng hàng trước khi vào khúc cua: phần đầu → `Đầu xe rơ móoc`, phần đuôi → `Đuôi xe rơ móoc`.
  * Xe bị kéo → `Đuôi xe rơ móoc đặc biệt`.
* **Xe công trình (Xe cẩu, xe máy xúc):** Được phép thay đổi kích thước theo thực tế qua từng frame khi đang thi công.
* **Nhiễu dọc:** Được phép căn chỉnh lại box theo ảnh 2D.
* **Bóng xe (Ghost points):** *(Xem Mục 7 để chốt Rule Profile)*.

---

## 3. Xe con & Xe nhỏ (Sedan, SUV, Bán tải, Bánh mì)

* **Phân loại cơ bản:**
  * **Xe bán tải** có đóng thùng sau → chuyển sang class `SUV`.
  * **Xe bán tải** chở xe đạp → vẽ 1 khung riêng cho xe đạp; xe bán tải để `Chở hàng = Không`.
  * **Xe bánh mì:** Chiều dài tiêu chuẩn **≥ 4.0 m**.
    * Dài `< 4.0 m` → để class `Sedan`.
    * *Ngoại lệ 1:* Dài `< 4.0 m` nhưng **chiều cao > 1.7 m** → vẫn để `Xe bánh mì`.
    * *Ngoại lệ 2:* Cửa xe **kéo trượt** (tay nắm cửa sau gần tay nắm cửa trước) → không xét chiều dài, để `Xe bánh mì`.
  * **Xe MPV:** Cao hơn SUV thông thường một cấp (thường **> 1.66 m**), phần đuôi giống xe bánh mì → để class `Xe bánh mì`.
  * **Xe đít bẹt:** *(Xem Mục 7 để chốt Rule Profile)*.
* **Chi tiết khung 3D:**
  * Có ăng-ten trên ảnh 2D nhưng không có điểm mây 3D → không đưa ăng-ten vào khung.
  * Nắp capo vẽ chung vào box của xe, không tách riêng.
  * Khi xe rẽ hướng, phải bao gồm cả bánh xe.
* **Cửa xe & Cốp xe:**
  * Phải để đúng thuộc tính của cửa.
  * Khi liên kết (`link`) với xe: **bắt buộc chọn xe trước, sau đó mới link vào cửa/cốp**.
  * Thân xe trước bị che khuất nhưng vẫn thấy cửa xe → vẽ bổ sung 1 khung xe + gán `Hợp lệ` + `Cửa xe bị che khuất nghiêm trọng`.
  * Chỉ nhìn thấy cốp → vẫn phải vẽ cả xe và cốp.
* **Thuộc tính gương:** Chỉ xét khi xe lùi vào bãi đỗ, trong phạm vi **5 m**.
* **Xe đạp / Xe máy đang đỗ:** Để vào class `bike-stoped`.

---

## 4. Cọc tiêu, Cột & Chướng ngại vật

* **Hướng của cọc tiêu:** Để cùng hướng với xe TTDL ở **frame đầu tiên** và giữ cố định ở tất cả các frame sau (dù xe TTDL đổi hướng).
* **Cọc tiêu:**
  * Chỉ cọc tiêu mới được gắn thuộc tính `Cọc tiêu` (kể cả cọc chống va chạm cũng không được gắn).
  * Cọc tiêu hình nón: chiều rộng và dài **≤ 50 cm** (khoảng 40–50 cm).
  * Cọc tiêu dạng bảng đứng bị biến dạng: lấy theo kích thước thật.
  * Điểm mây của cọc tiêu bị nhiễu/thiếu: được phép chỉnh theo 2D.
  * CIPO cọc tiêu: trên mặt đường → `CIPO 3`; ở làn ngược lại có dải phân cách cứng → `CIPO 4`.
* **Cọc chống va chạm:**
  * Cọc trên vỉa hè: **phải vẽ**.
  * Nhận dạng: phần trên và phần dưới có độ dày giống nhau là cột chống va chạm; khác nhau thì không phải.
  * Cọc có gắn thêm vật thể trên thân → **không cần vẽ**.
* **Cột trụ:**
  * Chiều cao tối đa: **3 m**.
  * Cột hình tròn hoặc tứ giác đều (vuông/chữ nhật) → gán nhãn bình thường. Cột hình dạng không quy tắc → không gán nhãn.
  * Hai cột liền nhau tách biệt (trên point cloud hoặc ảnh) → vẽ 2 box riêng, **không chồng lấn** nếu point cloud không chồng lấn. Không xác định được liền hay tách → gộp 1 box.
  * Ống nước, ống khói gắn vào cột **không** được tính là cột có vật treo.
* **Rào chắn, dải phân cách & cổng:**
  * **Rào chắn nước:** xếp thành hàng vẫn phải gán nhãn **từng cái một**.
  * **Dải phân cách bê tông** xếp thành hàng: **không phải vẽ**, không được coi là rào chắn nước.
  * **Hàng rào lan can:** đứng riêng lẻ trên mặt đường → `Chướng ngại vật`; không nằm trên mặt đường hoặc xếp thành hàng/quây vòng → không cần gán nhãn.
  * **Cổng ra vào:** chỉ vẽ nếu ở phía trước và nằm trong hướng xe đi vào; bên cạnh hoặc đằng sau → không vẽ.
  * Cọc bê tông không ảnh hưởng đến xe TTDL → không vẽ.
* **Xe đẩy tay:** Thuộc mục tiêu cần gán nhãn; **không** gán thuộc tính `bị kéo`.

---

## 5. Người đi bộ

* Nếu không có điểm mây nhưng ảnh 2D nhìn thấy → vẫn vẽ **từng box một**.
* Trường hợp đi thành nhóm → vẽ **từng người một**, tuyệt đối không vẽ 1 box gộp nhóm *(nếu thực sự không vẽ nổi thì báo cáo lại)*.
* Được phép thay đổi kích thước box nếu người đi bộ gập, cúi người, ngồi xuống hoặc đứng lên.

---

## 6. Quy tắc CIPO & Mục tiêu quan tâm (给关注)

### CIPO

* Áp dụng cho **tất cả** đối tượng (xe, cọc tiêu, chướng ngại vật), không chỉ riêng xe.
* Xe đi cách xe TTDL 1 làn, nếu chạm vạch làn bên cạnh + tỷ lệ che phủ `< 50%` → `CIPO 3` (phần ở giữa cũng được tính là một làn đường).

### Mục tiêu quan tâm (给关注)

Chỉ những sự kiện có thể nhìn thấy từ góc nhìn thứ hai mới đánh dấu quan tâm:

1. Tất cả mục tiêu có **`CIPO 1` và `CIPO 2`**.
2. Người đi bộ, động vật, xe đạp/xe máy có người (kể cả người dắt xe đạp) có **`CIPO 1–3`**.
3. **Mục tiêu băng ngang đường:** đánh dấu toàn bộ quá trình ở `CIPO 1, 2, 3` (chu trình thường gặp: `3 → 2 → 1 → 2 → 3`).
4. **Tránh xe lớn:** xe lớn (gồm xe công trình như xe ủi, máy xúc) trong phạm vi **20 m** → đánh dấu đồng bộ cả phần đầu xe.
5. **Chướng ngại vật trong làn mình** (cọc tiêu, cột trụ...) có **`CIPO 3`** (ngoài làn thì bỏ).
6. **Xe đang dừng** có **`CIPO 1, 2, 3`** (`CIPO 3` phải trong làn mình, ngoài làn thì bỏ):
   * Khu vực đô thị: phạm vi **60 m**.
   * Đường cao tốc: phạm vi **100 m**.
7. **Ùn tắc / Dừng chờ đèn đỏ:**
   * Chỉ đánh dấu mục tiêu xe mình đi theo có `CIPO 1`.
   * Mục tiêu băng ngang đường có `CIPO 1`: **không** đánh dấu.
   * Các mục tiêu khác: **không** đánh dấu (kể cả bị cắt cụt ở `Cam 2`).
8. **Xe bị cắt cụt hình ảnh:** đánh dấu quan tâm, **trừ** xe hai/ba bánh đang đỗ và chướng ngại vật (cột trụ, cọc tiêu).

---

## 7. Các điểm mâu thuẫn cần chốt theo dự án (Rule Profile)

Trước khi chạy pre-label cho từng batch, **QC cần chọn 1 trong 2 phương án** cho 4 quy tắc sau:

| Hạng mục | Phương án A (Đường trường / Cao tốc) | Phương án B (Cập nhật / Đô thị) |
| :--- | :--- | :--- |
| **Bóng xe (Ghost points)** | Xe tải: trong 50m lấy bóng 1, ngoài 50m lấy bóng 2. Xe con: mặc định lấy bóng 2. | Luôn lấy **bóng 1** cho tất cả các xe có bóng. |
| **Đầu xe tải** | Xe tải dài >16m lấy đầu dài / đầu nhỏ, tách đầu và đuôi khi vào cua. | Không cần vẽ đầu xe tải (không có class đầu xe). |
| **Thấy 2D nhưng thiếu 3D** | Với **người đi bộ**, vẫn vẽ từng box một. | Áp dụng chung: không có 3D thì **không vẽ**. |
| **Xe đít bẹt** | Dưới 4m → `Sedan`; trên 4m → `SUV`. | Tất cả xe có đuôi bẹt → `SUV`. |