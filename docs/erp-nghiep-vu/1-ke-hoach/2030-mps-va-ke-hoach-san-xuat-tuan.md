---
id: mps-va-ke-hoach-san-xuat-tuan
title: "MPS & kế hoạch sản xuất theo tuần"
slug: /erp-nghiep-vu/ke-hoach/mps-va-ke-hoach-san-xuat-tuan
sidebar_position: 2030
description: "MPS là tầng kế hoạch trên MRP: chọn chủng loại nào đưa vào kế hoạch, bảng theo gói thời gian tuần, chốt phiên bản MPS, giao diện MPS sang MRP, và ranh giới với lập lịch xưởng."
date: 2026-12-08
last_update:
  date: 2026-12-08
tags: [erp, ke-hoach, mps, ke-hoach-san-xuat, goi-thoi-gian]
---

# MPS & kế hoạch sản xuất theo tuần

MRP trả lời câu hỏi *"cần mua và làm gì"* nhưng nó nhận nhu cầu từ đâu? Với hàng làm theo kho, nhu cầu **không phải** đơn bán — đó là một quyết định của doanh nghiệp: tuần này làm bao nhiêu mã A, bao nhiêu mã B. Quyết định đó là **MPS (Master Production Schedule)**. Thiếu MPS, MRP vẫn chạy nhưng mỗi đơn mới lại làm đề xuất nhảy; có MPS, kế hoạch sản xuất được chốt ở tầng trên và MRP nổ xuống ổn định hơn nhiều.

Bài này chỉ nói **tầng kế hoạch**: chọn chủng loại, dựng bảng theo tuần, chốt phiên bản, đưa sang MRP. Cách xếp thứ tự lệnh trên chuyền, lập lịch theo giờ và máy là việc của điều độ xưởng — xem [Lệnh sản xuất & WIP](../4-san-xuat/2000-lenh-san-xuat-va-wip.md). Nguồn nhu cầu nằm ở [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md); thuật toán nổ BOM nằm ở [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md).

## Nguyên lý (áp dụng mọi ERP)

1. **MPS là tầng kế hoạch giữa dự báo và MRP.** Dự báo nói *thị trường muốn gì*; MPS nói *doanh nghiệp quyết định làm gì, khi nào*, có cân nhắc năng lực và chiến lược tồn; MRP nói *cần vật tư gì để làm được việc đó*.
2. **Không phải mọi mã đều lên MPS.** Chỉ mã được chọn mới có dòng MPS: thường là thành phẩm/nhóm sản phẩm quan trọng, mã giá trị cao (nhóm A), mã có cấu hình biến thể, hoặc mã đại diện cho cả một họ. Mã còn lại nhận nhu cầu trực tiếp vào MRP hoặc chạy min-max.
3. **MPS làm việc bằng gói thời gian (time bucket), không bằng ngày lẻ.** Cột là tuần (hoặc tháng), không phải từng ngày. Đây là điểm khác căn bản với MRP, nơi nhu cầu được đặt theo ngày cần.
4. **MPS là một cam kết, nên phải có phiên bản và người chốt.** MPS nháp bị sửa liên tục; MPS chốt là thứ MRP đọc vào. Không có bản chốt thì mỗi người đọc một con số khác nhau.
5. **Bảng MPS là một bảng tồn kho theo tuần.** Mỗi dòng có tồn đầu, nhu cầu trong tuần, lượng sản xuất dự kiến và tồn cuối. Tồn cuối tuần này là tồn đầu tuần sau — chuỗi này nối liền và tự kiểm tra được.
6. **Tổng sản xuất trong MPS phải cân bằng với tổng cầu trừ tồn.** Làm nhiều hơn để dư tồn, làm ít hơn thì thiếu; cả hai đều là quyết định có chủ đích, không phải sai số.
7. **MPS không thay thế MRP, nó là đầu vào của MRP.** Một MPS đã chốt trở thành nhu cầu gộp của mã MPS; MRP chạy tiếp từ đó để nổ xuống vật tư và bán thành phẩm.
8. **MPS là chỗ để "cân" mà chưa cần "xếp lịch".** Ở tầng này chỉ cần biết tổng giờ máy có vượt năng lực không (xem [Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md)); xếp lệnh nào chạy máy nào vào 8 giờ sáng thứ Ba là việc khác.

### Thuật ngữ cần nắm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **MPS (Master Production Schedule)** | Kế hoạch sản xuất chủ đạo theo gói thời gian cho các mã được chọn |
| **Mã MPS (MPS item)** | Mã hàng được đưa vào tầng kế hoạch chủ đạo |
| **Gói thời gian (time bucket)** | Đơn vị thời gian của một cột: thường là tuần hoặc tháng |
| **Dòng tồn kho dự kiến (projected available)** | Tồn cuối mỗi gói, tính bằng tồn đầu + sản xuất − nhu cầu |
| **Lượng sản xuất dự kiến (MPS quantity)** | Lượng doanh nghiệp quyết định sản xuất trong gói |
| **Chân trời kế hoạch MPS (MPS horizon)** | Số tuần MPS nhìn tới, thường bằng hoặc ngắn hơn chân trời MRP |
| **Vùng đóng băng MPS (MPS fence)** | Số tuần gần nhất MPS không được tự sửa, chỉ sửa có phê duyệt |
| **Phiên bản MPS (version)** | Bản nháp/chốt của MPS; chỉ bản chốt được MRP đọc |
| **Nhu cầu quyết định (planned order demand)** | Kết quả của MPS, trở thành nhu cầu gộp cho MRP |

### MPS và MRP khác nhau ở đâu

| Khía cạnh | MPS | MRP |
|---|---|---|
| Câu hỏi | Làm gì, bao nhiêu, tuần nào? | Cần mua/làm gì để thực hiện việc đó? |
| Đối tượng | Mã được chọn (thành phẩm, họ sản phẩm) | Mọi mã tham gia kế hoạch, mọi tầng BOM |
| Đơn vị thời gian | Gói (tuần, tháng) | Ngày cần hàng |
| Người quyết định | Kế hoạch sản xuất + Kinh doanh + Sản xuất | Hoạch định (với đề xuất) |
| Đầu ra | Lượng sản xuất theo tuần | Đề xuất mua, đề xuất làm, đề xuất dời |
| Cân nhắc năng lực | Có (RCCP sơ bộ) | Không (MRP giả định năng lực đủ) |
| Mức độ ràng buộc | Cam kết, cần chốt | Đề xuất, có thể đổi |

## 1. Luồng vận hành

```mermaid
flowchart TB
    FC["Dự báo đã tiêu hao<br/>theo tuần"] --> ITEM{"1. Chọn mã lên MPS<br/>nhóm A, họ sản phẩm, mã cấu hình"}
    SO["Đơn bán đã chốt"] --> ITEM
    ITEM --> TABLE["2. Dựng bảng MPS<br/>tồn đầu, cầu, sản xuất, tồn cuối"]
    TABLE --> LOAD{"3. Tổng giờ máy<br/>vượt năng lực?"}
    LOAD -->|Có| ADJ["Điều chỉnh lượng,<br/>dời tuần, hoặc tăng ca"]
    ADJ --> TABLE
    LOAD -->|Không| VER["4. Chốt phiên bản MPS<br/>người chốt khác người lập"]
    VER --> PUB["5. Công bố MPS<br/>làm nhu cầu của MRP"]
    PUB --> MRP["MRP nổ xuống<br/>vật tư, bán thành phẩm"]
    MRP -.->|"tồn thực tế<br/>lệch kế hoạch"| FC
```

**Đọc sơ đồ:** điểm quyết định ở bước 3 là chỗ MPS khác MRP. MPS cho phép người ta **quyết định** làm ít hơn nhu cầu (khi thiếu năng lực) và ghi nhận hệ quả vào tồn cuối, thay vì để hệ thống hứa một ngày giao không thể thực hiện.

### Ví dụ có số: bảng MPS bốn tuần

**Dữ liệu.** Mã **A** là mã MPS. Tồn đầu tuần W1: **50 cái**. Tồn an toàn: 20 cái. Dự báo và đơn bán đã tiêu hao (theo quy tắc tiêu hao cùng kỳ ở [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)):

| | W1 | W2 | W3 | W4 |
|---|---|---|---|---|
| Nhu cầu MPS (dự báo đã tiêu hao + đơn) | 40 | 45 | 60 | 35 |

**Bảng MPS đề xuất — lô sản xuất 50 cái (mẻ cố định của dây chuyền):**

| | W1 | W2 | W3 | W4 |
|---|---|---|---|---|
| Nhu cầu | 40 | 45 | 60 | 35 |
| Tồn đầu | 50 | 60 | 65 | 55 |
| Sản xuất (lượng MPS) | 50 | 50 | 50 | 0 |
| Tồn cuối | 60 | 65 | 55 | 20 |

Cách đọc: W1 cần 40, tồn đầu 50 đủ nhưng chỉ còn 10 (dưới tồn an toàn 20) → làm 50, tồn cuối 60. W2 cần 45, còn 15 → làm 50, tồn cuối 65. W3 cần 60, còn 5 → làm 50, tồn cuối 55. W4 cần 35, còn 20 → đúng tồn an toàn, không làm. **Tổng sản xuất 150, tổng cầu 180, tồn giảm 30 từ 50 xuống 20 — đúng bằng chênh lệch và đúng bằng phần xâm phạm tồn an toàn ban đầu.**

**Kiểm tra bằng tay:**

```
Tổng sản xuất = Tổng cầu + Tồn cuối − Tồn đầu
150           = 180 + 20 − 50
```

Đây là phép kiểm tra **bắt buộc** cho mọi bảng MPS: nếu đẳng thức không đúng thì có một dòng nhập sai.

**Khi năng lực không đủ.** Giả sử W3 xưởng chỉ làm được 40 cái chứ không phải 50. Ba lựa chọn, mỗi lựa chọn có hệ quả nhìn thấy trên bảng:

| Phương án | Thay đổi | Tồn cuối W3 | Tồn cuối W4 | Hệ quả |
|---|---|---|---|---|
| Dời 10 cái sang W2 | W2 làm 60, W3 làm 40 | 55 | 20 | W2 phải làm thêm 10 — kiểm tra năng lực W2 |
| Giảm W3 còn 40, bù ở W4 | W3 làm 40, W4 làm 10 | 45 | 20 | Đúng tồn an toàn, nhưng W4 phải chạy thêm một mẻ |
| Không bù, chấp nhận rủi ro | W3 làm 40, W4 làm 0 | 45 | **10** | Dưới tồn an toàn — phải báo Kinh doanh rủi ro giao |

Không có phương án nào "miễn phí": MPS không phải chỗ để làm cho bảng đẹp, nó là chỗ để **ghi nhận rủi ro bằng số**.

## 2. Ai làm gì ở module nào

| Bước | Hoạch định / Kế hoạch SX | Kinh doanh | Sản xuất | Thu mua | Kế toán |
|---|---|---|---|---|---|
| Chọn mã nào lên MPS | ✅ đề xuất | Góp ý theo thị trường | Góp ý theo khả năng làm | — | Cung cấp giá trị mã |
| Dựng bảng MPS, tính tồn cuối | ✅ sở hữu | Cung cấp đơn và dự báo | — | — | — |
| Cân năng lực sơ bộ (RCCP) cho MPS | ✅ tính | — | ✅ xác nhận năng lực thực tế | — | — |
| Quyết định khi năng lực thiếu | ✅ đề xuất | ✅ nếu phải hạ nhu cầu | ✅ nếu tăng ca/tăng ngày | Đọc | Đọc chi phí |
| Chốt phiên bản MPS | Trình | Đồng ý | ✅ xác nhận | Đọc | — |
| Công bố MPS cho MRP | ✅ thực thi | Đọc | Đọc | ✅ nhận nhu cầu qua MRP | — |
| Chỉnh MPS trong vùng đóng băng | ✅ có phê duyệt | — | ✅ đồng ý | — | — |

**Ranh giới cốt lõi:** người **lập** bảng MPS không tự **chốt**; chuyển từ nháp sang chốt phải có người khác duyệt và có xác nhận của Sản xuất về năng lực. Kế hoạch SX **không** tự phát hành lệnh sản xuất từ MPS — việc đó thuộc [Sản xuất](../4-san-xuat/0000-tong-quan-san-xuat.md) sau khi MRP đã đề xuất. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 3. Hạch toán

MPS **không tạo bút toán**. Nó là kế hoạch, không phải giao dịch.

| Sự kiện | Có bút toán? |
|---|---|
| Dựng bảng MPS, tính tồn cuối | Không |
| Chốt phiên bản MPS | Không |
| Công bố MPS, MRP nổ xuống | Không |
| Sản xuất thật, nhập thành phẩm | **Có**, thuộc khối Sản xuất và Kho |

MPS là nơi **vốn lưu động được quyết định trước khi có bút toán nào**: chọn làm nhiều hơn cầu → tồn tăng → vốn bị chôn, sau đó mới hiện lên trên sổ qua giá trị thành phẩm nhập kho. Ngược lại, MPS thấp hơn cầu nhưng không ai báo → thiếu hàng, mất doanh thu, và hệ quả nằm ở doanh thu chứ không ở sản xuất. Bút toán thật nằm ở [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md).

## 4. Điểm chạm & rủi ro

- **Nhu cầu đưa vào MPS (dự báo đã tiêu hao, đơn đã chốt)**: [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- **MPS là đầu vào của MRP**: [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- **Kiểm tra tổng giờ máy so với năng lực**: [Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md)
- **Năng lực, ca kíp, lịch nhà máy**: [Work Center & năng lực](../4-san-xuat/1000-work-center-va-nang-luc.md)
- **Thời gian công đoạn dùng để tính tải**: [Routing & công đoạn](../4-san-xuat/1020-routing-va-cong-doan.md)
- **BOM dùng khi MRP nổ xuống từ MPS**: [BOM & định mức](../4-san-xuat/1010-bom-va-dinh-muc.md)
- **Lập lịch và thứ tự lệnh trên xưởng**: [Lệnh sản xuất & WIP](../4-san-xuat/2000-lenh-san-xuat-va-wip.md)
- **Cam kết giao hàng cho khách theo MPS**: [Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)
- **Họp cân bằng cung cầu cấp công ty**: [S&OP & cân bằng cung cầu](./3010-s-op-va-can-bang-cung-cau.md)

**Rủi ro chính:**

- **Đưa quá nhiều mã lên MPS** — bảng MPS phình to, không ai đọc hết, kế hoạch mất tác dụng.
- **Đưa quá ít mã lên MPS** — mã quan trọng chạy trực tiếp từ đơn, kế hoạch nhảy mỗi lần có đơn mới.
- **Không chốt phiên bản** — mỗi người đọc một con số khác nhau, MRP chạy trên MPS nháp.
- **Bảng MPS không cân bằng** — tổng sản xuất không khớp tổng cầu, tồn cuối vô lý mà không ai kiểm tra.
- **MPS không cân năng lực** — bảng đẹp nhưng không làm được, MRP sinh đề xuất cho một kế hoạch bất khả thi.
- **Vùng đóng băng MPS không có** — sửa MPS sát ngày khiến xưởng đổi kế hoạch liên tục.
- **Dùng gói thời gian MPS để điều độ** — cố gắng xếp lệnh theo giờ trong một bảng theo tuần, gây nhầm lẫn và trùng việc với điều độ xưởng.
- **Mã MPS và mã con lệch nhau** — BOM đổi nhưng MPS vẫn tính theo cấu trúc cũ, tồn cuối sai.

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ

| Khái niệm | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| Chọn mã MPS | Planner / MPS item, `MRP_PLANNING_CODE`* | Cờ MPS trên `Erp.PartPlant`*; kiểm chứng* | Material type `FERT` + MPS indicator, `MARC-SERVP`* | Bật "Master Production Schedule" trên sản phẩm (bản Enterprise)* |
| Bảng MPS theo gói | MPS Workbench* | MPS Entry* | MD40 / MD41 (MPS), gói `MARC-PERKZ`* | MPS report, cột theo tuần* |
| Gói thời gian | Bucket trong MPS* | Bucket của MPS* | `MARC-PERKZ` (period indicator)* | Tuần của MPS* |
| Chốt phiên bản | Plan name / snapshot MPS* | Snapshot hoặc công bố MPS* | Version MPS*, snapshot BC* | Không có chuẩn; lưu theo bản* |
| Nhu cầu từ MPS vào MRP | Demand interface* | `PartDtl` sinh từ MPS* | Planned order → `PLAF`/`VBBE`* | Replenishment đọc MPS* |
| Vùng đóng băng MPS | MPS time fence* | Time fence MPS* | Planning time fence `MARC-FXHOR`* | Không có chuẩn* |
| Kiểm tra năng lực sơ bộ (RCCP) | Rough-cut Capacity Planning* | Capacity Planning / APS* | MPS → capacity planning, CM01/CM21* | Không có chuẩn* |

**Lưu ý Odoo:** MPS nằm ở bản Enterprise và ít tính năng hơn SAP/Oracle (thiếu version chốt và RCCP đầy đủ). Với doanh nghiệp cần MPS nghiêm túc, phải bổ sung báo cáo hoặc làm theo bảng ngoài rồi đẩy vào.

### B. Hệ thống tự xây: thiết kế tối thiểu

```sql
-- 1. Khai mã nào lên MPS
ALTER TABLE MRP_Item_Plan ADD
    Is_MPS_Item     BIT NOT NULL DEFAULT 0,
    MPS_Bucket      VARCHAR(10) NULL,        -- WEEK | MONTH
    MPS_Fence_Weeks INT NOT NULL DEFAULT 2;

-- 2. Phiên bản MPS (nháp / chốt), lưu lịch sử, không ghi đè
CREATE TABLE MPS_Version (
    Version_ID    BIGINT IDENTITY PRIMARY KEY,
    Horizon_Start DATE NOT NULL,             -- tuần đầu của chân trời
    Horizon_Weeks INT NOT NULL,
    Status        VARCHAR(12) NOT NULL,      -- DRAFT | APPROVED | SUPERSEDED
    Created_By    VARCHAR(50) NOT NULL,
    Approved_By   VARCHAR(50) NULL,
    Approved_At   DATETIME2 NULL,
    CONSTRAINT CK_MPS_Ver CHECK (Status <> 'APPROVED'
                                 OR (Approved_By IS NOT NULL AND Approved_By <> Created_By))
);

-- 3. Dòng MPS: mỗi mã, mỗi tuần
CREATE TABLE MPS_Line (
    Version_ID      BIGINT NOT NULL REFERENCES MPS_Version(Version_ID),
    Item_ID         VARCHAR(50) NOT NULL,
    Site_ID         VARCHAR(20) NOT NULL,
    Bucket_Start    DATE NOT NULL,
    Demand_Qty      DECIMAL(18,4) NOT NULL DEFAULT 0,   -- cầu đã tiêu hao
    MPS_Qty         DECIMAL(18,4) NOT NULL DEFAULT 0,   -- quyết định sản xuất
    Opening_Qty     DECIMAL(18,4) NOT NULL,
    Closing_Qty     DECIMAL(18,4) NOT NULL,
    Is_Frozen       BIT NOT NULL DEFAULT 0,
    PRIMARY KEY (Version_ID, Item_ID, Site_ID, Bucket_Start)
);
```

Năm ràng buộc bắt buộc:

1. **`MPS_Qty` chỉ dòng của bản `DRAFT` được sửa; bản `APPROVED` là bất biến.** Muốn sửa, tạo bản mới.
2. **`Closing_Qty = Opening_Qty + MPS_Qty − Demand_Qty`**; kiểm tra ở tầng dịch vụ hoặc bằng `CHECK` trên cột sinh.
3. **`Opening_Qty` của gói n phải bằng `Closing_Qty` của gói n−1** trong cùng phiên bản và cùng mã.
4. **Thay đổi `MPS_Qty` trong vùng đóng băng (`Is_Frozen = 1`) phải có lý do và người duyệt khác người sửa.**
5. **MRP chỉ đọc các dòng `Status = 'APPROVED'`.**

### C. Truy vấn kiểm soát

**Bảng MPS không cân bằng (tổng sản xuất khác tổng cầu cộng chênh tồn):**

```sql
SELECT l.Item_ID, l.Site_ID,
       SUM(l.MPS_Qty)                       AS Tong_San_Xuat,
       SUM(l.Demand_Qty)                    AS Tong_Cau,
       SUM(l.Closing_Qty) - SUM(l.Opening_Qty) AS Chenh_Ton
FROM MPS_Line l
JOIN MPS_Version v ON v.Version_ID = l.Version_ID AND v.Status = 'APPROVED'
GROUP BY l.Item_ID, l.Site_ID
HAVING ABS(SUM(l.MPS_Qty) - (SUM(l.Demand_Qty) + SUM(l.Closing_Qty) - SUM(l.Opening_Qty))) > 0.0001;
```

**Tồn cuối dưới tồn an toàn ở bất kỳ tuần nào (phải báo hoặc phải quyết định):**

```sql
SELECT l.Item_ID, l.Bucket_Start, l.Closing_Qty, p.Safety_Stock
FROM MPS_Line l
JOIN MPS_Version v ON v.Version_ID = l.Version_ID AND v.Status = 'APPROVED'
JOIN MRP_Item_Plan p ON p.Item_ID = l.Item_ID AND p.Site_ID = l.Site_ID
WHERE l.Closing_Qty < p.Safety_Stock
ORDER BY l.Item_ID, l.Bucket_Start;
```

**Tồn cuối vượt quá nhiều tuần cầu (dấu hiệu làm dư trong MPS):**

```sql
SELECT l.Item_ID, l.Bucket_Start, l.Closing_Qty,
       l.Closing_Qty / NULLIF(l.Demand_Qty, 0) AS So_Tuan_Ton
FROM MPS_Line l
JOIN MPS_Version v ON v.Version_ID = l.Version_ID AND v.Status = 'APPROVED'
WHERE l.Demand_Qty > 0
  AND l.Closing_Qty > 4 * l.Demand_Qty
ORDER BY So_Tuan_Ton DESC;
```

**Mã lên MPS nhưng thiếu ngày chốt / cả hai phiên bản đều cùng mã đang mở (bị chồng):**

```sql
SELECT DISTINCT l.Item_ID, l.Site_ID, v.Version_ID, v.Status
FROM MPS_Line l
JOIN MPS_Version v ON v.Version_ID = l.Version_ID
WHERE v.Status IN ('DRAFT', 'APPROVED')
  AND l.Item_ID IN (
      SELECT Item_ID FROM MPS_Line ml
      JOIN MPS_Version mv ON mv.Version_ID = ml.Version_ID AND mv.Status = 'APPROVED'
  )
ORDER BY l.Item_ID, v.Status DESC;
```

**MPS sửa trong vùng đóng băng mà không có người duyệt:**

```sql
SELECT l.Item_ID, l.Bucket_Start, l.MPS_Qty, v.Version_ID, v.Created_By, v.Approved_By
FROM MPS_Line l
JOIN MPS_Version v ON v.Version_ID = l.Version_ID
WHERE l.Is_Frozen = 1
  AND v.Status = 'APPROVED'
  AND v.Approved_By IS NULL;
```

## 6. Bẫy thực chiến & Checklist

| # | Bẫy | Triệu chứng | Cách phòng tránh |
|---|---|---|---|
| 1 | Mọi mã đều lên MPS | Bảng hàng chục nghìn dòng, không ai đọc | Chỉ chọn mã A, họ sản phẩm, mã cấu hình; ghi lý do chọn |
| 2 | Không có phiên bản chốt | Mỗi người thấy một con số, MRP chạy trên bản nháp | Phiên bản MPS, chỉ bản APPROVED vào MRP |
| 3 | Bảng MPS không cân bằng | Tổng sản xuất khác tổng cầu, tồn cuối vô lý | Truy vấn kiểm tra tổng; nhập bằng công thức |
| 4 | Sửa MPS sát ngày | Xưởng đổi kế hoạch liên tục, lãng phí setup | Vùng đóng băng MPS + phê duyệt |
| 5 | MPS không cân năng lực | Bảng đẹp nhưng không làm được | RCCP sơ bộ: tổng giờ máy theo tuần |
| 6 | Dùng gói MPS để điều độ | Cố xếp lệnh theo giờ trong bảng theo tuần | Tách tầng: MPS theo tuần, điều độ theo giờ ở xưởng |
| 7 | MPS ôm cả nhu cầu chưa có đơn | Làm dư, tồn tăng mà không ai quyết định | Chỉ đưa nhu cầu dự báo đã tiêu hao và đơn chốt |
| 8 | Không kiểm tra tồn an toàn trong bảng | Tồn cuối âm hoặc dưới an toàn mà không ai thấy | Cột tồn cuối hiển thị cảnh báo; truy vấn kiểm tra |
| 9 | MPS không được công bố | MRP vẫn chạy theo đơn lẻ, MPS làm xong bỏ không | Công bố MPS là điểm khởi động của MRP; ghi nhật ký |
| 10 | MPS không cập nhật khi đổi BOM | Tồn cuối tính theo cấu trúc cũ, sai vật tư | Khi đổi BOM, chạy lại MRP và so tồn với bảng MPS |

**Checklist trước go-live:**

- [ ] Đã chốt danh sách mã lên MPS và lý do chọn từng nhóm.
- [ ] Gói thời gian MPS (tuần hoặc tháng) và chân trời MPS đã chốt.
- [ ] MPS có phiên bản DRAFT/APPROVED; người chốt khác người lập.
- [ ] Bảng MPS có cột tồn đầu, nhu cầu, sản xuất, tồn cuối và đẳng thức cân bằng được kiểm tra.
- [ ] Đã có vùng đóng băng MPS và quy trình sửa có phê duyệt.
- [ ] Có kiểm tra năng lực sơ bộ cho các mã MPS (tổng giờ máy theo tuần).
- [ ] Đã chạy thử với dữ liệu mẫu và so với tính tay (ví dụ mã A ở mục 1).
- [ ] MRP đọc được MPS chốt và tạo nhu cầu gộp đúng.
- [ ] Đã chốt quy trình: MPS đổi → MRP chạy lại → kiểm tra tồn so với dự kiến.
- [ ] Đã chạy các truy vấn kiểm soát ở mục 5C và xử lý hết kết quả.

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- [Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md)
- [S&OP & cân bằng cung cầu](./3010-s-op-va-can-bang-cung-cau.md)
- [Sản xuất: Lệnh sản xuất & WIP](../4-san-xuat/2000-lenh-san-xuat-va-wip.md)
- [Sản xuất: Work Center & năng lực](../4-san-xuat/1000-work-center-va-nang-luc.md)
- [Bán hàng: Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>
