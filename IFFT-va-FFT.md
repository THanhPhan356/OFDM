# IFFT và FFT

Tài liệu giải thích bản chất IFFT và FFT trong OFDM: chúng nhận gì, tính gì, vì sao có thể ghép và tách các sóng mang con. Đây là ghi chú chuyên đề riêng, không đánh số theo chuỗi bài học.

Trước hết, giả sử kênh truyền lý tưởng, không có nhiễu hay phản xạ và máy thu đồng bộ đúng.

## OFDM cần cộng nhiều sóng mang con

Sau bước điều chế QPSK hoặc QAM, máy phát có các giá trị dữ liệu:

$$
X[0],\quad X[1],\quad \ldots,\quad X[N-1].
$$

Mỗi giá trị là một số phức mô tả **biên độ và pha cần đặt lên một sóng mang con**. Chúng chưa phải các mẫu của tín hiệu phát và không nhất thiết là các bit 0 hoặc 1.

Ví dụ:

- Nhân một sóng với $+1$: giữ nguyên sóng.
- Nhân với $-1$: đảo pha sóng $180^\circ$.
- Nhân với một số phức: điều chỉnh biên độ và pha của sóng.

Nếu tạo tín hiệu trực tiếp, máy phát phải tạo từng sóng, nhân với dữ liệu tương ứng rồi cộng lại:

$$
x(t)=\sum_{k=0}^{N-1}X[k]s_k(t).
$$

**IFFT tính các mẫu theo thời gian của tín hiệu tổng này**, với một hệ số chuẩn hóa tùy quy ước.

## Bốn sóng mang con nhìn qua bốn mẫu

Gọi $T_u$ là thời gian hữu ích của một ký hiệu OFDM, không tính cyclic prefix (CP). Chọn các sóng mang con băng gốc:

$$
s_k(t)=e^{j2\pi kt/T_u}.
$$

Theo công thức Euler:

$$
e^{j\theta}=\cos\theta+j\sin\theta,\qquad j^2=-1.
$$

Biểu thức phức gói hai thành phần cos và sin vào một cách viết. Trong phần cứng, phần thực và phần ảo tương ứng với hai nhánh I và Q.

Lấy bốn mẫu cách đều tại:

$$
t_n=\frac{nT_u}{4},\qquad n=0,1,2,3.
$$

Khi đó:

$$
s_k[n]=e^{j2\pi kn/4}.
$$

Các mẫu của bốn sóng mang con là:

| Sóng mang con | Mẫu $n=0$ | Mẫu $n=1$ | Mẫu $n=2$ | Mẫu $n=3$ |
|---|---:|---:|---:|---:|
| $k=0$ | $1$ | $1$ | $1$ | $1$ |
| $k=1$ | $1$ | $j$ | $-1$ | $-j$ |
| $k=2$ | $1$ | $-1$ | $1$ | $-1$ |
| $k=3$ | $1$ | $-j$ | $-1$ | $j$ |

Bạn có thể hình dung $1,j,-1,-j$ là bốn hướng lần lượt cách nhau $90^\circ$ trên mặt phẳng phức.

Bảng này là **bốn mẫu sóng đã biết sẵn**. Dữ liệu quyết định phải nhân mỗi hàng với bao nhiêu.

Để tạo tín hiệu tổng:

1. Nhân hàng $k=0$ với $X[0]$.
2. Nhân hàng $k=1$ với $X[1]$.
3. Làm tương tự cho các hàng còn lại.
4. Cộng theo từng cột để có từng mẫu thời gian.

Lưu ý về cách đánh số: $k=0$ là thành phần DC của tín hiệu băng gốc. Với cách diễn giải tần số băng gốc có dấu, bin $k=3$ của DFT bốn điểm tương đương bin $k=-1$ do tính tuần hoàn khi lấy mẫu. Bảng vẫn đúng trong cả hai cách đánh số; các tần số vô tuyến thực tế còn được dịch lên quanh tần số mang RF.

## IFFT thực sự tính gì?

Theo quy ước IFFT có hệ số $1/4$, phép tổng hợp bốn điểm là:

$$
x[0]=\frac14\bigl(X[0]+X[1]+X[2]+X[3]\bigr),
$$

$$
x[1]=\frac14\bigl(X[0]+jX[1]-X[2]-jX[3]\bigr),
$$

$$
x[2]=\frac14\bigl(X[0]-X[1]+X[2]-X[3]\bigr),
$$

$$
x[3]=\frac14\bigl(X[0]-jX[1]-X[2]+jX[3]\bigr).
$$

**Đây là phép IFFT bốn điểm đang làm về mặt toán học: nhân dữ liệu với các mẫu sóng tương ứng rồi cộng lại.**

Phân biệt hai chỉ số:

| Đại lượng | Ý nghĩa |
|---|---|
| $k$ trong $X[k]$ | Chỉ số sóng mang con |
| $X[k]$ | Hệ số dữ liệu đặt lên sóng mang con $k$ |
| $n$ trong $x[n]$ | Chỉ số mẫu theo thời gian |
| $x[n]$ | Giá trị của tín hiệu tổng tại thời điểm lấy mẫu thứ $n$ |

Một mẫu $x[n]$ chứa đóng góp của nhiều sóng mang con. Nó không dành riêng cho một sóng mang con.

## Ví dụ tính cụ thể

Chọn các hệ số minh họa:

$$
X=[1,\;2,\;0,\;0].
$$

Đây là các giá trị thuận tiện cho phép tính, không nhằm mô tả một chòm sao QAM cụ thể.

Ý nghĩa:

- Sóng mang con $0$ có hệ số $1$.
- Sóng mang con $1$ có hệ số $2$.
- Hai sóng còn lại không được bật.

IFFT cho:

$$
\boxed{
x=
\left[
\frac34,\;
\frac14+\frac12j,\;
-\frac14,\;
\frac14-\frac12j
\right].
}
$$

Có thể tính từng mẫu:

$$
\begin{aligned}
x[0]&=\frac14(1+2)=\frac34,\\
x[1]&=\frac14(1+2j)=\frac14+\frac12j,\\
x[2]&=\frac14(1-2)=-\frac14,\\
x[3]&=\frac14(1-2j)=\frac14-\frac12j.
\end{aligned}
$$

Bốn con số này là **bốn mẫu liên tiếp theo thời gian của tín hiệu tổng**. Chúng được phát lần lượt theo thời gian, dù các sóng mang con mà chúng biểu diễn cùng tồn tại trong một ký hiệu OFDM.

IFFT không tự phát sóng điện từ. Nó tính ra dãy mẫu dùng để tạo dạng sóng cần phát. Sau đó, các khối tiếp theo chuyển chúng thành tín hiệu tương tự và đưa lên tần số vô tuyến.

Với:

$$
x[n]=I[n]+jQ[n],
$$

phần thực đi vào nhánh I, phần ảo đi vào nhánh Q. Tín hiệu điện áp phát qua anten cuối cùng vẫn là tín hiệu thực.

## FFT ở máy thu thực sự tính gì?

Máy thu nhận tín hiệu tổng. Muốn biết dữ liệu trên sóng mang con $k=1$, nó đối chiếu tín hiệu nhận được với mẫu sóng $k=1$.

Mẫu sóng đó là:

$$
[1,\;j,\;-1,\;-j].
$$

Máy thu nhân với **liên hợp phức** của mẫu sóng:

$$
[1,\;-j,\;-1,\;j],
$$

rồi cộng các kết quả. Liên hợp phức nghĩa là đổi dấu phần ảo.

Do đó:

$$
\widehat X[1]=x[0]-jx[1]-x[2]+jx[3].
$$

Thay các mẫu của ví dụ vào:

$$
\begin{aligned}
\widehat X[1]
&=\frac34
-j\left(\frac14+\frac12j\right)
-\left(-\frac14\right)
+j\left(\frac14-\frac12j\right)\\
&=\frac34+\left(\frac12-\frac14j\right)
+\frac14+\left(\frac12+\frac14j\right)\\
&=2.
\end{aligned}
$$

Ta lấy lại đúng dữ liệu đã đặt lên sóng mang con $1$.

Đối với sóng mang con $0$, mẫu tham chiếu toàn số $1$, nên:

$$
\widehat X[0]=x[0]+x[1]+x[2]+x[3]=1.
$$

Thực hiện phép đo tương ứng cho cả bốn sóng mang con, FFT trả về:

$$
\boxed{\widehat X=[1,\;2,\;0,\;0].}
$$

**FFT cần cả khối mẫu thời gian để tính mỗi đầu ra tần số.** Nó không lấy riêng $x[0]$ để tìm $X[0]$, rồi lấy riêng $x[1]$ để tìm $X[1]$.

## Vì sao phép nhân rồi cộng tách được các sóng?

Đây là chỗ dùng tính **trực giao**.

Vẫn xét máy thu muốn lấy sóng $k=1$. Nếu tín hiệu chứa chính mẫu sóng đó, phép đối chiếu cho:

$$
\begin{aligned}
&1\times1+j\times(-j)+(-1)\times(-1)+(-j)\times j\\
&=1+1+1+1=4.
\end{aligned}
$$

Đóng góp của sóng cần tìm được cộng dồn.

Còn với sóng $k=0$, mẫu là $[1,1,1,1]$, phép đối chiếu với cùng mẫu tham chiếu cho:

$$
1-j-1+j=0.
$$

Đóng góp của sóng khác triệt tiêu. Hai sóng còn lại cũng cho kết quả bằng $0$.

Hệ số $4$ của phép đo bù cho hệ số $1/4$ ở IFFT, nên lấy lại đúng dữ liệu ban đầu.

**IFFT ghép dữ liệu bằng các sóng trực giao; FFT dùng chính các mẫu sóng đó để đo và tách dữ liệu ra.**

Tính trực giao tổng quát của các mẫu sóng là:

$$
\sum_{n=0}^{N-1}e^{j2\pi(k-m)n/N}
=
\begin{cases}
N,&k=m,\\
0,&k\ne m,
\end{cases}
\qquad k,m\in\{0,\ldots,N-1\}.
$$

Khi đối chiếu với sóng mang con $m$, chỉ dữ liệu trên sóng $m$ được giữ lại; các sóng khác không đóng góp vào kết quả trong điều kiện lý tưởng.

## Công thức tổng quát

Với $N$ điểm, phép tổng hợp ở máy phát là **IDFT**:

$$
\boxed{
x[n]=\frac1N\sum_{k=0}^{N-1}
X[k]e^{j2\pi kn/N},
\qquad n=0,\ldots,N-1.
}
$$

Phép phân tích ở máy thu là **DFT**:

$$
\boxed{
\widehat X[k]=\sum_{n=0}^{N-1}
x[n]e^{-j2\pi kn/N},
\qquad k=0,\ldots,N-1.
}
$$

Dấu $+$ ở phép tổng hợp và dấu $-$ ở phép phân tích thể hiện hai chiều ngược nhau. Trong phép phân tích, dấu $-$ chính là việc dùng liên hợp phức của sóng tham chiếu.

Hệ số chuẩn hóa có thể được bố trí khác tùy hệ thống hoặc thư viện. Ở đây, IDFT có $1/N$ và DFT không có hệ số đó; hai quy ước được ghép phù hợp để khôi phục đúng dữ liệu.

Trong hệ thống thực tế, không phải mọi bin IFFT đều mang dữ liệu: một số dành cho pilot, khoảng bảo vệ hoặc DC. Kích thước IFFT vẫn là $N$.

## FT, DFT, FFT và IFFT khác nhau thế nào?

| Tên | Bản chất |
|---|---|
| FT liên tục | Biến đổi tín hiệu liên tục $x(t)$ thành phổ $X(f)$ bằng tích phân |
| DFT | Biến đổi một khối $N$ mẫu thời gian thành $N$ hệ số tần số |
| IDFT | Phép ngược của DFT: từ $N$ hệ số tần số tạo $N$ mẫu thời gian |
| FFT | Một họ thuật toán tính nhanh DFT |
| IFFT | Thuật toán tính nhanh IDFT |

DFT quy định **kết quả cần tính**. FFT quy định **cách tính hiệu quả** để có kết quả đó.

Có thể tính DFT trực tiếp theo công thức tổng. FFT tận dụng cấu trúc của các hệ số mũ phức, chia bài toán thành những phần nhỏ và dùng lại kết quả trung gian.

Một ví dụ đơn giản về tiết kiệm phép tính là:

$$
ab+ac=a(b+c).
$$

Vế trái cần hai phép nhân; vế phải chỉ cần một phép nhân. Kết quả bằng nhau. FFT khai thác cấu trúc toán học để tiết kiệm phép tính ở quy mô lớn hơn.

Với các kích thước thích hợp, chẳng hạn $N$ là lũy thừa của $2$:

| Cách tính | Mức tăng số phép tính |
|---|---:|
| DFT trực tiếp | $O(N^2)$ |
| FFT | $O(N\log_2N)$ |

Ví dụ $N=1024$, hai biểu thức $N^2$ và $N\log_2N$ lần lượt xấp xỉ một triệu và mười nghìn. Đây là minh họa mức tăng công việc, không phải số phép tính chính xác.

Chữ **Fast** nói về tốc độ xử lý tính toán. Nó không có nghĩa sóng truyền nhanh hơn hay tự làm tốc độ dữ liệu tăng.

FFT/IFFT cũng không tự tạo ra tính trực giao. Tính trực giao nằm trong các mẫu sóng được chọn, cùng cách lấy mẫu và cửa sổ quan sát phù hợp.

## Vị trí trong hệ thống OFDM thực tế

Ở máy phát:

**Bit → ánh xạ QPSK/QAM → xếp vào các bin sóng mang con → IFFT → thêm CP → chuyển đổi sang tín hiệu tương tự và đưa lên RF → anten.**

Ở máy thu:

**Anten → đưa về băng gốc và lấy mẫu → đồng bộ, chọn khối và bỏ CP → FFT → cân bằng kênh → quyết định ký hiệu, khôi phục bit.**

Đây là luồng khái quát; chi tiết đồng bộ, pilot và ước lượng kênh phụ thuộc hệ thống.

Khi kênh có phản xạ, FFT thường chưa trả về ngay dữ liệu gốc. Với CP đủ dài, đồng bộ phù hợp và kênh gần như không đổi trong một ký hiệu, ta có mô hình:

$$
Y[k]=H[k]X[k]+W[k].
$$

Trong đó:

- $Y[k]$: đầu ra FFT trên sóng mang con $k$.
- $H[k]$: hệ số kênh trên sóng mang con đó.
- $W[k]$: nhiễu sau FFT.

Máy thu còn phải ước lượng và cân bằng kênh. Nếu điều kiện đồng bộ hoặc CP không được đáp ứng, mô hình đơn giản trên có thể không còn đúng vì có thêm nhiễu giữa các ký hiệu hoặc giữa các sóng mang con.

**Điều cần nắm: đầu vào IFFT cho biết mỗi sóng mang con cần mang hệ số dữ liệu nào; đầu ra IFFT cho biết tín hiệu tổng có giá trị bao nhiêu tại từng thời điểm lấy mẫu. FFT phân tích khối mẫu theo thời gian để lấy lại các hệ số trên từng sóng mang con.**
