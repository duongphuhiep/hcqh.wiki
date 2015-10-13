# Khuyến cáo

* Do nhu cầu chuyên biệt của người dùng. Tài liệu viết cho người Việt biết tiếng Pháp. Người dùng không cần hiểu biết nhiều về kỹ thuật. 
* Để ngắn gọn Tài liệu này sẽ dùng thuật ngữ "Chú" để đại diện cho "người dùng"

# Đăng Nhập

* Bất kỳ người nào có hòm thư gmail đều có thể đăng nhập vào ứng dụng **Admin en Lecture seule**. Chỉ có 1 số người dùng nhất định (như Chú) mới đăng nhập được vào ứng dụng **Admin Complete**.
* Giao diện **Admin en Lecture seule** hoàn toàn giống với giao diện **Admin Complete**. Nhưng En lecture seule, mỗi khi người dùng thực thi những lệnh Xóa, Sửa, Tạo bài viết.. Serveur sẽ rejecter với lỗi 401 - Operation non authorisé. Chỉ có Administrator thực sự (như Chú) mới có quyền thực thi những lệnh này.

# Giao diện Admin - Terminology

Typiquement, giao diện Admin sẽ có những thành phần như sau

![admin overview](https://cloud.githubusercontent.com/assets/1638594/10443438/91d21a0a-715b-11e5-894e-0448ab07994b.png)

* Khu vực **Tiroir** chứa nhiều thẻ: **Carte Répertoire** (viết tắt là **CR**)
* Khu vực **Bureau** sẽ thay đổi giao diện tùy theo **CR** mà Chú sélectionner. Bureau thường được chia làm 2 khu:
  * Phía trên là khu **Contenu du Répertoire** (viết tắt là **COR**)
  * Bên dưới là khu **Contenu du Fichier** (viết tắt là **COF**)
* **COR** chứa 1 danh sách các thẻ "Carte Fichier" (viết tắt là **CF**)
* Mỗi thẻ **CF** đại diện cho 1 fichier
* Mỗi thẻ **CR** đại diện cho 1 répertoire
  * Khi Chú bấm vào 1 thẻ **CR**, danh sách các fichier trong đó sẽ được hiển thị trong **COR**
  * Chú có 1 hộp dụng cụ **BOR** dùng để "upload fichier" tức là mang fichier từ máy Chú nhét vào trong **COR** này
* Khi chú bấm vào 1 **CF** nội dung của nó sẽ được hiển thị ở khu vực **COF**. 
  * Nếu khi bấm vào 1 **CF** mà không thấy gì hiển thị ở đây có nghĩa là fichier đó quá đặc biệt, máy không biết cách hiển thị
  * Nếu **CF** mà Chú bấm vào là 1 bài viết, hay 1 fichier text thì Chú có thể sửa nội dung nó trong **COF** rồi nhấn nút "Save" (sauvegarder)
  
 


