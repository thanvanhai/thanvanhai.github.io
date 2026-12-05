---
id: du-bao-va-nhu-cau
title: "Dự báo & nhu cầu"
slug: /erp-nghiep-vu/ke-hoach/du-bao-va-nhu-cau
sidebar_position: 1010
description: "Nhu cầu đến từ đâu và được đưa vào MRP thế nào: nhu cầu độc lập và phụ thuộc, đơn bán, dự báo, tiêu hao dự báo bằng đơn thật để tránh đếm đôi, đo độ chính xác dự báo, và các truy vấn kiểm soát dữ liệu nhu cầu."
date: 2026-12-05
last_update:
  date: 2026-12-05
tags: [erp, ke-hoach, du-bao, nhu-cau, tieu-hao-du-bao]
---

# Dự báo & nhu cầu

MRP chỉ biết **mua gì, làm gì** khi nó biết **cần gì, khi nào**. Bài này nói về đầu vào đầu tiên của chuỗi: nhu cầu. Nó đến từ đơn bán thật, từ dự báo, từ hàng mẫu, từ chuyển kho, và từ chính MRP khi nổ BOM xuống tầng dưới. Hai lỗi kinh điển ở khâu này là **đếm đôi** (vừa tính dự báo vừa tính đơn thật cho cùng một nhu cầu) và **bỏ sót** (đơn đã hủy vẫn còn trong kế hoạch, hoặc nhu cầu nội bộ không ai nhập).

Bài này mô tả các loại nhu cầu, cách tiêu hao dự báo bằng đơn thật, và cách đo độ chính xác của dự báo. Thông số áp lên nhu cầu nằm ở [Thông số kế hoạch](./1000-thong-so-ke-hoach.md); thuật toán tính nhu cầu ròng nằm ở [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md).

## Nguyên lý (áp dụng mọi ERP)

1. **Dự báo và nhu cầu không làm thay đổi tồn kho và không tạo bút toán.** Chúng chỉ là dữ liệu đầu vào cho kế hoạch. Chỉ khi nhu cầu được đáp ứng bằng chứng từ thật (xuất kho, giao hàng) mới có tác động tới kho và kế toán.
2. **Có hai loại nhu cầu.** Nhu cầu độc lập (đơn bán, dự báo, hàng mẫu, bảo hành, chuyển kho) do con người nhập vào hoặc phát sinh từ bên ngoài. Nhu cầu phụ thuộc (nguyên vật liệu, bán thành phẩm) do MRP tự tính từ BOM của mã cha. **Không nhập tay nhu cầu cho mã phụ thuộc** nếu đã nổ BOM từ mã cha, vì sẽ bị tính hai lần.
3. **Đơn thật có độ tin cậy cao hơn dự báo; dự báo chỉ lấp phần chưa có đơn.** Vì thế khi đơn thật đến, nó phải **tiêu hao** (trừ vào) dự báo cùng kỳ. Không tiêu hao thì nhu cầu bị đếm đôi và MRP đề xuất mua dư.
4. **Dự báo đặt ở cấp nào thì chính xác ở cấp đó.** Dự báo cho họ sản phẩm thường chính xác hơn dự báo từng mã; dự báo từng mã lẻ thường sai. Doanh nghiệp hay dự báo ở cấp họ rồi chia xuống mã theo tỷ lệ (planning BOM).
5. **Dự báo luôn sai, vấn đề là sai bao nhiêu và lệch về phía nào.** Phải đo sai số và xu hướng lệch (quá cao hay quá thấp) để điều chỉnh; dự báo không đo thì không cải thiện được.
6. **Ngày của nhu cầu là ngày cần hàng, không phải ngày nhập đơn.** Dùng ngày khách yêu cầu hay ngày đã hứa giao là một lựa chọn phải thống nhất; chọn sai thì toàn bộ lùi ngày bị lệch.
7. **Nhu cầu hết hiệu lực phải được gỡ khỏi kế hoạch.** Đơn hủy, đơn đã giao xong, dự báo kỳ cũ chưa tiêu hao hết: nếu còn nằm đó, MRP vẫn mua cho nhu cầu không tồn tại.
8. **Chiến lược đáp ứng quyết định cách dùng dự báo.** Làm theo kho (make-to-stock) dựa nhiều vào dự báo; làm theo đơn (make-to-order) gần như chỉ dựa vào đơn thật; lắp theo đơn (assemble-to-order) dự báo cho linh kiện chung và lắp khi có đơn.

### Thuật ngữ cần nắm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **Nhu cầu độc lập (independent demand)** | Nhu cầu từ bên ngoài: đơn bán, dự báo, hàng mẫu, bảo hành |
| **Nhu cầu phụ thuộc (dependent demand)** | Nhu cầu do MRP tính từ BOM của mã cha |
| **Dự báo (forecast)** | Ước lượng nhu cầu tương lai theo kỳ, chưa có đơn |
| **Tiêu hao dự báo (forecast consumption)** | Đơn thật trừ dần vào dự báo cùng kỳ |
| **Cửa sổ tiêu hao** | Số kỳ trước hoặc sau mà đơn thật được phép trừ vào dự báo |
| **Nhu cầu gộp (gross requirement)** | Tổng nhu cầu sau tiêu hao, chưa trừ tồn |
| **Planning BOM (BOM kế hoạch)** | BOM chỉ dùng để chia dự báo họ sản phẩm xuống từng mã theo tỷ lệ |
| **WAPE / MAPE** | Chỉ số sai số dự báo theo phần trăm |
| **Bias (độ lệch)** | Xu hướng dự báo luôn cao hoặc luôn thấp hơn thực tế |
| **Make-to-stock / Make-to-order** | Làm sẵn dựa trên dự báo / chỉ làm khi có đơn |

### Các nguồn nhu cầu

| Nguồn | Loại | Ghi chú |
|---|---|---|
| **Đơn bán (SO) đã xác nhận** | Độc lập | Nguồn tin cậy nhất; chỉ lấy đơn đã duyệt, chưa hủy, chưa giao hết |
| **Dự báo bán hàng** | Độc lập | Lấp phần chưa có đơn; phải được tiêu hao bằng đơn thật |
| **Hàng mẫu, khuyến mại, bảo hành** | Độc lập | Hay bị quên vì không đi qua SO thông thường |
| **Chuyển kho giữa các nhà máy** | Độc lập (với kho xuất) | Nhu cầu của kho xuất, nguồn cung của kho nhập |
| **Vật tư bảo trì, tiêu hao nội bộ** | Độc lập | Chỉ tính nếu mã tham gia kế hoạch |
| **Nổ BOM từ đề xuất của mã cha** | Phụ thuộc | Do MRP tự sinh; không nhập tay |

## 1. Luồng vận hành

```mermaid
flowchart TB
    SO["Đơn bán đã xác nhận"] --> IND
    FC["Dự báo bán hàng<br/>theo kỳ, theo phiên bản"] --> CON
    OTH["Hàng mẫu, bảo hành,<br/>chuyển kho, nội bộ"] --> IND
    SO --> CON["1. Tiêu hao dự báo<br/>đơn thật trừ vào dự báo cùng kỳ"]
    CON --> REM["Dự báo còn lại"]
    REM --> IND["2. Nhu cầu độc lập<br/>= đơn thật + dự báo còn lại + khác"]
    IND --> GROSS["3. Nhu cầu gộp theo mã, theo ngày"]
    GROSS --> MRP["4. MRP: nhu cầu ròng, cỡ lô, lead time<br/>rồi nổ BOM thành nhu cầu phụ thuộc"]
    MRP -.->|"độ chính xác dự báo<br/>quay lại điều chỉnh"| FC
```

**Đọc sơ đồ:** điểm quan trọng nhất là bước 1. Đơn thật vừa là nhu cầu, vừa là thứ làm **giảm** phần dự báo còn lại; bỏ bước này thì kế hoạch đếm đôi.

### Ví dụ có số: tiêu hao dự báo

**Dữ liệu.** Mã thành phẩm **A** dự báo 100 cái mỗi tuần cho W1 đến W4. Đơn bán đã xác nhận theo tuần giao:

| | W1 | W2 | W3 | W4 | Tổng |
|---|---|---|---|---|---|
| Dự báo | 100 | 100 | 100 | 100 | 400 |
| Đơn bán thật | 130 | 60 | 20 | 0 | 210 |

**Cách sai: cộng thẳng đơn thật và dự báo (không tiêu hao).**

| | W1 | W2 | W3 | W4 | Tổng |
|---|---|---|---|---|---|
| Nhu cầu = dự báo + đơn | 230 | 160 | 120 | 100 | **610** |

Nhu cầu bị thổi lên 610 trong khi dự báo cả giai đoạn chỉ 400 và đơn thật đã có 210 trong số đó. MRP sẽ đề xuất mua cho phần đếm đôi.

**Cách đúng 1: tiêu hao trong cùng kỳ.** Dự báo còn lại mỗi tuần = max(0, dự báo − đơn thật); nhu cầu = đơn thật + dự báo còn lại.

| | W1 | W2 | W3 | W4 | Tổng |
|---|---|---|---|---|---|
| Dự báo còn lại | 0 (đơn vượt 30) | 40 | 80 | 100 | 220 |
| **Nhu cầu gộp** | **130** | **100** | **100** | **100** | **430** |

Nhu cầu tuần W1 là 130 (đơn thật vượt dự báo), các tuần còn lại giữ ở mức 100. Tổng 430 hợp lý hơn nhiều so với 610.

**Cách đúng 2: tiêu hao tiến một kỳ.** Phần đơn W1 vượt dự báo (30 cái) được trừ tiếp vào dự báo W2, vì khách thường đặt sớm hơn dự kiến:

| | W1 | W2 | W3 | W4 | Tổng |
|---|---|---|---|---|---|
| Dự báo còn lại | 0 | 100 − 30 − 60 = 10 | 80 | 100 | 190 |
| **Nhu cầu gộp** | **130** | **60 + 10 = 70** | **20 + 80 = 100** | **100** | **400** |

Tổng nhu cầu bằng đúng tổng dự báo 400: đơn thật chỉ **thay thế** một phần dự báo, không cộng thêm. Cách này hợp với mặt hàng khách hay đặt sớm hơn hoặc muộn hơn một chút so với kỳ dự báo.

**Kết luận của ví dụ:** cùng dữ liệu, ba cách cho ba tổng khác nhau (610, 430, 400). Phải **chọn một quy tắc, ghi rõ vào tài liệu thiết lập, và áp dụng nhất quán**. Quy tắc nào cũng tốt hơn việc không có quy tắc.

### Đo độ chính xác dự báo

Sau khi kỳ kết thúc, so dự báo với **nhu cầu thực tế** (không phải đơn đã có trước đó). Ví dụ mã A, bốn tuần:

| | W1 | W2 | W3 | W4 | Tổng |
|---|---|---|---|---|---|
| Dự báo | 100 | 100 | 100 | 100 | 400 |
| Thực tế | 120 | 80 | 95 | 110 | 405 |
| Sai số tuyệt đối | 20 | 20 | 5 | 10 | **55** |
| Dự báo trừ thực tế | −20 | +20 | +5 | −10 | **−5** |

```
WAPE = tổng sai số tuyệt đối / tổng thực tế = 55 / 405 ≈ 13,6%
Bias = tổng (dự báo − thực tế)               = −5   (hơi thấp, rất nhỏ)
```

WAPE 13,6% nghĩa là dự báo lệch trung bình khoảng 14% so với thực tế. Bias gần 0 nghĩa là dự báo không lệch một phía. Nếu bias luôn âm đáng kể thì dự báo luôn thấp, dẫn tới thiếu hàng; luôn dương thì tồn dư. Báo cáo sai số theo mã nằm ở [Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md).

## 2. Ai làm gì ở module nào

| Bước | Hoạch định | Kinh doanh | Kho | Kỹ thuật / Sản xuất | Thu mua | Kế toán |
|---|---|---|---|---|---|---|
| Nhập và xác nhận SO | Đọc | ✅ | — | — | — | — |
| Lập dự báo bán hàng | Tổng hợp, chốt | ✅ cung cấp và giải trình | — | — | — | — |
| Duy trì tỷ lệ chia dự báo (planning BOM) | ✅ | Xác nhận tỷ lệ | — | Xác nhận cấu hình | — | — |
| Nhập hàng mẫu, bảo hành, nhu cầu nội bộ | ✅ | ✅ nguồn yêu cầu | Yêu cầu vật tư | Yêu cầu vật tư | — | — |
| Chốt phiên bản dự báo đưa vào MRP | ✅ | Đồng ý | — | — | — | — |
| Hủy, đóng SO và dự báo hết hạn | ✅ rà soát | ✅ hủy SO | — | — | — | — |
| Đo sai số dự báo, báo cáo | ✅ | Đọc, giải trình | — | — | — | — |
| Đánh giá hàng tồn dư do dự báo cao | Đọc | — | — | — | — | ✅ |

**Ranh giới cốt lõi:** **Kinh doanh sở hữu dự báo và SO** vì họ hiểu thị trường, còn **Hoạch định chốt và đưa vào MRP**. Người nhập dự báo không tự chạy MRP trên dự báo của chính mình mà không có bước chốt phiên bản; dự báo phải có người chịu trách nhiệm về số liệu. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 3. Hạch toán

Dự báo và nhu cầu **không tạo bút toán**. Ngay cả đơn bán (SO) cũng chỉ là cam kết, chưa phải nghiệp vụ ghi sổ.

| Sự kiện | Có bút toán? |
|---|---|
| Nhập, sửa, hủy dự báo | Không |
| Nhập SO, xác nhận SO | Không (cam kết bán, chưa phải doanh thu) |
| Tiêu hao dự báo bằng SO | Không |
| Xuất kho giao hàng, ghi nhận doanh thu | **Có**, thuộc khối Kho và Bán hàng |

Dù không có bút toán, dự báo lệch gây hậu quả tài chính. Dự báo quá cao dẫn tới mua và làm dư, hàng tồn nằm kho, có thể phải lập dự phòng giảm giá hàng tồn kho khi tồn quá hạn hoặc lỗi thời. Dự báo quá thấp dẫn tới thiếu hàng, mất đơn, phí giao gấp. Bút toán thật nằm ở [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md).

## 4. Điểm chạm & rủi ro

- **SO, giữ hàng và cam kết giao**: [Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)
- **Tồn hiện có và hàng đang giữ**: [Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)
- **Thông số áp lên nhu cầu (lead time, tồn an toàn, vùng đóng băng)**: [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- **Thuật toán dùng nhu cầu gộp**: [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- **BOM dùng để nổ nhu cầu phụ thuộc**: [Tổng quan Sản xuất](../4-san-xuat/0000-tong-quan-san-xuat.md)
- **Mã hàng và quy đổi đơn vị**: [Nguyên lý quy đổi UOM](../0-nen-tang/3020-nguyen-ly-quy-doi-uom.md)

**Rủi ro chính:**

- **Đếm đôi**: dự báo và đơn thật cộng dồn mà không tiêu hao, MRP mua dư.
- **Dự báo cho cả mã cha lẫn mã con**: mã con vừa có dự báo riêng vừa được nổ BOM từ mã cha.
- **SO đã hủy hoặc đã đóng vẫn còn nhu cầu mở**: MRP mua cho đơn không còn.
- **Dự báo kỳ cũ không bị dọn**: nhu cầu quá khứ nằm lại trong kế hoạch.
- **Chọn sai ngày nhu cầu**: dùng ngày nhập đơn thay vì ngày cần hàng, lùi ngày bị lệch.
- **Nhu cầu nội bộ không ai nhập**: hàng mẫu, bảo hành làm tồn thực tế thấp hơn kế hoạch tưởng.
- **Dự báo luôn lệch một phía**: không ai đo bias nên không ai sửa.
- **UOM của dự báo lệch UOM của kho**: dự báo theo thùng, kho tính theo cái.

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ

| Khái niệm | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| Nhập dự báo | MRP Forecast: `MRP_FORECAST_DESIGNATORS`, `MRP_FORECAST_DATES`, `MRP_FORECAST_ITEMS`* | Forecast Entry / Forecast Maintenance* | Planned Independent Requirements (PIR), giao dịch MD61*; bảng `PBIM`, `PBED`* | Lập kế hoạch dự báo trong Master Production Schedule (bản Enterprise)*; báo cáo Forecasted trên sản phẩm* |
| Đơn bán làm nhu cầu | `OE_ORDER_LINES_ALL` (qua demand interface)* | `OrderDtl` / `OrderRel`* | `VBBE` (sales requirements)*, `VBAP`* | `sale.order.line`, `stock.move`* |
| Tiêu hao dự báo | Forecast consumption trong tùy chọn kế hoạch (consume, forward/backward days)* | Forecast consumption trong MRP*; cần kiểm chứng* | Consumption mode, backward/forward consumption period trong MRP group*; planning strategy 40, 50* | MPS tính phần còn lại theo đơn đã xác nhận*; kiểm chứng trên bản đang dùng* |
| Chiến lược đáp ứng | Planning method, ATO/MTO của mã* | Make-to-stock / Make-to-order theo mã và dòng đơn* | Planning strategy: 10 (làm theo kho), 20 (theo đơn), 40, 50*, trên `MARC-STRGP`* | Route Make To Order / Replenish on Order* |
| BOM kế hoạch (chia dự báo) | Planning Bill (loại BOM Planning)* | Phantom hoặc planning BOM*; kiểm chứng* | Planning material, planning BOM*; nhóm biến thể* | BOM kiểu Kit hoặc Phantom*; kiểm chứng* |
| Phiên bản dự báo | Forecast set / designator* | Forecast ID hoặc tên bộ dự báo* | PIR version `PBIM-VERSB`*, active/inactive* | Không có phiên bản chuẩn; lưu theo kỳ trong MPS* |
| Hàng mẫu, nhu cầu thủ công | Manual Demand (MDS entry)* | Nhu cầu nhập tay trong Part Requirements* | Manual reservation, `RESB`* | Move nội bộ hoặc điều chỉnh tồn* |

**Lưu ý Odoo:** dự báo ở mức chuẩn khá cơ bản; tiêu hao dự báo bằng đơn thật và phiên bản dự báo không đầy đủ như SAP hoặc Oracle. Doanh nghiệp cần dự báo nghiêm túc nên kiểm chứng kỹ hoặc tích hợp công cụ dự báo bên ngoài.

### B. Hệ thống tự xây: thiết kế tối thiểu

```sql
CREATE TABLE MRP_Forecast (
    Forecast_ID    BIGINT IDENTITY PRIMARY KEY,
    Version_Code   VARCHAR(20) NOT NULL,         -- phiên bản dự báo, không ghi đè
    Item_ID        VARCHAR(50) NOT NULL,
    Site_ID        VARCHAR(20) NOT NULL,
    Period_Start   DATE NOT NULL,
    Qty            DECIMAL(18,4) NOT NULL,
    Is_Active      BIT NOT NULL DEFAULT 0,       -- chỉ một phiên bản active cho mỗi mã
    Created_By     VARCHAR(50) NOT NULL,
    Approved_By    VARCHAR(50) NULL,
    Created_At     DATETIME2 NOT NULL DEFAULT SYSDATETIME()
);

CREATE TABLE MRP_Demand (
    Demand_ID     BIGINT IDENTITY PRIMARY KEY,
    Item_ID       VARCHAR(50) NOT NULL,
    Site_ID       VARCHAR(20) NOT NULL,
    Demand_Type   CHAR(1) NOT NULL,              -- S = đơn bán, F = dự báo còn lại, M = hàng mẫu/nội bộ, T = chuyển kho
    Source_Doc    VARCHAR(30) NULL,              -- số SO hoặc số phiếu
    Need_Date     DATE NOT NULL,                 -- ngày cần hàng
    Qty           DECIMAL(18,4) NOT NULL,
    Consumed_Qty  DECIMAL(18,4) NOT NULL DEFAULT 0,  -- phần dự báo đã bị đơn thật tiêu hao
    Status        VARCHAR(12) NOT NULL           -- OPEN | CLOSED | CANCELLED
);

CREATE TABLE MRP_Demand_History (
    Item_ID     VARCHAR(50) NOT NULL,
    Site_ID     VARCHAR(20) NOT NULL,
    Week_Start  DATE NOT NULL,
    Qty         DECIMAL(18,4) NOT NULL,          -- nhu cầu thực tế đã xảy ra
    PRIMARY KEY (Item_ID, Site_ID, Week_Start)
);
```

Năm ràng buộc bắt buộc:

1. **Dự báo có phiên bản, không ghi đè.** Mỗi lần điều chỉnh tạo phiên bản mới; chỉ một phiên bản `Is_Active = 1` cho mỗi mã và kỳ.
2. **`Consumed_Qty` không âm và không vượt `Qty` dự báo của kỳ.**
3. **Khi SO bị hủy hoặc đóng, nhu cầu tương ứng chuyển `CANCELLED` hoặc `CLOSED` ngay**, và phần dự báo đã bị tiêu hao được hoàn lại.
4. **Không nhập nhu cầu độc lập cho mã đã nhận nhu cầu phụ thuộc từ BOM** (trừ phụ tùng bán riêng), để tránh đếm đôi.
5. **Người lập dự báo khác người duyệt (`Created_By` khác `Approved_By`) trước khi `Is_Active = 1`.**

### C. Truy vấn kiểm soát

**Nhu cầu đơn bán còn mở nhưng SO đã hủy hoặc đã đóng:**

```sql
SELECT d.Demand_ID, d.Item_ID, d.Source_Doc, d.Need_Date, d.Qty, h.Status AS SO_Status
FROM MRP_Demand d
JOIN SO_Header h ON h.SO_No = d.Source_Doc
WHERE d.Demand_Type = 'S'
  AND d.Status = 'OPEN'
  AND h.Status IN ('CANCELLED', 'CLOSED');
```

**Nhu cầu mở có ngày cần hàng đã rơi vào quá khứ (đơn trễ hoặc dữ liệu bẩn):**

```sql
SELECT Item_ID, Demand_Type, Source_Doc, Need_Date, Qty,
       DATEDIFF(DAY, Need_Date, CAST(GETDATE() AS DATE)) AS Days_Overdue
FROM MRP_Demand
WHERE Status = 'OPEN'
  AND Need_Date < CAST(GETDATE() AS DATE)
ORDER BY Days_Overdue DESC;
```

**Mã vừa có dự báo riêng vừa là mã con trong BOM (nguy cơ đếm đôi):**

```sql
SELECT DISTINCT f.Item_ID
FROM MRP_Forecast f
WHERE f.Is_Active = 1
  AND EXISTS (SELECT 1 FROM BOM_Line b WHERE b.Child_Item = f.Item_ID);
```

**Dự báo kỳ đã qua mà phiên bản vẫn đang active (chưa dọn):**

```sql
SELECT Item_ID, Site_ID, Period_Start, Qty, Version_Code
FROM MRP_Forecast
WHERE Is_Active = 1
  AND Period_Start < DATEADD(DAY, -7, CAST(GETDATE() AS DATE));
```

**Độ chính xác dự báo 8 tuần gần nhất theo mã (WAPE và bias):**

```sql
SELECT f.Item_ID,
       SUM(ABS(f.Qty - ISNULL(h.Qty, 0))) * 100.0 / NULLIF(SUM(ISNULL(h.Qty, 0)), 0) AS WAPE_Pct,
       SUM(f.Qty - ISNULL(h.Qty, 0)) AS Bias
FROM MRP_Forecast f
LEFT JOIN MRP_Demand_History h
       ON h.Item_ID = f.Item_ID AND h.Site_ID = f.Site_ID AND h.Week_Start = f.Period_Start
WHERE f.Version_Code = (SELECT MAX(Version_Code) FROM MRP_Forecast WHERE Is_Active = 1)
  AND f.Period_Start >= DATEADD(WEEK, -8, CAST(GETDATE() AS DATE))
  AND f.Period_Start < CAST(GETDATE() AS DATE)
GROUP BY f.Item_ID
ORDER BY WAPE_Pct DESC;
```

## 6. Bẫy thực chiến & Checklist

| # | Bẫy | Triệu chứng | Cách phòng tránh |
|---|---|---|---|
| 1 | Không tiêu hao dự báo | Nhu cầu cao gấp 1,5 đến 2 lần thực tế, mua dư liên tục | Bật tiêu hao; chọn và ghi rõ quy tắc cửa sổ tiêu hao |
| 2 | Dự báo cả mã cha lẫn mã con | Vật tư tính hai lần, một lần từ dự báo riêng, một lần từ nổ BOM | Chỉ dự báo ở cấp độc lập; ràng buộc và truy vấn kiểm tra |
| 3 | SO hủy mà nhu cầu còn | MRP vẫn đề xuất mua cho đơn đã hủy | Hủy SO phải đồng bộ xóa nhu cầu; truy vấn đối chiếu hằng ngày |
| 4 | Dự báo kỳ cũ không dọn | Nhu cầu quá khứ nằm lại, tồn dự kiến âm giả | Đóng kỳ định kỳ; cảnh báo dự báo quá hạn |
| 5 | Dùng ngày nhập đơn làm ngày nhu cầu | Đề xuất sớm hoặc trễ so với nhu cầu thật | Thống nhất dùng ngày cần hàng hoặc ngày hứa giao |
| 6 | Quên nhu cầu nội bộ | Hàng mẫu, bảo hành làm tồn thực tế hụt so với kế hoạch | Có kênh nhập nhu cầu phi SO, có người chịu trách nhiệm |
| 7 | Dự báo ghi đè, không phiên bản | Không giải thích được vì sao kế hoạch tuần này khác tuần trước | Phiên bản dự báo, chỉ một bản active, lưu lịch sử |
| 8 | Không đo sai số dự báo | Dự báo luôn lệch một phía mà không ai biết | Báo cáo WAPE và bias hằng tháng theo nhóm mã |
| 9 | Dự báo ở cấp mã lẻ | Sai số rất lớn ở mã nhu cầu thất thường | Dự báo cấp họ rồi chia bằng planning BOM |
| 10 | UOM dự báo lệch UOM kho | Dự báo theo thùng, MRP hiểu theo cái, lệch gấp bội | Khai UOM dự báo, kiểm tra quy đổi trước khi nạp |

**Checklist trước go-live:**

- [ ] Đã xác định mỗi nhóm mã dùng chiến lược nào: làm theo kho, theo đơn, hay lắp theo đơn.
- [ ] Quy tắc tiêu hao dự báo (cửa sổ, hướng) đã chọn, ghi tài liệu và cấu hình.
- [ ] Không còn mã vừa có dự báo riêng vừa nhận nhu cầu từ nổ BOM (đã chạy truy vấn kiểm tra).
- [ ] Ngày nhu cầu thống nhất là ngày cần hàng hoặc ngày hứa giao, không phải ngày nhập đơn.
- [ ] Chỉ SO đã xác nhận mới tạo nhu cầu; SO hủy và đóng đồng bộ gỡ nhu cầu.
- [ ] Có kênh nhập nhu cầu hàng mẫu, bảo hành, nội bộ và người chịu trách nhiệm.
- [ ] Dự báo có phiên bản, người duyệt khác người lập, chỉ một phiên bản active.
- [ ] UOM dự báo khớp UOM kho và đã kiểm tra quy đổi.
- [ ] Có quy trình dọn dự báo và nhu cầu hết hạn định kỳ.
- [ ] Có báo cáo WAPE và bias theo nhóm mã, có người rà hằng tháng.
- [ ] Đã chạy thử với dữ liệu mẫu và so tổng nhu cầu với tính tay (ví dụ mã A ở mục 1: 430 hoặc 400 tùy quy tắc).

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- [Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md)
- [Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md)
- [Bán hàng: Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)
- [Kho: Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>