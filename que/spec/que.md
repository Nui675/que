# 3D ASSET SPECIFICATION: LOW-POLY TREE BRANCH (CÀNH CÂY)

## 1. TỔNG QUAN & PHONG CÁCH (OVERVIEW & STYLE)
- **Tên asset:** `low_poly_branch_01`
- **Loại vật thể:** Cành cây gãy (Environment Prop / Static Mesh)
- **Phong cách:** Stylized Low-Poly, cạnh vát sắc nét (faceted / hard edges), không làm mịn quá mức (no heavy smoothing), không dùng gradient phức tạp trên texture.
- **Độ dài chuẩn (tham chiếu):** `1.0 unit` (hoặc `1.0m` theo trục X). Tỉ lệ giữ nguyên theo ảnh multi-view `front / back / left / right / top / bottom / 3/4`.

---

## 2. MÔ TẢ HÌNH KHỐI & CẤU TRÚC (GEOMETRY & STRUCTURE)
Dựa trên hệ 6 góc chiếu trực giao và góc 3/4:
1. **Thân chính (Main Trunk):**
   - Hình trụ vát cạnh (hexagonal hoặc octagonal prism: 6–8 mặt quanh chu vi).
   - Có độ cong nhẹ tự nhiên theo chiều dài, không thẳng tắp tuyệt đối.
2. **Đầu gãy (Broken End - phía bên phải ở góc Front/Top):**
   - Mặt cắt gãy lởm chởm với 4–5 gai nhọn nhỏ (splinters) chĩa ra ngoài.
   - Lộ rõ phần lõi gỗ sáng màu bên trong mặt cắt.
3. **Đầu chẽ nhánh (Forked End - phía bên trái ở góc Front/Top):**
   - Chia làm 2 nhánh phụ tạo hình chữ **V** / **Y**, góc mở vừa phải.
   - Đầu 2 nhánh phụ hơi thon lại (tapered) và vát đầu tù.
4. **Nhánh nhỏ & Chồi non (Twigs & Buds):**
   - **Nhánh nhỏ 1 (phía trên - Top/Front):** Mọc chéo lên gần phía đầu gãy, trên đầu có chồi/gai nhọn sáng màu.
   - **Nhánh nhỏ 2 (phía dưới/ngang - Top/3/4):** Mọc lệch sang bên ở đoạn giữa thân, đầu nhọn sáng màu.
5. **Đốt mấu (Joint Bands):**
   - Có **2 cụm vòng đai/đốt gỗ** ôm quanh thân chính (mỗi cụm gồm 2 vòng gờ nổi sát nhau màu nâu sẫm).

---

## 3. HỆ TỌA ĐỘ, PIVOT & HƯỚNG ĐẶT (COORDINATES & ORIENTATION)
- **Hệ tọa độ:** Right-Handed Y-Up (chuẩn glTF / Three.js / WebGL).
- **Trục phân bố:**
  - **Chiều dài thân cây:** Nằm dọc theo trục **X** (đầu chẽ chữ V ở phía `-X`, đầu gãy nhọn ở phía `+X`).
  - **Mặt trước (Front View):** Hướng về phía `+Z`.
  - **Mặt trên (Top View):** Hướng về phía `+Y`.
- **Điểm neo (Pivot / Origin Point):**
  - Đặt tại **`(0, 0, 0)`** ở **tâm khối thân chính** (Center of Geometry) hoặc **mặt dưới điểm tiếp xúc** tùy mục đích gắn kết:
    - *Nếu dùng làm vật thể nằm rải rác trên đất:* Pivot ở `(0, 0, 0)` tại đáy thấp nhất của cành để khi đặt `y = 0` cành không bị lơ lửng hay lún đất.
    - *Nếu dùng làm vật cầm tay / gắn vào thân cây lớn:* Pivot ở sát phần đầu gãy (`+X`) hoặc tâm cành.
- **Scale & Rotation:** Đã reset transform (`Rotation: 0, 0, 0`, `Scale: 1, 1, 1`).

---

## 4. BẢNG MÃ MÀU CHÍNH XÁC (COLOR PALETTE - HEX)
Sử dụng **màu phẳng (Flat Color / Palette Texture)**, đúng phân vùng theo bảng màu:

| Bộ phận | Tên tiếng Anh | Mã HEX | Ghi chú vật liệu |
| :--- | :--- | :--- | :--- |
| **Đốt mấu** | Joint Band | `#372317` | 2 cặp vòng gờ ôm quanh thân |
| **Mảng tối** | Dark Bark | `#4E311D` | Mặt khuất sáng / vùng gầm dưới |
| **Vỏ thân chính** | Main Bark | `#784E31` | Màu chủ đạo toàn bộ thân cành |
| **Mảng sáng** | Warm Highlight | `#925F3C` | Các diện vát hướng lên đón sáng |
| **Nhánh con** | Young Twig | `#B88E62` | Phần chuyển tiếp ở các nhánh nhỏ |
| **Gỗ gãy / Mặt gãy** | Broken Wood | `#D4B386` | Phần xước / vát mép ở đầu gãy |
| **Lõi gỗ** | Inner Wood | `#E2C79F` | Bề mặt phẳng bên trong vết gãy |
| **Chồi non** | Bud | `#E7C99E` | Đỉnh nhọn của các nhánh nhỏ |

- **Thông số vật liệu (PBR Material):**
  - `Roughness`: `0.85 – 0.95` (gỗ khô, lì, không bóng)
  - `Metalness`: `0.0`
  - `Flat Shading`: **Bật (True)** để giữ rõ các mảng đa giác low-poly.

---

## 5. CHỐNG VỠ HÌNH & TỐI ƯU LƯỚI (TOPOLOGY & ANTI-CLIPPING)
Để model 3D không bị vỡ hình, rách mặt (holes) hoặc lỗi đổ bóng khi xuất sang `.glb` / `.gltf`:
1. **Lưới khép kín (Watertight / Manifold):**
   - Toàn bộ đầu gãy, chóp chồi non và 2 đầu chữ V phải được bịt kín (capped), không để hở mặt trong.
2. **Kiểm tra pháp tuyến (Normals):**
   - Toàn bộ normal hướng ra ngoài (`Outward facing`). Không bị lộn mặt (flipped faces).
   - Không dùng Smooth Shading chung cho toàn bộ object; dùng `Flat Shading` hoặc tách hard edges ở góc > `35°`.
3. **Ngăn ngừa Z-Fighting & Chồng lấn:**
   - Các vòng `Joint Band` phải nhô ra khỏi bề mặt thân chính tối thiểu `0.005–0.01 units`, không được nằm trùng mặt phẳng (coplanar) với thân.
   - Các gai nhọn ở đầu gãy (`splinters`) phải nối liền đỉnh (merged vertices) vào tiết diện đầu gãy, không rời rạc.
4. **Không dùng N-gon:**
   - Chỉ sử dụng **Quad** (4 cạnh) và **Triangle** (3 cạnh), không để mặt đa giác > 4 cạnh gây lỗi khi import vào game engine.
5. **Tối ưu số lượng đa giác (Polycount Budget):**
   - Mục tiêu: `150 – 350 triangles` (tối ưu cho game 3D / WebGL / Three.js).

---

## 6. YÊU CẦU XUẤT FILE & KIỂM TRA (EXPORT & QA CHECKLIST)
- **Định dạng xuất:** `.glb` (Binary glTF 2.0) hoặc `.obj` + `.mtl`.
- **Trạng thái file:**
  - [ ] Chỉ chứa duy nhất mesh `low_poly_branch_01` (không xuất kèm camera, đèn hoặc lưới sàn).
  - [ ] Đã kiểm tra khớp với cả 6 góc `front`, `back`, `left`, `right`, `top`, `bottom` và góc `3/4`.
  - [ ] Kiểm tra 2 cụm đốt mấu (`#372317`) rõ nét, không bị chìm vào thân.
  - [ ] Kiểm tra độ sáng màu sắc tổng thể khớp tông ấm (`#784E31` – `#925F3C`), không bị tối đen như ảnh gốc chưa chỉnh sáng.