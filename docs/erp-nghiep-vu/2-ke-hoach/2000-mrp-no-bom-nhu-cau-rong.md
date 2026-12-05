---
id: mrp-no-bom-nhu-cau-rong
title: "MRP: nổ BOM & nhu cầu ròng"
slug: /erp-nghiep-vu/ke-hoach/mrp-no-bom-nhu-cau-rong
sidebar_position: 2000
description: "Cách MRP biến nhu cầu thành đề xuất: công thức nhu cầu ròng, bảng kế hoạch theo thời gian, nổ BOM nhiều tầng, cỡ lô, lùi ngày theo lead time, hai chế độ chạy và các truy vấn kiểm soát dữ liệu đầu vào."
date: 2026-12-05
last_update:
  date: 2026-12-05
tags: [erp, ke-hoach, mrp, bom, nhu-cau-rong]
---

# MRP: nổ BOM & nhu cầu ròng

MRP là bước biến **nhu cầu** thành **đề xuất hành động**. Mọi câu hỏi kiểu *"sao hệ thống lại đề nghị mua 90 cái này, và sao phải đặt ngay tuần này?"* đều có câu trả lời ở đây. MRP chỉ làm đúng bốn việc cho từng mã hàng, theo từng mốc thời gian: tính nhu cầu ròng, làm tròn theo cỡ lô, lùi ngày theo lead time, nổ xuống tầng dưới. Nó không thông minh hơn dữ liệu đưa vào: dữ liệu sai thì MRP tính sai một cách rất chính xác, và hệ thống không báo lỗi.

Bài này mô tả thuật toán và cách đọc kết quả. Cách khai báo thông số nằm ở [Thông số kế hoạch](./1000-thong-so-ke-hoach.md); cách xử lý đề xuất sau khi MRP chạy nằm ở [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md).

## Nguyên lý (áp dụng mọi ERP)

1. **MRP không làm thay đổi tồn kho và không tạo bút toán.** Nó chỉ sinh đề xuất. Chỉ khi đề xuất được chuyển thành PO hoặc lệnh sản xuất thật thì mới có tác động tới kho và kế toán.
2. **Có hai loại nhu cầu.** Nhu cầu độc lập (đơn bán, dự báo, hàng mẫu) do con người nhập vào. Nhu cầu phụ thuộc (nguyên vật liệu, bán thành phẩm) do MRP tự tính bằng cách nổ BOM từ mã cha. Vì vậy sai BOM là sai toàn bộ tầng dưới.
3. **Nhu cầu ròng là phần thiếu thật sự.** Công thức tại mỗi mốc thời gian: `Nhu cầu ròng = Nhu cầu gộp − Tồn dự kiến − Hàng đang về + Tồn an toàn`. Lớn hơn 0 thì có đề xuất; nhỏ hơn hoặc bằng 0 thì không làm gì.
4. **Tồn dự kiến không phải toàn bộ tồn vật lý.** Phần đang bị giữ cho đơn khác, hoặc nằm ở kho không tham gia kế hoạch, bị loại ra. Hàng đang về gồm PO mở chưa nhận và lệnh sản xuất đang chạy chưa hoàn thành.
5. **Cỡ lô làm tròn nhu cầu ròng thành lượng đặt, và luôn làm tròn lên.** Lô theo nhu cầu, lô cố định, MOQ/bội số, theo chu kỳ. Cỡ lô lớn làm tồn dự kiến cao hơn cần thiết và chôn vốn.
6. **Lead time lùi ngày, và ngày phát hành của mã cha là ngày cần hàng của mã con.** `Ngày phát hành = Ngày cần hàng − Lead time`. Đây là cách các tầng BOM nối với nhau về thời gian, và là lý do lead time các tầng cộng dồn thành lead time tích lũy.
7. **MRP tính từ tầng trên xuống tầng dưới, theo mã tầng thấp nhất.** Một mã xuất hiện ở nhiều tầng trong nhiều sản phẩm chỉ được tính sau khi mọi nhu cầu từ trên đã dồn xuống. Sửa BOM xong mà không tính lại mã tầng thấp nhất thì thứ tự tính sai.
8. **MRP là cơ chế chuẩn, không phải cơ chế duy nhất.** Điểm đặt hàng lại, min-max, mua/làm theo đơn vẫn hợp lệ và thường chạy song song trong cùng một doanh nghiệp. Xem [Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md).

### Thuật ngữ cần nắm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **Nhu cầu gộp (gross requirement)** | Tổng nhu cầu của mã tại một mốc, chưa trừ gì |
| **Hàng đang về (scheduled receipt)** | Nguồn cung đã cam kết: PO mở, lệnh sản xuất đang chạy |
| **Tồn dự kiến (projected on hand)** | Tồn sau mỗi mốc nếu mọi thứ diễn ra như kế hoạch |
| **Đề xuất nhận (planned receipt)** | Lượng MRP muốn hàng về, vào ngày cần |
| **Đề xuất phát hành (planned order release)** | Ngày phải phát hành PO / lệnh SX, bằng ngày nhận lùi theo lead time |
| **Mã tầng thấp nhất (low-level code)** | Tầng sâu nhất mà mã xuất hiện trong mọi BOM |
| **Vùng đóng băng (time fence)** | Khoảng gần mà MRP không tự thêm, bớt, dời đề xuất |
| **Đề xuất chốt (firm planned order)** | Đề xuất người dùng khóa; lần chạy sau không xóa hay đổi |

### Cỡ lô

| Quy tắc | Cách làm | Hợp với |
|---|---|---|
| **Lô theo nhu cầu (lot-for-lot)** | Đặt đúng bằng nhu cầu ròng | Hàng giá trị cao, nhu cầu thất thường |
| **Lô cố định** | Đặt theo bội số của một lượng cố định | Hàng đóng theo thùng/pallet, máy chạy theo mẻ |
| **MOQ / bội số** | Không đặt dưới MOQ, làm tròn lên theo bội số | Hàng mua có MOQ của nhà cung cấp |
| **Theo chu kỳ** | Gộp nhu cầu nhiều tuần thành một lần đặt | Hàng rẻ, muốn giảm số lần đặt |

## 1. Luồng vận hành

```mermaid
flowchart TB
    START["Bắt đầu một lần chạy MRP"] --> LLC["Sắp mã hàng theo mã tầng thấp nhất<br/>(tầng 0 → tầng sâu nhất)"]
    LLC --> ITEM["Với mỗi mã, theo từng mốc thời gian"]
    ITEM --> G["1. Tổng hợp nhu cầu gộp<br/>độc lập + phụ thuộc từ mã cha"]
    G --> N["2. Trừ tồn dự kiến, trừ hàng đang về<br/>cộng tồn an toàn"]
    N --> Q{"Nhu cầu ròng > 0 ?"}
    Q -->|Không| NEXT["Sang mã / mốc tiếp"]
    Q -->|Có| L["3. Làm tròn theo cỡ lô<br/>= đề xuất nhận"]
    L --> LT["4. Lùi ngày theo lead time<br/>= đề xuất phát hành"]
    LT --> EXP["5. Nổ BOM: đề xuất phát hành<br/>thành nhu cầu gộp của mã con"]
    EXP --> NEXT
    NEXT --> DONE["Kết thúc: danh sách đề xuất<br/>+ thông điệp ngoại lệ"]
```

**Đọc sơ đồ:** điểm quan trọng nhất là bước 5. Đề xuất phát hành của mã cha trở thành nhu cầu gộp của mã con, nên một nhu cầu ở cuối kế hoạch có thể buộc mã con phải đặt ngay tuần này.

### Ví dụ có số: từ bảng kế hoạch đến nổ BOM

**Dữ liệu.** Thành phẩm **A** là hàng tự làm. Cấu trúc BOM:

```
A (tự làm, lead time 1 tuần, lô cố định 40, tồn an toàn 10, tồn đầu 35)
├── 2 × B   (mua, lead time 2 tuần, lô theo nhu cầu, tồn 50, PO mở về tuần 3: 20)
└── 1 × C   (tự làm, lead time 1 tuần, lô theo nhu cầu, tồn 10)
        └── 3 × D   (mua, lead time 2 tuần, lô theo nhu cầu, tồn 0)
```

**Bước 1: bảng kế hoạch của A** (đơn vị: cái; W1 là tuần hiện tại).

| | W1 | W2 | W3 | W4 | W5 |
|---|---|---|---|---|---|
| Nhu cầu gộp | 20 | 15 | 30 | 0 | 25 |
| Hàng đang về (lệnh SX đang chạy) | | 40 | | | |
| Tồn dự kiến cuối mốc | 15 | 40 | 10 | 10 | **25** |
| Nhu cầu ròng | | | | | **25** |
| Đề xuất nhận | | | | | **40** |
| Đề xuất phát hành | | | | **40** | |

**Cách đọc.** Tồn đầu 35, trừ 20 còn 15 (không thấp hơn tồn an toàn 10). W2 nhận thêm 40 rồi trừ 15 còn 40. W3 trừ 30 còn đúng 10, chạm tồn an toàn nhưng chưa vi phạm. W5 cần 25 mà chỉ còn 10, và 10 đó là tồn an toàn không được đụng:

```
Nhu cầu ròng W5 = 25 − 10 − 0 + 10 = 25
```

Lô cố định 40 nên đề xuất nhận **40** ở W5 (làm tròn lên, dư 15). Lead time 1 tuần nên **phát hành lệnh SX ở W4**.

**Bước 2: nổ xuống tầng dưới.** Đề xuất phát hành của A (40 cái, W4) thành nhu cầu gộp của B và C:

| Mã | Nhu cầu gộp | Tính toán | Nhu cầu ròng | Phát hành |
|---|---|---|---|---|
| **B** (mua) | W4: 2 × 40 = **80** | Tồn 50 + PO về 20 = 70, thiếu 10 | **10** | PO đề xuất **W2** (lead time 2 tuần) |
| **C** (làm) | W4: 1 × 40 = **40** | Tồn 10, thiếu 30 | **30** | Lệnh SX đề xuất **W3** (lead time 1 tuần) |

**Bước 3: nổ tiếp xuống tầng 2.** Đề xuất phát hành của C (30 cái, W3) thành nhu cầu của D:

| Mã | Nhu cầu gộp | Tính toán | Nhu cầu ròng | Phát hành |
|---|---|---|---|---|
| **D** (mua) | W3: 3 × 30 = **90** | Tồn 0, không có hàng đang về | **90** | PO đề xuất **W1** (lead time 2 tuần) |

**Kết quả của một nhu cầu ở W5:**

| Đề xuất | Mã | Số lượng | Phát hành tuần |
|---|---|---|---|
| PO | D | 90 | W1 (**ngay tuần này**) |
| PO | B | 10 | W2 |
| Lệnh SX | C | 30 | W3 |
| Lệnh SX | A | 40 | W4 |

Điều thường làm người dùng bất ngờ: **một nhu cầu ở W5 đòi đặt D ngay W1**, vì lead time cộng dồn của nhánh A → C → D là 1 + 1 + 2 = 4 tuần. Nếu ngày phát hành tính ra rơi vào quá khứ, MRP phát thông điệp ngoại lệ (đề xuất trễ). Người lập kế hoạch phải quyết: đàm phán rút ngắn lead time, đổi nhà cung cấp, hay lùi cam kết giao hàng.

### Hai chế độ chạy

| Chế độ | Ý nghĩa | Khi nào dùng |
|---|---|---|
| **Tính lại toàn bộ (regenerative)** | Xóa các đề xuất chưa chốt, tính lại từ đầu cho mọi mã | Định kỳ (cuối tuần), sau khi sửa BOM hoặc thông số hàng loạt |
| **Tính theo thay đổi (net change)** | Chỉ tính lại mã có thay đổi (SO mới, PO nhận, tồn đổi) kể từ lần chạy trước | Hằng ngày, nhanh hơn nhiều |

Net change nhanh nhưng tích lũy sai lệch nếu dữ liệu nền bị sửa mà hệ thống không đánh dấu thay đổi, nên vẫn cần chạy tính lại toàn bộ định kỳ.

## 2. Ai làm gì ở module nào

| Bước | Hoạch định | Kinh doanh | Kho | Kỹ thuật / Sản xuất | Thu mua | Kế toán |
|---|---|---|---|---|---|---|
| Nhập SO, cập nhật dự báo | Đọc | ✅ | — | — | — | — |
| Duy trì BOM, routing | — | — | — | ✅ | — | — |
| Duy trì thông số (lead time, cỡ lô, tồn an toàn) | ✅ đề xuất | — | — | Xác nhận lead time SX | Xác nhận lead time mua | — |
| Giữ tồn kho khớp thực tế | Đọc | — | ✅ | — | — | — |
| Chốt dữ liệu và chạy MRP | ✅ | — | — | — | — | — |
| Rà soát đề xuất theo ngoại lệ | ✅ | — | — | — | — | — |
| Chuyển đề xuất mua thành PO | — | — | — | — | ✅ | — |
| Chuyển đề xuất làm thành lệnh SX | Trình | — | — | ✅ phát hành | — | — |
| Đóng PO / lệnh SX đã xong | — | — | ✅ xác nhận nhận đủ | ✅ | ✅ | — |

**Ranh giới cốt lõi:** người **chạy MRP** không duyệt PO; người **sửa thông số kế hoạch** không tự phát hành PO sinh ra từ chính thông số đó. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 3. Hạch toán

MRP **không tạo bút toán**. Đề xuất nhận, đề xuất phát hành, PO đề xuất, lệnh SX đề xuất đều chỉ là dữ liệu kế hoạch.

| Sự kiện | Có bút toán? |
|---|---|
| MRP chạy, sinh đề xuất | Không |
| Chốt đề xuất mua thành PO | Không (PO là cam kết, chưa phải nghĩa vụ ghi sổ) |
| Chốt đề xuất làm thành lệnh SX | Không, cho tới khi cấp liệu |
| Nhận hàng, cấp liệu, hoàn thành lệnh | **Có**, thuộc khối Kho, Mua hàng, Sản xuất |

Dù không có bút toán, hậu quả tài chính của MRP rất thật. Đề xuất dư (cỡ lô lớn, tồn an toàn cao, BOM thừa hệ số) tạo hàng tồn và chôn vốn lưu động. Đề xuất thiếu hoặc trễ (lead time sai, tồn ảo) gây dừng chuyền, mất đơn, phí giao gấp. Bút toán thật nằm ở [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md).

## 4. Điểm chạm & rủi ro

- **Tồn hiện có và hàng đang giữ**: [Giữ hàng, phân bổ & ATP](../1-kho/2010-giu-hang-phan-bo-va-atp.md)
- **Nhu cầu độc lập (SO, dự báo)**: [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md), [Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)
- **Lead time, cỡ lô, tồn an toàn**: [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- **Đề xuất chuyển thành PO**: [Tổng quan Mua hàng](../3-mua-hang/0000-tong-quan-p2p.md), [Đơn mua hàng](../3-mua-hang/2000-don-mua-hang.md)
- **BOM, routing, đề xuất chuyển thành lệnh SX**: [Tổng quan Sản xuất](../4-san-xuat/0000-tong-quan-san-xuat.md)
- **Quy đổi UOM**: [Nguyên lý quy đổi UOM](../0-nen-tang/3020-nguyen-ly-quy-doi-uom.md)

**Rủi ro chính:**

- **Tồn kho ảo**: sổ có, thực tế không, nên MRP không đề xuất mua và dẫn tới thiếu hàng.
- **BOM sai**: hệ số, mã thay thế hoặc ngày hiệu lực sai làm nhu cầu vật tư sai ở mọi tầng dưới.
- **Lead time khai sai hoặc không tính cộng dồn**: đề xuất luôn trễ, cam kết giao hàng không thực hiện được.
- **PO / lệnh SX đã xong mà chưa đóng**: MRP tưởng còn hàng đang về, bỏ sót nhu cầu mới.
- **UOM quy đổi sai**: mua gấp 10 lần hoặc chỉ bằng một phần mười nhu cầu.
- **Net change chạy mãi**: sai lệch tích lũy, đề xuất ngày càng lệch thực tế.

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ

| Khái niệm | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| Chạy MRP | Oracle MRP / ASCP: chạy Plan* | MRP Process* | MD01 / MD01N* | Run Scheduler (Replenishment)* |
| Xem nhu cầu / cung cấp theo mã | Planner Workbench* | Time Phased Inventory Requirements* | MD04 (Stock/Requirements List)* | Báo cáo Forecasted trên sản phẩm* |
| Đề xuất (planned order) | `MRP_RECOMMENDATIONS`* | Suggestions (Job / Purchase)* | `PLAF` (Planned Order)* | Đề xuất MO / RFQ từ scheduler* |
| Kết quả tính theo mã | `MRP_GROSS_REQUIREMENTS`, `MRP_SCHEDULE_DATES`* | `PartDtl`* | `MDKP` / `MDTB`* | Không lưu bảng riêng* |
| Thông số kế hoạch của mã | `MRP_SYSTEM_ITEMS`* | `PartPlant`* | `MARC` (view MRP)* | `stock.warehouse.orderpoint`, trường trên `product.product`* |
| Cỡ lô, MOQ | Fixed Lot Multiplier, Minimum Order Quantity* | Min / Multiple / Max Order Qty* | Lot-sizing procedure, rounding value* | MOQ / bội số trên Reordering Rule hoặc Vendor Pricelist* |
| Chốt đề xuất, vùng đóng băng | Firm Planned Order, Time Fence* | Firm trong Suggestions* | Firming indicator, planning time fence* | MO nháp, xác nhận thủ công* |
| Đề xuất mua chuyển thành | Requisition* | Purchase Suggestion → PO* | `EBAN` (Purchase Requisition)* | RFQ / `purchase.order`* |

**Lưu ý Odoo:** Replenishment và MPS ở mức cơ bản; mức độ time-phased và mã tầng thấp nhất không đầy đủ như SAP hoặc Oracle ASCP. Với bài toán nổ nhiều tầng quy tắc phức tạp, hãy kiểm chứng trên bản Odoo đang dùng.

### B. Hệ thống tự xây: thiết kế tối thiểu

```sql
CREATE TABLE MRP_Item_Plan (
    Item_ID         VARCHAR(50) NOT NULL,
    Site_ID         VARCHAR(20) NOT NULL,
    Make_Or_Buy     CHAR(1) NOT NULL,            -- M = tự làm, B = mua
    Lead_Time_Days  INT NOT NULL,
    Lot_Rule        VARCHAR(10) NOT NULL,        -- LFL | FIXED | MOQ | PERIOD
    Lot_Size        DECIMAL(18,4) NULL,
    Min_Order_Qty   DECIMAL(18,4) NULL,
    Safety_Stock    DECIMAL(18,4) NOT NULL DEFAULT 0,
    Low_Level_Code  INT NOT NULL,                -- tầng sâu nhất trong mọi BOM
    PRIMARY KEY (Item_ID, Site_ID)
);

CREATE TABLE MRP_Run (
    Run_ID      BIGINT IDENTITY PRIMARY KEY,
    Run_Mode    VARCHAR(12) NOT NULL,            -- REGEN | NETCHANGE
    Started_At  DATETIME2 NOT NULL,
    Finished_At DATETIME2 NULL,
    Horizon_End DATE NOT NULL,
    Run_By      VARCHAR(50) NOT NULL
);

CREATE TABLE MRP_Planned_Order (
    Planned_ID     BIGINT IDENTITY PRIMARY KEY,
    Run_ID         BIGINT NOT NULL,
    Item_ID        VARCHAR(50) NOT NULL,
    Site_ID        VARCHAR(20) NOT NULL,
    Order_Type     CHAR(1) NOT NULL,             -- P = PO đề xuất, W = lệnh SX đề xuất
    Qty            DECIMAL(18,4) NOT NULL,
    Need_Date      DATE NOT NULL,                -- ngày nhận
    Release_Date   DATE NOT NULL,                -- ngày phát hành = Need_Date - Lead time
    Is_Firm        BIT NOT NULL DEFAULT 0,
    Parent_Planned BIGINT NULL,                  -- đề xuất của mã cha sinh ra nhu cầu này
    Status         VARCHAR(12) NOT NULL,         -- PLANNED | FIRM | CONVERTED | CANCELLED
    Converted_Doc  VARCHAR(30) NULL              -- số PO / lệnh SX thật
);
```

Bốn ràng buộc bắt buộc:

1. **`Release_Date = Need_Date − Lead_Time_Days`** khi tạo đề xuất; kiểm tra lại nếu Lead time đổi.
2. **`Low_Level_Code` phải được tính lại** mỗi khi BOM thay đổi, trước lần chạy tính lại toàn bộ kế tiếp.
3. **BOM không được có vòng lặp** (A chứa B, B lại chứa A); chặn ngay khi lưu BOM.
4. **Không xóa đề xuất đã `FIRM` hoặc `CONVERTED`** khi chạy tính lại toàn bộ.

### C. Truy vấn kiểm soát

**Mã tham gia kế hoạch nhưng thiếu lead time hoặc cỡ lô, MRP sẽ tính sai:**

```sql
SELECT p.Item_ID, p.Site_ID, p.Make_Or_Buy, p.Lead_Time_Days, p.Lot_Rule, p.Lot_Size
FROM MRP_Item_Plan p
WHERE p.Lead_Time_Days <= 0
   OR (p.Lot_Rule = 'FIXED' AND ISNULL(p.Lot_Size, 0) <= 0);
```

**Đề xuất có ngày phát hành đã rơi vào quá khứ (đề xuất trễ):**

```sql
SELECT o.Item_ID, o.Order_Type, o.Qty, o.Need_Date, o.Release_Date,
       DATEDIFF(DAY, o.Release_Date, CAST(GETDATE() AS DATE)) AS Days_Late
FROM MRP_Planned_Order o
WHERE o.Status IN ('PLANNED', 'FIRM')
  AND o.Release_Date < CAST(GETDATE() AS DATE)
ORDER BY Days_Late DESC;
```

**PO đã nhận đủ nhưng chưa đóng, `On-Order` ảo làm MRP bỏ sót nhu cầu:**

```sql
SELECT h.PO_No, h.Vendor_ID, h.Status
FROM PO_Header h
WHERE h.Status IN ('SENT', 'CONFIRMED', 'PARTIAL')
  AND NOT EXISTS (
      SELECT 1 FROM PO_Shipment s
      WHERE s.PO_ID = h.PO_ID AND s.Qty_Open > 0);
```

**Vòng lặp trong BOM (cha chứa con, con lại chứa cha):**

```sql
WITH Walk AS (
    SELECT Parent_Item, Child_Item,
           CAST(Parent_Item + '>' + Child_Item AS VARCHAR(MAX)) AS Path
    FROM BOM_Line
    UNION ALL
    SELECT w.Parent_Item, b.Child_Item,
           CAST(w.Path + '>' + b.Child_Item AS VARCHAR(MAX))
    FROM Walk w
    JOIN BOM_Line b ON b.Parent_Item = w.Child_Item
    WHERE CHARINDEX('>' + b.Child_Item + '>', '>' + w.Path + '>') = 0
)
SELECT DISTINCT w.Parent_Item, w.Path
FROM Walk w
WHERE w.Child_Item = w.Parent_Item;
```

**Đề xuất mua của mã đã ngưng dùng (đã đánh dấu obsolete):**

```sql
SELECT o.Item_ID, o.Qty, o.Release_Date
FROM MRP_Planned_Order o
JOIN Item_Master i ON i.Item_ID = o.Item_ID
WHERE o.Status IN ('PLANNED', 'FIRM')
  AND i.Lifecycle_Status = 'OBSOLETE';
```

## 6. Bẫy thực chiến & Checklist

| # | Bẫy | Triệu chứng | Cách phòng tránh |
|---|---|---|---|
| 1 | Tồn kho ảo | Sổ 100, thực tế 20; MRP không đề xuất mua rồi thiếu hàng | Kiểm kê định kỳ, sửa gốc ở khối Kho trước khi chạy MRP |
| 2 | Lead time khai sai | Đề xuất luôn trễ; nhà cung cấp mất 21 ngày nhưng khai 7 | So lead time khai báo với thực tế (ngày PO đến ngày nhận) định kỳ |
| 3 | Lead time tích lũy bị bỏ quên | Hứa giao ngắn hơn tổng lead time các tầng, MRP luôn báo trễ | Báo cho kinh doanh lead time tích lũy của từng thành phẩm |
| 4 | BOM sai hoặc không cập nhật | Mua loại vật liệu không còn dùng; hệ số sai một chữ số | Quy trình đổi BOM có duyệt; ngày hiệu lực đúng; rà BOM trước go-live |
| 5 | Mã tầng thấp nhất chưa tính lại | Một số mã tính khi nhu cầu từ trên chưa dồn xuống | Sau khi sửa BOM, chạy tính lại toàn bộ |
| 6 | PO / lệnh SX xong mà chưa đóng | MRP tưởng còn hàng về, không đề xuất cho nhu cầu mới | Job đóng tự động, báo cáo đơn treo |
| 7 | Duyệt đề xuất hàng loạt | Mua dư mã ngưng dùng, mã giá trị lớn không ai xem | Lọc theo thông điệp ngoại lệ; rà riêng mã giá trị lớn |
| 8 | Cỡ lô và tồn an toàn đặt đại trà | Vốn bị chôn hàng loạt vì tồn an toàn cao cho mọi mã | Phân loại ABC, đặt theo nhóm |
| 9 | Chạy MRP khi dữ liệu chưa chốt | Kết quả sai vì đang nhập SO hoặc kiểm kê dở | Khung giờ chốt dữ liệu trước khi chạy |
| 10 | Net change chạy mãi | Sai lệch tích lũy, đề xuất lệch thực tế | Chạy tính lại toàn bộ định kỳ (hằng tuần) |

**Checklist trước go-live:**

- [ ] Tồn kho đã kiểm kê và khớp sổ.
- [ ] Mọi mã có UOM và quy đổi UOM đúng.
- [ ] BOM đã rà soát: hệ số, ngày hiệu lực, mã thay thế, không có vòng lặp (đã chạy truy vấn vòng lặp).
- [ ] Mã tầng thấp nhất đã tính lại sau lần sửa BOM cuối.
- [ ] Lead time mua và làm đã khai và đối chiếu thực tế; không còn mã thiếu lead time.
- [ ] Cỡ lô, tồn an toàn đặt theo nhóm mã, không đặt đại trà.
- [ ] Đã xác định mã nào chạy MRP, mã nào min-max, mã nào theo đơn.
- [ ] SO và PO mở đã làm sạch (đóng các dòng đã xong).
- [ ] Chân trời kế hoạch và vùng đóng băng đã khai báo.
- [ ] Có quy trình rà soát đề xuất theo ngoại lệ; phân quyền chạy MRP khác phân quyền duyệt PO.
- [ ] Đã chạy thử trên dữ liệu mẫu và so với kế hoạch thủ công (ví dụ A, B, C, D ở mục 1 là một ca thử tốt).

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)
- [Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md)
- [Kho: Giữ hàng, phân bổ & ATP](../1-kho/2010-giu-hang-phan-bo-va-atp.md)
- [Mua hàng: Đơn mua hàng](../3-mua-hang/2000-don-mua-hang.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>