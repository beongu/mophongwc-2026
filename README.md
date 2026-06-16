# ⚽ Dự đoán World Cup 2026 bằng Trí tuệ nhân tạo (AI)

> **💡 DÀNH CHO NHỮNG AI LẤY (CLONE/FORK) CODE NÀY TỪ NGƯỜI KHÁC:**
> Nếu bạn thấy dự án này trên GitHub và muốn tự tạo một trang web y hệt cho riêng mình, bạn **KHÔNG CẦN** dùng các lệnh Git ở Bước 1. Hãy làm cực nhanh như sau:
> 1. Trên trang GitHub của dự án này, nhìn lên góc trên cùng bên phải, bấm nút **Fork** -> **Create fork** để copy nhanh toàn bộ code về tài khoản GitHub của bạn.
> 2. Bỏ qua Bước 1, kéo thẳng xuống **Bước 2** (Đăng nhập Vercel và Import cái thư mục dự án bạn vừa Fork xong).
> 3. Đừng quên Cài đặt các mã API ở **Bước 3** là trang web sẽ chạy thành công!
> 
> *(Ghi chú: Nếu bạn tải hẳn thư mục code (file ZIP) về máy tính cá nhân và muốn tự đẩy lên một kho GitHub hoàn toàn mới tinh của riêng bạn, thì bạn mới cần làm Bước 1 ở bên dưới).*

---

### Bước 1: Đưa thư mục chứa code này lên GitHub bằng lệnh Git


**1. Cài đặt phần mềm Git (Nếu máy tính chưa có):**
- Tải và cài đặt phần mềm Git tại [git-scm.com](https://git-scm.com/).
- Quá trình cài đặt chỉ cần bấm "Next" liên tục cho đến khi xong.

**2. Tạo kho lưu trữ trên trang web GitHub:**
- Vào trang [github.com](https://github.com/) và tạo một tài khoản (nếu chưa có).
- Nhìn sang góc trái hoặc trên cùng bên phải, bấm nút **New** (hoặc dấu `+` -> **New repository**).
- Ở ô **Repository name**, điền tên (ví dụ: `du-doan-wc2026`), để nguyên mọi cài đặt khác và bấm **Create repository** màu xanh lá.
- *Lưu ý: Mở sẵn màn hình này để lấy đường link kho code.*

**3. Tạo file `.gitignore` (Rất quan trọng để loại bỏ file rác):**
Trang web không cần nhận các file siêu nặng hoặc file rác từ máy tính của bạn (như thư mục cài đặt `.venv`). Để chặn chúng lại, ta cần tạo một file tên là `.gitignore`.
- Trên máy tính Windows, bạn hãy mở phần mềm **Notepad** (nhấn phím hình cửa sổ Windows góc dưới trái màn hình, gõ chữ "Notepad" rồi mở lên).
- Copy toàn bộ đoạn code dưới đây và dán vào Notepad:
  ```text
  __pycache__/
  *.pyc
  .venv/
  venv/
  .vercel/
  .env
  DATA_RAW/
  figures/
  *.ipynb
  models/random_forest_baseline.pkl
  models/random_forest_tuned.pkl
  hf_space/models/*.pkl
  ```
- Trên Notepad, bấm **File** -> **Save As...**.
- Tìm và chọn lưu vào đúng thư mục chứa code dự án của bạn (thư mục `WC2026_FINAL`).
- **CỰC KỲ QUAN TRỌNG:** Ở ô **Save as type**, bạn BẮT BUỘC phải bấm sổ xuống và chọn **All Files (*.*)**. (Nếu không chọn, file sẽ bị Windows lén đổi thành `.gitignore.txt` và bị mất tác dụng).
- Ở ô **File name**, bạn gõ chính xác dòng này: `.gitignore` (nhớ là có một dấu chấm ở đầu tiên). Sau đó bấm **Save**.

**4. Đẩy code từ máy tính lên GitHub:**
- Quay lại mở thư mục chứa code dự án trên máy tính.
- Nhấn chuột phải vào khoảng trống trong thư mục, chọn **"Open Git Bash here"** (hoặc nhấn giữ phím Shift + chuột phải chọn "Open PowerShell window here").
- Copy và dán lần lượt các lệnh sau vào bảng đen vừa hiện ra (nhớ nhấn phím **Enter** sau khi dán mỗi lệnh):

  *Khởi tạo một kho Git tại thư mục này:*
  ```bash
  git init
  ```
  
  *Thêm toàn bộ file vào danh sách chuẩn bị lưu:*
  ```bash
  git add .
  ```
  
  *Đóng gói và dán nhãn cho lần lưu này:*
  ```bash
  git commit -m "Đưa code lên lần đầu"
  ```
  
  *Tạo nhánh chính tên là 'main' (tiêu chuẩn của GitHub):*
  ```bash
  git branch -M main
  ```
  
  *Kết nối thư mục máy tính với kho code trên web.* 
  *(Lưu ý: Bạn copy đường link ở trang GitHub vừa tạo để thay vào phần `LINK-GITHUB-CỦA-BẠN`, ví dụ: `https://github.com/ten-cua-ban/du-doan-wc2026.git`)*:
  ```bash
  git remote add origin LINK-GITHUB-CỦA-BẠN
  ```
  
  *Bắt đầu đẩy code lên mạng:*
  ```bash
  git push -u origin main
  ```
- **Mẹo nhỏ:** Nếu máy tính hiện ra bảng hỏi đăng nhập, hãy bấm **"Sign in with your browser"** (Đăng nhập bằng trình duyệt) để cho phép Git tải code lên kho GitHub của bạn. Xong thao tác này, code của bạn đã nằm an toàn trên GitHub!

### Bước 2: Đưa từ GitHub lên Vercel
1. Vào trang [vercel.com](https://vercel.com/) và tạo tài khoản (Sign up). Hãy chọn **Continue with GitHub** để đăng nhập luôn bằng tài khoản GitHub vừa tạo.
2. Tại bảng điều khiển (Dashboard) của Vercel, bấm nút **Add New...** rồi chọn **Project**.
3. Bạn sẽ thấy danh sách các kho code từ GitHub của mình. Tìm tên kho bạn vừa tạo (ví dụ `du-doan-wc2026`) và bấm nút **Import**.
4. Ở màn hình "Configure Project", Vercel sẽ tự động nhận diện mọi thứ nhờ file `vercel.json` có sẵn trong code. **NHƯNG KHOAN BẤM DEPLOY NHÉ!** Bạn cần kéo xuống phần **Environment Variables** (Biến môi trường) để điền các mã bảo mật.

### Bước 3: Cài đặt Biến Môi Trường (API Variables)
Trang web cần một số "chìa khóa" (Token/Biến môi trường) để hoạt động đầy đủ tính năng. Tại phần **Environment Variables** trên Vercel, bạn hãy nhập lần lượt các cặp `NAME` và `VALUE` dưới đây rồi bấm nút **Add**:

| Tên biến (NAME) | Giá trị (VALUE) | Tác dụng |
| --- | --- | --- |
| `ADMIN_PASSWORD` | *(Nhập một mật khẩu tùy ý, ví dụ: `123456`)* | Mật khẩu để bạn vào trang quản lý khung ảnh photobooth. |
| `ADMIN_PATH` | *(Nhập đường dẫn bí mật, ví dụ: `quan-ly-anh-cua-toi`)* | Đường dẫn giấu kín để vào trang quản lý. (Ví dụ URL sẽ là `tenweb.vercel.app/quan-ly-anh-cua-toi`). |
| `INFERENCE_API_URL` | `https://itentad-wc-2026-model-inference.hf.space` | Đường dẫn kết nối bộ não AI. (Giữ nguyên link này, hoặc kéo xuống cuối cùng để xem phần tự tạo link riêng). |
| `FOOTBALL_API_TOKEN` | *(Điền mã API bóng đá của bạn)* | Dùng để cập nhật lịch thi đấu tự động. *(Xem cách lấy ở phần dưới)*. |
| `BLOB_READ_WRITE_TOKEN`| *(Điền mã Vercel Blob của bạn)* | Dùng để bạn có thể tải khung ảnh mới lên tính năng Photobooth. *(Xem cách lấy ở phần dưới)*. |

**👉 Cách lấy mã Football API (FOOTBALL_API_TOKEN):**
- Vào trang [football-data.org](https://www.football-data.org/) và bấm **Register** ở góc trên.
- Điền tên và email để đăng ký. Họ sẽ gửi một đoạn mã Token qua email cho bạn. Copy đoạn mã đó dán vào Vercel.

**👉 Cách lấy mã Vercel Blob (BLOB_READ_WRITE_TOKEN):**
- Chức năng lưu ảnh của Vercel yêu cầu bạn bật "Storage". Tạm thời bạn có thể **bỏ qua biến này** lúc Deploy.
- Sau khi web đã chạy, trong Vercel Dashboard, bạn bấm vào thẻ **Storage** ở thanh menu trên cùng -> Chọn **Create Database** -> Chọn **Blob** -> Đặt tên bất kỳ.
- Vercel sẽ tạo cho bạn một bộ lưu trữ và hiện ra bảng hướng dẫn. Trong đó có đoạn mã ghi là `BLOB_READ_WRITE_TOKEN="những-chữ-cái-dài"`. 
- Copy đoạn mã dài đó, quay lại phần **Settings** của dự án -> **Environment Variables** -> Thêm biến `BLOB_READ_WRITE_TOKEN` và dán vào. Xong thì nhớ sang tab **Deployments** và bấm **Redeploy**.

### Bước 4: Hoàn thành và chạy web
1. Sau khi đã điền xong các Biến môi trường ở **Bước 3**, hãy bấm nút **Deploy** to màu xanh.
2. Vercel sẽ bắt đầu chạy (mất khoảng 1-2 phút). Quá trình chạy màn hình sẽ có hiệu ứng pháo hoa chúc mừng.
3. Bấm vào nút **Continue to Dashboard** hoặc bấm ngay vào hình ảnh trang web để truy cập!
4. **Xong!** Trang web của bạn đã có trên mạng với đường link dạng `https://ten-du-an.vercel.app`. Hãy gửi link này cho bạn bè trải nghiệm nhé.

---

## 💻 Hướng dẫn dành cho ai muốn chạy thử trên máy tính cá nhân (Local)

Nếu bạn chỉ muốn mở web trên máy tính của mình mà không đưa lên mạng:

1. **Cài đặt Python**: Máy tính cần cài sẵn phần mềm Python (tải tại python.org).
2. **Cài đặt thư viện**: Mở cửa sổ dòng lệnh (Terminal/Command Prompt) tại thư mục chứa code và gõ:
   ```bash
   pip install -r requirements.txt
   ```
3. **Chạy web**:
   ```bash
   python app.py
   ```
4. Mở trình duyệt web (Chrome/Cốc Cốc) và vào địa chỉ: `http://127.0.0.1:5000`

---

## 🛠️ Các lỗi hay gặp khi đưa lên mạng (Dành cho người mới)

- **Trang web báo lỗi "500 Internal Server Error" khi bấm Dự đoán**: 
  Thường là do bạn nhập sai `INFERENCE_API_URL` ở mục Biến môi trường. Hãy vào Vercel > Settings > Environment Variables kiểm tra lại xem có copy dư dấu cách (space) nào không.
- **Tính năng Photobooth tải khung ảnh lên báo lỗi**:
  Bạn chưa thiết lập `BLOB_READ_WRITE_TOKEN` trong Vercel. Vui lòng xem kỹ phần hướng dẫn "Cách lấy mã Vercel Blob" ở trên.
- **Không thấy kết quả các bảng đấu/nhánh đấu**:
  Bạn hãy kiểm tra lại thư mục `outputs` và `data_processed` trên kho GitHub của bạn xem lúc kéo thả file có bị sót không. Nếu thiếu các tệp đuôi `.csv` ở 2 thư mục này, web sẽ không lấy được dữ liệu để hiển thị.

---

## 🤖 Hướng dẫn tự tạo Bộ Não AI riêng (Tùy chọn nâng cao)
Mặc định, bạn có thể giữ nguyên link `INFERENCE_API_URL` đã cung cấp. Tuy nhiên, nếu bạn muốn tự tạo một bản copy của "bộ não AI" này lên mạng (sử dụng trang web Hugging Face), hãy làm theo các bước sau:

**1. Chuẩn bị file AI (Models):**
- Trong thư mục code dự án trên máy tính, mở thư mục `models`, bạn sẽ thấy các file có đuôi `.pkl` (ví dụ: `random_forest_tuned.pkl`, v.v.).
- Hãy copy tất cả các file `.pkl` này.
- Tiếp theo, mở thư mục `hf_space`. Nếu bên trong chưa có thư mục con tên là `models`, hãy tự tạo một thư mục mới đặt tên là `models`. Sau đó, dán các file `.pkl` vừa copy vào trong đó.

**2. Tạo nơi chứa AI trên mạng:**
- Vào trang [huggingface.co](https://huggingface.co/) và tạo một tài khoản (Sign up).
- Sau khi đăng nhập, nhìn lên góc trên bên phải (cạnh biểu tượng ảnh đại diện), bấm vào chữ **New Space**.
- Tại ô **Space name**, nhập tên tùy ý, viết liền không dấu (ví dụ: `api-ai-wc2026`).
- Tại phần **Select the Space SDK**, bạn chọn biểu tượng con cá voi **Docker** -> sau đó chọn **Blank**.
- Các phần khác cứ để nguyên (Public, Free), kéo xuống bấm nút **Create Space** màu vàng hoặc xanh.

**3. Đẩy file AI lên mạng:**
- Trong trang Space bạn vừa tạo, chuyển sang thẻ (tab) **Files**.
- Bấm vào nút **Add file** -> Chọn **Upload files**.
- Bạn hãy kéo thả toàn bộ các file nằm bên trong thư mục `hf_space` của máy tính (bao gồm các file: `app.py`, `Dockerfile`, `requirements.txt` và cả thư mục `models` vừa làm ở bước 1) vào khung Upload của trang web.
- Kéo xuống dưới cùng và bấm nút **Commit changes to main** màu cam/xanh.
- Đợi khoảng 5-10 phút để hệ thống tải bộ não AI. Nhìn góc trên bên phải, khi chữ "Building" biến thành chữ "Running" màu xanh lá là thành công!

**4. Cách lấy Link (URL) dán vào Vercel:**
- Bấm vào dấu **3 chấm** ở góc trên cùng bên phải màn hình Space -> Chọn **Embed this Space**.
- Trong bảng hiện ra, bạn tìm mục "Direct URL" (Đường link trực tiếp). Nó sẽ có dạng `https://ten-tai-khoan-ten-space.hf.space`. 
- Hãy copy đường link đó. Quay lại trang cài đặt của Vercel (Settings > Environment Variables) và dán link này vào thay thế cho giá trị của biến `INFERENCE_API_URL`.
- Xong xuôi, chuyển sang tab **Deployments** trong Vercel và bấm nút **Redeploy** để web cập nhật bộ não mới!
