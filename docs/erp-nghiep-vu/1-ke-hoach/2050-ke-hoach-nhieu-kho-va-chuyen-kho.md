---
id: ke-hoach-nhieu-kho-va-chuyen-kho
title: "Kế hoạch nhiều kho & chuyển kho"
slug: /erp-nghiep-vu/ke-hoach/ke-hoach-nhieu-kho-va-chuyen-kho
sidebar_position: 2050
description: "Khi doanh nghiệp có nhiều cơ sở: site nào giữ tồn, chuyển kho là nguồn cung hay nhu cầu, lead time vận chuyển và hàng đi đường, netting không được gộp tồn hai site, DRP và cross-dock, cùng các truy vấn kiểm soát."
date: 2026-12-08
last_update:
  date: 2026-12-08
tags: [erp, ke-hoach, multi-site, chuyen-kho, drp, hang-di-duong]
---

# Kế hoạch nhiều kho & chuyển kho

Mọi ví dụ trong các bài trước đều giả định một kho. Thực tế phần lớn doanh nghiệp có ít nhất hai: một nhà máy và một kho bán, hoặc vài chi nhánh. Ngay khi có site thứ hai, câu hỏi kế hoạch đổi hẳn: **tồn ở đâu mới được tính**, **chuyển kho là nhu cầu hay nguồn cung**, và **hàng đang trên xe thì tính cho ai**.

Sai ở đây gây hai lỗi đối nghịch mà cùng một gốc: cộng tồn hai site lại rồi tưởng mình có nhiều hàng hơn thực tế (nên không mua, rồi thiếu), hoặc không tính hàng đang chuyển (nên mua trùng hai lần). Bài này mô tả cách kế hoạch vận hành khi có nhiều cơ sở. Cấu trúc kho và vị trí thuộc [Cấu trúc kho & vị trí](../2-kho/1000-cau-truc-kho-va-vi-tri.md); cơ chế ghi giao dịch chuyển thuộc [Giao dịch nhập, xuất & chuyển](../2-kho/2000-giao-dich-nhap-xuat-chuyen.md).

## Nguyên lý (áp dụng mọi ERP)

1. **Site là đơn vị kế hoạch, không phải công ty.** Mỗi site có tồn riêng, nhu cầu riêng, lead time riêng, và MRP chạy riêng. Gộp hai site thành một bài toán là nguồn gốc của mọi lỗi trong bài này.
2. **Tồn không cộng dồn qua site.** 100 cái ở Hà Nội và 100 cái ở Đà Nẵng không phải 200 cái bán được ở Hà Nội. Netting chỉ dùng tồn của chính site đang xét, cộng nguồn cung **sẽ về site đó**.
3. **Chuyển kho là hai sự kiện, không phải một.** Với site xuất, nó là **nhu cầu** (giống một đơn bán nội bộ). Với site nhập, nó là **nguồn cung có ngày về**. Cùng một phiếu, hai vai trò, hai bên phải khớp số.
4. **Hàng đang chuyển thuộc về một site tại một thời điểm.** Hoặc còn ở site xuất (chưa xuất kho), hoặc đã sang "hàng đi đường" (không thuộc site nào), hoặc đã về site nhập. Không được tính hai lần, và cũng không được biến mất khỏi cả hai.
5. **Lead time vận chuyển là lead time thật, phải khai.** Nó gồm đóng gói, chờ xe, thời gian đi, nhận và kiểm. Khai 0 ngày nghĩa là hệ thống tin hàng dịch chuyển tức thời — mọi kế hoạch chuyển kho sẽ trễ.
6. **Site nguồn cũng phải thấy nhu cầu chuyển đi trong MRP của nó.** Nếu nhà máy không thấy kho bán đang xin 300 cái, nó không sản xuất, và chuyến hàng không có gì để chở.
7. **Chọn nguồn cung là quyết định kế hoạch, không phải quyết định của hệ thống.** Cùng một mã có thể lấy từ nhà máy, từ kho trung tâm, hay mua ngoài. Hệ thống chỉ tính đúng khi biết **thứ tự ưu tiên nguồn** đã được chốt.
8. **Chuyển kho không phải cách chữa thiếu hàng tại chỗ.** Nếu site nguồn cũng thiếu, chuyển kho chỉ dời chỗ thiếu; kế hoạch phải nhìn cả chuỗi, không nhìn từng site rời rạc.
9. **Một mã, nhiều site, một lịch sử.** Khi điều tra "vì sao site B thiếu hàng", phải truy được chuỗi: nhu cầu B → yêu cầu chuyển → sản xuất tại A → mua nguyên liệu. Mất chuỗi này là mất khả năng giải thích.

### Thuật ngữ cần nắm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **Site / Plant** | Cơ sở vật lý có tồn kho và năng lực riêng, đơn vị chạy MRP |
| **Chuyển kho (transfer / stock transport order)** | Lệnh chuyển hàng từ site này sang site khác |
| **Hàng đi đường (in-transit)** | Hàng đã rời site xuất nhưng chưa nhập site nhận |
| **DRP (Distribution Requirements Planning)** | Kế hoạch phân phối: tính nhu cầu bổ sung cho các kho bán từ nguồn cung cấp |
| **Nguồn cung ưu tiên (source priority)** | Thứ tự lấy hàng: sản xuất tại chỗ, chuyển từ site khác, hay mua ngoài |
| **Kho trung tâm (central / hub warehouse)** | Kho gom hàng từ nhiều nhà máy rồi phân phối đi các kho bán |
| **Cross-dock** | Hàng về kho trung tâm và đi tiếp ngay, không nhập kệ |
| **Tồn an toàn theo site** | Mức đệm riêng của từng site, không dùng chung |
| **Nhu cầu nội bộ (internal demand)** | Nhu cầu phát sinh từ chuyển kho, không phải từ khách |
| **Chuyển kho liên pháp nhân** | Chuyển giữa hai pháp nhân, phải lập hóa đơn nội bộ và sinh bút toán |

## 1. Luồng vận hành

```mermaid
flowchart TB
    subgraph SITEB["Site B — kho bán"]
        NB["Nhu cầu khách<br/>tại B"]
        OB["Tồn tại B<br/>+ hàng đang về B"]
        RB["Nhu cầu ròng tại B"]
    end
    subgraph SITEA["Site A — nhà máy / kho trung tâm"]
        NA["Nhu cầu chuyển sang B<br/>(nhu cầu nội bộ)"]
        OA["Tồn tại A<br/>+ PO, lệnh SX đang về"]
        RA["Nhu cầu ròng tại A"]
    end
    NB --> RB
    OB --> RB
    RB -->|"1. Yêu cầu chuyển<br/>số lượng, ngày cần"| NA
    NA --> RA
    OA --> RA
    RA -->|"2. Sản xuất hoặc mua<br/>tại A"| SUP["Nguồn cung tại A"]
    SUP -->|"3. Xuất khỏi A<br/>hàng đi đường"| TR["Hàng đi đường<br/>lead time vận chuyển"]
    TR -->|"4. Nhập vào B<br/>thành nguồn cung"| OB
```

**Đọc sơ đồ:** nhu cầu đi từ phải sang trái (B đòi A), hàng đi từ trái sang phải (A gửi B). Mũi tên ngược chiều nhau là bản chất của bài toán nhiều site — và là chỗ hệ thống hay tính sai nếu chỉ nhìn một chiều.

### Ví dụ có số: một nhà máy, một kho bán

**Dữ liệu.** Site **A** (nhà máy) sản xuất mã X. Site **B** (kho bán) bán mã X cho khách. Không có site nào khác.

| | Site A | Site B |
|---|---|---|
| Tồn hiện tại | 400 | 60 |
| Hàng đang về | PO 200 về tuần sau | Không |
| Nhu cầu khách tuần này | 0 | **500** |
| Tồn an toàn | 100 | 50 |
| Lead time vận chuyển A → B | — | **1 tuần** |

**Cách sai 1: cộng tồn hai site.** Tổng tồn 460, cộng PO 200 = 660, đủ cho 500. Kết luận "không cần làm gì". Nhưng 400 cái đang ở A, không ở B — khách ở B vẫn thiếu.

**Cách sai 2: chỉ nhìn site B.** Tồn 60, cần 500, tồn an toàn 50 → thiếu 490. Đặt sản xuất 490 tại A **ngay tuần này**, trong khi A còn 400 cái sẵn sàng gửi đi. Vừa chậm vừa dư.

**Cách đúng: tính hai tầng.**

```
Tầng B (nhu cầu ròng tại B):
  Nhu cầu ròng = 500 − 60 + 50 = 490
  Nhưng B có thể nhận từ A trong 1 tuần → yêu cầu chuyển 490 từ A

Tầng A (nhu cầu nội bộ tại A):
  Nhu cầu chuyển đi = 490
  Tồn A 400 + PO về 200 = 600
  Nhu cầu ròng tại A = 490 − 600 + 100 = −10  → không cần sản xuất thêm
```

Kết quả: **một phiếu chuyển 490 cái từ A sang B, không cần lệnh sản xuất mới.** Tồn A sau khi chuyển: 400 − 490 = −90, bù bằng PO 200 về tuần sau → 110, vẫn trên tồn an toàn 100.

**Điểm mấu chốt:** nếu A không thấy nhu cầu chuyển 490, MRP của A sẽ tính nhu cầu ròng bằng `0 − 600 + 100 = −500`, tức "dư 500, không làm gì". Sau đó B xin hàng, A phải làm gấp. Nhu cầu nội bộ **phải** vào MRP của A, nếu không toàn bộ chuỗi lệch một nhịp.

**Khi A cũng thiếu.** Giả sử PO của A trễ và A chỉ có 400, tồn an toàn 100:

```
Nhu cầu ròng tại A = 490 − 400 + 100 = 190 → phải sản xuất 190
Nhưng lead time sản xuất 2 tuần, lead time vận chuyển 1 tuần
→ Hàng tới B sau 3 tuần, trong khi khách cần tuần này
```

Ba lựa chọn, phải chọn và ghi lại:

| Lựa chọn | Cách làm | Hệ quả |
|---|---|---|
| Chuyển trước một phần | Gửi 300 cái sẵn có ngay, 190 còn lại sau | B thiếu 190 trong 3 tuần — báo Kinh doanh |
| Mua ngoài cho B | Mua 190 từ nhà cung cấp gần B | Giá cao hơn, nhưng giao nhanh |
| Điều từ site khác | Nếu có site C dư hàng | Chỉ hiệu quả nếu lead time C → B ngắn hơn A → B |

**Hàng đi đường.** Trong 1 tuần vận chuyển, 490 cái nằm ở đâu?

| Thời điểm | Site A | Hàng đi đường | Site B |
|---|---|---|---|
| Trước khi xuất | 400 | 0 | 60 |
| Đã xuất, chưa tới | 400 − 490 = −90 → 0 (đã trừ) | **490** | 60 |
| Đã nhập | 0 | 0 | 60 + 490 = 550 |

Nếu hệ thống không có khái niệm hàng đi đường, 490 cái biến mất khỏi cả hai site trong 1 tuần. Lúc đó MRP của B lại xin thêm 490, và MRP của A lại sản xuất thêm 490 — **mua trùng đúng bằng lượng đang trên xe**.

## 2. Ai làm gì ở module nào

| Bước | Kế hoạch / DRP | Kho site xuất | Kho site nhập | Thu mua | Kinh doanh |
|---|---|---|---|---|---|
| Chốt nguồn cung ưu tiên cho từng mã | ✅ đề xuất | Góp ý khả năng cấp | Góp ý nhu cầu | Xác nhận khả năng mua | Góp ý mức phục vụ |
| Tính nhu cầu ròng tại site bán | ✅ sở hữu | — | Cung cấp tồn, đã giữ | — | Cung cấp đơn |
| Tạo yêu cầu chuyển kho | ✅ đề xuất | Nhận thông báo | Xác nhận nhu cầu | — | — |
| Duyệt và phát hành lệnh chuyển | Đọc | ✅ thực hiện xuất | ✅ nhận và kiểm | — | — |
| Khai lead time vận chuyển | ✅ đề xuất | Cung cấp thời gian đóng gói | Cung cấp thời gian nhận, kiểm | ✅ nếu thuê vận chuyển | — |
| Theo dõi hàng đi đường quá hạn | ✅ | ✅ truy vận đơn | ✅ xác nhận chậm | ✅ làm việc với đơn vị vận chuyển | — |
| Xử lý khi site nguồn cũng thiếu | ✅ đề xuất | — | — | ✅ tìm nguồn ngoài | ✅ điều chỉnh cam kết |
| Tồn an toàn riêng từng site | ✅ sở hữu | Đọc | Đọc | — | — |

**Ranh giới cốt lõi:** **Kế hoạch quyết định chuyển bao nhiêu, khi nào**; **kho site xuất quyết định xuất thực tế**; **kho site nhập quyết định nhận và kiểm**. Không ai được sửa tồn của site khác để làm đẹp báo cáo của mình, và lệnh chuyển không được phát hành mà không có xác nhận của cả hai đầu. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 3. Hạch toán

Chuyển kho **có thể** sinh bút toán hoặc không, tùy pháp nhân và tài khoản tồn kho. Đây là điểm hay bị hiểu sai nhất.

| Tình huống | Có bút toán? | Ghi nhận |
|---|---|---|
| Chuyển giữa hai kho cùng pháp nhân, cùng tài khoản tồn | **Không** | Chỉ đổi vị trí; giá trị tồn không đổi |
| Chuyển giữa hai kho cùng pháp nhân, khác tài khoản tồn kho | **Có** | Chuyển giá trị giữa hai tài khoản tồn |
| Chuyển giữa hai pháp nhân | **Có** | Bán nội bộ ở site xuất, mua nội bộ ở site nhận; cần hóa đơn nội bộ |
| Hàng đang đi đường, cùng pháp nhân | **Không** | Vẫn là tài sản của mình, chỉ đổi trạng thái vị trí |
| Hàng đang đi đường, khác pháp nhân | **Có**, tại thời điểm chuyển quyền sở hữu | Theo điều kiện giao hàng nội bộ đã thỏa thuận |

Hệ quả cho kế hoạch: nếu chuyển kho khác pháp nhân, **giá** ở hai đầu có thể khác nhau (giá bán nội bộ), nên giá trị tồn và giá vốn của site nhận không giống site xuất. Kế hoạch không cần biết giá, nhưng khi báo cáo tồn dư theo giá trị thì phải dùng đúng giá của từng site. Bút toán thật nằm ở [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md) và [Giá vốn & định giá tồn kho](../6-ke-toan/ke-toan-tong-hop/1010-gia-von-va-dinh-gia-ton-kho.md).

## 4. Điểm chạm & rủi ro

- **Cấu trúc site, kho, vị trí**: [Cấu trúc kho & vị trí](../2-kho/1000-cau-truc-kho-va-vi-tri.md)
- **Giao dịch chuyển và hàng đi đường**: [Giao dịch nhập, xuất & chuyển](../2-kho/2000-giao-dich-nhap-xuat-chuyen.md)
- **Tồn khả dụng, hàng đã giữ tại từng site**: [Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)
- **Nhu cầu tại site bán**: [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- **Thuật toán netting tại từng site**: [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- **Tầng kế hoạch chủ đạo cho từng site**: [MPS & kế hoạch sản xuất theo tuần](./2030-mps-va-ke-hoach-san-xuat-tuan.md)
- **Cân tải tại site sản xuất**: [Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md)
- **PO mua ngoài khi site nguồn thiếu**: [Đơn mua hàng](../3-mua-hang/2000-don-mua-hang.md)
- **Cam kết giao cho khách theo ATP của site**: [Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)

**Rủi ro chính:**

- **Cộng tồn nhiều site** — tưởng có hàng, không mua, rồi thiếu ở đúng site cần.
- **Nhu cầu chuyển không vào MRP site nguồn** — nhà máy không sản xuất, chuyến hàng rỗng.
- **Không có hàng đi đường** — hàng biến mất khỏi cả hai site trong thời gian vận chuyển, mua trùng.
- **Lead time vận chuyển khai 0** — mọi kế hoạch chuyển kho trễ, nhưng trễ một cách "hợp lý" trên giấy.
- **Tính hàng đi đường cho cả hai site** — tồn ảo tăng, MRP bỏ sót nhu cầu.
- **Tồn an toàn dùng chung một con số** — site bán xa dùng tồn an toàn của nhà máy, thiếu hàng định kỳ.
- **Không có thứ tự ưu tiên nguồn** — hệ thống chọn ngẫu nhiên giữa sản xuất, chuyển kho và mua ngoài.
- **Chuyển kho để chữa thiếu mà không nhìn site nguồn** — dời thiếu hụt từ B sang A.
- **Mất chuỗi truy vết giữa các site** — không giải thích được vì sao B thiếu, không quy được trách nhiệm.
- **Chuyển kho liên pháp nhân không có hóa đơn nội bộ** — sổ sách hai bên lệch, kiểm toán không chấp nhận.

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ

| Khái niệm | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| Đơn vị kế hoạch (site) | Inventory Organization (`MTL_PARAMETERS`)* | `Erp.Plant`* | Plant (`WERKS`), MRP area (`MARC-BERID`)* | `stock.warehouse` (mỗi kho một đơn vị)* |
| Lệnh chuyển kho | Internal Requisition / Internal Sales Order* | Transfer Order (`Erp.TFOrdHed` / `TFOrdDtl`)* | Stock Transport Order (STO), `EKKO` loại `UB`* | `stock.picking` loại internal* |
| Hàng đi đường | Intransit Inventory* | `Erp.TFOrdDtl` ở trạng thái đã xuất chưa nhận* | Stock in transit (movement 313/315)* | Vị trí `Transit`* |
| Nhu cầu nội bộ trong MRP | Demand từ Internal Requisition* | `Erp.PartDtl` với `SourceFile = 'TF'`* | `VBBE` + nhu cầu STO* | Nhu cầu từ `stock.picking` nội bộ* |
| Nguồn cung ưu tiên | Sourcing rules, supply chain planning* | Part Plant: Buy / Make / Transfer* | Source list (`EORD`), quota arrangement* | Route / rule reordering* |
| DRP | DRP / Inventory Planning* | DRP module hoặc MRP đa site* | DRP (Advanced Planning)* | Không có chuẩn* |
| Tồn an toàn theo site | `MTL_SAFETY_STOCKS` theo org* | Safety Qty trên `PartPlant`* | `MARC-EISBE` theo plant* | `stock.warehouse.orderpoint` theo kho* |

**Lưu ý Odoo:** Odoo mô hình hóa site bằng `stock.warehouse`; chuyển kho là `stock.picking` loại internal với vị trí transit. Không có DRP, không có source priority đầy đủ; nhu cầu nội bộ có thể không vào replenishment của kho nguồn nếu cấu hình route sai. Với chuỗi nhiều kho, cần kiểm chứng kỹ trước khi go-live.

### B. Hệ thống tự xây: thiết kế tối thiểu

Dùng lại `MRP_Item_Plan` (đã có khóa theo `Item_ID`, `Site_ID`) và thêm ba bảng:

```sql
-- 1. Nguồn cung ưu tiên cho từng mã tại từng site
CREATE TABLE Item_Source (
    Item_ID        VARCHAR(50) NOT NULL,
    Site_ID        VARCHAR(20) NOT NULL,
    Priority       INT NOT NULL,              -- 1 = ưu tiên cao nhất
    Source_Type    VARCHAR(10) NOT NULL,      -- MAKE | TRANSFER | BUY
    Source_Site    VARCHAR(20) NULL,          -- site nguồn nếu TRANSFER
    Vendor_ID      VARCHAR(30) NULL,          -- nếu BUY
    Transfer_Days  DECIMAL(9,2) NULL,         -- lead time vận chuyển nếu TRANSFER
    Is_Active      BIT NOT NULL DEFAULT 1,
    PRIMARY KEY (Item_ID, Site_ID, Priority),
    CONSTRAINT CK_Src_Type CHECK (Source_Type IN ('MAKE','TRANSFER','BUY')),
    CONSTRAINT CK_Src_Trf  CHECK (Source_Type <> 'TRANSFER' OR (Source_Site IS NOT NULL AND Transfer_Days IS NOT NULL)),
    CONSTRAINT CK_Src_Buy  CHECK (Source_Type <> 'BUY' OR Vendor_ID IS NOT NULL),
    CONSTRAINT CK_Src_Self CHECK (Source_Type <> 'TRANSFER' OR Source_Site <> Site_ID)
);

-- 2. Yêu cầu / lệnh chuyển kho
CREATE TABLE Transfer_Order (
    Transfer_ID    BIGINT IDENTITY PRIMARY KEY,
    Transfer_No    VARCHAR(30) NOT NULL UNIQUE,
    Item_ID        VARCHAR(50) NOT NULL,
    From_Site      VARCHAR(20) NOT NULL,
    To_Site        VARCHAR(20) NOT NULL,
    Qty_Requested  DECIMAL(18,4) NOT NULL,
    Qty_Shipped    DECIMAL(18,4) NOT NULL DEFAULT 0,
    Qty_Received   DECIMAL(18,4) NOT NULL DEFAULT 0,
    Need_Date      DATE NOT NULL,             -- ngày cần tại site nhận
    Ship_Date      DATE NULL,                 -- ngày thực xuất
    ETA_Date       DATE NULL,                 -- ngày dự kiến tới
    Status         VARCHAR(12) NOT NULL,      -- DRAFT | APPROVED | SHIPPED | RECEIVED | CANCELLED
    Created_By     VARCHAR(50) NOT NULL,
    Approved_By    VARCHAR(50) NULL,
    CONSTRAINT CK_Trf_Site CHECK (From_Site <> To_Site),
    CONSTRAINT CK_Trf_Qty  CHECK (Qty_Shipped <= Qty_Requested AND Qty_Received <= Qty_Shipped),
    CONSTRAINT CK_Trf_Appr CHECK (Status = 'DRAFT' OR Approved_By IS NOT NULL)
);

-- 3. Số dư theo site, dùng cho netting và kiểm soát
CREATE TABLE Item_Site_Balance (
    Item_ID        VARCHAR(50) NOT NULL,
    Site_ID        VARCHAR(20) NOT NULL,
    Qty_OnHand     DECIMAL(18,4) NOT NULL DEFAULT 0,
    Qty_Reserved   DECIMAL(18,4) NOT NULL DEFAULT 0,
    Qty_OnOrder    DECIMAL(18,4) NOT NULL DEFAULT 0,   -- PO, lệnh SX sẽ về site này
    Qty_InTransit  DECIMAL(18,4) NOT NULL DEFAULT 0,   -- đang trên đường tới site này
    Safety_Stock   DECIMAL(18,4) NOT NULL DEFAULT 0,
    PRIMARY KEY (Item_ID, Site_ID)
);
```

Năm ràng buộc bắt buộc:

1. **Mỗi mã tại mỗi site có ít nhất một dòng `Item_Source` đang hiệu lực**, và `Priority` không trùng.
2. **`Qty_InTransit` chỉ thuộc site nhận**, không đồng thời nằm ở site xuất; tổng tồn hệ thống phải bằng tổng tồn các site cộng hàng đi đường.
3. **Netting tại site dùng `Qty_OnHand − Qty_Reserved + Qty_OnOrder + Qty_InTransit − Safety_Stock`**, không dùng tồn của site khác.
4. **Lệnh chuyển phải có `Approved_By` khác `Created_By` trước khi `SHIPPED`.**
5. **Mọi lệnh chuyển ở trạng thái `SHIPPED` phải có `ETA_Date`**, và quá `ETA_Date` phải sinh cảnh báo.

### C. Truy vấn kiểm soát

**Nhu cầu chuyển kho chưa vào MRP của site nguồn (nhà máy không biết phải sản xuất):**

```sql
SELECT t.From_Site, t.Item_ID,
       SUM(t.Qty_Requested - t.Qty_Shipped) AS Cho_Chuyen,
       ISNULL(d.Demand_Qty, 0)              AS Da_Vao_MRP
FROM Transfer_Order t
LEFT JOIN (
    SELECT Site_ID, Item_ID, SUM(Qty) AS Demand_Qty
    FROM MRP_Demand
    WHERE Demand_Type = 'T' AND Status = 'OPEN'
    GROUP BY Site_ID, Item_ID) d
  ON d.Site_ID = t.From_Site AND d.Item_ID = t.Item_ID
WHERE t.Status IN ('APPROVED', 'SHIPPED')
GROUP BY t.From_Site, t.Item_ID, d.Demand_Qty
HAVING SUM(t.Qty_Requested - t.Qty_Shipped) > ISNULL(d.Demand_Qty, 0);
```

**Hàng đi đường quá ETA mà chưa nhập (hàng treo, nguồn cung ảo):**

```sql
SELECT Transfer_No, Item_ID, From_Site, To_Site,
       Qty_Shipped, Qty_Received, ETA_Date,
       DATEDIFF(DAY, ETA_Date, CAST(GETDATE() AS DATE)) AS Ngay_Tre
FROM Transfer_Order
WHERE Status = 'SHIPPED'
  AND ETA_Date < CAST(GETDATE() AS DATE)
ORDER BY Ngay_Tre DESC;
```

**Tổng tồn các site không khớp với tồn hệ thống (hàng bị tính hai lần hoặc biến mất):**

```sql
SELECT i.Item_ID,
       SUM(b.Qty_OnHand)                        AS Tong_OnHand_Cac_Site,
       ISNULL(tr.Qty_InTransit, 0)              AS Dang_Di_Duong,
       SUM(b.Qty_OnHand) + ISNULL(tr.Qty_InTransit, 0) AS Tong_He_Thong
FROM Item_Site_Balance b
JOIN Item_Master i ON i.Item_ID = b.Item_ID
LEFT JOIN (
    SELECT Item_ID, SUM(Qty_Shipped - Qty_Received) AS Qty_InTransit
    FROM Transfer_Order
    WHERE Status = 'SHIPPED'
    GROUP BY Item_ID) tr ON tr.Item_ID = b.Item_ID
GROUP BY i.Item_ID, tr.Qty_InTransit;
```

**Mã có nhu cầu ở site nhưng không có nguồn cung ưu tiên (MRP không biết lấy từ đâu):**

```sql
SELECT DISTINCT d.Site_ID, d.Item_ID
FROM MRP_Demand d
WHERE d.Status = 'OPEN'
  AND NOT EXISTS (
      SELECT 1 FROM Item_Source s
      WHERE s.Item_ID = d.Item_ID AND s.Site_ID = d.Site_ID AND s.Is_Active = 1);
```

**Site nguồn cũng thiếu: yêu cầu chuyển vượt khả năng cấp (chuyển kho chỉ dời thiếu hụt):**

```sql
SELECT t.From_Site, t.To_Site, t.Item_ID,
       SUM(t.Qty_Requested - t.Qty_Shipped) AS Can_Chuyen,
       b.Qty_OnHand - b.Qty_Reserved + b.Qty_OnOrder - b.Safety_Stock AS Kha_Dung_Tai_Nguon
FROM Transfer_Order t
JOIN Item_Site_Balance b ON b.Item_ID = t.Item_ID AND b.Site_ID = t.From_Site
WHERE t.Status IN ('APPROVED', 'SHIPPED')
GROUP BY t.From_Site, t.To_Site, t.Item_ID,
         b.Qty_OnHand, b.Qty_Reserved, b.Qty_OnOrder, b.Safety_Stock
HAVING SUM(t.Qty_Requested - t.Qty_Shipped)
       > b.Qty_OnHand - b.Qty_Reserved + b.Qty_OnOrder - b.Safety_Stock;
```

**Lệnh chuyển được duyệt bởi chính người lập (vi phạm phân tách nhiệm vụ):**

```sql
SELECT Transfer_No, Item_ID, From_Site, To_Site, Qty_Requested, Created_By, Approved_By
FROM Transfer_Order
WHERE Approved_By = Created_By;
```

## 6. Bẫy thực chiến & Checklist

| # | Bẫy | Triệu chứng | Cách phòng tránh |
|---|---|---|---|
| 1 | Cộng tồn nhiều site để netting | Tưởng đủ hàng, không mua, thiếu ở site cần | Netting theo từng site, chỉ cộng nguồn sẽ về site đó |
| 2 | Nhu cầu chuyển không vào MRP site nguồn | Nhà máy không sản xuất, chuyến hàng rỗng | Nhu cầu nội bộ là `Demand_Type = 'T'` tại site xuất; truy vấn kiểm tra |
| 3 | Không có khái niệm hàng đi đường | Hàng biến mất khỏi cả hai site, mua trùng | Bảng tồn có `Qty_InTransit`, chỉ thuộc site nhận |
| 4 | Lead time vận chuyển khai 0 | Kế hoạch chuyển kho luôn trễ trên thực tế | Khai đủ: đóng gói, chờ xe, vận chuyển, nhận, kiểm |
| 5 | Hàng đi đường tính cho cả hai site | Tồn ảo tăng, MRP bỏ sót nhu cầu | Một lượng chỉ ở một nơi; đối soát tổng tồn hệ thống |
| 6 | Tồn an toàn dùng chung | Site bán xa thiếu hàng định kỳ | Tồn an toàn theo site, tính từ lead time và biến động của site đó |
| 7 | Không có thứ tự ưu tiên nguồn | Hệ thống chọn ngẫu nhiên giữa làm, chuyển, mua | Bảng `Item_Source` có `Priority`; mỗi mã phải có |
| 8 | Chuyển kho để chữa thiếu mà không nhìn nguồn | Dời thiếu hụt từ site B sang site A | Truy vấn "nguồn cũng thiếu" trước khi duyệt chuyển |
| 9 | Mất chuỗi truy vết giữa site | Không giải thích được vì sao site thiếu | Giữ liên kết yêu cầu chuyển → nhu cầu → lệnh SX → PO |
| 10 | Chuyển kho liên pháp nhân không hóa đơn | Sổ hai bên lệch, kiểm toán bắt lỗi | Xác định trước quy tắc hạch toán theo cặp pháp nhân |
| 11 | Duyệt chuyển kho một người | Không ai kiểm tra tính hợp lý của lệnh chuyển | `Approved_By` khác `Created_By`, kiểm bằng truy vấn |
| 12 | Không theo dõi ETA hàng đi đường | Hàng treo nhiều tuần vẫn tính là nguồn cung | Cảnh báo quá ETA; loại khỏi nguồn cung nếu quá hạn nặng |

**Checklist trước go-live:**

- [ ] Danh sách site và vai trò từng site đã chốt (nhà máy, kho bán, kho trung tâm).
- [ ] Mỗi mã tại mỗi site có nguồn cung ưu tiên, có thứ tự rõ ràng.
- [ ] Netting chạy theo site, không cộng tồn chéo site.
- [ ] Nhu cầu chuyển kho vào được MRP của site xuất.
- [ ] Có bảng tồn với `Qty_InTransit`, và tổng tồn hệ thống đối soát được.
- [ ] Lead time vận chuyển đã khai và đối chiếu thực tế.
- [ ] Tồn an toàn đặt riêng theo site.
- [ ] Đã chốt quy tắc hạch toán cho từng cặp site (cùng/khác pháp nhân).
- [ ] Có cảnh báo hàng đi đường quá ETA và quy trình xử lý.
- [ ] Đã chạy thử với dữ liệu mẫu và so với tính tay (ví dụ A → B ở mục 1).
- [ ] Đã chạy các truy vấn kiểm soát ở mục 5C và xử lý hết kết quả.

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- [MPS & kế hoạch sản xuất theo tuần](./2030-mps-va-ke-hoach-san-xuat-tuan.md)
- [Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md)
- [Kho: Cấu trúc kho & vị trí](../2-kho/1000-cau-truc-kho-va-vi-tri.md)
- [Kho: Giao dịch nhập, xuất & chuyển](../2-kho/2000-giao-dich-nhap-xuat-chuyen.md)
- [Kho: Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>
