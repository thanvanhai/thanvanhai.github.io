---
id: chien-luoc-ke-hoach-thay-the
title: "Chiến lược kế hoạch thay thế"
slug: /erp-nghiep-vu/ke-hoach/chien-luoc-ke-hoach-thay-the
sidebar_position: 2020
description: "Khi nào không nên dùng MRP: điểm đặt hàng lại, min-max, rà soát định kỳ, kanban, mua/làm theo đơn và hàng ký gửi. Cách chọn phương pháp cho từng nhóm mã bằng ma trận ABC-XYZ, kèm ví dụ tính và các truy vấn kiểm soát."
date: 2026-12-05
last_update:
  date: 2026-12-05
tags: [erp, ke-hoach, min-max, kanban, mto, abc-xyz]
---

# Chiến lược kế hoạch thay thế

MRP là cơ chế chuẩn, nhưng không phải thuốc chữa mọi mã. Nó đòi hỏi dữ liệu sạch (BOM, lead time, tồn kho) và công rà soát đề xuất hằng ngày. Dùng MRP cho con ốc giá vài chục đồng là phí công; dùng điểm đặt hàng lại cho một cụm lắp ráp giá trị cao với nhu cầu dồn cục theo lệnh sản xuất là gây thiếu hàng. Câu hỏi đúng không phải "MRP hay không MRP" mà là **mỗi nhóm mã nên dùng phương pháp nào, với giá nào**.

Bài này giới thiệu các phương pháp thay thế, công thức tính của từng phương pháp và cách chọn bằng ma trận ABC-XYZ. Thuật toán MRP nằm ở [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md); cách khai thông số nằm ở [Thông số kế hoạch](./1000-thong-so-ke-hoach.md).

## Nguyên lý (áp dụng mọi ERP)

1. **Chọn phương pháp theo giá trị và độ biến động của mã, không theo thói quen.** Hai trục đủ dùng: giá trị tiêu thụ (ABC) và độ biến động nhu cầu (XYZ). Mã giá trị cao, biến động thấp đáng được lập kế hoạch kỹ; mã giá trị thấp, nhu cầu đều thì nên đơn giản hóa.
2. **Điểm đặt hàng lại hợp với nhu cầu độc lập, đều, ít dồn cục.** Nó kích hoạt khi tồn xuống thấp. Với nhu cầu phụ thuộc BOM (dồn cục theo từng lệnh sản xuất), điểm đặt hàng lại thường kích hoạt sai thời điểm: hoặc quá sớm, hoặc đúng lúc đã thiếu.
3. **Tồn khả dụng tính cả hàng đang về, trừ hàng đã giữ.** Kích hoạt đặt hàng lại theo tồn vật lý sẽ đặt trùng khi PO trước còn chưa về.
4. **Rà soát định kỳ gộp đơn theo nhịp.** Thay vì đặt khi chạm điểm, xem tồn theo chu kỳ cố định (mỗi tuần, mỗi hai tuần) rồi đặt đủ để lên mức mục tiêu. Hợp với nhiều mã cùng nhà cung cấp, giúp gộp PO và tiết kiệm vận chuyển.
5. **Kanban là phương pháp kéo, dựa trên số thẻ.** Mỗi thùng hoặc thẻ đại diện một lượng cố định; thùng rỗng là tín hiệu bổ sung. Hợp nhu cầu đều và lặp lại, lead time ngắn, nhà cung cấp gần. Khi nhu cầu đổi phải tính lại số thẻ.
6. **Theo đơn trả giá bằng lead time.** Mua hoặc làm theo đơn (make-to-order) không giữ tồn, nhưng thời gian giao bằng lead time tích lũy. Chỉ nên dùng khi khách chấp nhận chờ, hoặc hàng đặc chế, giá trị cao, nhu cầu thất thường.
7. **Hàng ký gửi và hàng do nhà cung cấp quản lý đẩy tồn sang bên kia.** Nhà cung cấp giữ hàng tại kho mình hoặc tại kho bạn nhưng vẫn thuộc sở hữu của họ cho tới khi bạn dùng. Giảm vốn chôn nhưng cần kiểm soát chặt số lượng và thời điểm tiêu thụ.
8. **Mỗi mã đúng một phương pháp.** Chạy chồng hai phương pháp cho cùng một mã sinh đề xuất trùng (xem [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)).
9. **Mã không chạy MRP vẫn nằm trong luồng kế hoạch.** Nó vẫn bị xuất kho cho lệnh sản xuất, vẫn là hàng đang về khi có PO mở. Khi mã cha chạy MRP và mã con chạy min-max, nhu cầu của cha **không nổ xuống** mã con; mã con được bổ sung nhờ tồn giảm chạm điểm đặt hàng lại.
10. **Đổi phương pháp là thay đổi lớn.** Phải xử lý các đề xuất đang mở của phương pháp cũ, ghi lịch sử, và có người duyệt.

### Thuật ngữ cần nắm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **Điểm đặt hàng lại (reorder point)** | Mức tồn khả dụng kích hoạt đặt hàng |
| **Min-max** | Khi tồn khả dụng xuống Min thì đặt đến Max |
| **Rà soát định kỳ (periodic review, R-S)** | Xem tồn theo chu kỳ R, đặt đến mức mục tiêu S |
| **Mức mục tiêu (order-up-to level)** | Mức tồn khả dụng muốn đạt sau khi đặt, ký hiệu S |
| **Kanban** | Hệ thống kéo dùng thẻ hoặc thùng làm tín hiệu bổ sung |
| **Mua/làm theo đơn (MTO)** | Chỉ mua hoặc làm khi có đơn của khách |
| **Làm theo thiết kế (ETO)** | Thiết kế rồi mới làm theo đơn đặc thù |
| **Hàng ký gửi (consignment)** | Hàng nằm tại bạn nhưng chưa thuộc sở hữu của bạn |
| **VMI (vendor-managed inventory)** | Nhà cung cấp tự theo dõi tồn của bạn và bổ sung |
| **Tồn khả dụng (available)** | Tồn kho cộng hàng đang về, trừ hàng đã giữ |
| **Ma trận ABC-XYZ** | Phân loại mã theo giá trị (ABC) và độ biến động (XYZ) |
| **Hệ số biến thiên (CV)** | Độ lệch chuẩn chia cho nhu cầu trung bình |

### So sánh các phương pháp

| Phương pháp | Kích hoạt | Lượng đặt | Hợp với | Rủi ro chính |
|---|---|---|---|---|
| **MRP** | Nhu cầu ròng theo thời gian | Theo cỡ lô | Nhu cầu phụ thuộc, mã giá trị cao | Cần dữ liệu sạch, công rà soát lớn |
| **Điểm đặt hàng lại, min-max** | Tồn khả dụng chạm Min | Đủ để lên Max | Nhu cầu độc lập, đều, giá trị thấp đến trung bình | Đặt sai thời điểm với nhu cầu dồn cục |
| **Rà soát định kỳ** | Đến chu kỳ rà soát | Đủ để lên mức mục tiêu S | Nhiều mã cùng nhà cung cấp, cần gộp PO | Tồn an toàn phải bao phủ cả chu kỳ rà soát |
| **Kanban** | Thùng hoặc thẻ rỗng | Một thùng hoặc bội số | Nhu cầu đều, lặp lại, lead time ngắn | Số thẻ lỗi thời khi nhu cầu đổi |
| **Theo đơn (MTO, ETO)** | Có đơn khách | Đúng số lượng đơn | Hàng đặc chế, giá trị cao, nhu cầu thất thường | Lead time giao dài |
| **Ký gửi, VMI** | Tiêu thụ thực tế | Nhà cung cấp tự bổ sung | Vật tư phổ thông, tiêu thụ đều | Tranh chấp tồn, sở hữu hàng chưa rõ |

## 1. Luồng vận hành

```mermaid
flowchart TB
    START["Một mã hàng"] --> Q1{"Hàng đặc chế theo đơn,<br/>khách chấp nhận chờ?"}
    Q1 -->|Có| MTO["Theo đơn (MTO / ETO)"]
    Q1 -->|Không| Q2{"Giá trị cao,<br/>nhóm A?"}
    Q2 -->|Có| MRP1["MRP, lô theo nhu cầu,<br/>tồn an toàn thấp"]
    Q2 -->|Không| Q3{"Nhu cầu phụ thuộc BOM,<br/>dồn cục theo lệnh SX?"}
    Q3 -->|Có| MRP2["MRP, cỡ lô theo nhóm"]
    Q3 -->|Không| Q4{"Nhu cầu đều, lặp lại,<br/>lead time ngắn?"}
    Q4 -->|Có| KB["Kanban hoặc min-max"]
    Q4 -->|Không| MM["Min-max hoặc<br/>rà soát định kỳ"]
    MTO --> REV["Rà soát phân loại hằng quý"]
    MRP1 --> REV
    MRP2 --> REV
    KB --> REV
    MM --> REV
    REV -.->|nhu cầu và giá trị đổi| START
```

**Đọc sơ đồ:** cây quyết định này chỉ là điểm xuất phát. Cùng một mã có thể chuyển nhóm khi giá trị hoặc độ biến động đổi, nên phải rà phân loại hằng quý.

### Ví dụ có số: từ phân loại đến phương pháp

**Bước 1: phân loại ABC-XYZ.** Sáu mã, tổng giá trị tiêu thụ năm 4.665 triệu đồng. Quy tắc: xếp theo giá trị giảm dần, mã nào **bắt đầu** ở vị trí dưới 80% giá trị tích lũy thì thuộc **A**, từ 80% đến 95% thuộc **B**, phần còn lại thuộc **C**. Nhóm **XYZ** theo hệ số biến thiên CV: X nếu CV không quá 0,5; Y nếu từ trên 0,5 đến 1,0; Z nếu trên 1,0.

| Mã | Giá trị năm (triệu) | Tích lũy | Nhu cầu TB tuần | Độ lệch chuẩn | CV | Nhóm |
|---|---|---|---|---|---|---|
| P1 | 2.400 | 51,4% | 100 | 20 | 0,20 | **AX** |
| P2 | 1.800 | 90,0% | 60 | 75 | 1,25 | **AZ** |
| P3 | 300 | 96,5% | 200 | 80 | 0,40 | **BX** |
| P4 | 120 | 99,0% | 150 | 120 | 0,80 | **CY** |
| P5 | 30 | 99,7% | 500 | 100 | 0,20 | **CX** |
| P6 | 15 | 100% | 20 | 40 | 2,00 | **CZ** |

**Bước 2: đề xuất phương pháp theo nhóm.**

| Nhóm | Đặc điểm | Phương pháp gợi ý | Lý do |
|---|---|---|---|
| **AX** (P1) | Giá trị cao, đều | MRP, lô theo nhu cầu, tồn an toàn thấp | Đáng đầu tư dữ liệu và rà soát; nhu cầu dự đoán được nên tồn an toàn nhỏ |
| **AZ** (P2) | Giá trị cao, thất thường | MRP bám đơn thật hoặc theo đơn | Giữ tồn nhiều là rủi ro lớn về vốn; dự báo kém tin cậy |
| **BX** (P3) | Trung bình, đều | Min-max hoặc MRP cỡ lô theo nhóm | Đều nên min-max đủ dùng, đỡ công rà soát |
| **CY** (P4) | Giá trị thấp, biến động vừa | Min-max hoặc rà soát định kỳ | Tồn an toàn hào phóng hơn, chi phí vốn thấp |
| **CX** (P5) | Giá trị rất thấp, đều | Kanban hoặc min-max, đặt lô lớn | Đặt ít lần, tồn dư không đáng ngại |
| **CZ** (P6) | Giá trị rất thấp, thất thường | Min-max với mức thấp, hoặc mua khi cần, hoặc cân nhắc bỏ khỏi danh mục | Không đáng công lập kế hoạch kỹ |

**Bước 3: min-max cho mã P3.** Lead time 4 tuần, mức phục vụ 95%. Tính Min theo cách ở bài [Thông số kế hoạch](./1000-thong-so-ke-hoach.md), chọn Max = 2.000, đặt theo bội số 50:

```
Tồn an toàn = 1,65 × 80 × √4 = 264
Min (điểm đặt hàng lại) = 200 × 4 + 264 = 1.064
```

Hiện tại tồn kho 300, hàng đang về 140, đã giữ cho đơn 0:

```
Tồn khả dụng = tồn kho + đang về − đã giữ = 300 + 140 − 0 = 440
440 không lớn hơn Min (1.064) → kích hoạt đặt hàng
Lượng đặt  = Max − tồn khả dụng = 2.000 − 440 = 1.560
Làm tròn lên bội số 50 → 1.600
Tồn khả dụng sau khi đặt = 440 + 1.600 = 2.040
```

Lưu ý hai điểm: (1) lượng đặt tính trên **tồn khả dụng 440**, không phải tồn vật lý 300; nếu dùng 300 thì lượng đặt thành 1.700, đặt trùng 140 đang về; (2) làm tròn theo bội số làm tồn sau khi đặt (2.040) vượt Max (2.000) một chút, chấp nhận được nhưng cần biết.

**Bước 4: rà soát định kỳ.** Mã **P4** nhu cầu trung bình 150/tuần, độ lệch chuẩn 120. Rà soát mỗi **2 tuần** (R = 2), lead time **4 tuần** (L = 4), mức phục vụ 95% (Z ≈ 1,65). Tồn an toàn phải bao phủ cả chu kỳ rà soát lẫn lead time:

```
Tồn an toàn = Z × độ lệch chuẩn × √(R + L) = 1,65 × 120 × √6 ≈ 1,65 × 120 × 2,449 ≈ 485
Mức mục tiêu S = nhu cầu TB × (R + L) + tồn an toàn = 150 × 6 + 485 = 1.385
```

Tại kỳ rà soát, tồn khả dụng 600:

```
Lượng đặt = S − tồn khả dụng = 1.385 − 600 = 785
```

Điểm khác với min-max: **luôn đặt** tại mỗi kỳ rà soát (nếu S lớn hơn tồn khả dụng), không chờ chạm ngưỡng. Đổi lại cần tồn an toàn lớn hơn vì phải chịu biến động trong cả thời gian chờ đến kỳ rà soát kế tiếp.

**Bước 5: số thẻ kanban.** Mã **P5** nhu cầu khoảng 500 cái mỗi tuần, tức khoảng **70 cái mỗi ngày**. Thời gian bổ sung (từ thùng rỗng đến thùng đầy về) **3 ngày**, hệ số an toàn 20%, mỗi thùng chứa **25 cái**:

```
Số thẻ = nhu cầu ngày × thời gian bổ sung × (1 + hệ số an toàn) / sức chứa thùng
       = 70 × 3 × 1,2 / 25 = 252 / 25 = 10,08 → làm tròn lên 11 thẻ
```

11 thẻ nghĩa là có 11 thùng lưu thông (275 cái), đủ bao phủ nhu cầu trong thời gian bổ sung cộng 20% dự phòng. Nếu nhu cầu tăng lên 100 cái mỗi ngày mà vẫn giữ 11 thẻ, hệ thống sẽ hụt (cần 100 × 3 × 1,2 / 25 = 14,4, tức 15 thẻ); số thẻ phải tính lại mỗi khi nhu cầu hoặc lead time đổi đáng kể.

## 2. Ai làm gì ở module nào

| Bước | Hoạch định | Kinh doanh | Kho | Kỹ thuật / Sản xuất | Thu mua | Kế toán |
|---|---|---|---|---|---|---|
| Phân loại ABC-XYZ, đề xuất phương pháp | ✅ | Góp ý nhu cầu | — | — | — | Cung cấp giá trị tiêu thụ |
| Duyệt đổi phương pháp của mã | ✅ người duyệt khác người đề xuất | — | — | — | — | Đọc |
| Khai Min, Max, chu kỳ rà soát | ✅ | — | — | — | Xác nhận lead time, MOQ | — |
| Tính số thẻ kanban, quản lý thẻ | Đề xuất | — | ✅ vận hành thùng | ✅ vị trí sử dụng | — | — |
| Đặt hàng khi chạm Min hoặc kỳ rà soát | Đề xuất | — | — | — | ✅ phát hành PO | — |
| Quản lý hàng ký gửi, VMI | Đọc | — | ✅ đếm, đối chiếu | — | ✅ hợp đồng | ✅ ghi nhận khi tiêu thụ |
| Làm theo đơn: báo lead time và giá cho khách | ✅ lead time tích lũy | ✅ cam kết giao | — | ✅ khả năng làm | ✅ nguồn mua | — |
| Rà soát phân loại hằng quý | ✅ | Đọc | Đọc | Đọc | Đọc | Đọc |

**Ranh giới cốt lõi:** người **đề xuất đổi phương pháp** không tự duyệt; người **lập kế hoạch** không phát hành PO cho mã min-max (đã giao cho Thu mua). Với hàng ký gửi, **Kho và Kế toán** phải đối chiếu số tiêu thụ với nhà cung cấp trước khi thanh toán. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 3. Hạch toán

Bản thân việc chọn phương pháp **không tạo bút toán**. Khác biệt hạch toán nằm ở hàng ký gửi và ở khối lượng giao dịch.

| Sự kiện | Có bút toán? |
|---|---|
| Đổi phương pháp kế hoạch, khai Min, Max, số thẻ | Không |
| Đặt hàng khi chạm Min, PO theo kỳ rà soát | Không (cam kết mua, chưa ghi sổ) |
| Nhận hàng mua thường | **Có**, ghi tồn kho theo [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md) |
| Hàng ký gửi tại kho bạn, nhà cung cấp còn sở hữu | **Thường không ghi tồn kho kế toán** cho tới khi bạn tiêu thụ |
| Tiêu thụ hàng ký gửi | **Có**, ghi nhận hàng tồn hoặc chi phí và nghĩa vụ phải trả tại thời điểm dùng |
| Kanban: nhiều lần nhận hàng nhỏ | Có từng lần nhận, hoặc gộp theo kỳ nếu chính sách cho phép đối chiếu cuối kỳ |

Điểm cần cân nhắc là **chính sách ghi nhận hàng ký gửi** (theo thỏa thuận với nhà cung cấp và chuẩn mực kế toán áp dụng); hãy thống nhất với Kế toán trước khi triển khai, vì nó ảnh hưởng số liệu tồn kho và công nợ. Hậu quả tài chính của việc chọn sai phương pháp rất thật: MRP cho mã vặt tốn công mà không thêm giá trị; min-max cho mã nhu cầu dồn cục gây thiếu hàng và phí giao gấp; theo đơn mà hứa giao ngắn hơn lead time tích lũy gây phạt trễ.

## 4. Điểm chạm & rủi ro

- **Thông số Min, Max, tồn an toàn, cỡ lô**: [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- **Nhu cầu độc lập, dự báo cho mã min-max**: [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- **Mã min-max là mã con của mã chạy MRP**: [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- **Đề xuất đặt hàng theo Min, theo kỳ**: [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)
- **Tồn khả dụng, hàng đã giữ**: [Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)
- **PO, hợp đồng ký gửi, VMI**: [Tổng quan Mua hàng](../3-mua-hang/0000-tong-quan-p2p.md), [Đơn mua hàng](../3-mua-hang/2000-don-mua-hang.md)
- **Cam kết giao theo lead time tích lũy**: [Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)
- **Làm theo đơn, kanban trong xưởng**: [Tổng quan Sản xuất](../4-san-xuat/0000-tong-quan-san-xuat.md)

**Rủi ro chính:**

- **Chọn phương pháp theo thói quen**: mọi mã đều MRP, hoặc mọi mã đều min-max.
- **Min-max cho nhu cầu dồn cục**: điểm đặt hàng lại kích hoạt sai thời điểm.
- **Kích hoạt theo tồn vật lý**: bỏ qua hàng đang về, đặt trùng.
- **Số thẻ kanban lỗi thời**: nhu cầu đổi mà số thẻ giữ nguyên.
- **Hứa giao theo đơn ngắn hơn lead time tích lũy**: trễ hàng loạt.
- **Min-max đặt Max quá cao**: chôn vốn, tồn dư.
- **Ký gửi không đối chiếu**: tranh chấp số lượng và công nợ.
- **Đổi phương pháp mà không dọn đề xuất mở**: đề xuất MRP cũ vẫn tồn tại song song min-max.
- **Mã "không kế hoạch" bị quên**: không ai bổ sung, thiếu hàng bất ngờ.

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ

| Khái niệm | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| Chọn phương pháp kế hoạch | `MRP_PLANNING_CODE` (MRP, Min-Max, Not planned)* | Cờ dùng cho MRP và Min/Max trên Part Plant* | `MARC-DISMM`: PD (MRP), VB (điểm đặt hàng lại thủ công), VM (tự động), VV (theo dự báo), ND (không kế hoạch)* | Reordering Rule hoặc route* |
| Min-max | Min-Max Planning: `MIN_MINMAX_QUANTITY`, `MAX_MINMAX_QUANTITY`* | Minimum Qty, Max Qty trên Part Plant* | `MARC-MINBE` (điểm đặt hàng lại), `MARC-EISBE`* | `stock.warehouse.orderpoint`: `product_min_qty`, `product_max_qty`* |
| Rà soát định kỳ | Min-Max theo lịch chạy; kiểm chứng* | Chạy MRP theo chu kỳ cho nhóm mã*; kiểm chứng* | Procedure lot size theo chu kỳ (`MARC-DISLS`: W, M)*; planning calendar* | Chu kỳ chạy scheduler (Run Scheduler)* |
| Kanban | Oracle Kanban: `MTL_KANBAN_CARDS`, `MTL_KANBAN_PULL_SEQUENCES`* | Kanban (module Lean)*; kiểm chứng* | Kanban: control cycle, thẻ (`PKHD`)* | Chưa có kanban kéo chuẩn; chỉ có kanban view giao diện, không phải kéo vật tư* |
| Theo đơn (MTO) | Make-to-order, Assemble-to-order, pegging* | Sales Order Job / make-direct* | Planning strategy 20 (MTO), 25 (biến thể), `MARC-STRGP`* | Route Make To Order* |
| Ký gửi, VMI | Supplier Consigned Inventory, VMI* | Consignment (nếu bật)*; kiểm chứng* | Consignment: loại mua sắm đặc biệt K, info record `EINE`*; VMI* | Owner của quant (hàng ký gửi)*; kiểm chứng* |
| Ma trận ABC | ABC Compile (phân loại ABC)* | ABC Code trên Part* | ABC indicator `MARC-MAABC`*; phân tích ABC (MC40)* | Phân loại ABC cần tùy biến hoặc báo cáo ngoài* |

**Lưu ý Odoo:** kanban trong Odoo là kiểu giao diện hiển thị, không phải hệ thống kéo vật tư bằng thẻ theo triết lý Lean. Quy tắc Min/Max chạy qua scheduler, phù hợp phần lớn doanh nghiệp vừa; nhưng không có phân loại XYZ hay rà soát định kỳ đầy đủ nên cần báo cáo bổ sung.

### B. Hệ thống tự xây: thiết kế tối thiểu

Dùng lại cột `Plan_Method`, `Reorder_Point`, `Max_Qty` đã thêm vào `MRP_Item_Plan` ở bài [Thông số kế hoạch](./1000-thong-so-ke-hoach.md), và thêm các bảng sau:

```sql
ALTER TABLE MRP_Item_Plan ADD
    Review_Period_Days INT NULL,                 -- chu kỳ rà soát (nếu dùng rà soát định kỳ)
    Order_Up_To_Level  DECIMAL(18,4) NULL;       -- mức mục tiêu S

CREATE TABLE MRP_Item_Class (
    Item_ID          VARCHAR(50) NOT NULL,
    Site_ID          VARCHAR(20) NOT NULL,
    Annual_Value     DECIMAL(18,2) NOT NULL,
    Abc_Class        CHAR(1) NOT NULL,
    Xyz_Class        CHAR(1) NOT NULL,
    CV               DECIMAL(9,4) NOT NULL,
    Suggested_Method VARCHAR(10) NOT NULL,       -- MRP | MINMAX | MTO | KANBAN
    Override_Reason  VARCHAR(200) NULL,          -- lý do nếu phương pháp thực tế khác gợi ý
    Computed_At      DATETIME2 NOT NULL,
    PRIMARY KEY (Item_ID, Site_ID)
);

CREATE TABLE MRP_Kanban (
    Kanban_ID       BIGINT IDENTITY PRIMARY KEY,
    Item_ID         VARCHAR(50) NOT NULL,
    Site_ID         VARCHAR(20) NOT NULL,
    Location        VARCHAR(30) NOT NULL,        -- vị trí sử dụng
    Container_Qty   DECIMAL(18,4) NOT NULL,      -- sức chứa mỗi thùng
    Card_Count      INT NOT NULL,
    Avg_Daily_Demand DECIMAL(18,4) NOT NULL,
    Replenish_Days  DECIMAL(9,2) NOT NULL,       -- thời gian bổ sung
    Safety_Factor   DECIMAL(5,2) NOT NULL DEFAULT 0.20,
    Is_Active       BIT NOT NULL DEFAULT 1
);

CREATE VIEW V_Item_Available AS
SELECT Item_ID, Site_ID,
       Qty_OnHand + Qty_OnOrder - Qty_Reserved AS Available_Qty
FROM Inv_Position;                               -- giả định có bảng tồn tổng hợp Inv_Position
```

Năm ràng buộc bắt buộc:

1. **Mỗi mã đúng một `Plan_Method`**; đổi phương pháp ghi vào `MRP_Param_Audit` và phải có người duyệt khác người đề xuất.
2. **Mã `MINMAX` bắt buộc có Min, Max với Max không nhỏ hơn Min; kích hoạt đặt hàng tính trên `V_Item_Available` (đã gồm hàng đang về), không tính trên tồn vật lý.**
3. **Mã `MTO` không giữ `Safety_Stock` và không có điểm đặt hàng lại**; đề xuất của mã `MTO` phải gắn với một đơn (pegging).
4. **Số thẻ kanban kiểm tra lại khi `Avg_Daily_Demand` hoặc `Replenish_Days` đổi quá 20%.**
5. **Khi đổi phương pháp, đề xuất mở của phương pháp cũ phải được hủy hoặc chuyển đổi trước khi phương pháp mới có hiệu lực.**

### C. Truy vấn kiểm soát

**Mã chạy phương pháp khác với gợi ý của ma trận mà không có lý do:**

```sql
SELECT c.Item_ID, c.Site_ID, c.Abc_Class, c.Xyz_Class, c.Suggested_Method,
       p.Plan_Method AS Phuong_Phap_Hien_Tai
FROM MRP_Item_Class c
JOIN MRP_Item_Plan p ON p.Item_ID = c.Item_ID AND p.Site_ID = c.Site_ID
WHERE p.Plan_Method <> c.Suggested_Method
  AND c.Override_Reason IS NULL
ORDER BY c.Annual_Value DESC;
```

**Mã min-max đã chạm Min mà chưa có PO hoặc đề xuất (trễ đặt hàng lại):**

```sql
SELECT p.Item_ID, p.Site_ID, p.Reorder_Point, a.Available_Qty
FROM MRP_Item_Plan p
JOIN V_Item_Available a ON a.Item_ID = p.Item_ID AND a.Site_ID = p.Site_ID
WHERE p.Plan_Method = 'MINMAX'
  AND a.Available_Qty <= p.Reorder_Point
  AND NOT EXISTS (
      SELECT 1 FROM MRP_Planned_Order o
      WHERE o.Item_ID = p.Item_ID AND o.Site_ID = p.Site_ID
        AND o.Status IN ('PLANNED', 'FIRM'));
```

**Mã min-max có tồn khả dụng vượt Max (đặt dư hoặc Max quá thấp so với bội số):**

```sql
SELECT p.Item_ID, p.Site_ID, p.Max_Qty, a.Available_Qty,
       a.Available_Qty - p.Max_Qty AS Vuot_Max
FROM MRP_Item_Plan p
JOIN V_Item_Available a ON a.Item_ID = p.Item_ID AND a.Site_ID = p.Site_ID
WHERE p.Plan_Method = 'MINMAX'
  AND a.Available_Qty > p.Max_Qty * 1.1
ORDER BY Vuot_Max DESC;
```

**Mã theo đơn (MTO) vẫn còn tồn mà không có đơn mở nào cần dùng:**

```sql
SELECT p.Item_ID, p.Site_ID, i.Qty_OnHand
FROM MRP_Item_Plan p
JOIN Inv_Position i ON i.Item_ID = p.Item_ID AND i.Site_ID = p.Site_ID
WHERE p.Plan_Method = 'MTO'
  AND i.Qty_OnHand > 0
  AND NOT EXISTS (
      SELECT 1 FROM MRP_Demand d
      WHERE d.Item_ID = p.Item_ID AND d.Site_ID = p.Site_ID
        AND d.Demand_Type = 'S' AND d.Status = 'OPEN');
```

**Thẻ kanban không còn đủ bao phủ nhu cầu hiện tại:**

```sql
SELECT k.Item_ID, k.Location, k.Card_Count,
       CEILING(k.Avg_Daily_Demand * k.Replenish_Days * (1 + k.Safety_Factor)
               / k.Container_Qty) AS So_The_Can
FROM MRP_Kanban k
WHERE k.Is_Active = 1
  AND k.Card_Count < CEILING(k.Avg_Daily_Demand * k.Replenish_Days * (1 + k.Safety_Factor)
                             / k.Container_Qty);
```

## 6. Bẫy thực chiến & Checklist

| # | Bẫy | Triệu chứng | Cách phòng tránh |
|---|---|---|---|
| 1 | Mọi mã đều MRP | Người lập kế hoạch ngập đề xuất của mã vặt | Phân loại ABC-XYZ; chuyển mã C đều sang min-max hoặc kanban |
| 2 | Mọi mã đều min-max | Cụm lắp giá trị cao thiếu hàng, vì nhu cầu dồn cục | Giữ MRP cho mã A và mã phụ thuộc dồn cục |
| 3 | Kích hoạt theo tồn vật lý | Đặt trùng khi PO trước chưa về | Dùng tồn khả dụng gồm hàng đang về, trừ hàng đã giữ |
| 4 | Max quá cao | Vốn bị chôn, tồn quá hạn | Max theo mức phục vụ và chi phí giữ; rà theo ABC |
| 5 | Số thẻ kanban lỗi thời | Hụt hàng sau khi nhu cầu tăng | Kiểm tra lại số thẻ khi nhu cầu hoặc lead time đổi trên 20% |
| 6 | Hứa giao theo đơn ngắn hơn lead time tích lũy | Trễ hàng loạt, bị phạt hợp đồng | Báo Kinh doanh lead time tích lũy của từng mã theo đơn |
| 7 | Rà soát định kỳ mà tồn an toàn chỉ tính theo lead time | Hụt hàng giữa hai kỳ rà soát | Tồn an toàn tính trên R cộng L |
| 8 | Ký gửi không đối chiếu | Tranh chấp công nợ, số liệu tồn lệch | Đối chiếu tiêu thụ với nhà cung cấp hằng kỳ trước thanh toán |
| 9 | Đổi phương pháp không dọn đề xuất cũ | Đề xuất MRP và min-max cùng tồn tại cho một mã | Hủy hoặc chuyển đổi đề xuất mở trước khi đổi |
| 10 | Mã "không kế hoạch" bị bỏ rơi | Không ai bổ sung, thiếu hàng bất ngờ | Truy vấn rà mã không phương pháp; có người chịu trách nhiệm |

**Checklist trước go-live:**

- [ ] Đã phân loại ABC-XYZ cho toàn bộ mã tham gia kế hoạch và lưu ngày tính.
- [ ] Mỗi mã có đúng một phương pháp; phương pháp khác gợi ý của ma trận đều có lý do.
- [ ] Mã giá trị cao và mã nhu cầu phụ thuộc dồn cục chạy MRP, không chạy min-max.
- [ ] Mã min-max có Min, Max, bội số, và kích hoạt trên tồn khả dụng gồm hàng đang về.
- [ ] Mã rà soát định kỳ có chu kỳ R, mức mục tiêu S, tồn an toàn tính trên R cộng L.
- [ ] Mã kanban có số thẻ tính theo công thức, có người chịu trách nhiệm thùng và thẻ.
- [ ] Mã theo đơn có lead time tích lũy báo cho Kinh doanh, và đề xuất gắn với đơn (pegging).
- [ ] Hàng ký gửi, VMI có hợp đồng, quy trình đối chiếu và chính sách ghi nhận đã thống nhất với Kế toán.
- [ ] Đã chạy các truy vấn kiểm soát ở mục 5C và xử lý hết kết quả.
- [ ] Có quy trình đổi phương pháp: duyệt, dọn đề xuất mở, ghi lịch sử.
- [ ] Có lịch rà soát phân loại và số thẻ hằng quý.

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)
- [Mua hàng: Đơn mua hàng](../3-mua-hang/2000-don-mua-hang.md)
- [Kho: Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>