---
id: tong-quan-ke-hoach
title: "Tổng quan Kế hoạch (MRP/MPS)"
sidebar_label: Tổng quan Kế hoạch
slug: /erp-nghiep-vu/ke-hoach/tong-quan
sidebar_position: 0
description: "Bức tranh toàn cảnh Kế hoạch: nhu cầu, nổ BOM, nhu cầu ròng, đề xuất mua và đề xuất sản xuất — cùng ranh giới trách nhiệm với kho, mua hàng, sản xuất và bán hàng."
date: 2026-12-05
last_update:
  date: 2026-12-05
tags: [erp, ke-hoach, mrp, mps, tong-quan]
---

# Tổng quan Kế hoạch (MRP/MPS)

Kế hoạch là nơi trả lời câu hỏi **mua gì, làm gì, bao nhiêu, khi nào**. Kho ghi lại những gì đã xảy ra; Kế hoạch quyết định những gì *sẽ* xảy ra. Hầu hết đơn mua và lệnh sản xuất không tự phát sinh, chúng được tạo ra từ đây, và hỏng ở bất kỳ khâu nào cũng dẫn tới cùng một kết quả: **thiếu hàng khi cần, hoặc dư hàng không ai cần**.

Khối này không tạo bút toán và không làm thay đổi tồn kho. Nó chỉ cho ra **đề xuất**; chỉ khi đề xuất được chuyển thành chứng từ thật (PO, lệnh sản xuất) thì mới tác động tới kho và kế toán. Chi tiết từng bước nằm ở các bài riêng trong cùng khối.

## Quy trình gồm sáu bước

```mermaid
flowchart LR
    DEM["1. Nhu cầu<br/>SO, dự báo"] --> NET["2. Nhu cầu ròng<br/>trừ tồn, trừ hàng đang về"]
    NET --> BOM["3. Nổ BOM<br/>nhu cầu tầng dưới"]
    BOM --> LOT["4. Cỡ lô & lead time<br/>làm tròn, lùi ngày"]
    LOT --> SUG["5. Đề xuất<br/>mua / sản xuất"]
    SUG --> REV["6. Rà soát & chốt<br/>chuyển thành PO, lệnh SX"]
    REV -.->|tồn kho thực tế<br/>quay lại| NET
```

Điểm mấu chốt: **MRP không thông minh hơn dữ liệu đưa vào**. Tồn kho ảo, BOM sai hay lead time sai đều khiến MRP tính sai một cách rất chính xác. MRP cũng không phải cơ chế duy nhất; điểm đặt hàng lại, min-max, mua/làm theo đơn vẫn là các lựa chọn hợp lệ và thường chạy song song trong một doanh nghiệp.

## Ba nhóm tài liệu

### 🟢 I. Dữ liệu gốc & Thiết lập nền tảng (Master Data & Setup)

*Mục đích: Xác lập nhu cầu đến từ đâu và các thông số để MRP tính được — trước khi chạy kế hoạch lần đầu.*

- **[1000 Thông số kế hoạch](./1000-thong-so-ke-hoach.md)** — Lead time, cỡ lô, tồn an toàn, điểm đặt hàng lại, chính sách mua hay làm.
- **[1010 Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)** — Nhu cầu độc lập và phụ thuộc, dự báo, tiêu hao dự báo bằng đơn thật.

### 🟡 II. Vận hành Kế hoạch (Operations)

*Mục đích: Luồng chạy thật của một chu kỳ kế hoạch, từ nhu cầu tới đề xuất được chốt.*

- **[2000 MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)** — Công thức nhu cầu ròng, nổ BOM nhiều tầng, chế độ chạy tính lại toàn bộ và tính theo thay đổi.
- **[2010 Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)** — PR/PO đề xuất, lệnh sản xuất đề xuất, chốt cứng và mềm, thông điệp ngoại lệ.
- **[2020 Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md)** — Reorder point, min-max, mua/làm theo đơn, kanban, và cách chọn phương pháp cho từng nhóm mã.

### 🔴 III. Kiểm soát & Báo cáo (Control & Reporting)

*Mục đích: Đo độ tin cậy của kế hoạch và học từ các sai sót thực tế.*

- **[3000 Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md)** — Độ chính xác dự báo, đề xuất trễ, thông điệp ngoại lệ tồn đọng, tồn dư theo mã.
- **[9000 Bẫy thực chiến kế hoạch](./9000-bay-ke-hoach.md)** — Những lỗi khiến MRP đề xuất sai mà hệ thống vẫn chạy không báo lỗi.

## Ranh giới trách nhiệm

| Việc | Kế hoạch quyết định | Kho | Mua hàng / Sản xuất | Bán hàng |
|---|---|---|---|---|
| Nhu cầu là bao nhiêu, khi nào | Tổng hợp và chốt | — | — | ✅ cung cấp SO, dự báo |
| Tồn hiện có là bao nhiêu | — | ✅ giữ số chính xác | — | — |
| Cần mua / làm bao nhiêu, khi nào | ✅ đề xuất | — | — | — |
| Phát hành PO, nhà cung cấp nào, giá nào | — | — | ✅ Mua hàng | — |
| Phát hành lệnh sản xuất, cấp liệu | — | — | ✅ Sản xuất | — |
| Thông số kế hoạch (lead time, cỡ lô, tồn an toàn) | ✅ đề xuất giá trị | — | Xác nhận lead time thực tế | — |

Nguyên tắc: **người chạy MRP không tự duyệt PO**, và người nhập thông số kế hoạch không tự phát hành PO từ chính thông số đó. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## Kế hoạch liên quan gì tới các phần khác

- **Kho** cung cấp tồn hiện có và hàng đang giữ để MRP trừ vào nhu cầu: [Giữ hàng, phân bổ & ATP](../1-kho/2010-giu-hang-phan-bo-va-atp.md)
- **Bán hàng** cung cấp nhu cầu độc lập (SO, dự báo): [Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)
- **Mua hàng** nhận đề xuất mua, chuyển thành PO; PO mở là hàng đang về: [Tổng quan Mua hàng](../3-mua-hang/0000-tong-quan-p2p.md)
- **Sản xuất** cung cấp BOM, routing, lead time và nhận đề xuất làm lệnh sản xuất: [Tổng quan Sản xuất](../4-san-xuat/0000-tong-quan-san-xuat.md)
- **Nền tảng** giữ mã hàng và quy đổi đơn vị; sai UOM thì mua gấp 10 lần hoặc chỉ bằng một phần mười nhu cầu: [Nguyên lý quy đổi UOM](../0-nen-tang/3020-nguyen-ly-quy-doi-uom.md)

## Bắt đầu đọc từ đâu

Nếu triển khai từ đầu, đọc theo thứ tự 1000 → 9000. Nếu đang xử lý sự cố, đi thẳng tới bài tương ứng:

- Hệ thống đề xuất mua hoặc làm mà không hiểu vì sao → [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- Đề xuất luôn trễ, quá nhiều hoặc quá ít → [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- Không chắc nên dùng MRP hay min-max cho nhóm hàng này → [Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md)
- Đề xuất tồn đọng hàng tháng không ai xử lý → [Bẫy thực chiến kế hoạch](./9000-bay-ke-hoach.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>