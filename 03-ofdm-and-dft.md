# Bài 3 — OFDM, IDFT và DFT

Ghi chú từ phần trao đổi về [OFDM and the DFT](https://www.youtube.com/watch?v=Z4LIgNgNAlI). Đây là phần diễn giải để học, không phải bản chép lời video.

## 1. Nhắc lại khái niệm OFDM

OFDM là phương pháp truyền dữ liệu trên nhiều sóng mang con trực giao với nhau. Luồng dữ liệu được chia thành các luồng song song, điều chế lên từng sóng mang con, rồi các sóng được cộng lại để phát đồng thời thành một tín hiệu tổng.

Trong khoảng hữu ích $T_u$ của một ký hiệu OFDM, khoảng cách thường dùng giữa hai sóng mang con liền kề là:

$$
\Delta f=\frac{1}{T_u}.
$$

Khi đồng bộ đúng và trong điều kiện lý tưởng, tính trực giao giúp máy thu tách dữ liệu của từng sóng mang: đóng góp của các sóng khác triệt tiêu trong phép đối chiếu.

OFDM là phương pháp truyền; IDFT và DFT là các phép toán giúp thực hiện phương pháp đó. IFFT và FFT là các thuật toán tính IDFT và DFT nhanh hơn.

## 2. Bài này giải quyết điều gì?

Ở cách nhìn bằng sóng liên tục:

- Máy phát nhân dữ liệu với từng sóng mang rồi cộng tất cả lại.
- Máy thu đối chiếu tín hiệu tổng với từng sóng mang rồi tích phân để tách dữ liệu.

Bài này cho thấy các công việc đó có cấu trúc IDFT/DFT khi xử lý các mẫu số.

| Phía xử lý | Phép toán | Đầu vào | Đầu ra |
|---|---|---|---|
| Máy phát | IDFT | Các ký hiệu dữ liệu $X_k$ trên các sóng mang | Các mẫu tín hiệu tổng $x[n]$ theo thời gian |
| Máy thu | DFT | Một khối mẫu tín hiệu nhận được | Các giá trị trên từng sóng mang |

Phần đang học tập trung vào IDFT, việc lấy mẫu và hệ số chuẩn hóa. Phần thu dưới đây chỉ nhắc nguyên lý trong điều kiện kênh bằng 1, không nhiễu.

## 3. Dữ liệu trên từng sóng mang là gì?

Với $N$ điểm IDFT, xét các giá trị:

$$
X_0,X_1,\ldots,X_{N-1}.
$$

$X_k$ là ký hiệu điều chế đặt lên sóng mang con thứ $k$. Đây thường là số phức, quyết định biên độ và pha của sóng mang. Chẳng hạn BPSK dùng $+1$ hoặc $-1$; QPSK và QAM dùng các tập ký hiệu khác.

Dạng sóng mang con trong biểu diễn băng gốc là:

$$
e^{j2\pi kt/T_u}.
$$

Theo công thức Euler:

$$
e^{j\theta}=\cos\theta+j\sin\theta.
$$

Biểu diễn phức gói hai thành phần I và Q; tín hiệu vô tuyến phát qua anten là tín hiệu thực được tạo từ các nhánh này.

Bỏ qua hệ số biên độ chung, tổng các sóng mang là:

$$
s(t)=\sum_{k=0}^{N-1}X_k e^{j2\pi kt/T_u}.
$$

Nghĩa là lấy dữ liệu của từng sóng mang nhân với sóng đó, rồi cộng tất cả lại. Trong phần suy luận này, dùng $s(t)$ cho tổng chưa chuẩn hóa để phân biệt rõ việc lấy mẫu với việc chia cho $N$.

## 4. Vì sao từ tín hiệu liên tục lại có tín hiệu rời rạc?

Một tín hiệu liên tục $x_c(t)$ cho biết giá trị tại mọi thời điểm $t$. Máy tính xử lý một dãy số, nên ta xét tín hiệu tại các thời điểm cách đều nhau:

$$
t_n=nT_s,\qquad n=0,1,\ldots
$$

Dãy mẫu được định nghĩa:

$$
\boxed{x[n]=x_c(nT_s).}
$$

| Thời điểm | Giá trị liên tục tại thời điểm đó | Ký hiệu mẫu |
|---|---|---|
| $0$ | $x_c(0)$ | $x[0]$ |
| $T_s$ | $x_c(T_s)$ | $x[1]$ |
| $2T_s$ | $x_c(2T_s)$ | $x[2]$ |
| $3T_s$ | $x_c(3T_s)$ | $x[3]$ |

- $t$ là thời gian, có đơn vị giây.
- $n$ là số thứ tự nguyên của mẫu, không có đơn vị.
- $T_s$ là khoảng thời gian giữa hai mẫu liên tiếp.

Vì vậy, chuyển từ $x_c(t)$ sang $x[n]$ là chọn các giá trị tại những thời điểm cụ thể. Lấy mẫu làm rời rạc trục thời gian; lượng tử hóa giá trị mẫu là một thao tác khác.

## 5. Lấy mẫu tổng sóng OFDM để thấy cấu trúc IDFT

Chọn $N$ mẫu cách đều trong khoảng hữu ích $T_u$:

$$
T_s=\frac{T_u}{N},\qquad
t_n=\frac{nT_u}{N},\qquad n=0,\ldots,N-1.
$$

Mẫu cuối ở thời điểm $(N-1)T_u/N$; không lấy thêm điểm $T_u$ vào khối $N$ mẫu.

Thay các thời điểm này vào tổng sóng chưa chuẩn hóa:

$$
\begin{aligned}
s[n]
&=s\left(\frac{nT_u}{N}\right)\\
&=\sum_{k=0}^{N-1}X_k
e^{j2\pi k(nT_u/N)/T_u}\\
&=\sum_{k=0}^{N-1}X_k e^{j2\pi kn/N}.
\end{aligned}
$$

Chính phép thay $t=nT_u/N$ làm xuất hiện hệ số mũ của IDFT.

Theo quy ước IDFT chia cho $N$, đặt $x[n]=s[n]/N$:

$$
\boxed{
x[n]=\frac{1}{N}\sum_{k=0}^{N-1}X_k e^{j2\pi kn/N}.
}
$$

Nếu muốn viết ngay tín hiệu liên tục tương ứng với quy ước đó, ta dùng $x_c(t)=s(t)/N$, rồi vẫn có $x[n]=x_c(nT_s)$.

**Lấy mẫu và chuẩn hóa là hai việc riêng:** lấy mẫu chọn các thời điểm; chuẩn hóa điều chỉnh độ lớn.

| Ký hiệu | Ý nghĩa |
|---|---|
| $k$ | Chỉ số sóng mang con |
| $X_k$ | Dữ liệu đặt trên sóng mang con $k$ |
| $n$ | Chỉ số mẫu thời gian |
| $x[n]$ | Giá trị mẫu thứ $n$ của tín hiệu tổng |

Để tính một mẫu $x[n]$, giữ cố định $n$, cộng đóng góp của tất cả các chỉ số $k$, rồi chia cho $N$. Mỗi mẫu chứa đóng góp của nhiều sóng mang, không phải một mẫu dành riêng cho một sóng mang.

## 6. Vì sao phải chuẩn hóa?

Với quy ước DFT không chia:

$$
\widehat X_m=\sum_{n=0}^{N-1}x[n]e^{-j2\pi mn/N},
$$

tính trực giao rời rạc cho:

$$
\sum_{n=0}^{N-1}e^{j2\pi(k-m)n/N}
=
\begin{cases}
N,&k=m,\\
0,&k\ne m.
\end{cases}
$$

Các sóng khác triệt tiêu, còn sóng cần lấy đóng góp $N$ lần cùng một giá trị. Vì vậy, nếu cả phép tổng hợp lẫn phân tích đều không chia, kết quả đi rồi về sẽ là $N X_m$.

Hệ số $1/N$ bù lại hệ số $N$ này để thu đúng $X_m$. Nó không tạo ra tính trực giao, cũng không tự bảo đảm công suất phát cố định cho mọi số lượng sóng mang.

Không bắt buộc phải chia tại máy phát:

| Hệ số phía IDFT | Hệ số phía DFT | Kết quả đi rồi về |
|---|---|---|
| $1/N$ | $1$ | Trả lại dữ liệu ban đầu |
| $1$ | $1/N$ | Trả lại dữ liệu ban đầu |
| $1/\sqrt N$ | $1/\sqrt N$ | Trả lại dữ liệu ban đầu |

Ghi chú này dùng quy ước đầu tiên.

## 7. Ví dụ IDFT hai điểm

Cho:

$$
X_0=1,\qquad X_1=-1,\qquad N=2.
$$

Với $n=0$:

$$
x[0]=\frac12\left(X_0+X_1\right)=0.
$$

Với $n=1$, dùng $e^{j\pi}=-1$:

$$
x[1]=\frac12\left(X_0+X_1e^{j\pi}\right)
=\frac12\left(1+(-1)(-1)\right)=1.
$$

Do đó:

$$
[1,-1]\xrightarrow{\mathrm{IDFT}}[0,1].
$$

DFT lấy lại:

$$
\widehat X_0=x[0]+x[1]=1,
$$

$$
\widehat X_1=x[0]-x[1]=-1.
$$

Nếu bỏ hệ số $1/2$ ở IDFT, các mẫu là $[0,2]$; DFT không chia sẽ cho $[2,-2]$, lớn gấp hai lần dữ liệu ban đầu.

Đây là ví dụ toán học tối giản. Thành phần $k=0$ là thành phần DC trong biểu diễn băng gốc; hệ thống thực tế có thể bỏ trống thành phần này. Đầu ra IDFT nói chung là số phức.

## 8. Máy phát có thực sự tạo sóng liên tục rồi lấy mẫu không?

Trong phần suy luận, ta bắt đầu từ tổng sóng liên tục rồi xét các mẫu để nhận ra công thức IDFT.

Trong máy phát số, ta thường làm trực tiếp theo thứ tự:

1. Ánh xạ bit thành các ký hiệu $X_k$.
2. Dùng IFFT để tính các mẫu $x[n]$.
3. Xử lý các khối phát tiếp theo, gồm chèn CP khi dùng CP-OFDM, chuyển đổi số sang tương tự và đưa tín hiệu lên tần số vô tuyến.

Vì thế, máy phát không cần tạo sẵn tổng sóng tương tự rồi mới lấy mẫu. IDFT tính thẳng các mẫu cần thiết.

## 9. Điểm dừng của buổi học

Nội dung vừa trao đổi:

- OFDM chia dữ liệu lên các sóng mang con trực giao và phát đồng thời.
- IDFT tổng hợp dữ liệu trên các sóng mang thành mẫu thời gian.
- $x[n]=x_c(nT_s)$ diễn tả việc lấy mẫu.
- Với $T_s=T_u/N$, hệ số mũ trở thành $e^{j2\pi kn/N}$.
- Chuẩn hóa $1/N$ điều chỉnh độ lớn để cặp IDFT/DFT trả lại dữ liệu ban đầu.

Phần cần giữ rõ nhất: **chuyển từ liên tục sang rời rạc là chọn thời điểm để xét giá trị tín hiệu; chia cho $N$ là một quy ước chuẩn hóa riêng.**
