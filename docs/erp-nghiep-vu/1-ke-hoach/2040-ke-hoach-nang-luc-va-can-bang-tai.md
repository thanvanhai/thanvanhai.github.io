---
id: ke-hoach-nang-luc-va-can-bang-tai
title: "Kế hoạch năng lực & cân bằng tải"
slug: /erp-nghiep-vu/ke-hoach/ke-hoach-nang-luc-va-can-bang-tai
sidebar_position: 2040
description: "Từ kế hoạch sản xuất sang tải máy: công thức tải theo work center, RCCP cho MPS và CRP cho MRP, bảng tải so với năng lực theo tuần, cách xử lý khi quá tải, và ranh giới với lập lịch chi tiết của xưởng."
date: 2026-12-08
last_update:
  date: 2026-12-08
tags: [erp, ke-hoach, nang-luc, rccp, crp, can-bang-tai]
---

# Kế hoạch năng lực & cân bằng tải

MRP giả định một điều không bao giờ đúng: **năng lực sản xuất là vô hạn**. Nó đề xuất làm 500 cái trong tuần tới mà không biết xưởng chỉ làm nổi 300. Kết quả là kế hoạch đẹp trên giấy, trễ trên sàn, và mọi người kết luận "hệ thống sai" — trong khi hệ thống chỉ trả lời đúng câu hỏi nó được hỏi. Kế hoạch năng lực là bước kiểm tra còn thiếu giữa **kế hoạch** và **lời hứa**.

Bài này tính **tải** (giờ máy cần) từ kế hoạch, so với **năng lực** (giờ máy có), theo gói thời gian, và nêu các cách xử lý khi tải vượt năng lực. Cách tính năng lực khả dụng, ca kíp và hiệu suất nằm ở [Work Center & năng lực](../4-san-xuat/1000-work-center-va-nang-luc.md); thời gian setup/run của từng công đoạn nằm ở [Routing & công đoạn](../4-san-xuat/1020-routing-va-cong-doan.md). Bài này **không** xếp lệnh vào từng giờ cụ thể — đó là lập lịch của xưởng, xem [Lệnh sản xuất & WIP](../4-san-xuat/2000-lenh-san-xuat-va-wip.md).

## Nguyên lý (áp dụng mọi ERP)

1. **Năng lực là ràng buộc cứng; tải là con số tính ra.** Năng lực có bao nhiêu là do nhà máy, ca kíp và thiết bị quyết định. Tải bao nhiêu là do kế hoạch quyết định. Cân bằng tải là việc **sửa tải**, không phải sửa năng lực cho vừa bảng.
2. **Có hai mức cân bằng, đừng trộn.** **RCCP (rough-cut)** cân ở tầng MPS/chủng loại, dùng nhóm công đoạn then chốt, sai số chấp nhận được — mục đích là trả lời "kế hoạch này có khả thi về tổng thể không". **CRP** cân ở tầng MRP/lệnh cụ thể, chi tiết theo từng work center — mục đích là tìm nút cổ chai thật.
3. **Tải phải tính theo công đoạn, không theo sản phẩm.** Một cái bàn qua 4 công đoạn, mỗi công đoạn một work center. Cộng gộp thành "giờ sản xuất" rồi so với "giờ nhà máy" là vô nghĩa vì công đoạn hàn không san sẻ được với công đoạn sơn.
4. **Setup không tỷ lệ theo số lượng, nên phải tách khỏi run.** Làm 1 cái hay 100 cái đều mất 2 giờ gá máy. Gộp setup vào giờ/cái sẽ khiến lô nhỏ trông rẻ và lô lớn trông đắt — ngược hoàn toàn thực tế.
5. **Hiệu suất và phế phẩm đều làm tải tăng.** Muốn ra 100 cái đạt với hiệu suất 80% và phế 5% thì phải chạy 132 cái — tải tính trên số phải chạy, không phải số mong muốn.
6. **Quá tải và thiếu tải đều là vấn đề.** Quá tải → trễ, làm gấp, thuê ngoài. Thiếu tải → chi phí cố định chôn trong máy rảnh, và thường là dấu hiệu năng lực khai sai (cao hơn thực tế).
7. **Cân bằng tải không phải bài toán một tuần.** Dồn tải tuần này sang tuần sau chỉ có nghĩa nếu tuần sau còn dư và nguyên vật liệu đã về. Dời tải mà vật tư chưa có là dời một sự trễ sang chỗ khác.
8. **Cân bằng tải phải xảy ra trước khi hứa ngày giao.** Hứa giao theo MRP mà chưa cân tải là hứa bằng niềm tin; đây là lý do OTIF thấp dù kho đủ hàng.

### Thuật ngữ cần nắm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **Tải (load)** | Số giờ máy/người cần để hoàn thành khối lượng kế hoạch trong một gói thời gian |
| **Năng lực khả dụng (available capacity)** | Số giờ máy/người thực sự làm được trong gói, đã trừ nghỉ, bảo trì |
| **RCCP** | Rough-Cut Capacity Planning — cân năng lực sơ bộ ở tầng MPS, theo nhóm công đoạn then chốt |
| **CRP** | Capacity Requirements Planning — cân chi tiết theo work center từ lệnh sản xuất |
| **Nút cổ chai (bottleneck)** | Work center có tải gần hoặc vượt năng lực, quyết định thông lượng toàn xưởng |
| **Quá tải (overload)** | Tải lớn hơn năng lực trong cùng gói |
| **Thiếu tải (underload)** | Tải nhỏ hơn năng lực đáng kể trong cùng gói |
| **San tải (load leveling)** | Dịch chuyển khối lượng giữa các gói để giảm đỉnh |
| **Đường dẫn tới hạn (critical path)** | Chuỗi công đoạn dài nhất quyết định thời gian hoàn thành |
| **Giờ định mức (standard hours)** | Giờ chuẩn để làm một đơn vị qua một công đoạn |

### Hai mức cân bằng

| | RCCP | CRP |
|---|---|---|
| Tầng dữ liệu | MPS, họ sản phẩm | MRP, lệnh sản xuất cụ thể |
| Đơn vị công đoạn | Nhóm công đoạn then chốt | Từng work center |
| Tần suất | Hằng tuần hoặc hằng tháng, trong S&OP | Hằng tuần hoặc trước khi phát hành lệnh |
| Mục đích | Kế hoạch tổng thể có khả thi không | Work center nào sẽ nghẽn, khi nào |
| Sai số chấp nhận | Cao (dùng tỷ lệ giờ/cái theo họ) | Thấp (dùng routing thật của mã) |
| Người dùng | Kế hoạch SX, S&OP | Điều độ sản xuất |

## 1. Luồng vận hành

```mermaid
flowchart TB
    MPS["MPS đã chốt<br/>hoặc MRP đã chạy"] --> QTY["1. Khối lượng theo mã, theo gói"]
    QTY --> ROUTE["2. Nhân với giờ định mức<br/>setup + run × số lượng"]
    ROUTE --> ADJ["3. Chia hiệu suất,<br/>cộng phế phẩm"]
    ADJ --> LOAD["4. Tải theo work center, theo gói"]
    CAP["Năng lực khả dụng<br/>từ Work Center"] --> CMP
    LOAD --> CMP{"5. So tải với năng lực"}
    CMP -->|Trong ngưỡng| OK["Chấp nhận kế hoạch"]
    CMP -->|Quá tải| ACT["6. Xử lý<br/>dời, tăng ca, thuê ngoài, giảm SL"]
    CMP -->|Thiếu tải| UNDER["7. Xem lại năng lực khai<br/>hoặc nhận thêm đơn"]
    ACT --> MPS
    OK --> PUB["Công bố kế hoạch<br/>khả thi cho Kinh doanh"]
```

**Đọc sơ đồ:** vòng lặp quay về MPS ở nhánh quá tải là điểm khác biệt so với MRP. MRP không có vòng này — nó không bao giờ tự nói "kế hoạch này không làm được".

### Ví dụ có số: ba mã, hai work center, bốn tuần

**Dữ liệu.** Hai work center: **WC-HAN** (hàn) và **WC-SON** (sơn). Năng lực khả dụng mỗi tuần (đã trừ nghỉ, bảo trì): **WC-HAN 200 giờ**, **WC-SON 120 giờ**. Hiệu suất: HAN 90%, SON 80%. Không có phế phẩm trong ví dụ này.

Routing:

| Mã | Công đoạn | Work center | Setup (giờ/lô) | Run (giờ/cái) |
|---|---|---|---|---|
| **A** | 10 | WC-HAN | 2,0 | 0,050 |
| **A** | 20 | WC-SON | 1,5 | 0,030 |
| **B** | 10 | WC-HAN | 4,0 | 0,080 |
| **C** | 10 | WC-HAN | 1,0 | 0,020 |

Kế hoạch sản xuất (từ MPS, mỗi mã một lô mỗi tuần):

| | W1 | W2 | W3 | W4 |
|---|---|---|---|---|
| A | 200 | 250 | 200 | 150 |
| B | 100 | 120 | 100 | 80 |
| C | 400 | 400 | 400 | 400 |

Mỗi mã làm một lô mỗi tuần, nên **setup chỉ tính một lần** cho cả tuần, không nhân theo số cái.

**Bước 1: tải WC-HAN tuần W2.**

```
A: 2,0 + 0,050 × 250 = 2,0 + 12,5  = 14,5 giờ
B: 4,0 + 0,080 × 120 = 4,0 + 9,6   = 13,6 giờ
C: 1,0 + 0,020 × 400 = 1,0 + 8,0   =  9,0 giờ
Tổng (chưa chia hiệu suất) = 37,1 giờ
Chia hiệu suất 90%: 37,1 / 0,90     = 41,2 giờ
```

**Bước 2: tải WC-SON tuần W2.**

```
A: 1,5 + 0,030 × 250 = 1,5 + 7,5    =  9,0 giờ
Chia hiệu suất 80%: 9,0 / 0,80      = 11,25 giờ
```

**Bảng tải so với năng lực — WC-HAN:**

| | W1 | W2 | W3 | W4 |
|---|---|---|---|---|
| Tải (giờ) | 36,7 | 41,2 | 36,7 | 32,1 |
| Năng lực (giờ) | 200 | 200 | 200 | 200 |
| Chênh | −163,3 | −158,8 | −163,3 | −167,9 |
| Tỷ lệ sử dụng | 18% | 21% | 18% | 16% |

**Bảng tải so với năng lực — WC-SON:**

| | W1 | W2 | W3 | W4 |
|---|---|---|---|---|
| Tải (giờ) | 9,4 | 11,3 | 9,4 | 7,5 |
| Năng lực (giờ) | 120 | 120 | 120 | 120 |
| Tỷ lệ sử dụng | 8% | 9% | 8% | 6% |

Cách tính từng cột cho WC-HAN (chưa chia hiệu suất, rồi chia 90%):

- **W1**: `A: 2 + 0,05×200 = 12`; `B: 4 + 0,08×100 = 12`; `C: 1 + 0,02×400 = 9` → 33,0 → **36,7 giờ**.
- **W2**: `A: 2 + 12,5 = 14,5`; `B: 4 + 9,6 = 13,6`; `C: 9` → 37,1 → **41,2 giờ**.
- **W3**: `A: 2 + 10 = 12`; `B: 4 + 8 = 12`; `C: 9` → 33,0 → **36,7 giờ**.
- **W4**: `A: 2 + 7,5 = 9,5`; `B: 4 + 6,4 = 10,4`; `C: 9` → 28,9 → **32,1 giờ**.

WC-SON chỉ có mã A, một công đoạn: W1 `1,5 + 6 = 7,5` → /0,8 = **9,4**; W2 `1,5 + 7,5 = 9` → **11,25**; W3 **9,4**; W4 `1,5 + 4,5 = 6` → **7,5**.

**Đọc kết quả:** cả hai work center đều **thiếu tải nặng** (dưới 25%). Với dữ liệu này, kết luận đúng **không phải** "kế hoạch khả thi" mà là một trong hai:

- Năng lực khai sai (khai 200 giờ/tuần cho một dây hàn chỉ chạy một ca thực tế ~40 giờ) → phải sửa ở [Work Center & năng lực](../4-san-xuat/1000-work-center-va-nang-luc.md).
- Doanh nghiệp đang dư năng lực lớn → cơ hội nhận thêm đơn, hoặc phải cắt ca để giảm chi phí cố định.

Đây là giá trị thật của cân bằng tải: nó phát hiện **cả hai chiều**, không chỉ chiều quá tải.

**Bước 3: thêm một mã gây quá tải.** Giả sử W3 nhận thêm mã **D** (lô 500 cái, chỉ chạy WC-HAN, setup 6 giờ, run 0,25 giờ/cái):

```
D: 6,0 + 0,25 × 500 = 131 giờ (chưa chia hiệu suất)
Tải D sau hiệu suất = 131 / 0,90 = 145,6 giờ
Tổng WC-HAN W3 = 36,7 + 145,6 = 182,3 giờ
Tỷ lệ sử dụng = 182,3 / 200 = 91%
```

| | W3 (trước D) | W3 (sau D) | Năng lực |
|---|---|---|---|
| Tải WC-HAN | 36,7 | **182,3** | 200 |
| Tỷ lệ sử dụng | 18% | **91%** | — |

91% là mức **báo động vàng**: không quá tải trên giấy nhưng không còn chỗ cho một sự cố máy, một lô phải làm lại, hay một đơn gấp. Ngưỡng thực tế thường đặt 85% cho work center đã tính cả bảo trì, và 90–95% chỉ chấp nhận trong thời gian ngắn có kế hoạch tăng ca.

**Bước 4: nếu vượt 100%.** Giả sử D là 600 cái thay vì 500:

```
D: 6,0 + 0,25 × 600 = 156 giờ (chưa chia hiệu suất)
Tải D sau hiệu suất = 156 / 0,90 = 173,3 giờ
Tổng W3 = 36,7 + 173,3 = 210,0 giờ > 200 giờ năng lực
Quá tải = 10 giờ
```

Với D = 700 cái: tải `6 + 175 = 181` giờ, chia 90% thành 201,1 giờ, tổng **237,8** giờ — quá tải 37,8 giờ. Ở mức đó, phải dời khoảng 170 cái sang tuần sau, hoặc tăng ca, hoặc thuê ngoài; dời vài chục cái không đủ.

Bốn cách xử lý, mỗi cách có cái giá riêng:

| Cách | Thực hiện | Cái giá |
|---|---|---|
| **Dời một phần sang W4** | Chuyển 40 cái D sang W4 (giảm 11,1 giờ tải) | Phải kiểm tra W4 còn dư và vật tư đã về; đơn D trễ 1 tuần |
| **Tăng ca** | Thêm 10 giờ × 1,5 hệ số ca | Chi phí tăng ca; cần người thật, không chỉ giấy |
| **Thuê ngoài (gia công)** | Gửi 40 cái D ra ngoài | Chi phí gia công + vận chuyển + lead time + rủi ro chất lượng; xem [Gia công ngoài](../4-san-xuat/2010-gia-cong-ngoai.md) |
| **Giảm số lượng** | Làm 560 cái D, thiếu 40 | Phải báo Kinh doanh và điều chỉnh cam kết giao |

**Không có cách nào trong bốn cách trên là "miễn phí".** Điểm quan trọng là quyết định này được đưa ra **trước** khi hứa với khách, có số liệu, có người chịu trách nhiệm.

**Bước 5: phế phẩm làm tải tăng.** Nếu công đoạn hàn của D có phế phẩm 4%, muốn nhập kho 600 cái đạt phải chạy:

```
Số phải chạy = 600 / (1 − 0,04) = 600 / 0,96 = 625 cái
Tải D = 6,0 + 0,25 × 625 = 162,25 giờ
```

Bỏ qua phế phẩm làm thiếu 25 cái tải — đúng bằng lượng hàng sẽ không có.

## 2. Ai làm gì ở module nào

| Bước | Kế hoạch SX / Hoạch định | Sản xuất / Điều độ | Kỹ thuật SX | Thu mua | Kinh doanh |
|---|---|---|---|---|---|
| Chốt routing và giờ định mức | Đọc | Đọc | ✅ sở hữu | — | — |
| Khai năng lực, ca kíp, hiệu suất | Đọc | ✅ xác nhận thực tế | ✅ sở hữu | — | — |
| Tính tải từ MPS (RCCP) | ✅ sở hữu | Góp ý | — | — | — |
| Tính tải chi tiết từ lệnh (CRP) | Đọc | ✅ sở hữu | — | — | — |
| Quyết định dời tải / tăng ca | ✅ đề xuất | ✅ thực hiện | — | — | ✅ nếu phải lùi giao |
| Quyết định gia công ngoài | Đề xuất | Đọc | Xác nhận kỹ thuật | ✅ hợp đồng, giá | Đọc |
| Báo Kinh doanh khi không đủ năng lực | ✅ | ✅ cung cấp số | — | — | ✅ điều chỉnh cam kết |
| Rà soát năng lực và hiệu suất định kỳ | Đọc | ✅ | ✅ sở hữu | — | — |

**Ranh giới cốt lõi:** **Kỹ thuật SX sở hữu giờ định mức**, **Sản xuất sở hữu năng lực thực tế**, **Kế hoạch SX tính và đề xuất**. Người tính tải không được tự sửa giờ định mức để bảng đẹp — đó là làm giả dữ liệu gốc. Người tính tải cũng không tự quyết định tăng ca: tăng ca là quyết định của Sản xuất với chi phí của Kế toán. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 3. Hạch toán

Kế hoạch năng lực **không tạo bút toán**. Nhưng nó quyết định ba loại chi phí sẽ phát sinh:

| Quyết định cân bằng tải | Chi phí phát sinh | Ghi nhận ở đâu |
|---|---|---|
| Tăng ca | Phụ cấp ca, lương tăng ca | Chi phí nhân công trực tiếp → WIP |
| Thuê ngoài gia công | Phí gia công, vận chuyển | Chi phí sản xuất, có thể vào giá thành |
| Dời tải gây trễ giao | Phạt hợp đồng, mất doanh thu | Doanh thu, chi phí ngoài sản xuất |
| Thiếu tải, cắt ca | Chi phí cố định trên đơn vị tăng | Giá thành đơn vị cao hơn |
| Làm gấp, vận chuyển nhanh | Phí giao gấp | Chi phí ngoài sản xuất |

Điểm cần nói rõ với Kế toán: **tải vượt năng lực không tự sinh chi phí, nhưng cách xử lý nó thì có**. Vì vậy quyết định xử lý phải được ghi lại cùng lý do, để khi giá thành chênh lệch người ta truy được nguyên nhân. Bút toán thật nằm ở [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md) và [Giá thành sản xuất](../4-san-xuat/2020-gia-thanh-san-xuat.md).

## 4. Điểm chạm & rủi ro

- **Năng lực khả dụng, ca kíp, lịch nhà máy, hiệu suất**: [Work Center & năng lực](../4-san-xuat/1000-work-center-va-nang-luc.md)
- **Giờ setup, run, wait, transit của công đoạn**: [Routing & công đoạn](../4-san-xuat/1020-routing-va-cong-doan.md)
- **Khối lượng cần cân tải từ tầng kế hoạch**: [MPS & kế hoạch sản xuất theo tuần](./2030-mps-va-ke-hoach-san-xuat-tuan.md)
- **Khối lượng cần cân tải từ tầng vật tư**: [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- **Hao hụt làm tăng tải**: [BOM & định mức](../4-san-xuat/1010-bom-va-dinh-muc.md)
- **Gia công ngoài khi quá tải**: [Gia công ngoài](../4-san-xuat/2010-gia-cong-ngoai.md)
- **Lập lịch chi tiết sau khi đã cân tải**: [Lệnh sản xuất & WIP](../4-san-xuat/2000-lenh-san-xuat-va-wip.md)
- **Cân bằng cung cầu ở tầng công ty**: [S&OP & cân bằng cung cầu](./3010-s-op-va-can-bang-cung-cau.md)
- **Cam kết giao hàng dựa trên năng lực thật**: [Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)

**Rủi ro chính:**

- **Kế hoạch chạy mà không cân tải** — MRP đề xuất 500 cái, xưởng làm nổi 300, mọi đơn trễ.
- **Cân tải ở tầng sản phẩm thay vì công đoạn** — nút cổ chai bị che bởi work center rảnh.
- **Bỏ setup khỏi tải** — lô nhỏ nhiều lần trông rẻ, thực tế gá máy ăn hết năng lực.
- **Bỏ hiệu suất và phế phẩm** — tải tính thiếu 10–25%, kế hoạch luôn lạc quan.
- **Năng lực khai theo thiết kế, không theo thực tế** — tải 30% mà thực tế nghẽn, hoặc ngược lại.
- **Cân tải một lần rồi thôi** — năng lực đổi theo mùa, theo người, theo bảo trì; tải phải tính lại mỗi chu kỳ kế hoạch.
- **Dời tải sang tuần sau mà vật tư chưa có** — chỉ chuyển sự trễ từ chỗ này sang chỗ khác.
- **Dùng bảng tải để điều độ từng giờ** — trùng việc với lập lịch xưởng, hai bảng mâu thuẫn nhau.
- **Người tính tải tự sửa giờ định mức** — bảng đẹp, sàn vẫn trễ, và dữ liệu gốc bị phá.
- **Không báo Kinh doanh khi quá tải** — bán hàng vẫn hứa ngày giao theo MRP, khách bị trễ hàng loạt.

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ

| Khái niệm | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| RCCP | Rough-Cut Capacity Planning trong MRP/ASCP* | Rough Cut Capacity trong APS*; kiểm chứng* | MPS → Capacity Planning (CM01/CM21, gói `MARC-PERKZ`)* | Không có chuẩn* |
| CRP | Capacity Requirements Planning* | Capacity Planning / Global Scheduling* | CRP: CM01, CM21, CM25; bảng `KAKO`* | Không có chuẩn; dùng work center load* |
| Tải theo work center | `BOM_RESOURCE_LOAD`, Resource Load* | `Erp.PartOpr` + `Erp.JobOper` tính tải* | `KBED` (capacity requirements), `CRHD`* | `mrp.workcenter` + `mrp.workorder` duration* |
| Năng lực khả dụng | `BOM_RESOURCES.CAPACITY_UNITS`, lịch* | `Erp.ResourceGroup` + `Erp.JCShift` + `Erp.ProdCal`* | `KAKO`, `CRCA`, `TCALS`* | `resource.calendar`, `mrp.workcenter.capacity`* |
| Nút cổ chai | Resource bottleneck report* | BAQ tải/năng lực* | CM01 lọc theo overload* | Báo cáo work center load* |
| San tải | Capacity planning, scheduling* | APS finite scheduling* | Capacity leveling (CM22/CM27)* | Không có chuẩn* |
| Gia công ngoài khi quá tải | OSP routing* | `PartOpr.SubContract`* | Control key `PP02`* | `mrp.bom.type = 'subcontract'`* |

**Lưu ý Odoo:** không có CRP/RCCP chuẩn. `mrp.workcenter` có `capacity` và `time_efficiency`, và `mrp.workorder` có duration, nên có thể dựng báo cáo tải bằng truy vấn; nhưng không có bảng cân bằng tải, không có san tải, không có cảnh báo quá tải. Doanh nghiệp cần cân tải nghiêm túc phải bổ sung báo cáo hoặc dùng APS ngoài.

### B. Hệ thống tự xây: thiết kế tối thiểu

Dùng lại `Work_Center`, `Work_Center_Shift`, `Routing_Operation` ở [Work Center & năng lực](../4-san-xuat/1000-work-center-va-nang-luc.md) và [Routing & công đoạn](../4-san-xuat/1020-routing-va-cong-doan.md), thêm bảng tải và bảng quyết định xử lý:

```sql
-- 1. Tải tính ra theo work center và gói thời gian
CREATE TABLE Capacity_Load (
    Load_ID          BIGINT IDENTITY PRIMARY KEY,
    Source_Type      VARCHAR(10) NOT NULL,        -- MPS | MRP
    Source_Version   BIGINT NULL,                 -- MPS_Version.Version_ID nếu từ MPS
    Item_ID          VARCHAR(50) NOT NULL,
    Site_ID          VARCHAR(20) NOT NULL,
    WC_ID            VARCHAR(50) NOT NULL,
    Bucket_Start     DATE NOT NULL,
    Qty              DECIMAL(18,4) NOT NULL,      -- số phải chạy, đã gồm phế phẩm
    Setup_Hours      DECIMAL(18,4) NOT NULL DEFAULT 0,
    Run_Hours        DECIMAL(18,4) NOT NULL DEFAULT 0,
    Load_Hours       DECIMAL(18,4) NOT NULL,      -- (setup + run) / efficiency
    Computed_At      DATETIME2 NOT NULL DEFAULT SYSDATETIME()
);
CREATE INDEX IX_Load_WC ON Capacity_Load (WC_ID, Bucket_Start)
    INCLUDE (Load_Hours);

-- 2. Năng lực khả dụng theo work center và gói
CREATE TABLE Capacity_Available (
    WC_ID         VARCHAR(50) NOT NULL,
    Bucket_Start  DATE NOT NULL,
    Avail_Hours   DECIMAL(18,4) NOT NULL,         -- đã trừ nghỉ, bảo trì, ngày lễ
    PRIMARY KEY (WC_ID, Bucket_Start)
);

-- 3. Quyết định khi quá tải: có người, có lý do, có chi phí
CREATE TABLE Capacity_Decision (
    Decision_ID   BIGINT IDENTITY PRIMARY KEY,
    WC_ID         VARCHAR(50) NOT NULL,
    Bucket_Start  DATE NOT NULL,
    Action_Type   VARCHAR(20) NOT NULL,           -- SHIFT | OVERTIME | OUTSOURCE | REDUCE | ACCEPT
    Hours_Shifted DECIMAL(18,4) NULL,
    To_Bucket     DATE NULL,
    Extra_Cost    DECIMAL(18,2) NULL,
    Reason        VARCHAR(400) NOT NULL,
    Decided_By    VARCHAR(50) NOT NULL,
    Approved_By   VARCHAR(50) NULL,
    Decided_At    DATETIME2 NOT NULL DEFAULT SYSDATETIME(),
    CONSTRAINT CK_Dec_Action CHECK (Action_Type IN ('SHIFT','OVERTIME','OUTSOURCE','REDUCE','ACCEPT')),
    CONSTRAINT CK_Dec_Shift  CHECK (Action_Type <> 'SHIFT' OR To_Bucket IS NOT NULL),
    CONSTRAINT CK_Dec_Appr   CHECK (Approved_By IS NULL OR Approved_By <> Decided_By)
);
```

Năm ràng buộc bắt buộc:

1. **`Load_Hours = (Setup_Hours + Run_Hours) / (Efficiency_Pct / 100)`**, và `Qty` phải là số **phải chạy** đã chia cho `(1 − Scrap_Pct)`.
2. **`Setup_Hours` chỉ tính một lần cho mỗi lô**, không nhân theo số lượng; `Run_Hours = Run_Hours_Per × Qty`.
3. **Không xóa dòng `Capacity_Load` cũ khi tính lại**; gắn `Computed_At` và chỉ đọc bộ mới nhất theo `Source_Type` + `Source_Version`.
4. **`Capacity_Decision` bắt buộc có `Reason`**, và `Action_Type` khác `ACCEPT` bắt buộc có `Approved_By` khác `Decided_By`.
5. **Không sửa `Capacity_Available` để che quá tải.** Thay đổi năng lực phải đi qua bảng năng lực gốc ở bài [Work Center & năng lực](../4-san-xuat/1000-work-center-va-nang-luc.md) với ngày hiệu lực.

### C. Truy vấn kiểm soát

**Work center quá tải theo tuần (tải lớn hơn năng lực):**

```sql
SELECT l.WC_ID, l.Bucket_Start,
       SUM(l.Load_Hours)                                   AS Tai_Gio,
       a.Avail_Hours                                        AS Nang_Luc_Gio,
       SUM(l.Load_Hours) - a.Avail_Hours                    AS Qua_Tai_Gio,
       SUM(l.Load_Hours) * 100.0 / NULLIF(a.Avail_Hours, 0) AS Ty_Le_Pct
FROM Capacity_Load l
JOIN Capacity_Available a ON a.WC_ID = l.WC_ID AND a.Bucket_Start = l.Bucket_Start
GROUP BY l.WC_ID, l.Bucket_Start, a.Avail_Hours
HAVING SUM(l.Load_Hours) > a.Avail_Hours
ORDER BY Qua_Tai_Gio DESC;
```

**Work center sắp nghẽn (tỷ lệ sử dụng từ 85% đến 100%, chưa quá tải nhưng không còn dư địa):**

```sql
SELECT l.WC_ID, l.Bucket_Start,
       SUM(l.Load_Hours) AS Tai_Gio, a.Avail_Hours,
       SUM(l.Load_Hours) * 100.0 / NULLIF(a.Avail_Hours, 0) AS Ty_Le_Pct
FROM Capacity_Load l
JOIN Capacity_Available a ON a.WC_ID = l.WC_ID AND a.Bucket_Start = l.Bucket_Start
GROUP BY l.WC_ID, l.Bucket_Start, a.Avail_Hours
HAVING SUM(l.Load_Hours) >= 0.85 * a.Avail_Hours
   AND SUM(l.Load_Hours) <= a.Avail_Hours
ORDER BY Ty_Le_Pct DESC;
```

**Work center thiếu tải nặng (dưới 40%) — dấu hiệu năng lực khai sai hoặc dư ca:**

```sql
SELECT l.WC_ID, l.Bucket_Start,
       SUM(l.Load_Hours) AS Tai_Gio, a.Avail_Hours,
       SUM(l.Load_Hours) * 100.0 / NULLIF(a.Avail_Hours, 0) AS Ty_Le_Pct
FROM Capacity_Load l
JOIN Capacity_Available a ON a.WC_ID = l.WC_ID AND a.Bucket_Start = l.Bucket_Start
GROUP BY l.WC_ID, l.Bucket_Start, a.Avail_Hours
HAVING SUM(l.Load_Hours) < 0.40 * a.Avail_Hours
ORDER BY Ty_Le_Pct;
```

**Quá tải nhưng không có quyết định xử lý nào được ghi:**

```sql
SELECT l.WC_ID, l.Bucket_Start,
       SUM(l.Load_Hours) - a.Avail_Hours AS Qua_Tai_Gio
FROM Capacity_Load l
JOIN Capacity_Available a ON a.WC_ID = l.WC_ID AND a.Bucket_Start = l.Bucket_Start
WHERE NOT EXISTS (
    SELECT 1 FROM Capacity_Decision d
    WHERE d.WC_ID = l.WC_ID AND d.Bucket_Start = l.Bucket_Start)
GROUP BY l.WC_ID, l.Bucket_Start, a.Avail_Hours
HAVING SUM(l.Load_Hours) > a.Avail_Hours
ORDER BY Qua_Tai_Gio DESC;
```

**Quyết định dời tải nhưng tuần đích cũng đã đầy (dời từ nghẽn sang nghẽn):**

```sql
SELECT d.WC_ID, d.Bucket_Start AS Tu_Tuan_Nguon, d.To_Bucket AS Tuan_Dich,
       d.Hours_Shifted,
       ISNULL(cur.Load_Hours, 0)                AS Tai_Hien_Tai,
       ISNULL(cur.Load_Hours, 0) + d.Hours_Shifted AS Tai_Sau_Doi,
       a.Avail_Hours
FROM Capacity_Decision d
LEFT JOIN (
    SELECT WC_ID, Bucket_Start, SUM(Load_Hours) AS Load_Hours
    FROM Capacity_Load GROUP BY WC_ID, Bucket_Start) cur
  ON cur.WC_ID = d.WC_ID AND cur.Bucket_Start = d.To_Bucket
LEFT JOIN Capacity_Available a ON a.WC_ID = d.WC_ID AND a.Bucket_Start = d.To_Bucket
WHERE d.Action_Type = 'SHIFT'
  AND a.Avail_Hours IS NOT NULL
  AND ISNULL(cur.Load_Hours, 0) + d.Hours_Shifted > a.Avail_Hours;
```

**Tải tính bằng 0 hoặc thiếu setup — routing hoặc số lượng có vấn đề:**

```sql
SELECT l.Item_ID, l.WC_ID, l.Bucket_Start, l.Qty, l.Setup_Hours, l.Run_Hours, l.Load_Hours
FROM Capacity_Load l
WHERE l.Qty > 0
  AND (l.Load_Hours <= 0 OR (l.Setup_Hours = 0 AND l.Run_Hours = 0));
```

## 6. Bẫy thực chiến & Checklist

| # | Bẫy | Triệu chứng | Cách phòng tránh |
|---|---|---|---|
| 1 | Chạy MRP/MPS mà không cân tải | Đề xuất khối lượng lớn hơn năng lực, mọi đơn trễ | RCCP bắt buộc trước khi chốt MPS; CRP trước khi phát hành lệnh |
| 2 | Cân tải ở tầng sản phẩm | Work center rảnh che mất nút cổ chai | Tính tải theo từng công đoạn và work center |
| 3 | Bỏ setup khỏi tải | Lô nhỏ nhiều lần trông rẻ, thực tế gá máy ăn hết năng lực | Setup tính một lần mỗi lô, tách khỏi run |
| 4 | Bỏ hiệu suất và phế phẩm | Tải thiếu 10–25%, kế hoạch lạc quan | Chia hiệu suất, chia (1 − scrap) trước khi ra tải |
| 5 | Năng lực khai theo thiết kế | Tải 30% mà sàn nghẽn, hoặc từ chối đơn oan | Năng lực theo dữ liệu thực, rà soát định kỳ |
| 6 | Dời tải mà không kiểm tuần đích | Dời từ nghẽn sang nghẽn khác | Truy vấn kiểm tuần đích trước khi duyệt dời |
| 7 | Dời tải khi vật tư chưa về | Lệnh dời xong vẫn không chạy được | Kiểm tra nhu cầu vật tư của lô dời (MRP) trước khi dời |
| 8 | Sửa giờ định mức để bảng đẹp | Bảng tải 100%, sàn vẫn trễ | Chỉ Kỹ thuật SX sửa routing; truy vết thay đổi |
| 9 | Sửa năng lực khả dụng để che quá tải | Không còn cảnh báo, nhưng vẫn trễ | Năng lực chỉ đổi qua bảng gốc có ngày hiệu lực và người duyệt |
| 10 | Không báo Kinh doanh khi quá tải | Bán hàng vẫn hứa ngày giao theo MRP | Quy trình bắt buộc: quá tải → báo Kinh doanh → điều chỉnh cam kết |
| 11 | Quá tải kéo dài không xử lý | Tồn WIP tăng, chi phí tăng ca triền miên | Ngưỡng cảnh báo 85%, quyết định có người duyệt và lý do |
| 12 | Dùng bảng tải theo tuần để điều độ từng giờ | Hai bảng mâu thuẫn, xưởng làm theo bảng miệng | Tách tầng: cân tải theo gói, lập lịch theo giờ ở xưởng |

**Checklist trước go-live:**

- [ ] Mọi work center có routing đầy đủ: setup, run, và giờ định mức đã đối chiếu thực tế.
- [ ] Năng lực khả dụng đã trừ nghỉ giữa ca, ngày lễ và lịch bảo trì.
- [ ] Đã chốt hiệu suất và phế phẩm dùng khi tính tải, có nguồn dữ liệu và ngày hiệu lực.
- [ ] Bảng tải tính theo work center và gói thời gian, không gộp theo sản phẩm.
- [ ] Đã có ngưỡng cảnh báo (ví dụ 85%) và ngưỡng nghiêm trọng (100%).
- [ ] Có bảng quyết định xử lý quá tải: dời, tăng ca, thuê ngoài, giảm số lượng, chấp nhận.
- [ ] Mọi quyết định xử lý có lý do, người duyệt, và chi phí ước tính.
- [ ] Đã chạy thử với dữ liệu mẫu và so với tính tay (ví dụ A, B, C ở mục 1).
- [ ] Có quy trình báo Kinh doanh khi quá tải trước khi hứa ngày giao.
- [ ] Đã chạy các truy vấn kiểm soát ở mục 5C và xử lý hết kết quả.
- [ ] Ranh giới rõ: Kỹ thuật SX sửa routing, Sản xuất xác nhận năng lực, Kế hoạch SX tính tải.

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [MPS & kế hoạch sản xuất theo tuần](./2030-mps-va-ke-hoach-san-xuat-tuan.md)
- [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- [S&OP & cân bằng cung cầu](./3010-s-op-va-can-bang-cung-cau.md)
- [Sản xuất: Work Center & năng lực](../4-san-xuat/1000-work-center-va-nang-luc.md)
- [Sản xuất: Routing & công đoạn](../4-san-xuat/1020-routing-va-cong-doan.md)
- [Sản xuất: Gia công ngoài](../4-san-xuat/2010-gia-cong-ngoai.md)
- [Sản xuất: Giá thành sản xuất](../4-san-xuat/2020-gia-thanh-san-xuat.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>
