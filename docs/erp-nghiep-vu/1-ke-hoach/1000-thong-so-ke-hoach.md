---
id: thong-so-ke-hoach
title: "Thông số kế hoạch"
slug: /erp-nghiep-vu/ke-hoach/thong-so-ke-hoach
sidebar_position: 1000
description: "Các thông số quyết định MRP tính đúng hay sai: lead time mua và làm, lead time tích lũy, tồn an toàn, điểm đặt hàng lại, cỡ lô, chính sách mua hay làm, vùng đóng băng, cùng các truy vấn kiểm soát dữ liệu thông số."
date: 2026-12-05
last_update:
  date: 2026-12-05
tags: [erp, ke-hoach, thong-so, lead-time, ton-an-toan, co-lo]
---

# Thông số kế hoạch

Thông số kế hoạch là **bộ núm vặn** của MRP: lead time bao lâu, đặt mỗi lần bao nhiêu, giữ tồn an toàn bao nhiêu, mã này mua hay làm. MRP chỉ là cái máy tính; thông số mới là thứ quyết định nó cho ra đề xuất hợp lý hay vô lý. Một mã khai lead time 7 ngày trong khi thực tế nhà cung cấp mất 21 ngày sẽ bị đề xuất trễ **mãi mãi**, và hệ thống không báo lỗi gì cả.

Bài này mô tả từng thông số, cách chọn giá trị và cách kiểm soát. Thuật toán dùng các thông số này nằm ở [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md); nguồn nhu cầu nằm ở [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md).

## Nguyên lý (áp dụng mọi ERP)

1. **Thông số là dữ liệu gốc, không phải cấu hình một lần.** Lead time của nhà cung cấp, năng lực máy, chính sách tồn kho đều thay đổi theo thời gian. Thông số không được rà soát sẽ lệch dần khỏi thực tế.
2. **Lead time là thời gian thực tế, không phải thời gian mong muốn.** Với hàng mua: từ ngày phát hành PO đến ngày hàng sẵn sàng sử dụng (xử lý đơn, vận chuyển, nhập kho, kiểm tra chất lượng). Với hàng làm: thời gian cố định (chuẩn bị, setup) cộng thời gian biến đổi theo số lượng, cộng thời gian chờ giữa các công đoạn.
3. **Lead time cộng dồn theo các tầng BOM.** Lead time tích lũy của một thành phẩm là tổng lead time dọc nhánh dài nhất, từ nguyên liệu mua ở tầng sâu nhất lên đến thành phẩm. Đây là con số quyết định cam kết giao hàng tối thiểu.
4. **Tồn an toàn là bảo hiểm cho biến động, không phải chỗ che dữ liệu sai.** Dùng nó để chống dao động của nhu cầu và của lead time. Không dùng để bù cho tồn kho ảo hay BOM sai; làm vậy chỉ chôn vốn mà vẫn thiếu hàng.
5. **Điểm đặt hàng lại chỉ dành cho mã chạy theo min-max.** Điểm đặt hàng lại bằng nhu cầu trong lead time cộng tồn an toàn. Mã đã chạy MRP mà vẫn khai thêm điểm đặt hàng lại sẽ bị tính hai lần.
6. **Cỡ lô cân bằng chi phí đặt hàng và chi phí giữ hàng, còn MOQ là ràng buộc của nhà cung cấp.** MOQ không phải lựa chọn; cỡ lô thì là. Cỡ lô cố định nhỏ hơn MOQ là cấu hình mâu thuẫn.
7. **Mỗi mã có đúng một chính sách mua/làm và đúng một phương pháp kế hoạch.** Mã không rõ mua hay làm, hoặc vừa MRP vừa min-max, là nguồn đề xuất trùng và đề xuất sai.
8. **Hệ số hao hụt khai ở một nơi.** Hao hụt khai ở dòng BOM hoặc ở mã đều được, nhưng khai cả hai nơi thì nhu cầu vật tư bị nhân hai lần.
9. **Mọi thay đổi thông số đều ảnh hưởng các lần chạy sau.** Cần có lịch sử thay đổi, người duyệt khác người sửa, và chạy tính lại toàn bộ sau khi đổi hàng loạt.

### Thuật ngữ cần nắm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **Lead time mua** | Từ phát hành PO đến hàng sẵn sàng dùng |
| **Lead time sản xuất** | Từ phát hành lệnh SX đến thành phẩm nhập kho; gồm phần cố định và phần biến đổi theo số lượng |
| **Lead time tích lũy (cumulative lead time)** | Tổng lead time dọc nhánh BOM dài nhất |
| **Tồn an toàn (safety stock)** | Lượng tồn tối thiểu muốn luôn giữ để chống biến động |
| **Điểm đặt hàng lại (reorder point)** | Mức tồn kích hoạt đặt hàng; dùng cho min-max |
| **Cỡ lô (lot size)** | Quy tắc làm tròn nhu cầu ròng thành lượng đặt |
| **MOQ** | Lượng đặt tối thiểu của nhà cung cấp |
| **Hệ số hao hụt (yield / scrap)** | Phần vật tư hao trong quá trình làm, cần cấp dư để ra đủ thành phẩm |
| **Chính sách mua/làm (make/buy)** | Mã được mua từ ngoài hay tự sản xuất |
| **Phương pháp kế hoạch** | MRP, min-max/điểm đặt hàng lại, hoặc mua/làm theo đơn |
| **Vùng đóng băng (time fence)** | Khoảng gần mà MRP không tự thêm, bớt, dời đề xuất |
| **Chân trời kế hoạch (planning horizon)** | Khoảng thời gian tương lai mà MRP tính tới |

### Chọn giá trị cho từng thông số

| Thông số | Cách chọn giá trị | Sai thì hậu quả |
|---|---|---|
| **Lead time mua** | Lấy trung bình hoặc phân vị 80% của lead time thực tế các PO gần nhất, không lấy lời hứa của nhà cung cấp | Khai thấp: đề xuất luôn trễ. Khai cao: đặt sớm, tồn cao |
| **Lead time làm** | Cố định + (biến đổi × số lượng), đối chiếu thời gian thực tế từ lệnh SX đã đóng | Khai thấp: thiếu hàng trước chuyền. Khai cao: hàng nằm kho |
| **Tồn an toàn** | Theo nhóm ABC và mức phục vụ mong muốn; mã A giá trị cao giữ thấp, mã rẻ cần cho dây chuyền giữ cao hơn | Đặt đại trà: chôn vốn hàng loạt |
| **Cỡ lô** | Lô theo nhu cầu cho mã đắt; bội số thùng hoặc pallet cho mã rẻ; cố định theo mẻ cho mã chạy mẻ | Cỡ lô lớn: tồn dư. Quá nhỏ: đặt quá nhiều lần |
| **MOQ** | Theo hợp đồng hoặc bảng giá của nhà cung cấp | Thiếu MOQ: PO bị nhà cung cấp trả lại |
| **Hao hụt** | Số liệu thực tế từ lệnh SX (cấp liệu so với thành phẩm) | Thiếu: thiếu vật tư giữa lệnh. Thừa: dư vật tư |
| **Vùng đóng băng** | Bằng khoảng mà xưởng không thể đổi kế hoạch nữa (ví dụ lead time sản xuất) | Quá ngắn: kế hoạch nhảy liên tục. Quá dài: kém linh hoạt |

## 1. Luồng vận hành

```mermaid
flowchart TB
    DATA["Dữ liệu thực tế<br/>lịch sử PO, lệnh SX, nhu cầu"] --> CLS["1. Phân loại mã<br/>ABC theo giá trị, XYZ theo độ biến động"]
    CLS --> METHOD["2. Chọn phương pháp kế hoạch<br/>MRP / min-max / theo đơn"]
    METHOD --> PARAM["3. Đề xuất thông số<br/>lead time, cỡ lô, tồn an toàn"]
    PARAM --> CONF["4. Xác nhận<br/>Thu mua: lead time mua<br/>Sản xuất: lead time làm"]
    CONF --> APPR["5. Duyệt và ghi lịch sử<br/>người duyệt khác người sửa"]
    APPR --> TEST["6. Chạy thử MRP<br/>so với kế hoạch thủ công"]
    TEST --> GOLIVE["7. Đưa vào vận hành"]
    GOLIVE -.->|"đối chiếu thực tế<br/>hằng quý"| DATA
```

**Đọc sơ đồ:** vòng lặp quay về dữ liệu thực tế là phần hay bị bỏ. Thông số đặt đúng ngày go-live sẽ lệch sau vài tháng; phải có kỳ đối chiếu định kỳ.

### Ví dụ có số: từ dữ liệu thực tế đến thông số

**Bước 1: lead time mua từ lịch sử PO.** Mã **B** khai lead time 7 ngày. Năm PO gần nhất, tính từ ngày phát hành đến ngày nhận:

| PO | Ngày phát hành → ngày nhận | Lead time thực tế |
|---|---|---|
| PO-101 | 01/09 → 19/09 | 18 ngày |
| PO-107 | 15/09 → 07/10 | 22 ngày |
| PO-113 | 02/10 → 22/10 | 20 ngày |
| PO-118 | 20/10 → 14/11 | 25 ngày |
| PO-124 | 05/11 → 25/11 | 20 ngày |

```
Trung bình = (18 + 22 + 20 + 25 + 20) / 5 = 21 ngày
```

Khai 7 ngày trong khi thực tế 21 ngày nghĩa là **mọi đề xuất của B đều trễ 14 ngày**. Nên khai **21 ngày** (hoặc 25 ngày nếu muốn an toàn theo phân vị cao), rồi báo cho Thu mua đàm phán rút ngắn nếu cần.

**Bước 2: lead time làm phụ thuộc số lượng.** Mã **C** tự làm, cố định 1 ngày (chuẩn bị), biến đổi 0,02 ngày mỗi cái:

| Số lượng lệnh | Tính toán | Lead time |
|---|---|---|
| 200 cái | 1 + 0,02 × 200 = 1 + 4 | **5 ngày** |
| 500 cái | 1 + 0,02 × 500 = 1 + 10 | **11 ngày** |

Một con số lead time cố định cho mã C sẽ sai ở một trong hai trường hợp. Vì vậy nhiều ERP cho khai tách phần cố định và phần biến đổi.

**Bước 3: tồn an toàn và điểm đặt hàng lại.** Mã **B** có nhu cầu trung bình 100 cái/tuần, độ lệch chuẩn 20 cái/tuần, lead time 4 tuần (≈ 21 ngày làm tròn), mức phục vụ mong muốn 95% (hệ số Z ≈ 1,65):

```
Tồn an toàn      = Z × độ lệch chuẩn × căn bậc hai (lead time tuần)
                 = 1,65 × 20 × √4 = 1,65 × 20 × 2 = 66 cái

Điểm đặt hàng lại = nhu cầu TB × lead time + tồn an toàn
                  = 100 × 4 + 66 = 466 cái
```

Nghĩa là: khi tồn khả dụng xuống còn 466, đặt hàng thì với mức phục vụ 95%, hàng về kịp trước khi hết. Mã chạy MRP chỉ dùng **tồn an toàn 66**; mã chạy min-max dùng **điểm đặt hàng lại 466**. Không khai cả hai.

**Bước 4: cỡ lô theo kinh tế.** Mã **B** nhu cầu 12.000 cái/năm, chi phí mỗi lần đặt 500.000 đồng, chi phí giữ hàng 10.000 đồng mỗi cái mỗi năm:

```
Lượng đặt kinh tế (EOQ) = √(2 × 12.000 × 500.000 / 10.000)
                        = √1.200.000 ≈ 1.095 cái
```

Hàng đóng thùng 50 cái, MOQ của nhà cung cấp 1.000 cái, nên khai: **bội số 50, MOQ 1.000**, làm tròn lên thành **1.100 cái** mỗi lần đặt (khoảng 11 lần/năm). EOQ chỉ là điểm xuất phát; MOQ và bội số đóng gói mới là ràng buộc cuối cùng.

## 2. Ai làm gì ở module nào

| Bước | Hoạch định | Kinh doanh | Kho | Kỹ thuật / Sản xuất | Thu mua | Kế toán |
|---|---|---|---|---|---|---|
| Phân loại ABC/XYZ, chọn phương pháp kế hoạch | ✅ | Góp ý nhu cầu | — | — | — | Cung cấp giá trị mã |
| Đề xuất lead time, cỡ lô, tồn an toàn | ✅ | — | — | — | — | — |
| Xác nhận lead time mua, MOQ, bội số | — | — | — | — | ✅ | — |
| Xác nhận lead time làm, hao hụt | — | — | — | ✅ | — | — |
| Cung cấp lead time nhận và kiểm hàng | — | — | ✅ | — | — | — |
| Duyệt thay đổi thông số | ✅ người duyệt khác người sửa | — | — | — | — | — |
| Đối chiếu lead time khai với thực tế | ✅ | — | — | Đọc | Đọc | — |
| Đánh giá vốn chôn do tồn an toàn | Đọc | — | — | — | — | ✅ |

**Ranh giới cốt lõi:** người **nhập thông số** không tự duyệt thông số; người **chạy MRP** không phải người sửa thông số của chính lần chạy đó. Lead time mua do Thu mua xác nhận, lead time làm do Sản xuất xác nhận, vì Hoạch định không thấy thực tế trên sàn. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 3. Hạch toán

Thông số kế hoạch **không tạo bút toán**. Chúng chỉ là dữ liệu cấu hình của mã hàng.

| Sự kiện | Có bút toán? |
|---|---|
| Khai hoặc sửa lead time, cỡ lô, tồn an toàn | Không |
| Đổi chính sách mua/làm của mã | Không (nhưng đổi cách MRP sinh đề xuất) |
| Đặt tồn an toàn cao hơn | Không, cho tới khi hàng thật được mua và nhập kho |

Nhưng hậu quả tài chính của thông số rất thật. Ví dụ: nâng tồn an toàn của một mã giá 50.000 đồng từ 66 lên 200 cái làm tồn kho tăng thêm:

```
(200 − 66) × 50.000 = 6.700.000 đồng cho một mã
```

Nếu đặt đại trà cho 500 mã, vốn lưu động bị chôn thêm khoảng **3,35 tỷ đồng** mà không ai ra quyết định mua cụ thể nào. Ngược lại, lead time khai thấp dẫn tới đề xuất trễ, gây dừng chuyền, phí giao gấp, mất đơn. Bút toán thật nằm ở [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md).

## 4. Điểm chạm & rủi ro

- **Lead time nhận và kiểm hàng, tồn hiện có**: [Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)
- **Nhu cầu mà thông số được áp lên**: [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- **Thuật toán dùng thông số**: [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- **MOQ, lead time nhà cung cấp, PO**: [Tổng quan Mua hàng](../3-mua-hang/0000-tong-quan-p2p.md), [Đơn mua hàng](../3-mua-hang/2000-don-mua-hang.md)
- **BOM, routing, hao hụt, lead time làm**: [Tổng quan Sản xuất](../4-san-xuat/0000-tong-quan-san-xuat.md)
- **Quy đổi UOM của MOQ và bội số**: [Nguyên lý quy đổi UOM](../0-nen-tang/3020-nguyen-ly-quy-doi-uom.md)

**Rủi ro chính:**

- **Lead time khai theo lời hứa**: nhà cung cấp hứa 7 ngày, thực tế 21 ngày, đề xuất trễ liên tục.
- **Thông số mặc định không ai khai**: lead time 0, cỡ lô 1, tồn an toàn 0; MRP chạy bình thường nhưng ra đề xuất vô nghĩa.
- **Tồn an toàn đặt đại trà**: chôn vốn hàng loạt, che mất vấn đề gốc.
- **Hao hụt khai hai lần**: ở BOM và ở mã, nhu cầu vật tư bị nhân hai.
- **Vừa MRP vừa điểm đặt hàng lại**: cùng một nhu cầu sinh ra hai đề xuất.
- **UOM của MOQ lệch UOM mua**: MOQ khai theo thùng mà PO tính theo cái.
- **Sửa thông số không lịch sử, không duyệt**: không truy được vì sao đề xuất hôm nay khác hôm qua.

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ

| Khái niệm | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| Lead time mua | `PREPROCESSING_LEAD_TIME`, `FULL_LEAD_TIME` trên `MTL_SYSTEM_ITEMS_B`* | Lead time trên Part Plant / Supplier Price List* | `MARC-PLIFZ` (planned delivery time), `MARC-WEBAZ` (xử lý nhập kho)* | `product.supplierinfo.delay`* |
| Lead time sản xuất | `FIXED_LEAD_TIME`, `VARIABLE_LEAD_TIME`* | Tính từ Routing / Resource scheduling* | `MARC-DZEIT` (in-house production time)* | `produce_delay` trên `product.template`* |
| Tồn an toàn | `MRP_SAFETY_STOCK_CODE`, bảng `MTL_SAFETY_STOCKS`* | Safety Qty trên Part Plant* | `MARC-EISBE`* | Chưa có trường riêng; dùng Min của Reordering Rule* |
| Điểm đặt hàng lại | Min-Max Planning: `MIN_MINMAX_QUANTITY`, `MAX_MINMAX_QUANTITY`* | Minimum Qty trên Part Plant* | `MARC-MINBE` (kiểu kế hoạch VB)* | `product_min_qty`, `product_max_qty` trên `stock.warehouse.orderpoint`* |
| Cỡ lô, MOQ, bội số | `FIXED_LOT_MULTIPLIER`, `MINIMUM_ORDER_QUANTITY`, `MAXIMUM_ORDER_QUANTITY`* | Min / Multiple / Max Order Qty* | `MARC-DISLS`, `BSTMI`, `BSTMA`, `BSTRF`* | `qty_multiple`; MOQ trên Vendor Pricelist* |
| Chính sách mua/làm | `PLANNING_MAKE_BUY_CODE`* | Phương thức (Purchase / Manufacture) trên Part Plant* | `MARC-BESKZ` (E: tự làm, F: mua ngoài, X: cả hai)* | Route Buy / Manufacture trên sản phẩm* |
| Phương pháp kế hoạch | `MRP_PLANNING_CODE`* | Cờ dùng cho MRP và Min/Max trên Part Plant* | `MARC-DISMM` (PD: MRP, VB: điểm đặt hàng lại, ND: không kế hoạch)* | Reordering Rule hoặc route Make To Order* |
| Vùng đóng băng | `PLANNING_TIME_FENCE_CODE`, `PLANNING_TIME_FENCE_DAYS`* | Time Fence trong MRP / Scheduling* | `MARC-FXHOR` (planning time fence)* | Không có khái niệm tương đương; có Security Lead Time ở cấp công ty* |

**Lưu ý Odoo:** thông số kế hoạch được chia nhỏ ở nhiều nơi (sản phẩm, nhà cung cấp, quy tắc bổ sung, cấu hình công ty), nên khó nhìn đầy đủ trên một màn hình. Với doanh nghiệp tự làm kế hoạch nghiêm túc, nên có báo cáo tổng hợp riêng.

### B. Hệ thống tự xây: thiết kế tối thiểu

Mở rộng bảng `MRP_Item_Plan` đã định nghĩa ở [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md), và thêm bảng lịch sử thay đổi:

```sql
ALTER TABLE MRP_Item_Plan ADD
    ABC_Class                  CHAR(1) NULL,
    Plan_Method                VARCHAR(10) NOT NULL DEFAULT 'MRP',   -- MRP | MINMAX | MTO
    Lead_Time_Fixed_Days       DECIMAL(9,2) NOT NULL DEFAULT 0,
    Lead_Time_Var_Days_Per_Qty DECIMAL(9,4) NOT NULL DEFAULT 0,
    Reorder_Point              DECIMAL(18,4) NULL,
    Max_Qty                    DECIMAL(18,4) NULL,
    Yield_Pct                  DECIMAL(5,2) NOT NULL DEFAULT 100,
    Time_Fence_Days            INT NOT NULL DEFAULT 0,
    Reviewed_By                VARCHAR(50) NULL,
    Reviewed_At                DATETIME2 NULL;

CREATE TABLE MRP_Param_Audit (
    Audit_ID    BIGINT IDENTITY PRIMARY KEY,
    Item_ID     VARCHAR(50) NOT NULL,
    Site_ID     VARCHAR(20) NOT NULL,
    Field_Name  VARCHAR(50) NOT NULL,
    Old_Value   VARCHAR(100) NULL,
    New_Value   VARCHAR(100) NULL,
    Changed_By  VARCHAR(50) NOT NULL,
    Changed_At  DATETIME2 NOT NULL DEFAULT SYSDATETIME(),
    Approved_By VARCHAR(50) NULL,
    Approved_At DATETIME2 NULL
);
```

Năm ràng buộc bắt buộc:

1. **`Plan_Method` chỉ nhận `MRP`, `MINMAX`, `MTO`**, và mỗi mã đúng một giá trị.
2. **Mã mua (`Make_Or_Buy = 'B'`) phải có lead time mua và nhà cung cấp chính; mã làm (`'M'`) phải có BOM và routing.**
3. **Mã `MINMAX` bắt buộc có `Reorder_Point` và `Max_Qty`, với `Max_Qty` lớn hơn hoặc bằng `Reorder_Point`; mã `MRP` không được có `Reorder_Point` lớn hơn 0.**
4. **`Lot_Rule = 'FIXED'` thì `Lot_Size` lớn hơn 0 và không nhỏ hơn `Min_Order_Qty`.**
5. **Mọi thay đổi ghi vào `MRP_Param_Audit`; `Approved_By` phải khác `Changed_By`.**

### C. Truy vấn kiểm soát

**Mã thiếu thông số cần thiết cho phương pháp kế hoạch của nó:**

```sql
SELECT p.Item_ID, p.Site_ID, p.Plan_Method, p.Make_Or_Buy,
       p.Lead_Time_Days, p.Lot_Rule, p.Lot_Size, p.Reorder_Point
FROM MRP_Item_Plan p
WHERE (p.Plan_Method = 'MRP'
       AND (p.Lead_Time_Days <= 0
            OR (p.Lot_Rule = 'FIXED' AND ISNULL(p.Lot_Size, 0) <= 0)))
   OR (p.Plan_Method = 'MINMAX'
       AND (ISNULL(p.Reorder_Point, 0) <= 0 OR p.Max_Qty IS NULL));
```

**Lead time mua khai báo lệch so với thực tế (180 ngày gần nhất):**

```sql
SELECT p.Item_ID, p.Lead_Time_Days AS Khai_Bao,
       AVG(DATEDIFF(DAY, h.Created_Date, r.Receipt_Date)) AS Thuc_Te,
       COUNT(*) AS So_PO
FROM MRP_Item_Plan p
JOIN PO_Line l    ON l.Item_ID = p.Item_ID
JOIN PO_Header h  ON h.PO_ID = l.PO_ID
JOIN PO_Receipt r ON r.PO_ID = l.PO_ID AND r.Item_ID = l.Item_ID
WHERE p.Make_Or_Buy = 'B'
  AND r.Receipt_Date >= DATEADD(DAY, -180, CAST(GETDATE() AS DATE))
GROUP BY p.Item_ID, p.Lead_Time_Days
HAVING ABS(AVG(DATEDIFF(DAY, h.Created_Date, r.Receipt_Date)) - p.Lead_Time_Days) >= 3
   AND COUNT(*) >= 3;
```

**Tồn an toàn vượt quá 4 tuần nhu cầu (nghi đặt đại trà):**

```sql
SELECT p.Item_ID, p.Safety_Stock,
       d.Avg_Weekly_Demand,
       p.Safety_Stock / NULLIF(d.Avg_Weekly_Demand, 0) AS Tuan_Ton_An_Toan
FROM MRP_Item_Plan p
JOIN (
    SELECT Item_ID, AVG(Qty) AS Avg_Weekly_Demand
    FROM MRP_Demand_History
    WHERE Week_Start >= DATEADD(WEEK, -13, CAST(GETDATE() AS DATE))
    GROUP BY Item_ID
) d ON d.Item_ID = p.Item_ID
WHERE p.Safety_Stock > 4 * d.Avg_Weekly_Demand
ORDER BY Tuan_Ton_An_Toan DESC;
```

**Mã vừa chạy MRP vừa khai điểm đặt hàng lại (nguy cơ tính hai lần):**

```sql
SELECT Item_ID, Site_ID, Plan_Method, Reorder_Point
FROM MRP_Item_Plan
WHERE Plan_Method = 'MRP'
  AND ISNULL(Reorder_Point, 0) > 0;
```

**Cỡ lô cố định nhỏ hơn MOQ của nhà cung cấp (cấu hình mâu thuẫn):**

```sql
SELECT Item_ID, Site_ID, Lot_Size, Min_Order_Qty
FROM MRP_Item_Plan
WHERE Lot_Rule = 'FIXED'
  AND Lot_Size < ISNULL(Min_Order_Qty, 0);
```

**Thông số đổi trong 30 ngày qua nhưng chưa duyệt hoặc người sửa tự duyệt:**

```sql
SELECT a.Item_ID, a.Field_Name, a.Old_Value, a.New_Value,
       a.Changed_By, a.Approved_By, a.Changed_At
FROM MRP_Param_Audit a
WHERE a.Changed_At >= DATEADD(DAY, -30, SYSDATETIME())
  AND (a.Approved_By IS NULL OR a.Approved_By = a.Changed_By)
ORDER BY a.Changed_At DESC;
```

## 6. Bẫy thực chiến & Checklist

| # | Bẫy | Triệu chứng | Cách phòng tránh |
|---|---|---|---|
| 1 | Lead time theo lời hứa nhà cung cấp | Khai 7 ngày, thực tế 21 ngày; đề xuất trễ liên tục | Đối chiếu với lịch sử PO định kỳ, dùng số thực tế |
| 2 | Để thông số mặc định | Lead time 0, cỡ lô 1; MRP chạy nhưng đề xuất vô nghĩa | Truy vấn mã thiếu thông số trước mỗi lần go-live |
| 3 | Lead time làm cố định một con số | Lệnh nhỏ thì dư, lệnh lớn thì thiếu thời gian | Tách phần cố định và phần biến đổi theo số lượng |
| 4 | Tồn an toàn đặt đại trà | Vốn bị chôn hàng loạt, không ai nhớ vì sao | Phân loại ABC, đặt theo nhóm, rà theo kỳ |
| 5 | Dùng tồn an toàn để che dữ liệu sai | Tồn ảo hoặc BOM sai nhưng "đã có an toàn" | Sửa dữ liệu gốc; tồn an toàn chỉ cho biến động thật |
| 6 | Vừa MRP vừa điểm đặt hàng lại | Một nhu cầu sinh hai đề xuất | Mỗi mã đúng một phương pháp; ràng buộc kiểm tra |
| 7 | Hao hụt khai hai nơi | Vật tư cấp nhiều hơn cần, tồn dư tăng | Chọn một nơi khai, ghi rõ trong tài liệu thiết lập |
| 8 | Cỡ lô nhỏ hơn MOQ | PO bị nhà cung cấp trả hoặc tự làm tròn lên | Ràng buộc cỡ lô lớn hơn hoặc bằng MOQ |
| 9 | Đổi thông số không lịch sử | Không giải thích được đề xuất hôm nay khác hôm qua | Bảng audit, người duyệt khác người sửa |
| 10 | Đổi hàng loạt xong không chạy tính lại | Đề xuất cũ vẫn theo thông số cũ | Chạy tính lại toàn bộ sau mỗi lần đổi hàng loạt |

**Checklist trước go-live:**

- [ ] Mọi mã tham gia kế hoạch đã có đúng một phương pháp kế hoạch (MRP, min-max hoặc theo đơn).
- [ ] Mọi mã đã có chính sách mua/làm; mã mua có nhà cung cấp chính, mã làm có BOM và routing.
- [ ] Lead time mua đã đối chiếu với lịch sử PO thực tế, không dùng lời hứa của nhà cung cấp.
- [ ] Lead time làm đã tách phần cố định và phần biến đổi, đối chiếu lệnh SX đã đóng.
- [ ] Đã tính và báo cho Kinh doanh lead time tích lũy của từng thành phẩm.
- [ ] Tồn an toàn đặt theo nhóm ABC, đã đánh giá vốn bị chôn với Kế toán.
- [ ] Mã min-max có điểm đặt hàng lại và mức tối đa; mã MRP không khai điểm đặt hàng lại.
- [ ] Cỡ lô không nhỏ hơn MOQ; UOM của MOQ và bội số khớp UOM mua.
- [ ] Hao hụt chỉ khai ở một nơi.
- [ ] Vùng đóng băng và chân trời kế hoạch đã khai báo.
- [ ] Có bảng lịch sử thay đổi thông số; người duyệt khác người sửa.
- [ ] Đã chạy các truy vấn kiểm soát ở mục 5C và xử lý hết kết quả.
- [ ] Có lịch đối chiếu lead time và tồn an toàn với thực tế hằng quý.

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)
- [Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md)
- [Mua hàng: Đơn mua hàng](../3-mua-hang/2000-don-mua-hang.md)
- [Kho: Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>