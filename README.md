# CoPlay — bản cài đặt

Chơi PES 2021 cùng nhau qua một mạng riêng. Một người làm chủ máy (host) mở game, những người khác vào
xem và cầm tay cầm điều khiển như đang ngồi cùng phòng.

**[⬇ Tải bản mới nhất](../../releases/latest)** — mở mục Releases, tải file `CoPlay_Setup.exe`.

Repo này **chỉ chứa file cài đặt**. Mã nguồn nằm ở một repo riêng, không công khai.

---

## Cài đặt

### 1. Windows sẽ cảnh báo, và đó là chuyện bình thường

Khi mở `CoPlay_Setup.exe`, Windows hiện **"Windows protected your PC"**.

Bấm **More info** → **Run anyway**.

Lý do: bản cài chưa được mua chứng chỉ ký số (code signing certificate). Windows không cảnh báo vì phát
hiện điều gì xấu — nó cảnh báo vì **không biết ai làm ra file này**. Mọi phần mềm chưa ký số đều bị như
vậy. Nếu bạn không tin, đừng cài — đó là phản ứng đúng, và không ai nên thuyết phục bạn cách khác.

### 2. Cài, rồi mở

Bản cài sẽ hỏi quyền quản trị (UAC). CoPlay **cần quyền quản trị mỗi lần mở**, không chỉ lúc cài: nó
phải thêm luật tường lửa và điều khiển driver tay cầm ảo.

### 3. Tạo tài khoản

Màn hình đầu tiên là đăng nhập.

1. Nhập email và mật khẩu (từ 10 ký tự), bấm **Create an account**.
2. Mở email, bấm link xác nhận. **Kiểm tra cả hộp thư rác** — thư đến từ `coplay.workspaces.com.vn`.
3. Quay lại app, bấm **Sign in**.

### 4. Kích hoạt máy này

Sau khi đăng nhập, nếu tài khoản của bạn đã có license, app **tự hiện nó ra** — bấm một nút là xong,
không cần gõ gì.

Nếu chưa có, app sẽ nói *"This account has no licence yet"*. Liên hệ người cấp cho bạn. License được
gửi qua email **một lần duy nhất**, lúc nó được tạo — không có email mới cho mỗi máy. Máy thứ hai,
thứ ba dùng lại **cùng một license đó**: chỉ cần đăng nhập cùng tài khoản, license sẽ hiện sẵn.

> Nếu đăng nhập bằng **tài khoản khác** với tài khoản sở hữu license thì key sẽ bị từ chối. Đây là
> nguyên nhân phổ biến nhất khi máy thứ hai không kích hoạt được.

### 5. Lần đầu mở sẽ mất thêm một hai phút

Lần đầu, app tự cài hai thứ máy bạn chưa có: **thành phần mạng** và **driver tay cầm ảo**. Bạn không
phải bấm gì — trên màn hình sẽ có dòng chữ và vòng xoay trong lúc nó làm.

Nếu app báo **"Restart CoPlay to finish"** thì đóng app và mở lại. Driver tay cầm chỉ có tác dụng sau
khi mở lại.

> Nếu bạn vào được phòng, **thấy game**, nhưng **tay cầm không điều khiển được gì** — gần như luôn là
> vì chưa mở lại app sau khi cài driver, hoặc driver chưa cài được. Vào **Settings** xem có dòng
> *"This computer needs one more step"* không; nếu cần, cài tay ở **Settings → Advanced → Install
> ViGEm** rồi mở lại app.

### 6. Chỉ máy chủ cần có game

Người làm host phải có **PES 2021** cài trên máy. App tự dò một số bản quen; nếu không thấy, vào
**Settings → CoPlay → Browse...** và trỏ tới file `.exe` của game.

Người vào xem/chơi cùng **không cần có game**.

---

## Cập nhật lên bản mới

Tải bản cài mới và chạy như lần đầu. **Không cần đăng nhập lại và không cần nhập lại license** — cả hai
được giữ nguyên. Đường dẫn game và cấu hình host thì sẽ về mặc định, nên đặt lại nếu bạn từng sửa.

## Yêu cầu

- Windows 10 hoặc 11, 64-bit
- Quyền quản trị
- Kết nối internet
- Chỉ host cần có PES 2021

## Gặp vấn đề

- **Tay cầm không phản hồi** → mở lại app; nếu vẫn vậy, xem mục 5
- **Không nhận được email xác nhận** → xem hộp thư rác; địa chỉ gửi thuộc `coplay.workspaces.com.vn`
- **Máy thứ hai không kích hoạt được** → kiểm tra xem có đang đăng nhập đúng tài khoản sở hữu license không
- **"CoPlay needs to reach the licence server at least once a day"** → máy đã offline quá 24 giờ; nối
  mạng rồi bấm **Try again**
