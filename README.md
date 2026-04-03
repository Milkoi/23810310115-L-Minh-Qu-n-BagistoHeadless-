# BÁO CÁO THỰC HÀNH: HEADLESS COMMERCE VỚI BAGISTO GRAPHQL

**Ngày thực hành:** 03/04/2026 
**Họ và tên:** Lê Minh Quân 
**MSSV:** 23810310115 
**Lớp:** D18CNPM2 

---

## 1. Hình ảnh minh chứng hệ thống

### 1.1 Quản trị sản phẩm trong Admin
Giao diện danh sách sản phẩm đã được khởi tạo trong hệ thống Bagisto với tiền tố tên sinh viên.
<img width="975" height="386" alt="image" src="https://github.com/user-attachments/assets/b5309a1d-a19a-459b-89c7-34df01fb8ca4" />


### 1.2 Truy vấn dữ liệu qua GraphQL Playground
Minh chứng việc thực hiện các câu lệnh truy vấn dữ liệu thực tế từ Headless API.

* **Query 1: Lấy danh mục sản phẩm (Categories)**
<img width="975" height="252" alt="image" src="https://github.com/user-attachments/assets/8fd59d33-6e78-4f3a-822d-92436f2e403f" />

* **Query 2: Lấy danh sách 05 sản phẩm mới nhất (ID, SKU, Name, Price)**
<img width="975" height="490" alt="image" src="https://github.com/user-attachments/assets/298626b5-80dd-425d-9e44-a5d5fffacc35" />


* **Query 3: Lọc sản phẩm theo tên sinh viên kèm Console Log định danh**
<img width="975" height="521" alt="image" src="https://github.com/user-attachments/assets/78e01d88-e94f-422c-966f-d3127946e46a" />


### 1.3 Giao diện Frontend hiển thị dữ liệu
Ứng dụng web đơn giản lấy dữ liệu thực tế từ API và hiển thị dưới dạng các thẻ (Cards).

<img width="1913" height="806" alt="image" src="https://github.com/user-attachments/assets/b483df54-f1f5-4e03-a2ca-1de048783225" />


## [cite_start]2. Giải thích mã nguồn [cite: 8]

<img width="975" height="597" alt="image" src="https://github.com/user-attachments/assets/b851308d-4768-496b-8686-b1b50b033e27" />


---

## 3. Câu trả lời báo cáo

### Câu 1: So sánh sự khác biệt về lưu lượng dữ liệu (Payload) 
Trong bài làm của em, sự khác biệt về Payload thể hiện rất rõ rệt: 
* **REST API:** Khi gọi một Endpoint thông thường, hệ thống sẽ trả về toàn bộ dữ liệu (Over-fetching) bao gồm hàng chục trường dữ liệu dư thừa ngay cả khi em chỉ cần hiển thị tên và SKU, làm tăng kích thước tệp tin JSON và tốn tài nguyên mạng. 
* **GraphQL:** Em đã tùy biến Query để chỉ lấy đúng các trường: `id`, `name`, `sku`, `urlKey` và `priceHtml`. Việc "chỉ lấy đúng trường cần thiết" giúp kích thước Payload giảm xuống tối đa (thường nhẹ hơn 70-80% so với REST), giúp ứng dụng Frontend tải nhanh hơn và tiết kiệm băng thông. 

### Câu 2: Loại hành động để thay đổi giá sản phẩm (Query hay Mutation)? 
Nếu muốn thay đổi giá của một sản phẩm qua Headless API, em sẽ sử dụng **Mutation**. 

**Giải thích:** 
* Trong kiến trúc GraphQL, **Query** chỉ được sử dụng cho các hành động **đọc dữ liệu** (Read-only) và không làm thay đổi trạng thái của hệ thống. 
* Ngược lại, **Mutation** được thiết kế riêng cho các hành động **ghi hoặc thay đổi dữ liệu** (Create, Update, Delete).  [cite_start]Việc thay đổi giá sản phẩm là một tác vụ cập nhật dữ liệu trong cơ sở dữ liệu của Bagisto, do đó bắt buộc phải sử dụng Mutation để đảm bảo tính toàn vẹn. 
