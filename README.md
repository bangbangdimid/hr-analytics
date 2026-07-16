# HR Analytics - Phân tích nhân sự (MySQL `employees`)

Website tĩnh trình bày kết quả phân tích nhân sự trên bộ dữ liệu `employees`
(300.024 nhân viên, 2,84 triệu dòng lương, giai đoạn 1985-2002).

**Xem trực tuyến:** _(điền URL GitHub Pages sau khi bật)_

## Kiến trúc

Đây là **web tĩnh hoàn toàn** - không có server, không có database.

```
MySQL (máy chủ nội bộ)  ──[build_static.js]──>  file tĩnh  ──> CDN (GitHub Pages)
   ^                                                              |
   └── nơi DUY NHẤT được insert/refresh dữ liệu                   └── chỉ đọc
```

- Bộ `employees` là dữ liệu lịch sử **đóng băng** (1985-2002) nên không cần DB chạy trên web.
- Toàn bộ 240.124 nhân sự được xuất ra **gói dữ liệu dạng cột** (`data/workforce.bin.gz`, ~4 MB).
- Trình duyệt tải gói này **một lần** (rồi cache), sau đó **mọi bộ lọc và tổng hợp chạy ngay trên máy người xem**
  bằng typed arrays - lọc toàn bộ 240K dòng chỉ mất khoảng **20 mili giây**.

### Vì sao chịu được nhiều người truy cập cùng lúc

Không có DB hay API để nghẽn cổ chai: CDN chỉ phục vụ file tĩnh và cache ở biên.
50 hay 5.000 người truy cập đồng thời đều như nhau.

### Vì sao an toàn

Website **không tồn tại đường ghi dữ liệu nào**. Việc `INSERT` / làm mới dữ liệu
chỉ thực hiện được trên máy chủ nội bộ có MySQL, sau đó chạy lại bước build và
xuất bản lại. Bản web luôn ở chế độ chỉ đọc.

## Nội dung

| Tab | Nội dung |
|---|---|
| Tổng quan | KPI, dòng chảy nhân sự, tháp tuổi, lương theo chức danh, phân bố lương, chênh lệch giới. Lọc đa điều kiện + du hành thời gian theo giai đoạn. |
| Trung tâm hành động | Watchlist rủi ro nghỉ việc, bất thường lương so với mô hình fair-pay. |
| Lịch sử & Kế nhiệm | Chuỗi kế nhiệm Manager, top giữ chức lâu nhất. |
| Nhân viên 360 | Hồ sơ cá nhân: lịch sử lương, chức danh, phòng ban, rủi ro. |
| ML & Phân khúc | Mô hình churn (leakage-free), hành trình nâng cấp, phân cụm K-means, cấu trúc lương OLS. |
| Deep Learning Lab | Mạng nơ-ron vs mô hình tuyến tính, phân tích sống sót, autoencoder. |
| Phân tích nâng cao | Mạng luân chuyển nội bộ, kiểm định thống kê, feature importance, RNN. |
| Mô phỏng kịch bản | Mô phỏng chi phí và năng lực theo chính sách nhân sự. |

## Dữ liệu

| File | Mô tả |
|---|---|
| `data/workforce.bin.gz` | 240.124 nhân sự, 16 cột, mã hoá nhị phân dạng cột |
| `data/meta.json` | Từ điển tên/chức danh/phòng ban + bố cục cột |
| `data/static.json` | Các view tính sẵn: dòng chảy, cohort, attrition, ảnh chụp 1991/1997/2002 |
| `data/ml.json` | Toàn bộ kết quả học máy và học sâu |
| `data/titlehist.json` | Kế nhiệm Manager + top giữ chức lâu nhất |
| `data/profiles/*.json` | 1.000 hồ sơ đầy đủ của nhóm nhân sự nổi bật |

Dữ liệu được xuất bằng `node web/build_static.js` từ máy chủ nội bộ.

## Yêu cầu trình duyệt

Chrome / Edge / Safari / Firefox bản mới (cần `DecompressionStream` để giải nén gói dữ liệu).
