# Phân tích và thiết kế: bảng doanh số TGDĐ

# 1. Input / Output


| Chức năng             | Dữ liệu nhập            | Kết quả                                                                        | Thông báo lỗi                                  |
| ----------------------- | -------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------- |
| 1. Xem bảng            | staff (list)               | Danh sách nhân viên và xếp hạng                                            | Bảng trống                                      |
| 2. Cập nhật doanh số | Mã nhân viên, doanh số | Doanh số mới                                                                   | Không có nhân viên, doanh số không hợp lệ |
| 3. Xóa nhân viên     | Mã nhân viên            | Thông báo xóa thành công                                                    | Không có nhân viên                            |
| 4. Thống kê           | Ngưỡng KPI               | Nhân viên cao nhất, thấp nhất, số người đạt KPI, doanh số trung bình | Ngưỡng KPI không hợp lệ                      |
| Menu chính, menu phụ  | Lựa chọn                 | Thực hiện chức năng                                                          | Lựa chọn không hợp lệ                        |

## 2. Luồng chương trình

* Khởi tạo bảng bằng hàm make\_staff().
* Hiển thị menu chính.
* Người dùng chọn chức năng.
* Thực hiện xem bảng, cập nhật doanh số, xóa nhân viên hoặc thống kê.
* Nếu có lỗi, hiển thị thông báo.
* Quay lại menu, chọn 0 để thoát.

## 3. Xếp hạng: sort() hay sorted()

* Dùng sorted() để xếp doanh số giảm dần.
* Nếu doanh số bằng nhau, giữ thứ tự ban đầu.
* sorted() tạo list mới, không thay đổi bảng staff gốc.
* sort() sắp xếp trực tiếp và làm thay đổi bảng ban đầu.

## 4. Cao nhất và thấp nhất trong một lượt


| Cách                            | Big-O thời gian | Bộ nhớ phụ |
| -------------------------------- | ---------------- | ------------- |
| Một lượt duyệt               | O(n)             | O(1)          |
| Sắp xếp rồi lấy đầu, cuối | O(n log n)       | O(n)          |
