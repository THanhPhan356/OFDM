# Bài 6 — Bốn cấu hình MIMO OFDM

Ghi chú từ phần trao đổi về video [What is MIMO OFDM? — Iain Explains Signals, Systems, and Digital Comms](https://www.youtube.com/watch?v=kaPK58WlG-A), dựa trên phụ đề tiếng Anh tự động. Các công thức và ví dụ bên dưới bổ sung để làm rõ ý tưởng.

**MIMO OFDM có nhiều cấu hình. Video trình bày bốn cách kết hợp nhiều anten với OFDM, từ đơn giản đến tổng quát.**

## 1. MIMO và OFDM đảm nhiệm việc gì?

OFDM chia dữ liệu lên nhiều sóng mang con. Với CP đủ dài, đồng bộ phù hợp và kênh gần như không đổi trong một ký hiệu, FFT cho phép xử lý kênh riêng trên từng sóng mang con.

MIMO dùng nhiều anten để khai thác chiều không gian: có thể truyền nhiều luồng dữ liệu, tạo búp sóng hoặc kết hợp các mục tiêu đó.

Trong hệ thống một anten, sau FFT:

$$
Y_k=H_kX_k+W_k.
$$

Trong hệ thống nhiều anten:

$$
\mathbf Y_k=\mathbf H_k\mathbf X_k+\mathbf W_k.
$$

Ở đây, $\mathbf X_k$ chứa tín hiệu phát từ các anten trên sóng mang con $k$, $\mathbf Y_k$ chứa các giá trị thu, còn $\mathbf H_k$ là ma trận kênh giữa các anten.

**FFT tách các sóng mang con. Bộ xử lý MIMO xử lý quan hệ giữa các anten trên cùng một sóng mang con.**

## 2. Tổng quan bốn cấu hình

| Cấu hình trong video | Cách thực hiện | Ý chính |
|---|---|---|
| OFDM Spatial Multiplexing — [0:43](https://youtu.be/kaPK58WlG-A?t=43) | Mỗi anten có một bộ IFFT riêng và mang dữ liệu riêng | Truyền nhiều luồng đồng thời |
| OFDM Direct Beamforming — [3:04](https://youtu.be/kaPK58WlG-A?t=184) | Một bộ IFFT, sau đó chia tín hiệu cho các anten và nhân trọng số | Dùng chung một bộ trọng số cho mọi sóng mang con |
| Multi-carrier Beamforming — [4:50](https://youtu.be/kaPK58WlG-A?t=290) | Tạo búp sóng riêng cho từng sóng mang con trước các bộ IFFT của từng anten | Mỗi sóng mang con có bộ trọng số phù hợp riêng |
| MIMO OFDM tổng quát: Space–Time–Frequency Encoder — [7:45](https://youtu.be/kaPK58WlG-A?t=465) | Xử lý dữ liệu trên các chiều anten, thời gian và tần số trước các bộ IFFT | Bao quát mã hóa và tiền xử lý tổng quát hơn |

Đây là bốn sơ đồ tác giả dùng để mở rộng ý tưởng, không phải một cách phân loại duy nhất hay bốn nhóm hoàn toàn tách biệt.

## 3. OFDM Spatial Multiplexing — ghép kênh không gian

Luồng dữ liệu được chia cho các sóng mang con của từng anten. Mỗi anten có một bộ IFFT riêng.

Với hai anten phát, trên cùng sóng mang con $k$:

$$
X_1[k]=a_k,\qquad X_2[k]=b_k.
$$

$a_k$ và $b_k$ là hai ký hiệu dữ liệu độc lập. Cả hai được truyền cùng lúc trên cùng tần số từ hai anten khác nhau.

Hai anten thu nhận hai hỗn hợp:

$$
\begin{aligned}
Y_1[k]&=H_{11}[k]a_k+H_{12}[k]b_k+W_1[k],\\
Y_2[k]&=H_{21}[k]a_k+H_{22}[k]b_k+W_2[k].
\end{aligned}
$$

$H_{ij}[k]$ là hệ số kênh từ anten phát $j$ đến anten thu $i$. Máy thu dùng các phép đo và ước lượng kênh để tách dữ liệu.

Ví dụ lý tưởng:

$$
y_1=a+b,\qquad y_2=a-b
$$

thì:

$$
a=\frac{y_1+y_2}{2},\qquad b=\frac{y_1-y_2}{2}.
$$

Khả năng truyền nhiều luồng phụ thuộc hạng và chất lượng của ma trận kênh. Hai anten phát không tự bảo đảm tốc độ tăng gấp đôi.

## 4. OFDM Direct Beamforming — tạo búp sóng sau IFFT

Cấu hình này dùng một bộ điều chế OFDM để tạo tín hiệu thời gian $x[n]$. Sau đó, tín hiệu được chia cho các anten và nhân với trọng số phức:

$$
x_1[n]=w_1x[n],\qquad x_2[n]=w_2x[n].
$$

Trọng số điều chỉnh biên độ và pha để tín hiệu từ các anten kết hợp thuận lợi theo hướng mong muốn.

Do cùng nhân lên toàn bộ tín hiệu OFDM, trên mọi sóng mang con ta có:

$$
X_1[k]=w_1d[k],\qquad X_2[k]=w_2d[k].
$$

$d[k]$ là dữ liệu trên sóng mang con $k$. Cặp trọng số $w_1,w_2$ không thay đổi theo $k$.

**Mọi sóng mang con dùng chung một bộ trọng số anten.**

Cách này đơn giản, nhưng pha do một độ trễ truyền sóng $\tau$ phụ thuộc tần số:

$$
\phi=-2\pi f\tau.
$$

Vì vậy, khi băng thông rộng, một bộ trọng số pha có thể không tạo búp sóng phù hợp trên toàn bộ băng. Với băng thông và độ rộng búp sóng phù hợp, cách này vẫn có thể dùng được.

## 5. Multi-carrier Beamforming — tạo búp sóng riêng từng sóng mang con

Ở cấu hình này, dữ liệu trên mỗi sóng mang con đi qua bộ beamforming riêng trước khi vào IFFT:

$$
X_1[k]=w_1[k]d[k],\qquad X_2[k]=w_2[k]d[k].
$$

Khác biệt nằm ở chỉ số $k$: trọng số có thể thay đổi theo sóng mang con.

| Dữ liệu | Đưa vào IFFT anten 1 | Đưa vào IFFT anten 2 |
|---|---|---|
| $d[0]$ | $w_1[0]d[0]$ tại đầu vào số 0 | $w_2[0]d[0]$ tại đầu vào số 0 |
| $d[1]$ | $w_1[1]d[1]$ tại đầu vào số 1 | $w_2[1]d[1]$ tại đầu vào số 1 |
| $d[k]$ | $w_1[k]d[k]$ tại đầu vào số $k$ | $w_2[k]d[k]$ tại đầu vào số $k$ |

**Tất cả đầu ra của bộ beamforming thứ $k$ đi vào cùng vị trí sóng mang con $k$ trên các anten khác nhau.**

Sau đó, IFFT của mỗi anten tổng hợp các thành phần tần số thành mẫu thời gian. Mỗi nhánh thêm CP rồi phát.

Mỗi sóng mang con có thể dùng bộ trọng số riêng để tạo búp sóng phù hợp tại tần số đó. Sơ đồ beamforming một luồng này vẫn gửi cùng dữ liệu $d[k]$ qua các anten, sau khi nhân trọng số.

## 6. Space–Time–Frequency Encoder — cấu hình tổng quát

Sơ đồ cuối giữ các bộ điều chế OFDM riêng cho từng anten, nhưng thay phần xử lý trước IFFT bằng một khối tổng quát hơn.

Khối này có thể phân bố hoặc mã hóa dữ liệu qua anten, thời gian và tần số; khi biết kênh, nó cũng có thể thực hiện tiền xử lý. Tác giả nêu các ví dụ như SVD precoding, multi-channel beamforming và zero-forcing precoding.

Một biểu thức minh họa cho tiền xử lý tuyến tính trên từng sóng mang con là:

$$
\mathbf X_k=\mathbf P_k\mathbf d_k.
$$

| Ký hiệu | Ý nghĩa |
|---|---|
| $\mathbf d_k$ | Vector các luồng dữ liệu trên sóng mang con $k$ |
| $\mathbf P_k$ | Ma trận tiền xử lý |
| $\mathbf X_k$ | Vector tín hiệu đưa đến các anten trên sóng mang con $k$ |

Với một luồng, $\mathbf P_k$ có thể là vector trọng số beamforming. Với nhiều luồng, nó có thể phân bố nhiều ký hiệu dữ liệu lên các anten.

Công thức trên chỉ minh họa trường hợp tuyến tính trên từng sóng mang con; khối mã hóa tổng quát còn có thể liên kết dữ liệu qua nhiều thời điểm và tần số.

## 7. Phân biệt nhanh

| Câu hỏi | Cấu hình tương ứng |
|---|---|
| Các anten mang những luồng dữ liệu độc lập? | Spatial multiplexing |
| Tạo một tín hiệu OFDM rồi nhân trọng số cho các anten? | Direct beamforming |
| Nhân trọng số riêng cho từng sóng mang con trước IFFT? | Multi-carrier beamforming |
| Cho phép mã hóa hoặc tiền xử lý tổng quát qua anten, thời gian, tần số? | Space–Time–Frequency Encoder |

Điểm cần nhớ nhất: **direct beamforming dùng trọng số $w_m$ chung cho mọi sóng mang con; multi-carrier beamforming cho phép trọng số $w_m[k]$ thay đổi theo sóng mang con.**

## Liên kết

- [Video gốc: What is MIMO OFDM?](https://www.youtube.com/watch?v=kaPK58WlG-A)
- [Bài 5: OFDM, ISI và cyclic prefix](05-ofdm-isi-and-cyclic-prefix.md)
