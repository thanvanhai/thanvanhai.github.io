---
id: ma-thay-the-va-ngay-hieu-luc
title: "Mã thay thế & ngày hiệu lực trong kế hoạch"
slug: /erp-nghiep-vu/ke-hoach/ma-thay-the-va-ngay-hieu-luc
sidebar_position: 2060
description: "Vật tư thay thế, thay thế một chiều và hai chiều, nhóm thay thế, ngày hiệu lực BOM và phiên bản, cách MRP chọn mã khi thiếu hàng, các bẫy nổ BOM sai thời điểm và truy vấn kiểm soát."
date: 2026-12-08
last_update:
  date: 2026-12-08
tags: [erp, ke-hoach, vat-tu-thay-the, ngay-hieu-luc, bom, eco]
---

# Mã thay thế & ngày hiệu lực trong kế hoạch

BOM nói sản phẩm cần gì, nhưng không nói **khi nào chính xác nó cần cái gì** và **có thể dùng cái khác thay được không**. Hai khoảng trống đó gây ra hai loại thiệt hại đối lập: không có mã thay thế thì hết một mã là dừng chuyền dù trong kho có mã tương đương; ngày hiệu lực sai thì lệnh sản xuất tháng này dùng nhầm cấu trúc của tháng sau, và hàng ra không đúng bản.

Bài này nói cách kế hoạch xử lý hai thứ đó: **nhóm thay thế** (substitute group) và **ngày hiệu lực** (effectivity). Cấu trúc BOM, hao hụt và phantom thuộc [BOM & định mức](../4-san-xuat/1010-bom-va-dinh-muc.md); quy trình thay đổi kỹ thuật và phê duyệt thuộc [Thay đổi kỹ thuật & ECO](../4-san-xuat/1040-thay-doi-ky-thuat-va-eco.md); chọn BOM theo quy mô lô thuộc [Phiên bản sản xuất & quy mô lô](../4-san-xuat/1030-phien-ban-san-xuat-va-lo.md).

## Nguyên lý (áp dụng mọi ERP)

1. **Thay thế là quan hệ có hướng, không phải quan hệ đối xứng.** "Dùng được B thay A" không có nghĩa "dùng được A thay B": B có thể chịu được nhiệt độ mà A không, nên chỉ thay được một chiều. Khai đối xứng là mở đường cho hàng lỗi ra thị trường.
2. **Nhóm thay thế là một tập mã thay được cho nhau trong cùng một dòng BOM.** Ba mã cùng nhóm nghĩa là tùy tình hình tồn, MRP có thể đề xuất mã này thay mã kia — nhưng **chỉ trong nhóm**, không chéo nhóm.
3. **Thay thế luôn có thứ tự ưu tiên.** Cùng thay được nhưng khác giá, khác lead time, khác chất lượng. Hệ thống phải biết mã nào là **chính** và mã nào là **phụ**, nếu không MRP sẽ chọn mã rẻ nhất ngay cả khi khách yêu cầu mã chính.
4. **Ngày hiệu lực là ngày sự thay đổi có hiệu lực với sản xuất, không phải ngày người ta sửa dữ liệu.** Hai ngày này thường khác nhau: sửa hôm nay, hiệu lực từ đầu tháng sau.
5. **Effectivity có hai kiểu, và chọn sai thì sai lâu.** Kiểu theo **ngày** (từ ngày X đến ngày Y) phù hợp khi biết trước lịch chuyển đổi. Kiểu theo **số serial hoặc số lô** phù hợp khi chuyển đổi giữa chừng một đợt sản xuất.
6. **Một thời điểm, một BOM hiệu lực.** Với cùng một thành phẩm, tại ngày của lệnh sản xuất chỉ được có đúng một BOM `APPROVED` có hiệu lực. Hai BOM cùng hiệu lực là lỗi dữ liệu, và MRP sẽ chọn khác nhau giữa các lần chạy.
7. **Thay thế không được vi phạm thay đổi kỹ thuật đã chốt.** Nếu bản vẽ mới bắt buộc dùng mã C, thì B không còn được thay thế A dù kho còn hàng tồn — trừ khi có phê duyệt ngoại lệ bằng văn bản.
8. **Kế hoạch phải thấy ngày hiệu lực trước khi nó tới.** MRP chạy hôm nay cho đơn cần hàng sau 6 tuần phải dùng BOM sẽ hiệu lực sau 3 tuần, không phải BOM hôm nay. Đây là điểm hay bị cả hệ thống lẫn người dùng bỏ qua.
9. **Mọi thay đổi thay thế và hiệu lực đều phải truy vết.** Khi khách hỏi lô hàng tháng này làm theo cấu trúc nào, phải trả lời được chính xác tới mã vật tư.

### Thuật ngữ cần nắm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **Vật tư thay thế (substitute)** | Mã có thể dùng thay cho mã khác trong cùng dòng BOM |
| **Nhóm thay thế (substitute group)** | Nhóm các mã thay được cho nhau, có một mã chính và các mã phụ |
| **Thay thế một chiều (one-way substitute)** | B thay được A, nhưng A không thay được B |
| **Thay thế hai chiều (two-way / form-fit-function)** | A và B thay được cho nhau hoàn toàn |
| **Tỷ lệ thay thế (substitution ratio)** | Dùng 1 đơn vị B thay cho bao nhiêu đơn vị A (thường là 1:1, nhưng không luôn luôn) |
| **Ngày hiệu lực (effective date)** | Ngày một cấu trúc, dòng BOM hoặc mã bắt đầu được dùng |
| **Ngày hết hiệu lực (obsolete / disable date)** | Ngày một cấu trúc hoặc mã không còn được dùng |
| **Effectivity theo lô/serial** | Chuyển đổi theo số lô hoặc serial thay vì theo ngày |
| **Thay thế khi thiếu (shortage substitution)** | Cho phép thay mã lúc vật tư chính không đủ, có kiểm soát |
| **Ngoại lệ kỹ thuật (deviation)** | Dùng mã không đúng BOM, được phê duyệt có thời hạn |

## 1. Luồng vận hành

```mermaid
flowchart TB
    DEM["Nhu cầu của mã cha<br/>tại ngày cần"] --> EFF{"1. BOM nào hiệu lực<br/>tại ngày phát hành lệnh?"}
    EFF --> LINE["2. Dòng BOM tương ứng<br/>mã chính + hệ số"]
    LINE --> GRP{"3. Dòng có nhóm<br/>thay thế?"}
    GRP -->|Không| NET["4. Netting theo mã chính"]
    GRP -->|Có| AVAIL{"5. Mã chính đủ tồn<br/>+ hàng về đúng ngày?"}
    AVAIL -->|Đủ| NET
    AVAIL -->|Thiếu| ALT["6. Xét mã phụ<br/>theo thứ tự ưu tiên"]
    ALT --> CUS{"7. Khách/ kỹ thuật<br/>cho phép thay?"}
    CUS -->|Có| USE["Dùng mã phụ<br/>đề xuất mua theo mã phụ"]
    CUS -->|Không| SHORT["Báo thiếu<br/>không tự thay"]
    USE --> LOG["8. Ghi log thay thế<br/>lô nào, mã nào, ai duyệt"]
    NET --> LOG
```

**Đọc sơ đồ:** hai điểm quyết định ở bước 1 và bước 7 là nơi hay bị bỏ qua. Bước 1 chọn **cấu trúc theo thời gian**; bước 7 kiểm tra **quyền được thay** — không phải cứ có mã phụ trong nhóm là được dùng.

### Ví dụ có số: hai mã cùng nhóm, một thay đổi hiệu lực

**Dữ liệu.** Thành phẩm **A** cần 1 dòng vật tư **nhóm G**. Trong nhóm G có:

| Mã | Vai trò | Ưu tiên | Tỷ lệ | Giá | Tồn | Lead time |
|---|---|---|---|---|---|---|
| **B** | Chính | 1 | 1:1 | 20.000 | 200 | 3 tuần |
| **C** | Phụ | 2 | 1:1 | 26.000 | 500 | 1 tuần |
| **D** | Phụ | 3 | 1:1 | 18.000 | 0 | 6 tuần |

Thay thế được phép: **C thay B** (một chiều). **D thay B** chỉ khi có phê duyệt ngoại lệ. **B không thay C** được.

**Tình huống 1: đủ tồn mã chính.** Lệnh sản xuất 500 cái A, cần 500 cái nhóm G. Tồn B 200, không có hàng về. Nhu cầu ròng theo B:

```
Nhu cầu G = 500
Tồn B     = 200
Thiếu     = 300
```

Ba cách xử lý, hệ quả khác nhau rõ rệt:

| Cách | Tính toán | Giá trị vật tư | Rủi ro |
|---|---|---|---|
| Không thay, mua thêm B | 300 × 20.000 | 6.000.000 | Trễ 3 tuần so với ngày cần |
| Thay bằng C | 300 × 26.000 | 7.800.000 | Đúng hạn, tốn thêm 1.800.000 |
| Thay bằng D | Không được tự thay | — | Phải có ngoại lệ bằng văn bản |

Chênh lệch 1.800.000 đồng là **cái giá của việc giữ đúng hạn**. Đây là quyết định kế hoạch, không phải quyết định của hệ thống — nhưng hệ thống phải **đưa ra con số đó** để người ta quyết.

**Tình huống 2: node này nằm ở đâu trong MRP.** Nếu dòng BOM khai `Substitute_Group = 'G'` và mã chính là B, MRP sẽ:

1. Tính nhu cầu ròng của **B** (không tính nhu cầu của C và D — chúng không có nhu cầu độc lập).
2. Nếu tồn B không đủ, hệ thống có thể (tùy cấu hình) phân bổ phần thiếu sang C theo ưu tiên.
3. Đề xuất mua **theo mã được chọn**, không phải theo mã chính.

Nếu bước 2 không được cấu hình, MRP chỉ đề xuất mua B cho 300 cái — đúng về số, nhưng chậm 3 tuần, và người dùng không thấy phương án C.

**Tình huống 3: ngày hiệu lực của BOM.** BOM của A có hai phiên bản:

| Phiên bản | Hiệu lực từ | Dòng G | Ghi chú |
|---|---|---|---|
| v1 | 01/01 | 1 × B | Cấu trúc cũ |
| v2 | 01/03 | 1 × C | Dùng C làm mã chính, B chuyển thành mã phụ |

Hôm nay là 10/02. Có hai lệnh:

| Lệnh | Ngày phát hành | Ngày hoàn thành | BOM đúng |
|---|---|---|---|
| SX-101 | 10/02 | 20/02 | **v1** — hiệu lực tại ngày phát hành |
| SX-102 | 10/02 | 10/03 | **v2** — vì sản xuất sau 01/03 |

Lệnh SX-102 phát hành hôm nay nhưng hoàn thành sau ngày đổi hiệu lực, nên phải dùng cấu trúc mới. Nếu hệ thống chọn BOM theo **ngày phát hành lệnh** thay vì **ngày sản xuất thực tế**, SX-102 sẽ sản xuất 500 cái theo cấu trúc cũ và ra hàng sai bản. Ngược lại, nếu chọn theo ngày hoàn thành cho cả hai lệnh, SX-101 sẽ dùng nhầm cấu trúc chưa hiệu lực.

**Quy tắc phải chốt và ghi vào tài liệu thiết lập:** *BOM được chọn theo ngày bắt đầu sản xuất (hoặc ngày phát hành, nếu sản xuất bắt đầu ngay), không theo ngày đặt lệnh.* Chọn một quy tắc, áp dụng nhất quán, và thẳng thắn ghi rõ trong tài liệu — vì cả hai quy tắc đều tồn tại trong thực tế và gây lỗi nếu trộn.

**Tình huống 4: giá trị hàng tồn khi đổi mã chính.** Sau ngày 01/03, C là mã chính. Tồn B 200 cái không còn nhu cầu — đó là **tồn dư do thay đổi kỹ thuật**, không phải dư do dự báo sai:

```
Tồn B không dùng = 200 × 20.000 = 4.000.000 đồng
```

Số này phải sang khối báo cáo như tồn dư có nguyên nhân (E&O do thay đổi kỹ thuật), để Kế toán và Kinh doanh xử lý: dùng cho sản phẩm khác, bán cho khách chấp nhận B, hay thanh lý. Báo cáo E&O nằm ở [Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md).

## 2. Ai làm gì ở module nào

| Bước | Kế hoạch | Kỹ thuật SX | Kinh doanh | Thu mua | QC | Kho |
|---|---|---|---|---|---|---|
| Đề xuất nhóm thay thế và thứ tự ưu tiên | ✅ đề xuất | ✅ duyệt kỹ thuật | Xác nhận yêu cầu khách | Góp ý MOQ, giá | ✅ xác nhận tương đương | — |
| Khai quan hệ thay thế một chiều / hai chiều | Đọc | ✅ sở hữu | — | — | ✅ sở hữu | — |
| Chốt ngày hiệu lực BOM, phiên bản | Đọc | ✅ sở hữu | Đọc | Đọc | Xác nhận điều kiện kỹ thuật | — |
| Quyết định dùng mã phụ khi thiếu | ✅ đề xuất, có kiểm tra | Xác nhận khi cần | Xác nhận nếu ảnh hưởng khách | ✅ cấp hàng | — | Xuất theo mã được duyệt |
| Phê duyệt ngoại lệ dùng mã ngoài BOM | ✅ trình | ✅ duyệt | Đồng ý | — | ✅ duyệt | Ghi xuất đúng mã |
| Theo dõi tồn dư sau đổi mã chính | ✅ báo cáo | Đọc | Tìm nhu cầu khác | Trả hoặc đổi hàng | — | Đếm chính xác |
| Cập nhật lead time và giá của mã phụ | ✅ đọc | — | — | ✅ sở hữu | — | — |

**Ranh giới cốt lõi:** **Kỹ thuật SX và QC quyết định mã nào thay được mã nào**; **Kế hoạch quyết định dùng mã nào trong nhóm khi thiếu hàng**, trong khuôn khổ đã duyệt; **Kho không tự xuất mã khác mã trên phiếu cấp liệu**. Người muốn dùng mã phụ không được tự duyệt quan hệ thay thế. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 3. Hạch toán

Nhóm thay thế và ngày hiệu lực **không tạo bút toán**. Nhưng chúng quyết định ba con số có bút toán:

| Sự kiện | Hệ quả tài chính |
|---|---|
| Dùng mã phụ đắt hơn mã chính | Giá trị vật tư xuất cao hơn, chênh lệch giá thành bất lợi |
| Mã chính bị thay bằng phiên bản mới | Tồn mã cũ thành hàng chậm luân chuyển, có thể phải dự phòng |
| Dùng mã phụ không đúng BOM trong kỳ | Chênh lệch lượng so với định mức, cần phân tích chênh lệch thay thế |
| Lệnh sản xuất dùng BOM sai hiệu lực | Hàng ra sai cấu trúc, giá thành theo định mức sai |

Điểm cần thống nhất với Kế toán trước: **chênh lệch do dùng mã thay thế** được ghi nhận riêng hay gộp vào chênh lệch vật tư chung. Nếu gộp, sau này không ai giải thích được vì sao giá thành tháng đó tăng. Bút toán thật nằm ở [Giá thành sản xuất](../4-san-xuat/2020-gia-thanh-san-xuat.md) và [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md).

## 4. Điểm chạm & rủi ro

- **Cấu trúc BOM, hệ số, hao hụt**: [BOM & định mức](../4-san-xuat/1010-bom-va-dinh-muc.md)
- **Quy trình ECO và phê duyệt thay đổi**: [Thay đổi kỹ thuật & ECO](../4-san-xuat/1040-thay-doi-ky-thuat-va-eco.md)
- **Chọn phiên bản theo quy mô lô**: [Phiên bản sản xuất & quy mô lô](../4-san-xuat/1030-phien-ban-san-xuat-va-lo.md)
- **Nổ BOM và netting theo mã**: [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- **Đề xuất mua theo mã phụ**: [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)
- **Tồn dư do đổi mã (E&O)**: [Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md)
- **PO và MOQ của mã phụ**: [Đơn mua hàng](../3-mua-hang/2000-don-mua-hang.md)
- **Giữ hàng và cấp phát đúng mã**: [Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)

**Rủi ro chính:**

- **Thay thế khai đối xứng khi thực tế một chiều** — dùng A thay B mà A không đáp ứng điều kiện của B, hàng lỗi ra khách.
- **Không có mã phụ** — hết mã chính là dừng chuyền, dù kho có mã tương đương.
- **Nhóm thay thế không có ưu tiên** — MRP chọn mã rẻ nhất hoặc mã tồn nhiều nhất, không phải mã khách yêu cầu.
- **Hai BOM cùng hiệu lực** — MRP chọn khác nhau giữa các lần chạy, kết quả không tái lập được.
- **Ngày hiệu lực theo ngày sửa dữ liệu** — thay đổi kỹ thuật áp dụng ngược về quá khứ, lệnh đang chạy đổi cấu trúc giữa chừng.
- **Chọn BOM theo ngày đặt lệnh, không theo ngày sản xuất** — lệnh dài ngày sản xuất theo cấu trúc cũ, ra hàng sai bản.
- **Không truy vết thay thế** — không trả lời được lô hàng nào dùng mã nào, khi khách khiếu nại thì không khoanh vùng được.
- **Tồn mã cũ không ai xử lý** — vốn bị chôn, tồn kho tăng sau mỗi lần đổi mã chính.
- **Tự thay mã khi thiếu mà không kiểm tra quyền thay** — vi phạm thay đổi kỹ thuật đã chốt.
- **Mã phụ không có lead time và giá cập nhật** — MRP đề xuất theo dữ liệu cũ, giá thành sai.

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ

| Khái niệm | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| Nhóm vật tư thay thế | Substitute components trên BOM (`BOM_SUBSTITUTE_COMPONENTS`)* | Substitute part trên `Erp.PartMtl`* | Alternative item group, `STPO-ALPOS` + `EWAHR`* | Không có chuẩn; dùng `mrp.bom.line` + tùy biến* |
| Thứ tự ưu tiên thay thế | `SUBSTITUTE_PRIORITY`* | Priority trên substitute* | `STPO-ALPRI` (priority), `EWAHR` (usage probability)* | Tùy biến* |
| Tỷ lệ thay thế | Không có chuẩn, khai qua component qty* | `PartMtl` qty* | `STPO-ALPGR` (group), quantity conversion* | Tùy biến* |
| Ngày hiệu lực BOM | `effectivity_date`, `disable_date` trên dòng* | `PartRev.EffectiveDate` + `Approved`* | `DATUV` / `DATUB` trên `STKO`, `PLKO`* | Phiên bản BOM* |
| Effectivity theo lô/serial | `CHANGE_NOTICE` + serial range* | ECO / revision theo ngày* | Change number (`AENNR`) + serial* | Không có chuẩn* |
| Ngoại lệ dùng mã ngoài BOM | Deviation / substitute transaction* | Lookup substitute lúc issue* | `BOM usage` + deviation* | Tùy biến* |
| Kiểm tra BOM hiệu lực khi tạo lệnh | Tạo lệnh SX theo effectivity* | `JobHead.RevisionNum` theo ngày* | Order start date quyết định BOM* | `mrp.production` theo ngày* |

**Lưu ý Odoo:** không có nhóm thay thế chuẩn. Cách phổ biến là tạo nhiều dòng BOM cùng nhóm và tùy biến logic chọn, hoặc xử lý bằng tay khi thiếu. Doanh nghiệp có nhiều mã tương đương nên kiểm chứng kỹ, đừng giả định Odoo tự thay.

### B. Hệ thống tự xây: thiết kế tối thiểu

Dùng lại `BOM_Header` (có `Effective_From`, `Effective_To`, `Status`) và `BOM_Line` (có `Substitute_Group`) ở [BOM & định mức](../4-san-xuat/1010-bom-va-dinh-muc.md), thêm hai bảng:

```sql
-- 1. Thành viên của nhóm thay thế: mã chính, mã phụ, ưu tiên, tỷ lệ
CREATE TABLE BOM_Substitute (
    Substitute_ID   BIGINT IDENTITY PRIMARY KEY,
    Substitute_Group VARCHAR(20) NOT NULL,
    Parent_Item      VARCHAR(50) NOT NULL,      -- thành phẩm chứa nhóm này
    Item_ID          VARCHAR(50) NOT NULL,      -- mã vật tư trong nhóm
    Role             VARCHAR(10) NOT NULL,      -- PRIMARY | ALTERNATE
    Priority         INT NOT NULL,              -- 1 = ưu tiên cao nhất
    Ratio_Num        DECIMAL(18,4) NOT NULL DEFAULT 1,  -- dùng Ratio_Num đơn vị mã này
    Ratio_Den        DECIMAL(18,4) NOT NULL DEFAULT 1,  -- thay cho Ratio_Den đơn vị mã chính
    Is_One_Way       BIT NOT NULL DEFAULT 0,    -- 1 = chỉ mã này thay mã chính, không ngược lại
    Requires_Approval BIT NOT NULL DEFAULT 0,   -- 1 = phải có phê duyệt ngoại lệ
    Effective_From   DATE NOT NULL,
    Effective_To     DATE NULL,
    CONSTRAINT CK_Sub_Role  CHECK (Role IN ('PRIMARY','ALTERNATE')),
    CONSTRAINT CK_Sub_Ratio CHECK (Ratio_Num > 0 AND Ratio_Den > 0),
    CONSTRAINT CK_Sub_Eff   CHECK (Effective_To IS NULL OR Effective_To >= Effective_From),
    CONSTRAINT UQ_Sub_Item  UNIQUE (Substitute_Group, Parent_Item, Item_ID, Effective_From)
);

-- 2. Nhật ký dùng mã thay thế: lô nào, dùng mã nào, ai duyệt
CREATE TABLE Substitute_Usage (
    Usage_ID      BIGINT IDENTITY PRIMARY KEY,
    Order_No      VARCHAR(30) NOT NULL,         -- lệnh SX hoặc số PO
    Item_ID       VARCHAR(50) NOT NULL,
    Primary_Item  VARCHAR(50) NOT NULL,
    Qty_Used      DECIMAL(18,4) NOT NULL,
    Reason        VARCHAR(400) NOT NULL,
    Customer_OK   BIT NOT NULL DEFAULT 0,
    Approved_By   VARCHAR(50) NULL,
    Used_At       DATETIME2 NOT NULL DEFAULT SYSDATETIME(),
    CONSTRAINT CK_Sub_Use_Appr CHECK (Customer_OK = 0 OR Approved_By IS NOT NULL)
);
```

Năm ràng buộc bắt buộc:

1. **Mỗi `Substitute_Group` + `Parent_Item` có đúng một dòng `Role = 'PRIMARY'` đang hiệu lực**, và `Priority` không trùng trong nhóm.
2. **`Ratio_Num` / `Ratio_Den` xác định lượng dùng**: dùng `Ratio_Num` đơn vị mã phụ thay cho `Ratio_Den` đơn vị mã chính. Không giả định 1:1.
3. **`Is_One_Way = 1` nghĩa là mã phụ thay được mã chính, không có chiều ngược lại**; hệ thống không được tự đề xuất chiều ngược.
4. **Mã có `Requires_Approval = 1` phải có dòng `Substitute_Usage` với `Approved_By` trước khi cấp liệu.**
5. **Khi chọn BOM theo ngày, dùng ngày bắt đầu sản xuất**, và không chấp nhận hai BOM `APPROVED` cùng hiệu lực tại ngày đó.

### C. Truy vấn kiểm soát

**Nhóm thay thế không có mã chính đang hiệu lực (MRP không biết dùng mã nào):**

```sql
SELECT s.Substitute_Group, s.Parent_Item
FROM BOM_Substitute s
WHERE s.Role = 'PRIMARY'
  AND s.Effective_From <= CAST(GETDATE() AS DATE)
  AND (s.Effective_To IS NULL OR s.Effective_To >= CAST(GETDATE() AS DATE))
GROUP BY s.Substitute_Group, s.Parent_Item
HAVING COUNT(*) <> 1;
```

**Nhóm thay thế có nhiều hơn một mã chính cùng hiệu lực:**

```sql
SELECT s.Substitute_Group, s.Parent_Item, COUNT(*) AS So_Ma_Chinh
FROM BOM_Substitute s
WHERE s.Role = 'PRIMARY'
  AND s.Effective_From <= CAST(GETDATE() AS DATE)
  AND (s.Effective_To IS NULL OR s.Effective_To >= CAST(GETDATE() AS DATE))
GROUP BY s.Substitute_Group, s.Parent_Item
HAVING COUNT(*) > 1;
```

**Lệnh sản xuất đang dùng BOM không hiệu lực tại ngày bắt đầu sản xuất:**

```sql
SELECT o.WO_No, o.Item_ID, o.BOM_ID, h.Version,
       h.Effective_From, h.Effective_To, o.Start_Date
FROM Work_Order o
JOIN BOM_Header h ON h.BOM_ID = o.BOM_ID
WHERE h.Status <> 'APPROVED'
   OR o.Start_Date < h.Effective_From
   OR (h.Effective_To IS NOT NULL AND o.Start_Date > h.Effective_To);
```

**Dùng mã thay thế nhưng không có phê duyệt (mã cần duyệt):**

```sql
SELECT u.Order_No, u.Item_ID, u.Primary_Item, u.Qty_Used, u.Reason, u.Customer_OK, u.Approved_By
FROM Substitute_Usage u
JOIN BOM_Substitute s ON s.Item_ID = u.Item_ID AND s.Parent_Item = u.Primary_Item
WHERE s.Requires_Approval = 1
  AND (u.Approved_By IS NULL OR u.Customer_OK = 0);
```

**Mã phụ trong nhóm nhưng thiếu giá hoặc lead time (MRP và giá thành sẽ sai):**

```sql
SELECT s.Item_ID, s.Parent_Item, s.Substitute_Group
FROM BOM_Substitute s
LEFT JOIN MRP_Item_Plan p ON p.Item_ID = s.Item_ID
WHERE p.Item_ID IS NULL
   OR p.Lead_Time_Days IS NULL
ORDER BY s.Substitute_Group, s.Priority;
```

**Tồn của mã vừa mất vai trò mã chính (nguy cơ tồn dư do thay đổi kỹ thuật):**

```sql
SELECT s.Item_ID, s.Parent_Item, b.Qty_OnHand,
       b.Qty_OnHand * i.Unit_Cost AS Gia_Tri_Ton
FROM BOM_Substitute s
JOIN Item_Site_Balance b ON b.Item_ID = s.Item_ID
JOIN Item_Master i       ON i.Item_ID = s.Item_ID
WHERE s.Role = 'ALTERNATE'
  AND s.Priority > 1
  AND b.Qty_OnHand > 0
  AND NOT EXISTS (
      SELECT 1 FROM BOM_Substitute p
      WHERE p.Substitute_Group = s.Substitute_Group
        AND p.Role = 'PRIMARY'
        AND p.Effective_From <= CAST(GETDATE() AS DATE)
        AND (p.Effective_To IS NULL OR p.Effective_To >= CAST(GETDATE() AS DATE)))
ORDER BY Gia_Tri_Ton DESC;
```

## 6. Bẫy thực chiến & Checklist

| # | Bẫy | Triệu chứng | Cách phòng tránh |
|---|---|---|---|
| 1 | Khai thay thế đối xứng khi thực tế một chiều | Dùng ngược chiều, hàng lỗi ra khách | `Is_One_Way`, QC xác nhận từng chiều |
| 2 | Nhóm không có ưu tiên | MRP chọn mã rẻ hoặc tồn nhiều, không đúng yêu cầu khách | `Priority` bắt buộc, mã chính duy nhất |
| 3 | Nhiều mã chính cùng hiệu lực | MRP chọn khác nhau giữa các lần chạy | Ràng buộc một PRIMARY đang hiệu lực mỗi nhóm |
| 4 | Không có mã phụ | Dừng chuyền dù kho có mã tương đương | Khai nhóm thay thế cho các mã có thể thay nhau |
| 5 | Ngày hiệu lực theo ngày sửa | Lệnh đang chạy bị đổi cấu trúc giữa chừng | Ngày hiệu lực là ngày sự đổi áp dụng cho sản xuất |
| 6 | Chọn BOM theo ngày đặt lệnh | Lệnh dài ngày ra hàng sai bản | Chọn theo ngày bắt đầu sản xuất, ghi vào tài liệu thiết lập |
| 7 | Mặc định tỷ lệ thay thế 1:1 | Dùng thiếu vật tư khi mã phụ có đóng gói khác | `Ratio_Num` / `Ratio_Den` bắt buộc, kiểm tra UOM |
| 8 | Tự thay khi thiếu mà không kiểm quyền | Vi phạm thay đổi kỹ thuật, khách từ chối hàng | `Requires_Approval` + `Substitute_Usage` bắt buộc |
| 9 | Không truy vết mã dùng thay | Không khoanh vùng được lô khi có khiếu nại | Nhật ký `Substitute_Usage` gắn với lệnh và lô |
| 10 | Tồn mã cũ không xử lý sau đổi mã chính | Vốn bị chôn, tồn kho tăng sau mỗi ECO | Báo cáo tồn dư do thay đổi kỹ thuật, có người xử lý |
| 11 | Mã phụ thiếu giá và lead time | MRP đề xuất theo dữ liệu cũ, giá thành sai | Truy vấn mã nhóm thiếu thông số kế hoạch |
| 12 | Effectivity theo lô khai nhưng không ghi lô | Không biết lô nào làm theo cấu trúc nào | Ghi lô trên lệnh sản xuất, liên kết với nhật ký thay thế |

**Checklist trước go-live:**

- [ ] Danh sách nhóm thay thế đã có, mỗi nhóm đúng một mã chính đang hiệu lực.
- [ ] Quan hệ một chiều / hai chiều đã được QC và Kỹ thuật xác nhận bằng văn bản.
- [ ] Tỷ lệ thay thế đã khai, có kiểm tra UOM.
- [ ] Mọi mã trong nhóm đều có giá, lead time, MOQ và nhà cung cấp.
- [ ] Đã chốt quy tắc chọn BOM: theo ngày bắt đầu sản xuất, không theo ngày đặt lệnh.
- [ ] Không còn hai BOM `APPROVED` cùng hiệu lực cho một thành phẩm.
- [ ] Có nhật ký dùng mã thay thế, có lý do và người duyệt.
- [ ] Mã cần phê duyệt (ảnh hưởng khách, an toàn) đã được gắn cờ và có quy trình duyệt.
- [ ] Đã chạy thử một ca: thiếu mã chính, hệ thống đề xuất mã phụ đúng thứ tự, đúng tỷ lệ.
- [ ] Có báo cáo tồn dư sau khi đổi mã chính, gửi Kế toán và Kinh doanh.
- [ ] Đã chạy các truy vấn kiểm soát ở mục 5C và xử lý hết kết quả.

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)
- [Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md)
- [Sản xuất: BOM & định mức](../4-san-xuat/1010-bom-va-dinh-muc.md)
- [Sản xuất: Thay đổi kỹ thuật & ECO](../4-san-xuat/1040-thay-doi-ky-thuat-va-eco.md)
- [Sản xuất: Phiên bản sản xuất & quy mô lô](../4-san-xuat/1030-phien-ban-san-xuat-va-lo.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>
