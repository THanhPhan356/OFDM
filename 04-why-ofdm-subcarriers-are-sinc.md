# Bài 4 — Vì sao phổ của sóng mang con OFDM có dạng sinc?

Ghi chú từ phần trao đổi về [Why are OFDM Subcarriers Sinc Functions?](https://www.youtube.com/watch?v=edXdRAzz2fY). Đây là phần diễn giải để học, không phải bản chép lời video.

## 1. Ý tưởng chính

**Một sóng mang con nhân với cửa sổ chữ nhật trong miền thời gian sẽ có phổ dạng sinc, dịch đến tần số sóng mang.**

Ở đây ta xét riêng đóng góp của một ký hiệu trên một sóng mang con, trong khoảng hữu ích $T_u$, bỏ qua CP và các kỹ thuật tạo dạng xung khác.

Cần phân biệt hai miền:

| Miền | Hình dạng đang xét |
|---|---|
| Thời gian | Một đoạn sóng sin/cos, hoặc sóng phức tương ứng |
| Tần số | Phổ dạng sinc có tâm tại tần số sóng mang |

Cả tín hiệu OFDM gồm nhiều sóng mang con. Phổ của nó là tổng các phổ phức của từng sóng mang con, không phải chỉ một hàm sinc duy nhất.

## 2. Sinc là gì?

Định nghĩa sinc chuẩn hóa:

$$
\operatorname{sinc}(u)=\frac{\sin(\pi u)}{\pi u},
\qquad \operatorname{sinc}(0)=1.
$$

Hình dạng của nó có:

- Một búp chính lớn ở giữa.
- Các búp phụ nhỏ dần ở hai bên, đối xứng qua tâm.
- Các điểm 0 tại $u=\pm1,\pm2,\ldots$.
- Các búp phụ luân phiên nằm trên và dưới trục ngang.

Những búp nhỏ không phải các bản sao tách biệt, mà là các phần dao động của cùng một hàm. Tử số sin tạo dao động; mẫu số làm độ lớn giảm dần khi xa tâm. Giá trị tại tâm được xác định bằng giới hạn và bằng 1.

Nếu hình minh họa có tất cả các búp hướng lên, đó có thể là độ lớn $|\operatorname{sinc}|$ hoặc bình phương $\operatorname{sinc}^2$. Phổ độ lớn và phổ công suất cần được phân biệt.

## 3. “Lấy bằng cửa sổ chữ nhật” nghĩa là gì?

Định nghĩa cửa sổ:

$$
p(t)=
\begin{cases}
1,&0\le t<T_u,\\
0,&\text{ngoài khoảng đó}.
\end{cases}
$$

Đây chính là một hàm rect được co giãn và dịch theo thời gian:

$$
p(t)=\operatorname{rect}\left(\frac{t-T_u/2}{T_u}\right).
$$

Quy ước giá trị rect tại các điểm biên không ảnh hưởng đến biến đổi Fourier liên tục.

Nhân sóng mang với cửa sổ:

$$
s_k(t)=X_k e^{j2\pi f_k t}p(t).
$$

- Trong khoảng $T_u$: nhân với 1 nên giữ nguyên đoạn sóng.
- Ngoài khoảng $T_u$: nhân với 0 nên bỏ phần còn lại.

“Chữ nhật” nói về hình dạng của cửa sổ, không có nghĩa đoạn sóng được giữ lại trở thành sóng chữ nhật.

Đây là cách mô tả toán học đóng góp của một ký hiệu. Khi truyền liên tục, các ký hiệu kế tiếp vẫn được phát với dữ liệu có thể thay đổi.

## 4. Vì sao Fourier lại ra sinc?

Dùng quy ước Fourier:

$$
S(f)=\int_{-\infty}^{\infty}s(t)e^{-j2\pi ft}\,dt.
$$

Một sóng phức tồn tại mãi có phổ là một xung tại tần số của nó:

$$
e^{j2\pi f_k t}\quad\longleftrightarrow\quad\delta(f-f_k).
$$

Phổ của cửa sổ chữ nhật là:

$$
P(f)=\int_0^{T_u}e^{-j2\pi ft}\,dt
=T_u\operatorname{sinc}(fT_u)e^{-j\pi fT_u}.
$$

Dùng tính chất **nhân trong miền thời gian tương ứng với chập trong miền tần số**:

$$
\begin{aligned}
S_k(f)
&=X_k\big[\delta(f-f_k)*P(f)\big]\\
&=X_kP(f-f_k)\\
&=X_kT_u\operatorname{sinc}\big((f-f_k)T_u\big)
e^{-j\pi(f-f_k)T_u}.
\end{aligned}
$$

Chập với xung tại $f_k$ dịch phổ của cửa sổ đến $f_k$.

| Thành phần | Vai trò |
|---|---|
| $X_k$ | Điều chỉnh biên độ và pha theo dữ liệu |
| $f-f_k$ | Đặt tâm phổ tại tần số $f_k$ |
| $T_u$ trong đối số sinc | Quyết định độ rộng phổ và vị trí các điểm 0 |
| $e^{-j\pi(f-f_k)T_u}$ | Thay đổi pha, không thay đổi độ lớn |

Do đó:

$$
|S_k(f)|=|X_k|T_u
\left|\operatorname{sinc}\big((f-f_k)T_u\big)\right|.
$$

Cách biểu diễn phức giúp xét một phổ có tâm tại $f_k$. Một sóng cos thực nhân cửa sổ có hai thành phần phổ tương ứng quanh $+f_k$ và $-f_k$.

## 5. Hiểu bằng phép “đối chiếu tần số”

Fourier kiểm tra mức độ khớp của đoạn tín hiệu với một sóng thử tại tần số $f$:

$$
S_k(f)=X_k\int_0^{T_u}e^{-j2\pi(f-f_k)t}\,dt.
$$

- Khi $f=f_k$, các đóng góp cùng pha nên cộng lại lớn nhất.
- Khi $f$ lệch khỏi $f_k$, các đóng góp triệt tiêu nhau một phần.
- Khi $(f-f_k)T_u$ là một số nguyên khác 0, độ lệch pha chạy đủ số nguyên vòng và tổng bằng 0.
- Giữa các điểm 0, tổng không triệt tiêu hoàn toàn, tạo các búp phụ nhỏ dần.

Đây là cách hình dung đỉnh giữa, các điểm 0 và các búp phụ của sinc.

## 6. Liên hệ với tính trực giao của OFDM

Các điểm 0 của phổ sóng mang con $k$ nằm tại:

$$
f=f_k+\frac{m}{T_u},
\qquad m=\pm1,\pm2,\ldots
$$

OFDM chọn khoảng cách thông dụng:

$$
\boxed{\Delta f=\frac{1}{T_u}.}
$$

Vì vậy, tâm của mỗi sóng mang con trùng với một điểm 0 của các phổ sóng mang con khác.

Ví dụ, nếu $T_u=1\,\text{ms}$ thì $\Delta f=1\,\text{kHz}$. Với sóng mang con có tâm tại $2\,\text{kHz}$:

| Tần số xét | Giá trị phổ của sóng mang con này |
|---|---|
| $2\,\text{kHz}$ | Tại đỉnh độ lớn |
| $1$ và $3\,\text{kHz}$ | Bằng 0 |
| $0$ và $4\,\text{kHz}$ | Bằng 0 |

Các phổ vẫn chồng lên nhau giữa những tần số đó. Khi máy thu đối chiếu đúng lưới tần số trong đúng khoảng $T_u$, với điều kiện đồng bộ lý tưởng, đóng góp của các sóng mang con khác triệt tiêu.

$T_u$ càng dài thì phổ sinc càng hẹp và khoảng cách sóng mang con càng nhỏ. Bề rộng búp chính giữa hai điểm 0 gần tâm nhất là $2/T_u$.

## 7. Câu chốt của buổi học

Cách hiểu đã thống nhất:

> Lấy sóng mang nhân với hàm rect trong miền thời gian, rồi Fourier ra phổ sinc có tâm tại tần số sóng mang.

Cần giữ đúng phạm vi: một tín hiệu bất kỳ nhân rect không nhất thiết có phổ là một sinc đơn. Trường hợp đang xét là một sóng mang có hệ số dữ liệu không đổi trong một ký hiệu; nếu thay hình dạng cửa sổ thì hình dạng phổ cũng thay đổi.

Các điểm 0 cách nhau $1/T_u$ ở trên được suy ra cho cửa sổ hữu ích dài $T_u$. Khi có CP, thời gian của toàn ký hiệu phát dài hơn; máy thu vẫn bỏ CP và phân tích trên $T_u$, nên khoảng cách sóng mang con vẫn được xác định từ $T_u$.
