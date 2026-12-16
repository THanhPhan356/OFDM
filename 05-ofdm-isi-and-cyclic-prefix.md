# Bài 5 — Vì sao OFDM giảm ISI và CP giúp cân bằng từng sóng mang con?

Ghi chú tổng hợp từ phần trao đổi về thời gian ký hiệu, nhiễu giữa các ký hiệu (ISI) và cyclic prefix (CP).

## 1. Chia luồng dữ liệu để truyền song song

OFDM chia luồng dữ liệu lên nhiều sóng mang con. Máy phát cộng các sóng mang con thành một tín hiệu chung để phát.

Giả sử cần gửi $N$ ký hiệu dữ liệu, mỗi ký hiệu khi truyền nối tiếp chiếm thời gian $T_s$. Thời gian gửi hết nhóm là $NT_s$.

Với OFDM, ta đặt $N$ ký hiệu đó lên $N$ sóng mang con và gửi đồng thời. Khi giữ cùng tốc độ dữ liệu, cùng số bit trên mỗi ký hiệu và tạm bỏ qua CP cùng các phần phụ trợ, thời gian hữu ích của một ký hiệu OFDM là:

$$
T_u=NT_s.
$$

Mỗi ký hiệu dữ liệu trên một sóng mang con được giữ trong toàn bộ khoảng $T_u$.

| Cách truyền | Phân bố $N$ ký hiệu dữ liệu | Thời gian mỗi ký hiệu dữ liệu tồn tại | Thời gian gửi cả nhóm, chưa tính phụ trợ |
|---|---|---:|---:|
| Một sóng mang | Gửi lần lượt | $T_s$ | $NT_s$ |
| OFDM với $N$ sóng mang con | Gửi đồng thời | $T_u=NT_s$ | $NT_s$ |

**Mỗi nhánh truyền chậm hơn, còn các nhánh hoạt động song song để duy trì tốc độ dữ liệu tổng thể trong phép so sánh này.**

## 2. Độ trễ nhỏ đi tương đối

Trong ví dụ hai đường truyền, gọi $\tau$ là độ trễ của đường phản xạ so với đường đến sớm nhất.

Khi đường sớm nhất đã chuyển sang ký hiệu B, đường phản xạ có thể vẫn đang mang ký hiệu A. Đầu khoảng thu B vì thế bị A tràn vào: đó là ISI.

OFDM không làm độ trễ vật lý $\tau$ giảm. Khi thời gian ký hiệu tăng từ $T_s$ lên $T_u=NT_s$, ta có:

$$
\frac{\tau}{T_u}
=
\frac{1}{N}\frac{\tau}{T_s}.
$$

Ví dụ, với $T_s=1\,\mu s$, $N=8$ và $\tau=0.3\,\mu s$:

| Đại lượng | Giá trị |
|---|---:|
| Thời gian hữu ích OFDM $T_u$ | $8\,\mu s$ |
| Tỷ lệ $\tau/T_s$ | $30\%$ |
| Tỷ lệ $\tau/T_u$ | $3.75\%$ |

Độ trễ chiếm phần nhỏ hơn so với thời gian hữu ích. Các tỷ lệ này mô tả thời gian tương đối, không phải tỷ lệ lỗi bit.

**Kéo dài ký hiệu giúp giảm ảnh hưởng tương đối của ISI, nhưng riêng bước này chưa loại bỏ hoàn toàn ISI.**

## 3. CP đủ dài bảo vệ phần đưa vào FFT

Sau IFFT, máy phát sao chép một phần đuôi của khối mẫu lên đầu. Phần thêm vào là CP.

Ví dụ, với khối hữu ích $[a,b,c,d]$ và CP dài một mẫu, máy phát gửi:

$$
[\underbrace{d}_{\mathrm{CP}},a,b,c,d].
$$

Các giá trị $a,b,c,d$ là mẫu tín hiệu theo thời gian sau IFFT.

Gọi $\tau_{\max}$ là độ trải trễ lớn nhất của kênh, đo từ đường đến sớm nhất đến đường đến muộn nhất trong mô hình. Nếu:

$$
T_{\mathrm{CP}}\geq\tau_{\max},
$$

và máy thu chọn đúng cửa sổ FFT, ảnh hưởng của khối trước nằm trong phần CP bị bỏ đi. Phần hữu ích giữ lại không còn bị khối trước tràn vào.

Thời gian hữu ích vẫn là $T_u$; tổng thời gian phát một khối có CP là:

$$
T_{\mathrm{OFDM}}=T_u+T_{\mathrm{CP}}.
$$

CP chiếm thêm thời gian truyền, nên cần tính phần phụ trợ này khi so sánh tốc độ dữ liệu thực tế.

## 4. Sao chép phần đuôi tạo cấu trúc vòng

CP còn tạo điều kiện để quan hệ giữa khối phát và phần thu hữu ích có dạng tích chập vòng.

Ví dụ, kênh có đường trực tiếp hệ số 1 và đường phản xạ trễ một mẫu hệ số $\alpha$. Sau khi bỏ CP một mẫu, máy thu giữ:

$$
\begin{aligned}
y[0]&=a+\alpha d,\\
y[1]&=b+\alpha a,\\
y[2]&=c+\alpha b,\\
y[3]&=d+\alpha c.
\end{aligned}
$$

Ở mẫu đầu, đường trễ lấy $d$ từ bản sao CP của chính khối hiện tại. Mọi thành phần đều thuộc cùng khối $[a,b,c,d]$.

Kênh vật lý vẫn thực hiện tích chập tuyến tính. CP đủ dài khiến phần mẫu được giữ lại tương đương kết quả tích chập vòng với khối hữu ích.

DFT biến tích chập vòng thành phép nhân theo từng sóng mang con. Với kênh gần như không đổi trong một ký hiệu và đồng bộ phù hợp:

$$
Y_k=H_kX_k+W_k.
$$

Trong đó:

| Ký hiệu | Ý nghĩa |
|---|---|
| $X_k$ | Dữ liệu phát trên sóng mang con $k$ |
| $H_k$ | Đáp ứng kênh tại sóng mang con $k$ |
| $Y_k$ | Giá trị thu sau FFT |
| $W_k$ | Nhiễu sau FFT |

Máy thu ước lượng $H_k$ rồi hiệu chỉnh riêng từng sóng mang con. Một cách đơn giản, khi $H_k\ne0$, là:

$$
\widehat X_k=\frac{Y_k}{H_k}.
$$

Cách chia này có thể khuếch đại nhiễu nếu $|H_k|$ rất nhỏ. CP không xóa phản xạ hay các điểm suy hao sâu của kênh.

## 5. Nội dung cần nhớ

| Cơ chế | Tác dụng |
|---|---|
| Chia dữ liệu lên nhiều sóng mang con để truyền song song | Kéo dài ký hiệu trên mỗi nhánh, làm độ trễ nhỏ hơn tương đối |
| CP đủ dài và cửa sổ FFT phù hợp | Bảo vệ phần hữu ích khỏi khối trước |
| CP là bản sao của phần đuôi | Tạo cấu trúc vòng, giúp FFT biểu diễn kênh bằng một hệ số trên mỗi sóng mang con |
| Cân bằng kênh | Hiệu chỉnh biên độ và pha còn bị kênh làm thay đổi |

**OFDM kéo dài ký hiệu; CP bảo vệ phần hữu ích và tạo cấu trúc vòng; FFT cùng bộ cân bằng khôi phục dữ liệu trên từng sóng mang con.**
