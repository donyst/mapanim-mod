# Ghi công dữ liệu địa chỉ Việt Nam

`assets/cities.zip` trong bản mod chứa `cities.csv` được cập nhật theo cơ cấu hành chính Việt Nam sau sắp xếp 2025 (34 tỉnh/thành, 3.321 đơn vị cấp xã, bỏ cấp huyện), có tính các thay đổi năm 2026.

Phần Việt Nam gồm **2.599 Xã**, **709 Phường**, **13 Đặc khu**. Các dòng quốc gia khác được giữ nguyên từ `cities.csv` gốc đi kèm app.

## Nguồn dữ liệu

| Thành phần | Nguồn | Giấy phép |
|---|---|---|
| Tên đầy đủ (prefix `Xã`/`Phường`/`Đặc khu`), loại đơn vị, dân số, đối chiếu sau sắp xếp | [HuyChuong/vietnam-administrative-units](https://github.com/HuyChuong/vietnam-administrative-units) — dữ liệu mở của [Địa Chỉ Việt](https://diachiviet.com/du-lieu-mo/), bản dựng 02/11/2026, hiệu lực văn bản đến 20/09/2026 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Toạ độ tâm xã/phường/đặc khu (GeoJSON 34 tỉnh + 3.321 wards, dữ liệu GIS 2026) | [lamngockhuong/vietnam-3d-map](https://github.com/lamngockhuong/vietnam-3d-map) — `public/wards/*.json`, tổng hợp từ [Vietnam GIS Data](https://gis.vn/ban-do-hanh-chinh-viet-nam) và API `sapnhap.bando.com.vn` | [MIT](https://github.com/lamngockhuong/vietnam-3d-map/blob/main/LICENSE), Copyright (c) 2025 Lam Ngoc Khuong |
| Tên tỉnh/thành rút gọn, đối chiếu mã đơn vị | [open-admin-data/vietnam-administrative-divisions](https://github.com/open-admin-data/vietnam-administrative-divisions) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Danh mục đơn vị hành chính trước 01/07/2025 (nền tảng đối chiếu của Địa Chỉ Việt) | [thanglequoc/vietnamese-provinces-database](https://github.com/thanglequoc/vietnamese-provinces-database) | MIT, Copyright (c) 2021 Thang Le Quoc |

## Thay đổi đã thực hiện

- Chuyển dữ liệu về đúng schema 17 cột của `cities.csv` mà `CityHelp` đọc.
- Gộp 3 nguồn theo mã xã (chuẩn hoá mã 5 chữ số, giữ số 0 ở đầu), không nối theo tên vì nhiều xã trùng tên.
- Tên hiển thị lấy từ Địa Chỉ Việt (có prefix); toạ độ lấy từ tâm GeoJSON của `vietnam-3d-map`, làm tròn 8 chữ số thập phân; `population` lấy từ Địa Chỉ Việt; `type=city`; `level` và `parent_id` để trống.
- Thay 488 dòng Việt Nam cũ bằng 3.321 dòng mới; giữ nguyên 153.735 dòng quốc gia khác.

## Lưu ý

Dữ liệu dùng để hiển thị và định vị gần đúng trong app, không phải nguồn pháp lý chính thức. Ranh giới/địa chỉ chính xác theo văn bản của cơ quan nhà nước có thẩm quyền.

## MIT License (lamngockhuong/vietnam-3d-map)

Copyright (c) 2025 Lam Ngoc Khuong

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## MIT License (thanglequoc/vietnamese-provinces-database)

Copyright (c) 2021 Thang Le Quoc

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
