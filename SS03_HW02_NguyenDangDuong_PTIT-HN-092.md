# BÀI 2: Tối ưu Prompt – Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập

**Họ và tên:** Nguyễn Đăng Dương  
**Mã sinh viên:** PTIT-HN-092  
**Lớp:** SS03

---

## 1. Prompt sau khi tối ưu

```markdown
Bạn hãy đóng vai trò là một **Giảng viên Java giàu kinh nghiệm** chuyên giảng dạy bằng phương pháp trực quan.

**Tài liệu đầu vào:**
"""
Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1). Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world).
"""

**Yêu cầu:**

1. **Bảng so sánh:** Hãy tóm tắt tài liệu trên thành một **bảng so sánh** phân biệt rõ 2 vùng bộ nhớ **Young Generation** và **Old Generation** theo các tiêu chí sau:
   - Các vùng con bên trong
   - Loại đối tượng lưu trữ
   - Điều kiện kích hoạt GC
   - Tốc độ thực thi của GC

2. **Sơ đồ ASCII:** Hãy vẽ một **sơ đồ ASCII đơn giản** để trực quan hóa **đường đi của một đối tượng** từ khi được khởi tạo bằng `new` cho tới khi được thăng cấp lên vùng Old Generation.

**Định dạng trình bày:** Kết quả trả về bao gồm bảng so sánh và sơ đồ ASCII, được đặt trong các khối code markdown (```) để dễ đọc và sao chép.
```

---

## 2. Phản hồi từ AI sau khi chạy prompt tối ưu

### 👨‍🏫 Giảng viên Java – Bài giảng: Garbage Collection trong Java

Chào em, hôm nay chúng ta sẽ hệ thống hóa kiến thức về Garbage Collection trong Java một cách trực quan và dễ nhớ nhé!

---

### 📊 Bảng so sánh: Young Generation vs Old Generation

| Tiêu chí | Young Generation | Old Generation (Tenured) |
|----------|-----------------|--------------------------|
| **Các vùng con bên trong** | Gồm 3 vùng: **Eden Space**, **Survivor S0**, **Survivor S1** | Là một vùng duy nhất, không chia nhỏ |
| **Loại đối tượng lưu trữ** | Các đối tượng **mới được tạo** (bằng `new`), có vòng đời ngắn | Các đối tượng **có thời gian sống dài**, đã sống sót qua nhiều lần Minor GC |
| **Điều kiện kích hoạt GC** | Khi **Eden Space đầy** → Minor GC được kích hoạt | Khi **vùng Old Generation đầy** → Major GC / Full GC được kích hoạt |
| **Tốc độ thực thi GC** | ⚡ **Nhanh** – vì chỉ quét vùng Young Gen (dung lượng nhỏ) | 🐢 **Chậm hơn rất nhiều** – vì phải duyệt toàn bộ Heap, có thể gây **Stop-the-World** |

---

### 🗺️ Sơ đồ ASCII: Đường đi của một đối tượng trong Heap

```
                      🆕 new Object()
                            |
                            ▼
              ┌─────────────────────────────┐
              │         Eden Space          │  <── Đối tượng mới được cấp phát tại đây
              │  [🟢 Đối tượng mới]         │
              └───────────┬─────────────────┘
                          │ Khi Eden đầy
                          ▼
              ⚡ Minor GC được kích hoạt
                          │
                    ┌─────┴─────┐
                    │           │
               (Chết)      (Sống sót)
                    │           │
              🗑️ Bị dọn    ┌───┴───┐
              (Xóa bỏ)    │       │
                          ▼       ▼
              ┌────────────┐ ┌────────────┐
              │ Survivor S0 │ │ Survivor S1 │  <── Đối tượng sống sót được chuyển đến
              │ [🟡 Tuổi 1] │ │             │      (luân phiên S0 ↔ S1)
              └────────────┘ └────────────┘
                          │
                    ┌─────┴─────┐
                    │           │
              (Sống sót    (Sống sót
               tiếp)        tiếp)
                    │           │
                    └─────┬─────┘
                          │ Đạt ngưỡng tuổi (threshold)
                          ▼
              ╔═══════════════════════════╗
              ║     Old Generation        ║  <── Đối tượng được thăng cấp (Promoted)
              ║  [🔴 Đối tượng sống lâu]  ║
              ╚═══════════════════════════╝
                          │
                      Khi đầy
                          ▼
              ⚠️ Major GC / Full GC
              🛑 Stop-the-World (Toàn bộ ứng dụng tạm dừng)
```

---

### 📝 Giải thích nhanh các ký hiệu:

| Ký hiệu | Ý nghĩa |
|---------|---------|
| 🟢 Đối tượng mới | Vừa được tạo bằng `new`, ở Eden |
| 🟡 Sống sót | Đã qua ít nhất 1 Minor GC, ở Survivor |
| 🔴 Sống lâu | Đã được promoted lên Old Generation |
| ⚡ Minor GC | Nhanh, chỉ dọn Young Gen |
| 🐢 Major/Full GC | Chậm, dọn toàn bộ Heap |
| 🛑 Stop-the-World | Ứng dụng bị tạm dừng trong lúc GC chạy |

---

### 💡 Mẹo ghi nhớ:

> **"Eden là nơi khởi đầu, Survivor là trạm trung chuyển, Old Gen là điểm đến cuối cùng cho những đối tượng 'trường thọ'."**

- ✅ **Đa số đối tượng chết ngay tại Eden** (vòng đời ngắn) → Minor GC dọn rất nhanh.
- ✅ **Chỉ những đối tượng khỏe mạnh** qua nhiều vòng Minor GC mới được lên Old Gen.
- ⚠️ **Full GC rất đắt** → Nếu ứng dụng của em có quá nhiều Full GC, đó là dấu hiệu cần tối ưu bộ nhớ!

---

## 3. Nhận xét

Prompt tối ưu đã đạt được mục tiêu:
- ✅ **Vai trò (Role):** Giảng viên Java giàu kinh nghiệm – giúp AI trình bày có phương pháp sư phạm.
- ✅ **Bảng so sánh:** Phân biệt rõ Young Gen và Old Gen với đủ 4 tiêu chí yêu cầu.
- ✅ **Sơ đồ ASCII:** Trực quan hóa đường đi của đối tượng từ `new` → Eden → Survivor → Old Gen.
- ✅ **Giải thích/mẹo ghi nhớ:** Hỗ trợ việc học tập và ghi nhớ lâu dài.
