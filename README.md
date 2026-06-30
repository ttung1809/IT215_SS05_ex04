# PHẦN 1. PHÂN TÍCH & ĐỀ XUẤT ĐA GIẢI PHÁP

## 1. Phân tích Input/Output

### Input

API:

```http
PUT /products/{product_id}
```

**Path Parameter**

* `product_id`: ID của sản phẩm cần cập nhật.

**Request Body**

```json
{
    "code": "SP001",
    "name": "Keyboard Gaming",
    "price": 600000,
    "stock": 8
}
```

---

### Output khi thành công

* HTTP Status: **200 OK**

Ví dụ:

```json
{
    "message": "Update product successfully",
    "data": {
        "id": 1,
        "code": "SP001",
        "name": "Keyboard Gaming",
        "price": 600000,
        "stock": 8
    }
}
```

---

### Output khi thất bại

#### Không tìm thấy sản phẩm

```json
{
    "detail": "Product not found"
}
```

---

#### Mã sản phẩm bị trùng

```json
{
    "detail": "Product code already exists"
}
```

---

#### Tên sản phẩm rỗng

```json
{
    "detail": "Product name cannot be empty"
}
```

---

#### Giá không hợp lệ

```json
{
    "detail": "Price must be greater than 0"
}
```

---

#### Tồn kho không hợp lệ

```json
{
    "detail": "Stock must be greater than or equal to 0"
}
```

---

# 2. Đề xuất tối thiểu 2 giải pháp

## Giải pháp 1: Duyệt List

### Ý tưởng

* Duyệt danh sách `products`.
* Tìm sản phẩm theo `product_id`.
* Nếu không tìm thấy → báo lỗi.
* Duyệt tiếp danh sách để kiểm tra `code` có bị trùng với sản phẩm khác không.
* Kiểm tra các điều kiện:

  * `name` không rỗng.
  * `price > 0`.
  * `stock >= 0`.
* Cập nhật thông tin sản phẩm.

### Ưu điểm

* Dễ hiểu.
* Dễ học đối với người mới.
* Không cần thêm cấu trúc dữ liệu.

### Nhược điểm

* Phải duyệt danh sách nhiều lần.
* Hiệu năng giảm khi dữ liệu lớn.

---

## Giải pháp 2: Dùng Dictionary

### Ý tưởng

Chuyển dữ liệu thành:

```python
products = {
    1: {
        "code": "SP001",
        "name": "Keyboard",
        "price": 500000,
        "stock": 10
    },
    2: {
        "code": "SP002",
        "name": "Mouse",
        "price": 300000,
        "stock": 5
    }
}
```

Sau đó:

* Kiểm tra `product_id` bằng:

```python
if product_id not in products:
```

* Lấy sản phẩm:

```python
product = products[product_id]
```

* Duyệt các sản phẩm để kiểm tra trùng `code` (bỏ qua chính sản phẩm đang cập nhật).
* Kiểm tra dữ liệu hợp lệ.
* Cập nhật trực tiếp vào dictionary.

### Ưu điểm

* Tìm kiếm theo ID rất nhanh.
* Dễ mở rộng.
* Phù hợp khi dữ liệu lớn.

### Nhược điểm

* Tốn bộ nhớ hơn.
* Phức tạp hơn đối với người mới học.

---

# PHẦN 2. SO SÁNH & LỰA CHỌN GIẢI PHÁP

| Tiêu chí         | Giải pháp 1: Duyệt List | Giải pháp 2: Dùng Dict        |
| ---------------- | ----------------------- | ----------------------------- |
| Tốc độ tìm kiếm  | Chậm hơn (O(n))         | Nhanh (O(1))                  |
| Bộ nhớ           | Ít                      | Nhiều hơn                     |
| Dễ hiểu          | Rất dễ                  | Khó hơn một chút              |
| Dễ bảo trì       | Tốt với dự án nhỏ       | Tốt với dự án lớn             |
| Bối cảnh phù hợp | Bài tập, dữ liệu ít     | Hệ thống thực tế, dữ liệu lớn |

---

## Kết luận lựa chọn

Đối với bài tập FastAPI đang sử dụng danh sách (`list`) để lưu dữ liệu trong bộ nhớ, **giải pháp 1 (duyệt list)** là phù hợp nhất vì:

* Dữ liệu hiện tại được lưu dưới dạng `list`.
* Dễ triển khai và dễ hiểu.
* Phù hợp với kiến thức FastAPI và Python cơ bản.
* Không cần thay đổi cấu trúc dữ liệu của chương trình.

Trong các hệ thống thực tế có dữ liệu lớn hoặc sử dụng cơ sở dữ liệu, **giải pháp 2 (dùng `dict` hoặc cơ sở dữ liệu với chỉ mục/index)** sẽ tối ưu hơn nhờ khả năng tìm kiếm nhanh và dễ mở rộng.
