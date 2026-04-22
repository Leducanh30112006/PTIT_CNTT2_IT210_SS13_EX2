Tại sao Hibernate bắt buộc phải có @Id?
Hibernate hoạt động dựa trên cơ chế quản lý trạng thái của các đối tượng (Persistence Context).

Để phân biệt đối tượng này với đối tượng khác trong bộ nhớ và để ánh xạ chính xác vào các dòng (rows) trong bảng dữ liệu, Hibernate cần một định danh duy nhất.

Nếu không có @Id, Hibernate sẽ không biết dòng nào trong Database tương ứng với Object nào trong Java, dẫn đến việc không thể thực hiện các thao tác cơ bản như update, delete hay find.

2. Cách cấu hình tên bảng khác với tên Class
   Mặc định, Hibernate sẽ lấy tên Class làm tên bảng. Để thay đổi điều này, chúng ta sử dụng Annotation @Table(name = "tên_bảng").
   Trong trường hợp này, để Class Medicine ánh xạ vào bảng medicines, ta chỉ cần thêm @Table(name = "medicines") ngay phía dưới @Entity.