# Project-HelpTruyen

## 1. Giới thiệu dự án 
HelpTruyện là dự án thiết kế dành cho các đội ngũ dịch truyện ở Việt Nam, người đọc có thể không cần đăng nhập để đọc truyện hoặc đăng nhập quản lý tài khoản của mình có thể đăng truyện hoặc bình luận trong các câu truyện của nhau

## 2. Hình ảnh giao diện
#### Trang home
<img src="./img/home.PNG" width="700" />
<img src="./img/home2.PNG" width="700" />

#### Thanh search
<img src="./img/search.png" width="700" />

#### Chapter
<img src="./img/chapter.PNG" width="700" />

#### Image trong Chapter
<img src="./img/detailChapter.PNG" width="700" />

#### Comment trong Chapter
<img src="./img/comment.PNG" width="700" />

#### SignIn và register
<img src="./img/SignIn.PNG" width="700" />
<img src="./img/Register.PNG" width="700" />

#### Account
<img src="./img/account.PNG" width="700" />

#### Setting
<img src="./img/setting.PNG" width="700" />

#### Update chapter
<img src="./img/updateChapter.PNG" width="700" />
<img src="./img/updatechapter2.PNG" width="700" />

#### Update trang truyện
<img src="./img/detailImageChapter.PNG" width="700" />


## 3. Chức năng
 .Thanh search giúp tìm truyện dễ hơn <br>
 .Có thể tự do điều chỉnh các chap, thứ tự hình ảnh, nội dung<br>
 .Đọc các trang truyện đã đăng tải<br>
 .Bình luận các nội dung mình muốn vào từng chương truyện<br>
 .Có thể tự do đăng nhập bằng google hoặc tạo tài khoản mới tại wed<br>
 .Tự do quản lý tài khoản và các truyện bản thân đã đăng<br>
 .Phân trang, sắp xếp các chương truyện

## 4. Công nghệ sử dụng
 . Next.js<br>
 . React<br>
 . Heroicons/react<br>
 . JavaScript<br>
 . Tailwind CSS<br>
 . Auth.js<br>
 . Date-fns<br>
 . Supabase (PostgreSQL)<br>

## 5. Cách cài đặt
 ### B1:
 git clone https://github.com/kothichdangky/Project-HelpTruyen.git
 cd helptruyen
 ### B2:    
 npm install
 ### B3: Biến môi trường

Tạo file `.env.local` ở ngoài cùng.

Yêu cầu các key:<br>
 . AUTH_SECRET:<br>
 . AUTH_GOOGLE_ID:<br>
 . AUTH_GOOGLE_SECRET:<br>
 . NEXT_PUBLIC_SUPABASE_URL:<br>
 . NEXT_PUBLIC_SUPABASE_ANON_KEY:<br>

 ### B4: 
npm run dev
Truy cập http://localhost:3000 để sử dụng ứng dụng.

## 6. Cấu trúc database

| Bảng | Mô tả 
|:---|:---|
| chapter_images | lưu trữ các hình ảnh của từng chapter trong manga, thứ tự | 
| chapters | lưu trữ thông tin của chapter như tên chap, thứ tự |
| comments | lưu trữ các comment của những người xem trong từng chapter của truyện |
| manga_genres | Dùng để liên kết với bảng types và bảng mangas để xuất ra type riêng cho từng manga |
| mangas | lưu trữ tên truyện, tên tác giả, tóm tắt câu truyện, ảnh nền lớn và ảnh chính của truyện |
| settings | lưu trữ các thông số có thể điều chỉnh trang wed, như số lượng chapter của mỗi trang, số lưỡng chữ để rút gọn, ảnh background và ảnh chính đầu tiên  |
| types | lưu trữ các type để người dùng có thể tự dùng và bỏ vào truyện của mình |
| users | lưu trữ thông tin user và password  |

## 7. Cấu trúc thư mục
app/<br>
├── account/<br>
│   ├── detail/<br>
│   └── setting/<br>
├── login/<br>
│   └── register/<br>
├── chapter/<br>
├── api/<br>
├── _Components/<br>
├── _constants/<br>
└── _lib/<br>
public/<br>

## 8. Tác giả

Developed by: Dương Thắng<br>
GitHub: kothichdangky<br>