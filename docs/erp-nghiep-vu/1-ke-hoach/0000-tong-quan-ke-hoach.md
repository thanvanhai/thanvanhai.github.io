---
id: tong-quan-ke-hoach
title: "Tổng quan Kế hoạch (S&OP/MPS/MRP)"
sidebar_label: Tổng quan Kế hoạch
slug: /erp-nghiep-vu/ke-hoach/tong-quan
sidebar_position: 0
description: "Bức tranh toàn cảnh Kế hoạch: S&OP cân cung cầu, MPS chốt tuần, MRP nổ BOM và nhu cầu ròng, cân bằng năng lực, kế hoạch nhiều kho và mã thay thế — cùng ranh giới trách nhiệm với kho, mua hàng, sản xuất và bán hàng."
date: 2026-12-05
last_update:
  date: 2026-12-08
tags: [erp, ke-hoach, sop, mps, mrp, tong-quan]
---

# Tổng quan Kế hoạch (S&OP/MPS/MRP)

Kế hoạch là nơi trả lời câu hỏi **mua gì, làm gì, bao nhiêu, khi nào**. Kho ghi lại những gì đã xảy ra; Kế hoạch quyết định những gì *sẽ* xảy ra. Hầu hết đơn mua và lệnh sản xuất không tự phát sinh, chúng được tạo ra từ đây, và hỏng ở bất kỳ khâu nào cũng dẫn tới cùng một kết quả: **thiếu hàng khi cần, hoặc dư hàng không ai cần**.

Khối này không tạo bút toán và không làm thay đổi tồn kho. Nó chỉ cho ra **kế hoạch và đề xuất**; chỉ khi đề xuất được chuyển thành chứng từ thật (PO, lệnh sản xuất) thì mới tác động tới kho và kế toán. Chi tiết từng bước nằm ở các bài riêng trong cùng khối.

Câu hỏi này được trả lời ở **ba tầng**, và mỗi tầng có gói thời gian riêng:

| Tầng | Gói thời gian | Trả lời | Bài |
|---|---|---|---|
| **S&OP** | Tháng, 12–18 tháng | Bán bao nhiêu, làm bao nhiêu, thiếu thì cắt ai | [3010](./3010-s-op-va-can-bang-cung-cau.md) |
| **MPS** | Tuần, 4–12 tuần | Làm mã nào, tuần nào | [2030](./2030-mps-va-ke-hoach-san-xuat-tuan.md) |
| **MRP** | Ngày | Mua gì, làm gì, khi nào, bao nhiêu | [2000](./2000-mrp-no-bom-nhu-cau-rong.md) |

Ba tầng này **không thay thế nhau**. Chỉ chạy MRP mà không có MPS thì kế hoạch nhảy theo từng đơn lẻ; chỉ có S&OP mà không có MRP thì không ai biết phải mua gì.

## Quy trình gồm tám bước

```mermaid
flowchart LR
    DEM["1. Nhu cầu<br/>SO, dự báo"] --> SOP["2. S&OP<br/>cân cung - cầu theo tháng"]
    SOP --> MPS["3. MPS<br/>làm gì, tuần nào"]
    MPS --> NET["4. Nhu cầu ròng<br/>trừ tồn, trừ hàng đang về"]
    NET --> BOM["5. Nổ BOM<br/>nhu cầu tầng dưới"]
    BOM --> LOT["6. Cỡ lô & lead time<br/>làm tròn, lùi ngày"]
    LOT --> SUG["7. Đề xuất<br/>mua / sản xuất"]
    SUG --> REV["8. Rà soát & chốt<br/>chuyển thành PO, lệnh SX"]
    REV -.->|năng lực và tồn thực tế<br/>quay lại| SOP
```

Bốn bước đầu là **tầng kế hoạch chủ đạo** (S&OP chốt tháng, MPS chốt tuần); bốn bước sau là **tầng thực thi vật tư** (MRP theo ngày). Bỏ tầng trên, MRP nhảy theo từng đơn lẻ; bỏ tầng dưới, kế hoạch không thành đề xuất mua và làm được.

**Đọc sơ đồ:** mũi tên nét đứt ở cuối là phần hay bị bỏ. Năng lực thực tế và tồn thực tế phải quay lại S&OP, nếu không mỗi tháng lại hứa một kế hoạch không khả thi.

Điểm mấu chốt: **MRP không thông minh hơn dữ liệu đưa vào**. Tồn kho ảo, BOM sai hay lead time sai đều khiến MRP tính sai một cách rất chính xác. MRP cũng không phải cơ chế duy nhất; điểm đặt hàng lại, min-max, mua/làm theo đơn vẫn là các lựa chọn hợp lệ và thường chạy song song trong một doanh nghiệp.

## Bốn nhóm tài liệu

### 🟢 I. Dữ liệu gốc & Thiết lập nền tảng (Master Data & Setup)

*Mục đích: Xác lập nhu cầu đến từ đâu và các thông số để MRP tính được — trước khi chạy kế hoạch lần đầu.*

- **[1000 Thông số kế hoạch](./1000-thong-so-ke-hoach.md)** — Lead time, cỡ lô, tồn an toàn, điểm đặt hàng lại, chính sách mua hay làm.
- **[1010 Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)** — Nhu cầu độc lập và phụ thuộc, dự báo, tiêu hao dự báo bằng đơn thật.

### 🟡 II. Hoạch định tổng thể & năng lực (Planning & Capacity)

*Mục đích: Chốt làm gì ở tầng tháng và tuần, và kiểm tra xưởng có làm nổi không — trước khi MRP sinh đề xuất.*

- **[2030 MPS & kế hoạch sản xuất theo tuần](./2030-mps-va-ke-hoach-san-xuat-tuan.md)** — Chọn mã lên MPS, bảng theo gói tuần, chốt phiên bản, giao diện sang MRP.
- **[2040 Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md)** — RCCP cho MPS, CRP cho MRP, bảng tải so với năng lực, cách xử lý quá tải.
- **[2050 Kế hoạch nhiều kho & chuyển kho](./2050-ke-hoach-nhieu-kho-va-chuyen-kho.md)** — Netting theo site, nhu cầu nội bộ, hàng đi đường, lead time vận chuyển, DRP.
- **[2060 Mã thay thế & ngày hiệu lực](./2060-ma-thay-the-va-ngay-hieu-luc.md)** — Nhóm thay thế, thay thế một chiều, ngày hiệu lực BOM và lỗi nổ BOM sai thời điểm.

### 🟠 III. Vận hành Kế hoạch (Operations)

*Mục đích: Luồng chạy thật của một chu kỳ kế hoạch, từ nhu cầu tới đề xuất được chốt.*

- **[2000 MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)** — Công thức nhu cầu ròng, nổ BOM nhiều tầng, chế độ chạy tính lại toàn bộ và tính theo thay đổi.
- **[2010 Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)** — PR/PO đề xuất, lệnh sản xuất đề xuất, chốt cứng và mềm, thông điệp ngoại lệ.
- **[2020 Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md)** — Reorder point, min-max, mua/làm theo đơn, kanban, và cách chọn phương pháp cho từng nhóm mã.

### 🔴 IV. Kiểm soát & Báo cáo (Control & Reporting)

*Mục đích: Đo độ tin cậy của kế hoạch, cân bằng cung cầu ở tầng công ty và học từ các sai sót thực tế.*

- **[3000 Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md)** — Độ chính xác dự báo, đề xuất trễ, thông điệp ngoại lệ tồn đọng, tồn dư theo mã.
- **[3010 S&OP & cân bằng cung cầu](./3010-s-op-va-can-bang-cung-cau.md)** — Chu trình năm bước, kịch bản, phân bổ thiếu hụt, biên bản quyết định.
- **[9000 Bẫy thực chiến kế hoạch](./9000-bay-ke-hoach.md)** — Những lỗi khiến MRP đề xuất sai mà hệ thống vẫn chạy không báo lỗi.

## Ranh giới trách nhiệm

| Việc | Kế hoạch quyết định | Kho | Mua hàng / Sản xuất | Bán hàng |
|---|---|---|---|---|
| Nhu cầu là bao nhiêu, khi nào | Tổng hợp và chốt | — | — | ✅ cung cấp SO, dự báo |
| Tồn hiện có là bao nhiêu | — | ✅ giữ số chính xác | — | — |
| Cần mua / làm bao nhiêu, khi nào | ✅ đề xuất | — | — | — |
| Làm bao nhiêu ở tầng tháng và tuần | ✅ MPS chốt | — | Xác nhận năng lực | Đọc |
| Xưởng có làm nổi không | ✅ tính tải, đề xuất xử lý | — | ✅ xác nhận năng lực thật | — |
| Cắt đơn nào khi cung thiếu | ✅ tính, trình phân bổ | — | — | ✅ đề xuất, giải trình với khách |
| Dùng mã thay thế nào khi thiếu | ✅ chọn trong nhóm đã duyệt | Xuất theo mã được duyệt | ✅ duyệt quan hệ thay thế | Xác nhận nếu ảnh hưởng khách |
| Phát hành PO, nhà cung cấp nào, giá nào | — | — | ✅ Mua hàng | — |
| Phát hành lệnh sản xuất, cấp liệu | — | — | ✅ Sản xuất | — |
| Thông số kế hoạch (lead time, cỡ lô, tồn an toàn) | ✅ đề xuất giá trị | — | Xác nhận lead time thực tế | — |

Nguyên tắc: **người chạy MRP không tự duyệt PO**, và người nhập thông số kế hoạch không tự phát hành PO từ chính thông số đó. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## Kế hoạch liên quan gì tới các phần khác

- **Kho** cung cấp tồn hiện có và hàng đang giữ để MRP trừ vào nhu cầu: [Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)
- **Bán hàng** cung cấp nhu cầu độc lập (SO, dự báo): [Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)
- **Mua hàng** nhận đề xuất mua, chuyển thành PO; PO mở là hàng đang về: [Tổng quan Mua hàng](../3-mua-hang/0000-tong-quan-p2p.md)
- **Sản xuất** cung cấp BOM, routing, lead time và nhận đề xuất làm lệnh sản xuất: [Tổng quan Sản xuất](../4-san-xuat/0000-tong-quan-san-xuat.md)
- **Nền tảng** giữ mã hàng và quy đổi đơn vị; sai UOM thì mua gấp 10 lần hoặc chỉ bằng một phần mười nhu cầu: [Nguyên lý quy đổi UOM](../0-nen-tang/3020-nguyen-ly-quy-doi-uom.md)
- **Kho** cũng là nơi có cấu trúc site và giao dịch chuyển kho — đầu vào của kế hoạch nhiều kho: [Cấu trúc kho & vị trí](../2-kho/1000-cau-truc-kho-va-vi-tri.md), [Giao dịch nhập, xuất & chuyển](../2-kho/2000-giao-dich-nhap-xuat-chuyen.md)
- **Kế toán** cung cấp giá trị tồn, chi phí giờ máy và ràng buộc vốn lưu động cho S&OP: [Giá vốn & định giá tồn kho](../6-ke-toan/ke-toan-tong-hop/1010-gia-von-va-dinh-gia-ton-kho.md)

## Bắt đầu đọc từ đâu

Nếu triển khai từ đầu, đọc theo thứ tự 1000 → 9000. Trình tự gợi ý cho một doanh nghiệp chưa có kế hoạch:

1. **Nền dữ liệu:** [Thông số kế hoạch](./1000-thong-so-ke-hoach.md) → [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
2. **Tầng kế hoạch:** [MPS & kế hoạch sản xuất theo tuần](./2030-mps-va-ke-hoach-san-xuat-tuan.md) → [Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md)
3. **Tầng vật tư:** [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md) → [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)
4. **Mở rộng:** [Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md) → [Kế hoạch nhiều kho & chuyển kho](./2050-ke-hoach-nhieu-kho-va-chuyen-kho.md) → [Mã thay thế & ngày hiệu lực](./2060-ma-thay-the-va-ngay-hieu-luc.md)
5. **Quản trị:** [Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md) → [S&OP & cân bằng cung cầu](./3010-s-op-va-can-bang-cung-cau.md) → [Bẫy thực chiến kế hoạch](./9000-bay-ke-hoach.md)

Nếu đang xử lý sự cố, đi thẳng tới bài tương ứng:

- Hệ thống đề xuất mua hoặc làm mà không hiểu vì sao → [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- Đề xuất luôn trễ, quá nhiều hoặc quá ít → [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- Không chắc nên dùng MRP hay min-max cho nhóm hàng này → [Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md)
- Kế hoạch đẹp nhưng xưởng vẫn trễ → [Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md)
- Tồn kho hai nơi không khớp, hàng đi đường biến mất → [Kế hoạch nhiều kho & chuyển kho](./2050-ke-hoach-nhieu-kho-va-chuyen-kho.md)
- Hết một mã là đứng chuyền dù kho có mã tương đương → [Mã thay thế & ngày hiệu lực](./2060-ma-thay-the-va-ngay-hieu-luc.md)
- Kinh doanh, sản xuất, tài chính không thống nhất được con số → [S&OP & cân bằng cung cầu](./3010-s-op-va-can-bang-cung-cau.md)
- Đề xuất tồn đọng hàng tháng không ai xử lý → [Bẫy thực chiến kế hoạch](./9000-bay-ke-hoach.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>