**1. REST yêu cầu dùng danh từ (số nhiều) cho đường dẫn (URL), không dùng động từ. Đúng hay sai? Cho ví dụ đúng và sai.**
Đúng.
- Ví dụ đúng: `GET /students`
- Ví dụ sai: `GET /getAllStudents`

**2. Hãy tự cho 2 ví dụ đúng và 2 ví dụ sai cho API quản lý sinh viên.**
- Đúng:
    - `POST /students`
    - `GET /students/123`
- Sai:
    - `GET /getStudentById/123`
    - `POST /createNewStudent`


**3. Các phương thức HTTP (GET, POST, PUT, DELETE) dùng để làm gì?**

| Method   | Mục đích chính                        | Có body không? (thường) |
| GET      | Lấy dữ liệu từ server                  | Không                    |
| POST     | Tạo mới một tài nguyên                 | Có                       |
| PUT      | Cập nhật toàn bộ một tài nguyên        | Có                       |
| PATCH    | Cập nhật một phần của tài nguyên       | Có                       |
| DELETE   | Xóa một tài nguyên                     | Không (thường)           |


**4. Phân biệt PUT và PATCH qua ví dụ nhỏ**
Sản phẩm ban đầu: { "id": 1, "name": "Bút bi", "price": 5000 }

- Dùng `PUT /products/1` với body `{ "name": "Bút mực" }`  
  → Kết quả: `{ "name": "Bút mực" }` (các trường khác bị mất)

- Dùng `PATCH /products/1` với cùng body  
  → Kết quả: { "id": 1, "name": "Bút mực", "price": 5000 }
--> PUT thay thế toàn bộ tài nguyên, PATCH chỉ cập nhật các trường được gửi lên.


**5. Mã trạng thái HTTP (status codes)**

| Mã   | Ý nghĩa                     | Tình huống ví dụ                                              |
| 200  | OK                          | Lấy danh sách sinh viên thành công                            |
| 201  | Created                     | Tạo mới một sinh viên thành công                              |
| 204  | No Content                  | Xóa sinh viên thành công, không cần trả về nội dung           |
| 400  | Bad Request                 | Gửi thiếu trường bắt buộc khi tạo sinh viên                   |
| 404  | Not Found                   | Yêu cầu lấy sinh viên với ID không tồn tại                    |
| 500  | Internal Server Error       | Lỗi kết nối database khi xử lý request                        |



