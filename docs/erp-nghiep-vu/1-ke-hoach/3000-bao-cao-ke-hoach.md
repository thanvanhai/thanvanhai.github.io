---
id: bao-cao-ke-hoach
title: "Báo cáo kế hoạch"
slug: /erp-nghiep-vu/ke-hoach/bao-cao-ke-hoach
sidebar_position: 3000
description: "Đo độ tin cậy của kế hoạch: độ chính xác dự báo (WAPE, bias, tracking signal), đề xuất trễ, ngoại lệ tồn đọng, tồn dư và tồn chậm luân chuyển theo mã, tuân thủ kế hoạch và mức phục vụ, cùng các truy vấn kiểm soát."
date: 2026-12-05
last_update:
  date: 2026-12-05
tags: [erp, ke-hoach, bao-cao, kpi, wape, ton-du]
---

# Báo cáo kế hoạch

Chạy MRP xong và duyệt đề xuất xong vẫn chưa biết kế hoạch **tốt hay xấu**. Muốn biết phải đo: dự báo lệch bao nhiêu, bao nhiêu đề xuất bị trễ, bao nhiêu ngoại lệ nằm đó không ai xử lý, hàng nào đang chất đống trong kho, và khách có nhận được hàng đúng hẹn không. Không đo thì mọi cuộc họp kế hoạch chỉ là cảm giác; đo sai thì còn tệ hơn, vì người ta sửa theo con số sai.

Bài này mô tả các chỉ số cốt lõi của khối Kế hoạch, công thức tính, cách đọc và cách biến chúng thành hành động. Nguồn dữ liệu của các chỉ số nằm ở [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md), [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md) và [Thông số kế hoạch](./1000-thong-so-ke-hoach.md).

## Nguyên lý (áp dụng mọi ERP)

1. **Báo cáo kế hoạch là cái gương, không tạo giao dịch và không tạo bút toán.** Nó đọc dữ liệu có sẵn và cho thấy kế hoạch đang vận hành thế nào; việc sửa nằm ở thông số, dữ liệu gốc và quyết định của con người.
2. **Phải đo cả hai phía: thiếu và thừa.** Chỉ đo thiếu hàng thì mọi người đẩy tồn an toàn lên và chôn vốn; chỉ đo tồn dư thì mọi người cắt tồn và dừng chuyền. Một bộ chỉ số tốt luôn có cặp đối trọng.
3. **Dự báo đo bằng hai thứ: sai số tuyệt đối và độ lệch có dấu.** Sai số tuyệt đối (WAPE) cho biết dự báo lệch bao nhiêu; độ lệch có dấu (bias) cho biết dự báo luôn cao hay luôn thấp. Một dự báo sai ngẫu nhiên khác hẳn một dự báo luôn thấp, vì cái sau sửa được.
4. **Dự báo phải đo ở đúng độ trễ (lag).** So dự báo lập **trước** một khoảng bằng lead time với thực tế. So dự báo được chỉnh sửa sát ngày với thực tế luôn đẹp và vô nghĩa, vì MRP đã phải ra quyết định mua từ lâu trước đó.
5. **Trung bình toàn công ty che mất mã tệ.** Mười nghìn mã sai nhẹ che ba mươi mã sai nặng. Luôn xem theo mã và nhóm mã, xếp theo giá trị (ABC) để ưu tiên.
6. **Phải lưu ảnh chụp (snapshot) theo thời gian.** Mỗi lần chạy MRP, đề xuất và ngoại lệ bị thay thế. Muốn biết tuần trước hoặc tháng trước thế nào, phải chụp lại và giữ lịch sử.
7. **Chỉ số phải truy ngược được.** Con số tổng phải bấm ra được danh sách mã, đề xuất, chứng từ đứng sau nó; nếu không, báo cáo chỉ gây tranh cãi chứ không gây hành động.
8. **Mỗi chỉ số có người chịu trách nhiệm và ngưỡng.** Chỉ số không có chủ và không có ngưỡng hành động thì chỉ là trang trí.
9. **Báo cáo chỉ đúng khi dữ liệu nền đúng.** Tồn kho ảo, UOM lệch, đơn không đóng làm mọi chỉ số đẹp hoặc xấu giả. Sửa dữ liệu gốc trước khi tin báo cáo.

### Thuật ngữ cần nắm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **WAPE** | Tổng sai số tuyệt đối chia tổng thực tế; sai số dự báo theo phần trăm, ổn định hơn MAPE |
| **MAPE** | Trung bình sai số tuyệt đối theo phần trăm của từng kỳ; hỏng khi thực tế gần 0 |
| **Bias (độ lệch)** | Tổng (dự báo trừ thực tế); âm là dự báo thấp, dương là dự báo cao |
| **Tracking signal** | Tổng sai số có dấu chia cho sai số tuyệt đối trung bình (MAD); báo dự báo lệch một phía |
| **Forecast lag** | Khoảng cách giữa lúc lập dự báo và kỳ được dự báo |
| **Ngày tồn (days of supply)** | Tồn hiện có chia nhu cầu trung bình mỗi ngày |
| **Vòng quay tồn kho** | Giá vốn hàng bán trong năm chia tồn kho bình quân |
| **Tồn dư (excess)** | Phần tồn vượt số ngày hoặc số tuần nhu cầu cho phép |
| **E&O (excess and obsolete)** | Tồn dư và tồn lỗi thời, không còn nhu cầu |
| **Tuân thủ kế hoạch (schedule adherence)** | Tỷ lệ đề xuất được thực hiện đúng ngày phát hành |
| **OTIF (on time in full)** | Tỷ lệ dòng đơn giao đúng hạn và đủ số lượng |
| **Ngoại lệ tồn đọng (exception backlog)** | Thông điệp ngoại lệ còn mở quá hạn xử lý |
| **S&OP** | Cuộc họp định kỳ chốt cân bằng cung cầu giữa Kinh doanh, Hoạch định, Sản xuất, Thu mua và Tài chính |

### Bộ chỉ số cốt lõi

| Chỉ số | Công thức | Đọc thế nào |
|---|---|---|
| **Sai số dự báo (WAPE)** | Tổng sai số tuyệt đối / tổng thực tế | Càng thấp càng tốt; so theo nhóm mã, không so chéo mã đều với mã thất thường |
| **Độ lệch dự báo (bias)** | Tổng (dự báo − thực tế) | Gần 0 là tốt; luôn âm là thiếu hàng, luôn dương là tồn dư |
| **Tracking signal** | Tổng (thực tế − dự báo) / MAD | Ngoài khoảng ±4 là dự báo lệch một phía, cần xem lại |
| **Đề xuất trễ** | Số đề xuất có ngày phát hành đã qua, theo tuổi | Tăng là lead time khai sai hoặc không ai xử lý |
| **Ngoại lệ tồn đọng** | Ngoại lệ còn mở quá hạn / tổng ngoại lệ | Cao là người dùng ngừng tin hệ thống |
| **Tồn dư** | (Tồn − nhu cầu N tuần) × giá, chỉ khi dương | Giá trị chôn vốn có thể tránh |
| **Ngày tồn, vòng quay** | Tồn / nhu cầu ngày; giá vốn / tồn bình quân | Đo tốc độ chuyển hóa |
| **Tuân thủ kế hoạch** | Đề xuất thực hiện đúng hạn / tổng đề xuất | Thấp là kế hoạch không khả thi hoặc không được thực thi |
| **OTIF** | Dòng đơn đúng hạn và đủ / tổng dòng đơn | Kết quả cuối cùng mà khách nhìn thấy |

## 1. Luồng vận hành

```mermaid
flowchart TB
    SRC["Nguồn dữ liệu<br/>MRP chạy, đề xuất, ngoại lệ,<br/>dự báo, nhu cầu thực tế, PO, SO, tồn kho"] --> SNAP["1. Chụp snapshot hằng tuần<br/>lưu, không sửa"]
    SNAP --> KPI["2. Tính chỉ số<br/>theo mã, nhóm mã, toàn công ty"]
    KPI --> DASH["3. Bảng chỉ số theo vai trò<br/>mỗi chỉ số có ngưỡng"]
    DASH --> MEET["4. Họp rà soát tuần / S&OP<br/>xem chỉ số vượt ngưỡng"]
    MEET --> ACT["5. Hành động<br/>sửa thông số, dọn ngoại lệ,<br/>đổi phương pháp, điều chỉnh dự báo"]
    ACT -.->|"kết quả đo ở kỳ sau"| SRC
```

**Đọc sơ đồ:** vòng lặp quay lại nguồn dữ liệu là mục đích của cả bài. Một chỉ số không dẫn tới hành động ở bước 5 là chỉ số thừa.

### Ví dụ có số: từ dữ liệu đến hành động

**Bước 1: sai số và độ lệch dự báo.** Mã **A** dự báo 100 cái mỗi tuần, đo ở độ trễ bằng lead time (dự báo lập 4 tuần trước). Sáu tuần gần nhất:

| | W1 | W2 | W3 | W4 | W5 | W6 | Tổng |
|---|---|---|---|---|---|---|---|
| Dự báo | 100 | 100 | 100 | 100 | 100 | 100 | 600 |
| Thực tế | 120 | 130 | 125 | 140 | 135 | 150 | 800 |
| Thực tế − dự báo | +20 | +30 | +25 | +40 | +35 | +50 | **+200** |

```
WAPE            = 200 / 800 = 25%
Bias            = tổng (dự báo − thực tế) = −200  (dự báo luôn thấp)
MAD             = 200 / 6 ≈ 33,3
Tracking signal = tổng (thực tế − dự báo) / MAD = 200 / 33,3 = 6,0
```

WAPE 25% chưa nói được điều gì khẩn cấp, nhưng **tracking signal 6,0 vượt xa ngưỡng ±4**: cả sáu tuần liên tiếp đều thấp hơn thực tế. Đây không phải sai số ngẫu nhiên mà là dự báo lệch một phía. Hành động: hỏi Kinh doanh vì sao nhu cầu tăng, nâng mức dự báo (khoảng 130 cái mỗi tuần), và xem lại tồn an toàn trong [Thông số kế hoạch](./1000-thong-so-ke-hoach.md). Nếu chỉ nhìn WAPE trung bình toàn công ty thì mã này bị che mất.

**Bước 2: đề xuất trễ và ngoại lệ tồn đọng.** Cuối tuần có 100 thông điệp ngoại lệ còn mở, phân theo tuổi:

| Tuổi ngoại lệ | Số lượng |
|---|---|
| 0 đến 3 ngày | 40 |
| 4 đến 7 ngày | 25 |
| 8 đến 14 ngày | 20 |
| Trên 14 ngày | 15 |
| **Tổng** | **100** |

```
Tồn đọng quá 7 ngày = (20 + 15) / 100 = 35%
Tồn đọng quá 14 ngày = 15 / 100 = 15%
```

Quy ước hạn xử lý là 5 ngày làm việc, mục tiêu tồn đọng quá 7 ngày dưới 10%. Con số 35% là mức báo động: nhóm 15 ngoại lệ quá 14 ngày thường là loại "hủy" và "dời muộn" không ai muốn đụng, và đó chính là hàng đang về ảo làm MRP bỏ sót nhu cầu (xem [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)). Hành động: giao từng ngoại lệ quá hạn cho một người cụ thể, ưu tiên theo giá trị.

**Bước 3: tồn dư theo mã.** Mã **E** có tồn 3.000 cái, nhu cầu trung bình 100 cái/tuần, giá 50.000 đồng. Quy ước tồn dư là phần vượt nhu cầu 12 tuần:

```
Ngày tồn         = 3.000 / (100 / 7) = 210 ngày  (30 tuần)
Tồn cho phép     = 100 × 12 = 1.200 cái
Tồn dư           = 3.000 − 1.200 = 1.800 cái
Giá trị tồn dư   = 1.800 × 50.000 = 90.000.000 đồng
```

Nếu kèm đó là mã không có nhu cầu trong 180 ngày thì chuyển nhóm **E&O** để xử lý riêng (thanh lý, trả nhà cung cấp, dùng thay thế). Ở cấp công ty, vòng quay tồn kho tính như sau, ví dụ giá vốn năm 12.000 triệu đồng và tồn bình quân 3.000 triệu đồng:

```
Vòng quay = 12.000 / 3.000 = 4 vòng/năm
Ngày tồn  = 365 / 4 ≈ 91 ngày
```

Vòng quay giảm theo quý là tín hiệu để xem lại cỡ lô, tồn an toàn và dự báo.

**Bước 4: tuân thủ kế hoạch và OTIF.** Trong tháng, MRP sinh 200 đề xuất mua đến hạn phát hành, trong đó 150 được chuyển thành PO đúng hoặc trước ngày phát hành:

```
Tuân thủ kế hoạch = 150 / 200 = 75%
```

Ở phía khách, 500 dòng đơn đến hạn giao trong tháng, 470 dòng giao đúng hạn và đủ số lượng:

```
OTIF = 470 / 500 = 94%
```

Đọc hai chỉ số cùng nhau: tuân thủ kế hoạch 75% (nhiều đề xuất không được thực hiện kịp) trong khi OTIF vẫn 94% cho thấy phần lớn hàng đã được cứu bằng tồn an toàn hoặc xử lý gấp. Đó là rủi ro ẩn: chi phí giao gấp và tồn an toàn cao đang che một quy trình thực thi kém.

## 2. Ai làm gì ở module nào

| Bước | Hoạch định | Kinh doanh | Kho | Kỹ thuật / Sản xuất | Thu mua | Kế toán |
|---|---|---|---|---|---|---|
| Chụp snapshot, duy trì công thức chỉ số | ✅ | — | — | — | — | — |
| Sai số và độ lệch dự báo | ✅ báo cáo | ✅ giải trình, chịu trách nhiệm | — | — | — | — |
| Đề xuất trễ, tuân thủ kế hoạch | ✅ | — | — | Chịu phần lệnh SX | Chịu phần PO | — |
| Xử lý ngoại lệ tồn đọng | ✅ giám sát | — | — | ✅ phần lệnh SX | ✅ phần PO | — |
| Tồn dư, E&O, vòng quay | ✅ đề xuất xử lý | Hỗ trợ tìm nhu cầu | ✅ số tồn chính xác | — | Trả hoặc đổi hàng | ✅ đánh giá, dự phòng |
| Độ tin cậy lead time | ✅ đối chiếu | — | Cung cấp ngày nhận | Cung cấp thực tế lệnh | ✅ làm việc với nhà cung cấp | — |
| OTIF, mức phục vụ | Đọc | ✅ | Đọc | Đọc | Đọc | — |
| Chủ trì họp rà soát tuần / S&OP | ✅ | ✅ | ✅ | ✅ | ✅ | Tham dự theo kỳ |

**Ranh giới cốt lõi:** Hoạch định **đo và công bố**, nhưng không tự chấm điểm chính mình ở các chỉ số nó chịu trách nhiệm (tuân thủ kế hoạch, ngoại lệ tồn đọng); số liệu lấy từ hệ thống, không nhập tay. Chủ sở hữu từng chỉ số phải khác người được lợi từ việc chỉnh số liệu. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 3. Hạch toán

Báo cáo kế hoạch **không tạo bút toán**. Nó đọc dữ liệu kế hoạch và dữ liệu giao dịch có sẵn.

| Sự kiện | Có bút toán? |
|---|---|
| Chụp snapshot, tính chỉ số, xem báo cáo | Không |
| Phát hiện tồn dư, E&O | Không, tự bản thân báo cáo |
| Quyết định lập dự phòng giảm giá hàng tồn kho, thanh lý, hủy | **Có**, thuộc khối Kế toán, theo chính sách của doanh nghiệp |

Báo cáo tồn dư và E&O là **đầu vào** để Kế toán đánh giá dự phòng giảm giá hàng tồn kho; Hoạch định đưa số lượng và lý do, Kế toán quyết định mức và thời điểm ghi nhận theo chuẩn mực áp dụng. Hậu quả tài chính của việc không đo cũng rõ ràng: tồn dư 90 triệu đồng ở một mã như ví dụ trên nhân với hàng trăm mã là vốn bị chôn không ai nhìn thấy. Bút toán thật nằm ở [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md).

## 4. Điểm chạm & rủi ro

- **Nguồn dự báo, nhu cầu thực tế và tiêu hao dự báo**: [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- **Đề xuất, ngoại lệ, chuyển đổi**: [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)
- **Thông số cần chỉnh khi chỉ số xấu**: [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- **Phương pháp kế hoạch cần đổi khi chỉ số xấu**: [Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md)
- **Số tồn thực tế và hàng đã giữ**: [Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)
- **Lead time nhà cung cấp, PO trễ**: [Tổng quan Mua hàng](../3-mua-hang/0000-tong-quan-p2p.md)
- **Lệnh sản xuất trễ**: [Tổng quan Sản xuất](../4-san-xuat/0000-tong-quan-san-xuat.md)
- **OTIF, cam kết giao hàng**: [Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)
- **Quy đổi UOM khi gộp số liệu**: [Nguyên lý quy đổi UOM](../0-nen-tang/3020-nguyen-ly-quy-doi-uom.md)

**Rủi ro chính:**

- **Đo dự báo cùng kỳ**: dự báo đã chỉnh sát ngày trông chính xác nhưng MRP đã mua từ trước đó.
- **Chỉ xem trung bình toàn công ty**: mã sai nặng bị che.
- **Không lưu snapshot**: không so được tuần này với tuần trước, không giải thích được xu hướng.
- **MAPE với nhu cầu gần 0**: mã bán ít cho sai số hàng nghìn phần trăm, kéo lệch cả báo cáo.
- **Chỉ đo thiếu hoặc chỉ đo thừa**: người dùng tối ưu một phía, đẩy vấn đề sang phía còn lại.
- **Tồn ảo**: tồn, ngày tồn, vòng quay đều sai theo.
- **Chỉ số không có chủ**: ai cũng thấy, không ai sửa.
- **Báo cáo không dẫn tới họp**: số liệu có mà không có hành động.

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ

| Khái niệm | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| Sai số dự báo | Forecast Comparison, Demantra accuracy*; báo cáo MRP tùy biến* | Không có báo cáo chuẩn đầy đủ; dùng BAQ và Dashboard để tính* | Forecast error trong module dự báo (MP80, MPBT)*; đánh giá MAD, tracking signal* | Không có chuẩn; dùng báo cáo tùy biến hoặc MPS (Enterprise)* |
| Đề xuất trễ | Late Order Report, Planner Workbench lọc theo ngày* | Suggestions lọc theo ngày bắt đầu* | MD06 / MD07, exception 02, 10*; MD04* | Lọc RFQ, MO nháp theo ngày* |
| Ngoại lệ tồn đọng | Exception Summary, Exception Messages*; `MRP_ITEM_EXCEPTIONS`* | Suggestion actions*; BAQ riêng* | MD06 theo nhóm ngoại lệ*; exception groups trên `MARC`* | Không có hệ thống ngoại lệ đầy đủ* |
| Tồn dư, ngày tồn | Inventory Value, Excess and Obsolete inventory report*; Item Cost* | Part Utilization*, Inventory Valuation, BAQ tồn theo ngày* | MC46 (Slow-Moving Items)*, MCBA (Stock Analysis)*, MB5L* | Báo cáo Inventory Valuation, Stock*; tuổi tồn kho cần bổ sung* |
| Tuân thủ kế hoạch | Report tùy biến trên `MRP_RECOMMENDATIONS`, `PO_REQUISITION`* | BAQ trên Suggestions và PO* | Báo cáo tùy biến trên `PLAF`, `EBAN`, `EKKO`* | Báo cáo tùy biến* |
| OTIF, mức phục vụ | OM Reports, Shipping Execution* | Order Status, Late Orders* | Delivery Performance (VL, LIS)*; SD reports* | Sales / Delivery analysis*; OTIF cần bổ sung* |
| Lưu lịch sử chỉ số | Snapshot MRP plan, lưu bản kế hoạch (Plan names)* | Không có chuẩn; bảng riêng ngoài hệ thống* | Snapshot trong LIS / MC*; BW / S4 analytics* | Không có chuẩn* |

**Lưu ý Epicor:** vì phần lớn chỉ số kế hoạch không có sẵn báo cáo chuẩn, cách làm phổ biến là viết **BAQ** cho từng chỉ số rồi dựng **Dashboard**, hoặc đẩy dữ liệu sang bảng riêng ngoài ERP để lưu snapshot. **Lưu ý Odoo:** MPS và Replenishment có số liệu thô nhưng không có sẵn WAPE, bias, tồn đọng ngoại lệ; thường cần báo cáo tùy biến hoặc công cụ BI ngoài.

### B. Hệ thống tự xây: thiết kế tối thiểu

```sql
CREATE TABLE MRP_Forecast_Accuracy (
    Item_ID        VARCHAR(50) NOT NULL,
    Site_ID        VARCHAR(20) NOT NULL,
    Period_Start   DATE NOT NULL,                -- kỳ được dự báo
    Lag_Weeks      INT NOT NULL,                 -- dự báo lập trước bao nhiêu tuần
    Forecast_Qty   DECIMAL(18,4) NOT NULL,       -- dự báo tại thời điểm lag, không sửa về sau
    Actual_Qty     DECIMAL(18,4) NOT NULL,       -- nhu cầu thực tế
    Computed_At    DATETIME2 NOT NULL DEFAULT SYSDATETIME(),
    PRIMARY KEY (Item_ID, Site_ID, Period_Start, Lag_Weeks)
);

CREATE TABLE MRP_KPI_Snapshot (
    Snapshot_Date       DATE NOT NULL,
    Item_ID             VARCHAR(50) NOT NULL,
    Site_ID             VARCHAR(20) NOT NULL,
    On_Hand_Qty         DECIMAL(18,4) NOT NULL,
    Avg_Weekly_Demand   DECIMAL(18,4) NOT NULL,  -- trung bình 13 tuần gần nhất
    Unit_Cost           DECIMAL(18,4) NOT NULL,
    Excess_Qty          DECIMAL(18,4) NOT NULL,  -- phần vượt N tuần nhu cầu
    Open_Exceptions     INT NOT NULL DEFAULT 0,
    Late_Planned_Orders INT NOT NULL DEFAULT 0,
    PRIMARY KEY (Snapshot_Date, Item_ID, Site_ID)
);

CREATE TABLE MRP_KPI_Target (
    KPI_Code       VARCHAR(30) NOT NULL,         -- WAPE | BIAS_TS | EXC_BACKLOG | EXCESS_WEEKS | OTIF | ADHERENCE
    Item_Class     VARCHAR(10) NOT NULL,         -- AX, AZ, ... hoặc ALL
    Warn_Value     DECIMAL(18,4) NOT NULL,
    Critical_Value DECIMAL(18,4) NOT NULL,
    Owner_Role     VARCHAR(30) NOT NULL,
    PRIMARY KEY (KPI_Code, Item_Class)
);
```

Năm ràng buộc bắt buộc:

1. **Snapshot chỉ ghi thêm, không sửa, không xóa**; tạo cố định mỗi tuần và sau mỗi lần chạy tính lại toàn bộ.
2. **`Forecast_Qty` lấy từ phiên bản dự báo đang hiệu lực ở thời điểm cách kỳ đó đúng `Lag_Weeks` tuần**, không bao giờ lấy từ bản chỉnh sát ngày.
3. **`Actual_Qty` lấy từ cùng một định nghĩa nhu cầu thực tế** với dữ liệu lịch sử ở [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md), cùng UOM.
4. **Mọi chỉ số có hàng trong `MRP_KPI_Target`** với ngưỡng cảnh báo, ngưỡng nghiêm trọng và vai trò chịu trách nhiệm; ngưỡng đặt theo nhóm mã, không dùng một ngưỡng cho tất cả.
5. **Phép chia luôn chặn mẫu số bằng 0** (`NULLIF`), và MAPE không dùng cho mã có nhu cầu gần 0; dùng WAPE.

### C. Truy vấn kiểm soát

**Sai số, độ lệch và tracking signal theo mã (độ trễ 4 tuần, 13 tuần gần nhất):**

```sql
SELECT a.Item_ID, a.Site_ID,
       SUM(ABS(a.Actual_Qty - a.Forecast_Qty)) * 100.0
           / NULLIF(SUM(a.Actual_Qty), 0)                    AS WAPE_Pct,
       SUM(a.Forecast_Qty - a.Actual_Qty)                    AS Bias,
       SUM(a.Actual_Qty - a.Forecast_Qty)
           / NULLIF(AVG(ABS(a.Actual_Qty - a.Forecast_Qty)), 0) AS Tracking_Signal
FROM MRP_Forecast_Accuracy a
WHERE a.Lag_Weeks = 4
  AND a.Period_Start >= DATEADD(WEEK, -13, CAST(GETDATE() AS DATE))
  AND a.Period_Start <  CAST(GETDATE() AS DATE)
GROUP BY a.Item_ID, a.Site_ID
HAVING ABS(SUM(a.Actual_Qty - a.Forecast_Qty)
           / NULLIF(AVG(ABS(a.Actual_Qty - a.Forecast_Qty)), 0)) > 4
ORDER BY ABS(SUM(a.Actual_Qty - a.Forecast_Qty)) DESC;
```

**Đề xuất trễ, phân theo tuổi:**

```sql
SELECT CASE
         WHEN DATEDIFF(DAY, o.Release_Date, CAST(GETDATE() AS DATE)) <= 3  THEN '1. 0-3 ngày'
         WHEN DATEDIFF(DAY, o.Release_Date, CAST(GETDATE() AS DATE)) <= 7  THEN '2. 4-7 ngày'
         WHEN DATEDIFF(DAY, o.Release_Date, CAST(GETDATE() AS DATE)) <= 14 THEN '3. 8-14 ngày'
         ELSE '4. Trên 14 ngày'
       END AS Tuoi_Tre,
       o.Order_Type, COUNT(*) AS So_De_Xuat
FROM MRP_Planned_Order o
WHERE o.Status IN ('PLANNED', 'FIRM')
  AND o.Release_Date < CAST(GETDATE() AS DATE)
GROUP BY CASE
         WHEN DATEDIFF(DAY, o.Release_Date, CAST(GETDATE() AS DATE)) <= 3  THEN '1. 0-3 ngày'
         WHEN DATEDIFF(DAY, o.Release_Date, CAST(GETDATE() AS DATE)) <= 7  THEN '2. 4-7 ngày'
         WHEN DATEDIFF(DAY, o.Release_Date, CAST(GETDATE() AS DATE)) <= 14 THEN '3. 8-14 ngày'
         ELSE '4. Trên 14 ngày'
       END, o.Order_Type
ORDER BY Tuoi_Tre;
```

**Ngoại lệ tồn đọng theo loại và tuổi:**

```sql
SELECT e.Exception_Type,
       SUM(CASE WHEN DATEDIFF(DAY, e.Created_At, SYSDATETIME()) <= 7 THEN 1 ELSE 0 END)  AS Trong_7_Ngay,
       SUM(CASE WHEN DATEDIFF(DAY, e.Created_At, SYSDATETIME()) > 7  THEN 1 ELSE 0 END)  AS Qua_7_Ngay,
       SUM(CASE WHEN DATEDIFF(DAY, e.Created_At, SYSDATETIME()) > 14 THEN 1 ELSE 0 END)  AS Qua_14_Ngay,
       SUM(ISNULL(e.Value_Amt, 0)) AS Tong_Gia_Tri
FROM MRP_Exception e
WHERE e.Status = 'OPEN'
GROUP BY e.Exception_Type
ORDER BY Qua_14_Ngay DESC;
```

**Tồn dư theo mã, xếp theo giá trị (snapshot mới nhất):**

```sql
SELECT TOP 50 s.Item_ID, s.Site_ID, s.On_Hand_Qty, s.Avg_Weekly_Demand,
       s.On_Hand_Qty / NULLIF(s.Avg_Weekly_Demand, 0)  AS Tuan_Ton,
       s.Excess_Qty,
       s.Excess_Qty * s.Unit_Cost                      AS Gia_Tri_Ton_Du
FROM MRP_KPI_Snapshot s
WHERE s.Snapshot_Date = (SELECT MAX(Snapshot_Date) FROM MRP_KPI_Snapshot)
  AND s.Excess_Qty > 0
ORDER BY Gia_Tri_Ton_Du DESC;
```

**Mã còn tồn nhưng không có nhu cầu 180 ngày (E&O):**

```sql
SELECT i.Item_ID, i.Site_ID, i.Qty_OnHand,
       MAX(h.Week_Start) AS Tuan_Nhu_Cau_Cuoi
FROM Inv_Position i
LEFT JOIN MRP_Demand_History h
       ON h.Item_ID = i.Item_ID AND h.Site_ID = i.Site_ID AND h.Qty > 0
WHERE i.Qty_OnHand > 0
GROUP BY i.Item_ID, i.Site_ID, i.Qty_OnHand
HAVING MAX(h.Week_Start) IS NULL
    OR MAX(h.Week_Start) < DATEADD(DAY, -180, CAST(GETDATE() AS DATE));
```

**Tuân thủ kế hoạch: tỷ lệ đề xuất mua chuyển đổi đúng hạn trong 30 ngày:**

```sql
SELECT COUNT(*) AS Tong_De_Xuat,
       SUM(CASE WHEN l.Converted_At <= DATEADD(DAY, 1, CAST(o.Release_Date AS DATETIME2))
                THEN 1 ELSE 0 END) AS Dung_Han,
       SUM(CASE WHEN l.Converted_At <= DATEADD(DAY, 1, CAST(o.Release_Date AS DATETIME2))
                THEN 1 ELSE 0 END) * 100.0 / NULLIF(COUNT(*), 0) AS Tuan_Thu_Pct
FROM MRP_Planned_Order o
LEFT JOIN MRP_Conversion_Log l ON l.Planned_ID = o.Planned_ID
WHERE o.Order_Type = 'P'
  AND o.Release_Date >= DATEADD(DAY, -30, CAST(GETDATE() AS DATE))
  AND o.Release_Date <  CAST(GETDATE() AS DATE);
```

**OTIF theo tháng (dòng đơn đúng hạn và đủ số lượng):**

```sql
SELECT FORMAT(l.Promise_Date, 'yyyy-MM') AS Thang,
       COUNT(*) AS Tong_Dong,
       SUM(CASE WHEN l.Ship_Date <= l.Promise_Date AND l.Qty_Shipped >= l.Qty_Ordered
                THEN 1 ELSE 0 END) AS Dung_Han_Du_SL,
       SUM(CASE WHEN l.Ship_Date <= l.Promise_Date AND l.Qty_Shipped >= l.Qty_Ordered
                THEN 1 ELSE 0 END) * 100.0 / COUNT(*) AS OTIF_Pct
FROM SO_Line l
WHERE l.Promise_Date >= DATEADD(MONTH, -6, CAST(GETDATE() AS DATE))
  AND l.Promise_Date <  CAST(GETDATE() AS DATE)
GROUP BY FORMAT(l.Promise_Date, 'yyyy-MM')
ORDER BY Thang;
```

## 6. Bẫy thực chiến & Checklist

| # | Bẫy | Triệu chứng | Cách phòng tránh |
|---|---|---|---|
| 1 | Đo dự báo cùng kỳ | Sai số rất thấp nhưng vẫn thiếu hàng, tồn dư | Đo ở độ trễ bằng lead time; lưu `Forecast_Qty` theo lag |
| 2 | Chỉ xem trung bình toàn công ty | Chỉ số "tốt" nhưng vài mã giá trị lớn sai nặng | Xem theo mã và nhóm ABC-XYZ; liệt kê top mã sai |
| 3 | Dùng MAPE cho mã nhu cầu gần 0 | Sai số hàng nghìn phần trăm, báo cáo vô nghĩa | Dùng WAPE; loại mã bán quá ít khỏi chỉ số dự báo |
| 4 | Không có snapshot | Không so được tuần trước, không giải thích được xu hướng | Chụp hằng tuần, bảng chỉ ghi thêm |
| 5 | Chỉ đo thiếu hàng | Mọi người đẩy tồn an toàn, vốn bị chôn | Luôn đo cặp: mức phục vụ cùng tồn dư và vòng quay |
| 6 | Chỉ đo tồn dư | Cắt tồn quá tay, dừng chuyền | Theo dõi OTIF và đề xuất trễ cùng lúc |
| 7 | Đo tồn dư bằng số lượng, không bằng giá trị | Xử lý mã rẻ trước, bỏ mã đắt | Xếp theo giá trị tồn dư; ưu tiên nhóm A |
| 8 | Chỉ số không có chủ, không có ngưỡng | Ai cũng thấy, không ai sửa | Bảng ngưỡng theo nhóm mã, gán vai trò chịu trách nhiệm |
| 9 | Một ngưỡng cho mọi nhóm mã | Mã thất thường luôn đỏ, mã đều luôn xanh | Ngưỡng theo nhóm AX, AZ, CX... |
| 10 | Báo cáo đẹp trên dữ liệu nền sai | Tồn ảo, UOM lệch làm mọi chỉ số sai | Kiểm kê, kiểm tra UOM trước khi tin chỉ số |
| 11 | Có báo cáo mà không có họp | Số liệu nằm đó, không dẫn tới hành động | Lịch họp rà soát tuần; mỗi chỉ số đỏ có việc và người nhận |

**Checklist trước go-live:**

- [ ] Đã chọn bộ chỉ số cốt lõi (sai số dự báo, đề xuất trễ, ngoại lệ tồn đọng, tồn dư, tuân thủ kế hoạch, OTIF) và công thức viết thành tài liệu.
- [ ] Dự báo đo ở độ trễ bằng lead time; có lưu `Forecast_Qty` theo lag.
- [ ] Nhu cầu thực tế có định nghĩa thống nhất và UOM đã quy đổi.
- [ ] Snapshot chạy hằng tuần, bảng chỉ ghi thêm, có sao lưu.
- [ ] Mỗi chỉ số có ngưỡng theo nhóm mã và vai trò chịu trách nhiệm (`MRP_KPI_Target`).
- [ ] Mọi chỉ số tổng bấm được xuống danh sách mã và chứng từ.
- [ ] Có báo cáo E&O gửi Kế toán định kỳ để đánh giá dự phòng.
- [ ] Đã đối chiếu tồn kho với kiểm kê trước khi tin ngày tồn, vòng quay.
- [ ] Đã chạy các truy vấn kiểm soát ở mục 5C trên dữ liệu thật và xử lý bất thường.
- [ ] Có lịch họp rà soát tuần (và S&OP hằng tháng) với biên bản và danh sách hành động.
- [ ] Có quy trình xử lý khi chỉ số vượt ngưỡng nghiêm trọng (ai nhận, hạn bao lâu).

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)
- [Chiến lược kế hoạch thay thế](./2020-chien-luoc-ke-hoach-thay-the.md)
- [Bẫy thực chiến kế hoạch](./9000-bay-ke-hoach.md)
- [Kho: Giữ hàng, phân bổ & ATP](../2-kho/2010-giu-hang-phan-bo-va-atp.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>