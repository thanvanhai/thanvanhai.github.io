---
id: de-xuat-mua-va-san-xuat
title: "Đề xuất mua & sản xuất"
slug: /erp-nghiep-vu/ke-hoach/de-xuat-mua-va-san-xuat
sidebar_position: 2010
description: "Xử lý kết quả sau khi MRP chạy: đề xuất mua và đề xuất sản xuất, chốt cứng và chốt mềm, vùng đóng băng, thông điệp ngoại lệ, gộp và chuyển đổi thành PO hoặc lệnh sản xuất thật, cùng các truy vấn kiểm soát."
date: 2026-12-05
last_update:
  date: 2026-12-05
tags: [erp, ke-hoach, de-xuat, ngoai-le, firm, chuyen-doi]
---

# Đề xuất mua & sản xuất

MRP chạy xong chưa phải là xong việc. Nó chỉ trả về một **danh sách đề xuất**: mua mã này, làm mã kia, dời đơn nọ, hủy đơn kia. Việc của người lập kế hoạch là rà soát danh sách đó, quyết định cái nào thành chứng từ thật, cái nào sửa, cái nào bỏ. Đây là khâu mà kế hoạch chuyển từ dữ liệu sang hành động, và cũng là khâu hay hỏng nhất: duyệt hàng loạt không xem, hoặc để thông điệp ngoại lệ tồn đọng hàng tháng không ai xử lý.

Bài này mô tả vòng đời của một đề xuất, cách đọc thông điệp ngoại lệ và cách chuyển đổi thành PO hoặc lệnh sản xuất. Thuật toán sinh đề xuất nằm ở [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md); các thông số điều khiển nằm ở [Thông số kế hoạch](./1000-thong-so-ke-hoach.md).

## Nguyên lý (áp dụng mọi ERP)

1. **Đề xuất không phải chứng từ.** Đề xuất mua, đề xuất làm chưa tạo cam kết với nhà cung cấp hay xưởng, chưa tạo bút toán. Chỉ khi chuyển đổi thành PO hoặc lệnh sản xuất thật thì mới có hiệu lực.
2. **Đề xuất có vòng đời.** Từ đề xuất mềm (do MRP tự sinh, lần chạy sau có thể xóa hoặc đổi), đến đề xuất chốt (người dùng khóa), đến chứng từ thật (PR, PO, lệnh SX), rồi đóng khi nhận hàng hoặc hoàn thành lệnh.
3. **Chốt đề xuất để cố định kế hoạch gần, không phải để cho MRP ngừng nghĩ.** Đề xuất chốt vẫn là nhu cầu cho mã con, nhưng MRP không tự đổi số lượng hay ngày của nó; thay vào đó MRP báo ngoại lệ nếu nó không còn khớp nhu cầu.
4. **Vùng đóng băng bảo vệ phần kế hoạch gần.** Trong vùng này MRP không tự thêm, bớt hay dời đề xuất; mọi thay đổi do người quyết định, vì xưởng và nhà cung cấp đã bắt đầu hành động.
5. **Thông điệp ngoại lệ là cách rà soát hiệu quả duy nhất khi có hàng nghìn mã.** Không ai xem hết từng mã mỗi ngày; chỉ xem mã có ngoại lệ: trễ, thừa, thiếu, không còn nhu cầu.
6. **Thông điệp "hủy" và "dời" quan trọng ngang thông điệp "mua mới".** Phần lớn người dùng chỉ xử lý đề xuất mới; PO mở không còn cần thì vẫn nằm đó, và MRP tiếp tục tưởng đó là hàng đang về.
7. **Chuyển đổi được phép khác số lượng đề xuất, nhưng phải có lý do.** Nhà cung cấp có MOQ, xưởng có mẻ cố định; chênh lệch giữa đề xuất và chứng từ thật là tín hiệu để sửa thông số, không phải để bỏ qua.
8. **Mỗi đề xuất chỉ được chuyển đổi một lần.** Chuyển hai lần tạo ra hai PO cho cùng một nhu cầu.
9. **Người chạy MRP không duyệt PO sinh ra từ lần chạy của mình.** Phân tách nhiệm vụ nằm ngay ở khâu này.

### Thuật ngữ cần nắm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **Đề xuất mua (planned purchase order)** | Đề xuất mua do MRP sinh, chưa phải PO |
| **Yêu cầu mua (PR, purchase requisition)** | Chứng từ nội bộ xin mua, chờ duyệt rồi mới thành PO |
| **Đề xuất làm (planned production order)** | Đề xuất sản xuất do MRP sinh, chưa phải lệnh SX |
| **Đề xuất chốt (firm planned order)** | Đề xuất được khóa số lượng và ngày |
| **Vùng đóng băng (time fence)** | Khoảng gần mà MRP không tự đổi đề xuất |
| **Thông điệp ngoại lệ (exception message)** | Cảnh báo MRP gắn vào mã hoặc chứng từ cần người xem |
| **Dời sớm / dời muộn (reschedule in / out)** | Đề nghị đổi ngày của PO hoặc lệnh đang mở |
| **Chuyển đổi (conversion)** | Biến đề xuất thành PR, PO hoặc lệnh SX thật |
| **Pegging (truy vết nhu cầu)** | Cho biết đề xuất sinh ra từ nhu cầu nào |

### Chốt cứng và chốt mềm

| Trạng thái | Ý nghĩa | Khi MRP chạy lại | Dùng khi |
|---|---|---|---|
| **Đề xuất mềm** (`PLANNED`) | Do MRP tự sinh | Xóa và tính lại, có thể đổi số lượng và ngày | Ngoài vùng đóng băng |
| **Đề xuất chốt** (`FIRM`) | Người dùng khóa số lượng và ngày | Giữ nguyên; chỉ báo ngoại lệ nếu không còn khớp nhu cầu | Trong vùng đóng băng, hoặc đã xác nhận với nhà cung cấp, xưởng |
| **Đã chuyển đổi** (`CONVERTED`) | Đã thành PR, PO hoặc lệnh SX thật | Coi là hàng đang về, không đụng tới | Sau khi chuyển |
| **Đã hủy** (`CANCELLED`) | Người dùng bỏ đề xuất | Không sinh lại cho cùng nhu cầu nếu đã ghi nhận | Nhu cầu không còn hoặc quyết định không làm |

### Các loại thông điệp ngoại lệ

| Loại | Ý nghĩa | Hành động điển hình |
|---|---|---|
| **Phát hành ngay / trễ (release now, past due)** | Ngày phát hành đã tới hoặc đã qua | Quyết định hôm nay: phát hành, rút ngắn lead time, hoặc lùi cam kết giao |
| **Dời sớm (reschedule in)** | PO hoặc lệnh đang mở về muộn hơn ngày cần | Liên hệ nhà cung cấp hoặc xưởng để dời sớm; nếu không được thì xử lý thiếu hụt |
| **Dời muộn (reschedule out)** | PO hoặc lệnh đang mở về sớm hơn ngày cần | Dời lùi nếu chi phí giữ hàng đáng kể |
| **Hủy (cancel)** | Chứng từ mở không còn nhu cầu | Hủy, hoặc gán cho nhu cầu khác; kiểm tra phí hủy |
| **Thừa (excess)** | Hàng đang về vượt nhu cầu một phần | Giảm số lượng nếu còn được |
| **Thiếu không thể đáp ứng (shortage)** | Dù phát hành ngay vẫn không kịp ngày cần | Báo Kinh doanh; tìm nguồn nhanh hoặc đổi cam kết |
| **Thiếu thông số** | Mã thiếu lead time hoặc cỡ lô | Bổ sung thông số rồi chạy lại |

## 1. Luồng vận hành

```mermaid
flowchart TB
    RUN["MRP chạy xong<br/>danh sách đề xuất + thông điệp ngoại lệ"] --> FILTER["1. Lọc và ưu tiên<br/>theo ngoại lệ, độ trễ, giá trị"]
    FILTER --> CHECK["2. Rà soát từng đề xuất<br/>kiểm tra dữ liệu, tồn thực tế, nhà cung cấp"]
    CHECK --> FIRM{"3. Quyết định"}
    FIRM -->|Còn xa, để MRP tự điều chỉnh| SOFT["Giữ đề xuất mềm"]
    FIRM -->|Gần, đã xác nhận| LOCK["Chốt đề xuất (FIRM)"]
    FIRM -->|Không còn cần| CANCEL["Hủy đề xuất"]
    LOCK --> CONV["4. Chuyển đổi<br/>PR / PO hoặc lệnh SX"]
    CONV --> APPR["5. Phê duyệt theo hạn mức<br/>do người khác với người chạy MRP"]
    APPR --> TRACK["6. Theo dõi nhận hàng, hoàn thành lệnh"]
    TRACK -.->|hàng đang về<br/>vào lần chạy sau| RUN
```

**Đọc sơ đồ:** nhánh quyết định ở bước 3 là chỗ người lập kế hoạch tạo giá trị. Phần lớn đề xuất ngoài vùng đóng băng nên để mềm; chỉ chốt phần đã thật sự cam kết.

### Ví dụ có số: từ danh sách đề xuất đến chứng từ thật

Dùng lại kết quả của ví dụ A, B, C, D ở bài [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md). MRP chạy ở W1 trả về bốn đề xuất:

| Đề xuất | Mã | Số lượng | Phát hành tuần | Ghi chú |
|---|---|---|---|---|
| PO | D | 90 | W1 (**ngay tuần này**) | Thông điệp: phát hành ngay |
| PO | B | 10 | W2 | |
| Lệnh SX | C | 30 | W3 | |
| Lệnh SX | A | 40 | W4 | |

**Bước 1: ưu tiên.** Xử lý theo ngày phát hành rồi đến giá trị. **D** phải xử lý hôm nay vì ngày phát hành là tuần hiện tại; ba đề xuất còn lại có thời gian.

**Bước 2: chuyển đổi D thành PO.** Nhà cung cấp của D có MOQ 100 cái, trong khi đề xuất là 90. PO phải lập 100:

| | Số lượng |
|---|---|
| Đề xuất của MRP | 90 |
| PO thật (theo MOQ) | **100** |
| Chênh lệch | +10 (dư 11,1%) |

Lô theo nhu cầu của D không biết MOQ. Chênh lệch này là tín hiệu sửa thông số: khai MOQ 100 cho D ở [Thông số kế hoạch](./1000-thong-so-ke-hoach.md) để lần sau MRP tự làm tròn và tính đúng tồn dự kiến. Ghi lý do chênh vào log chuyển đổi.

**Bước 3: lead time thật lệch 1 tuần.** Nhà cung cấp xác nhận lại: hàng D về sau **3 tuần**, không phải 2 tuần. Hệ quả dây chuyền:

| Mã | Kế hoạch | Thực tế sau khi lead time D lệch |
|---|---|---|
| D (mua) | Phát hành W1, về W3 | Phát hành W1, về **W4** |
| C (làm) | Phát hành W3, xong W4 | Phát hành **W4**, xong **W5** |
| A (làm) | Phát hành W4, xong W5 | Phát hành **W5**, xong **W6** |
| Giao hàng nhu cầu W5 | Đúng hạn | **Trễ 1 tuần** |

Một lead time lệch một tuần ở tầng sâu nhất đẩy trễ giao thành phẩm một tuần. Các lựa chọn cho người lập kế hoạch: yêu cầu nhà cung cấp giao một phần ở W3 (ví dụ 60 cái đủ cho lệnh C nhỏ hơn), đổi nhà cung cấp, vận chuyển nhanh chịu phí, hoặc báo Kinh doanh lùi cam kết. Đây chính là tình huống mà thông điệp **thiếu không thể đáp ứng** phải cảnh báo.

**Bước 4: chốt rồi nhu cầu giảm.** Giả sử đã **chốt** lệnh SX A 40 cái ở W4 để xưởng chuẩn bị. Sau đó Kinh doanh hủy nhu cầu 25 cái ở W5. Chạy lại MRP:

| | Trước | Sau khi nhu cầu W5 hủy |
|---|---|---|
| Nhu cầu gộp W5 | 25 | 0 |
| Tồn dự kiến cuối W4 | 10 | 10 |
| Đề xuất nhận W5 (chốt) | 40 | 40 (vẫn giữ vì đã chốt) |
| Tồn dự kiến cuối W5 | 25 | 10 + 40 = **50** |

Tồn dự kiến 50 so với tồn an toàn 10 nghĩa là dư 40, đúng bằng lượng lệnh chốt. MRP **không tự xóa** lệnh chốt mà phát thông điệp **hủy** (hoặc dời muộn) để người lập kế hoạch quyết: hủy lệnh, hoặc giữ làm hàng tồn nếu có đơn dự kiến sau. Nếu lệnh ở trạng thái mềm, lần chạy tính lại đã tự xóa mà không cần ai quyết.

**Bước 5: gộp để hưởng giá bậc thang.** Ba đề xuất mua mã **B** cho cùng nhà cung cấp, các tuần liên tiếp:

| Đề xuất | Tuần cần | Số lượng |
|---|---|---|
| PO-đề-xuất 1 | W2 | 30 |
| PO-đề-xuất 2 | W3 | 25 |
| PO-đề-xuất 3 | W4 | 40 |
| **Tổng** | | **95** |

Nhà cung cấp có giá bậc thang: từ 90 cái trở lên giá 95.000 đồng thay vì 100.000 đồng. Gộp thành **một PO 95 cái** với **ba lịch giao** (30 ở W2, 25 ở W3, 40 ở W4) vẫn giữ nguyên ngày cần của từng phần:

```
Tiết kiệm = (100.000 − 95.000) × 95 = 475.000 đồng
```

Nguyên tắc khi gộp: **chỉ gộp số lượng và giá, không dời sớm ngày giao**, nếu không sẽ làm tồn tăng sớm hơn cần và mất lợi thế.

## 2. Ai làm gì ở module nào

| Bước | Hoạch định | Kinh doanh | Kho | Kỹ thuật / Sản xuất | Thu mua | Kế toán |
|---|---|---|---|---|---|---|
| Chạy MRP, lọc thông điệp ngoại lệ | ✅ | — | — | — | — | — |
| Rà soát đề xuất, chốt hoặc hủy | ✅ | — | — | Xác nhận khả năng làm | Xác nhận khả năng mua | — |
| Chuyển đề xuất mua thành PR | ✅ trình | — | — | — | ✅ nhận xử lý | — |
| Duyệt PR, phát hành PO, chọn nhà cung cấp | — | — | — | — | ✅ | Duyệt theo hạn mức |
| Chuyển đề xuất làm thành lệnh SX | Trình | — | — | ✅ phát hành | — | — |
| Kiểm tra vật tư và năng lực trước khi phát hành lệnh | Đọc | — | Xác nhận tồn | ✅ | — | — |
| Dời, hủy PO và lệnh theo thông điệp | ✅ đề nghị | — | — | ✅ lệnh SX | ✅ PO | — |
| Báo trễ giao hàng cho khách | Báo | ✅ liên hệ khách | — | — | — | — |
| Đóng PO, lệnh đã xong | — | — | ✅ | ✅ | ✅ | — |

**Ranh giới cốt lõi:** người **chạy MRP** không **duyệt PO** sinh ra từ lần chạy đó; duyệt PR và PO theo **hạn mức giá trị** do Thu mua và Kế toán nắm; Hoạch định chỉ đề nghị, không chọn nhà cung cấp hay giá. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 3. Hạch toán

Giai đoạn đề xuất **không tạo bút toán**. Bút toán chỉ xuất hiện khi hàng thật di chuyển.

| Sự kiện | Có bút toán? |
|---|---|
| MRP sinh đề xuất mua, đề xuất làm | Không |
| Chốt đề xuất (`FIRM`) | Không |
| Chuyển đề xuất thành PR, duyệt PR | Không |
| Phát hành PO | Không (cam kết mua, chưa phải nghĩa vụ ghi sổ; một số ERP ghi cam kết ngân sách nếu bật) |
| Phát hành lệnh SX | Không, cho tới khi cấp liệu |
| Nhận hàng, cấp liệu, nhập thành phẩm | **Có**, thuộc khối Kho, Mua hàng, Sản xuất |

Hậu quả tài chính của khâu này nằm ở chất lượng quyết định. Duyệt đề xuất hàng loạt không xem dẫn tới mua dư, hàng tồn chôn vốn, có thể phải lập dự phòng giảm giá hàng tồn kho. Để thông điệp hủy và dời muộn tồn đọng nghĩa là trả tiền cho hàng không cần. Chuyển đổi trễ gây thiếu hàng, phí giao gấp. Bút toán thật nằm ở [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md).

## 4. Điểm chạm & rủi ro

- **Nguồn đề xuất và công thức**: [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- **Lead time, cỡ lô, MOQ, vùng đóng băng**: [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- **Đề xuất mua chuyển thành PO, nhận hàng**: [Tổng quan Mua hàng](../3-mua-hang/0000-tong-quan-p2p.md), [Đơn mua hàng](../3-mua-hang/2000-don-mua-hang.md)
- **Đề xuất làm chuyển thành lệnh SX, cấp liệu**: [Tổng quan Sản xuất](../4-san-xuat/0000-tong-quan-san-xuat.md)
- **Tồn hiện có khi kiểm tra vật tư**: [Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)
- **Báo trễ cho khách**: [Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)
- **Quy đổi UOM khi chuyển đổi**: [Nguyên lý quy đổi UOM](../0-nen-tang/3020-nguyen-ly-quy-doi-uom.md)

**Rủi ro chính:**

- **Duyệt hàng loạt không xem**: mua dư mã ngưng dùng, mã giá trị lớn không ai kiểm.
- **Chỉ xử lý đề xuất mới, bỏ qua hủy và dời**: PO mở không còn nhu cầu vẫn nằm đó, MRP tưởng còn hàng về.
- **Chốt quá nhiều**: kế hoạch đóng băng, MRP mất khả năng tự điều chỉnh.
- **Chuyển đổi hai lần**: hai PO cho một nhu cầu.
- **Mất truy vết nhu cầu**: PO sinh ra mà không biết phục vụ đơn nào.
- **Ép ngày về quá khứ**: sửa ngày phát hành cho "đẹp" thay vì xử lý trễ thật.
- **Người chạy MRP tự duyệt PO**: vi phạm phân tách nhiệm vụ.
- **Ngoại lệ tồn đọng**: danh sách vài trăm dòng không ai nhận, người dùng ngừng tin hệ thống.

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ

| Khái niệm | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| Danh sách đề xuất | Planner Workbench: `MRP_RECOMMENDATIONS`* | Suggestions (Job / Purchase / Transfer)* | MD04, MD05, MD07, MD06 (collective display)*; `PLAF`* | Replenishment, đề xuất RFQ và MO nháp* |
| Thông điệp ngoại lệ | Exception messages (`MRP_ITEM_EXCEPTIONS`)* | Suggestion actions: expedite, delay, cancel*; kiểm chứng* | Exception messages trong MD04: 10 dời sớm, 15 dời muộn, 20 hủy*; nhóm ngoại lệ trên `MARC`* | Không có hệ thống ngoại lệ đầy đủ; dùng báo cáo Forecasted và cảnh báo trễ* |
| Chốt đề xuất | Firm Planned Order*; Time Fence* | Firm flag trên Suggestion* | Firming indicator trên planned order (`PLAF`)*; planning time fence* | MO nháp rồi xác nhận thủ công* |
| Chuyển đề xuất mua | Release to Purchasing → `PO_REQUISITIONS_INTERFACE_ALL`* | Purchase Suggestion → PO (Convert to PO)* | Planned order → `EBAN` (PR) → PO qua ME59N hoặc ME21N* | RFQ nháp → xác nhận thành `purchase.order`* |
| Chuyển đề xuất làm | Release to WIP → `WIP_JOB_SCHEDULE_INTERFACE`* | Job suggestion → Job Entry* | MD14 (chuyển planned order thành production order), CO40/CO41* | Xác nhận MO nháp* |
| Truy vết nhu cầu | Pegging trong Planner Workbench* | Demand pegging / Job Requirements* | Pegged requirements trong MD04* | Origin / Source Document* |
| Phê duyệt PR, PO | Document approval, approval hierarchy* | PO approval theo hạn mức* | Release strategy (PR, PO)* | Quy trình duyệt theo ngưỡng giá trị (cấu hình)* |

**Lưu ý Odoo:** hệ thống ngoại lệ ở mức cơ bản; rà soát đề xuất chủ yếu qua danh sách RFQ và MO nháp. Doanh nghiệp lớn cần bổ sung báo cáo ngoại lệ riêng theo mục 5C.

### B. Hệ thống tự xây: thiết kế tối thiểu

Dùng lại bảng `MRP_Planned_Order` (đã có `Status`, `Is_Firm`, `Converted_Doc`) ở bài 2000, và thêm hai bảng:

```sql
CREATE TABLE MRP_Exception (
    Exception_ID    BIGINT IDENTITY PRIMARY KEY,
    Run_ID          BIGINT NOT NULL,
    Item_ID         VARCHAR(50) NOT NULL,
    Site_ID         VARCHAR(20) NOT NULL,
    Exception_Type  VARCHAR(20) NOT NULL,   -- RELEASE_NOW | PAST_DUE | RESCHED_IN | RESCHED_OUT
                                            -- | CANCEL | EXCESS | SHORTAGE | NO_LEADTIME
    Planned_ID      BIGINT NULL,
    Doc_Type        CHAR(1) NULL,           -- P = PO, W = lệnh SX
    Doc_No          VARCHAR(30) NULL,
    Days_Shift      INT NULL,
    Value_Amt       DECIMAL(18,2) NULL,
    Status          VARCHAR(12) NOT NULL DEFAULT 'OPEN',  -- OPEN | ACKNOWLEDGED | RESOLVED
    Assigned_To     VARCHAR(50) NULL,
    Resolved_By     VARCHAR(50) NULL,
    Resolved_At     DATETIME2 NULL,
    Resolution_Note VARCHAR(400) NULL,
    Created_At      DATETIME2 NOT NULL DEFAULT SYSDATETIME()
);

CREATE TABLE MRP_Conversion_Log (
    Log_ID         BIGINT IDENTITY PRIMARY KEY,
    Planned_ID     BIGINT NOT NULL,
    Doc_Type       CHAR(1) NOT NULL,         -- P hoặc W
    Doc_No         VARCHAR(30) NOT NULL,
    Qty_Planned    DECIMAL(18,4) NOT NULL,
    Qty_Converted  DECIMAL(18,4) NOT NULL,
    Reason_Code    VARCHAR(20) NULL,         -- MOQ | LOT | SUPPLIER | MANUAL
    Converted_By   VARCHAR(50) NOT NULL,
    Converted_At   DATETIME2 NOT NULL DEFAULT SYSDATETIME(),
    CONSTRAINT UQ_Conv_Planned UNIQUE (Planned_ID)   -- mỗi đề xuất chuyển đổi một lần
);
```

Năm ràng buộc bắt buộc:

1. **Mỗi đề xuất chuyển đổi đúng một lần** (ràng buộc `UQ_Conv_Planned`); sau chuyển đổi, `Status = 'CONVERTED'` và không sửa được.
2. **Không chuyển đổi đề xuất của mã đã ngưng dùng, hoặc mã mua không có nhà cung cấp chính.**
3. **Chênh lệch giữa `Qty_Planned` và `Qty_Converted` lớn hơn 5% bắt buộc có `Reason_Code`.**
4. **Thông điệp ngoại lệ phải có người nhận (`Assigned_To`) và đóng bằng `Resolution_Note`**; quá hạn thì leo thang cho người quản lý.
5. **Người duyệt PO khác người chạy MRP tạo ra đề xuất đó.**

### C. Truy vấn kiểm soát

**Ngoại lệ còn mở quá 5 ngày, ưu tiên theo giá trị:**

```sql
SELECT e.Item_ID, e.Exception_Type, e.Doc_No, e.Days_Shift, e.Value_Amt,
       e.Assigned_To, DATEDIFF(DAY, e.Created_At, SYSDATETIME()) AS Days_Open
FROM MRP_Exception e
WHERE e.Status = 'OPEN'
  AND e.Created_At < DATEADD(DAY, -5, SYSDATETIME())
ORDER BY e.Value_Amt DESC;
```

**Đề xuất đã chốt nhưng ngày phát hành đã qua mà chưa chuyển đổi (chốt treo):**

```sql
SELECT o.Item_ID, o.Order_Type, o.Qty, o.Need_Date, o.Release_Date,
       DATEDIFF(DAY, o.Release_Date, CAST(GETDATE() AS DATE)) AS Days_Stuck
FROM MRP_Planned_Order o
WHERE o.Status = 'FIRM'
  AND o.Release_Date < CAST(GETDATE() AS DATE)
ORDER BY Days_Stuck DESC;
```

**Chuyển đổi lệch số lượng quá 5% mà không ghi lý do:**

```sql
SELECT l.Planned_ID, l.Doc_Type, l.Doc_No, l.Qty_Planned, l.Qty_Converted,
       (l.Qty_Converted - l.Qty_Planned) * 100.0 / NULLIF(l.Qty_Planned, 0) AS Diff_Pct
FROM MRP_Conversion_Log l
WHERE ABS(l.Qty_Converted - l.Qty_Planned) > 0.05 * l.Qty_Planned
  AND l.Reason_Code IS NULL;
```

**Các đề xuất mua cùng nhà cung cấp, cùng tuần có thể gộp:**

```sql
SELECT iv.Vendor_ID,
       DATEPART(YEAR, o.Release_Date) AS Yr,
       DATEPART(ISO_WEEK, o.Release_Date) AS Wk,
       COUNT(*) AS So_De_Xuat,
       SUM(o.Qty) AS Tong_SL
FROM MRP_Planned_Order o
JOIN Item_Vendor iv ON iv.Item_ID = o.Item_ID AND iv.Is_Primary = 1
WHERE o.Order_Type = 'P'
  AND o.Status IN ('PLANNED', 'FIRM')
GROUP BY iv.Vendor_ID, DATEPART(YEAR, o.Release_Date), DATEPART(ISO_WEEK, o.Release_Date)
HAVING COUNT(*) >= 2;
```

**PO mở quá hạn giao mà chưa nhận, hàng đang về ảo làm MRP bỏ sót nhu cầu:**

```sql
SELECT h.PO_No, h.Vendor_ID, s.Item_ID, s.Qty_Open, s.Promise_Date,
       DATEDIFF(DAY, s.Promise_Date, CAST(GETDATE() AS DATE)) AS Days_Overdue
FROM PO_Header h
JOIN PO_Shipment s ON s.PO_ID = h.PO_ID
WHERE h.Status IN ('SENT', 'CONFIRMED', 'PARTIAL')
  AND s.Qty_Open > 0
  AND s.Promise_Date < DATEADD(DAY, -7, CAST(GETDATE() AS DATE))
ORDER BY Days_Overdue DESC;
```

**PO được duyệt bởi chính người chạy MRP tạo ra đề xuất (vi phạm phân tách nhiệm vụ):**

```sql
SELECT o.Planned_ID, o.Item_ID, o.Converted_Doc, r.Run_By, h.Approved_By
FROM MRP_Planned_Order o
JOIN MRP_Run r    ON r.Run_ID = o.Run_ID
JOIN PO_Header h  ON h.PO_No = o.Converted_Doc
WHERE o.Order_Type = 'P'
  AND o.Status = 'CONVERTED'
  AND h.Approved_By = r.Run_By;
```

## 6. Bẫy thực chiến & Checklist

| # | Bẫy | Triệu chứng | Cách phòng tránh |
|---|---|---|---|
| 1 | Duyệt đề xuất hàng loạt không xem | Mua dư mã ngưng dùng, mã giá trị lớn không ai kiểm | Lọc theo thông điệp ngoại lệ; rà riêng mã giá trị cao |
| 2 | Chỉ xử lý đề xuất mới | PO không còn cần vẫn nằm, MRP tưởng còn hàng về | Giao người xử lý cả hủy và dời; báo cáo ngoại lệ hủy hằng tuần |
| 3 | Chốt quá nhiều | Kế hoạch đóng băng, nhu cầu đổi mà đề xuất không đổi | Chỉ chốt trong vùng đóng băng hoặc khi đã cam kết; rà chốt treo hằng tuần |
| 4 | Chốt mà không chuyển đổi | Đề xuất chốt nằm quá ngày phát hành | Truy vấn chốt treo; quy định thời hạn chuyển đổi |
| 5 | Chuyển đổi hai lần | Hai PO cho một nhu cầu | Ràng buộc duy nhất; trạng thái `CONVERTED` khóa sửa |
| 6 | Sửa ngày về quá khứ cho "sạch" | Đề xuất trễ biến mất khỏi danh sách nhưng hàng vẫn thiếu | Xử lý thật: rút ngắn lead time, đổi nguồn, báo khách |
| 7 | Mất truy vết nhu cầu | PO sinh ra mà không biết phục vụ đơn nào | Giữ pegging; lưu `Parent_Planned` và liên kết SO |
| 8 | Chuyển đổi lệch số lượng không lý do | Lệch MOQ lặp lại, không ai sửa thông số | Bắt buộc ghi lý do; rà lệch định kỳ để sửa thông số |
| 9 | Người chạy MRP tự duyệt PO | Một người lập và duyệt, rủi ro gian lận và sai sót | Phân quyền chạy MRP khác duyệt PO; truy vấn kiểm tra |
| 10 | Ngoại lệ tồn đọng không ai nhận | Danh sách vài trăm dòng, người dùng ngừng xem | Gán người nhận, có hạn xử lý, leo thang khi quá hạn |

**Checklist trước go-live:**

- [ ] Đã định nghĩa vòng đời đề xuất: mềm, chốt, đã chuyển đổi, đã hủy; ai được chuyển trạng thái nào.
- [ ] Vùng đóng băng đã khai báo theo thực tế xưởng và nhà cung cấp.
- [ ] Có quy tắc chốt: khi nào chốt, ai chốt, thời hạn chuyển đổi sau khi chốt.
- [ ] Đã bật các loại thông điệp ngoại lệ (phát hành ngay, dời sớm, dời muộn, hủy, thừa, thiếu).
- [ ] Mỗi loại ngoại lệ có người nhận và hạn xử lý; có cơ chế leo thang.
- [ ] Chuyển đổi đề xuất thành PR, PO, lệnh SX đã chạy thử, giữ được truy vết nhu cầu.
- [ ] Hạn mức phê duyệt PR và PO đã cấu hình; người duyệt khác người chạy MRP.
- [ ] Có log chuyển đổi, bắt buộc lý do khi chênh lệch số lượng.
- [ ] Đã chạy các truy vấn kiểm soát ở mục 5C và xử lý hết kết quả.
- [ ] Có quy trình báo Kinh doanh khi xuất hiện thông điệp thiếu không thể đáp ứng.
- [ ] Có buổi rà soát ngoại lệ định kỳ (hằng ngày hoặc hằng tuần) và báo cáo ngoại lệ tồn đọng.

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- [Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md)
- [Mua hàng: Đơn mua hàng](../3-mua-hang/2000-don-mua-hang.md)
- [Sản xuất: Tổng quan](../4-san-xuat/0000-tong-quan-san-xuat.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>