# Bài 2 — Dạng sóng OFDM và tính trực giao

Ghi chú từ phần trao đổi về [OFDM Waveforms](https://www.youtube.com/watch?v=F6B4Kyj2rLw). Đây là phần diễn giải để học, không phải bản chép lời video.

## 1. Ý tưởng chính

Chọn các sóng mang sao cho dù cộng chúng lại để truyền cùng lúc, máy thu vẫn đo riêng được dữ liệu trên từng sóng. Tính chất giúp làm điều đó gọi là **trực giao**.

Giả sử hai sóng mang $s_1(t)$ và $s_2(t)$ mang hai giá trị dữ liệu $a$ và $b$. Tín hiệu tổng được phát là:

$$
x(t)=a\,s_1(t)+b\,s_2(t).
$$

Máy thu nhận một tín hiệu tổng và cần tìm lại $a$, $b$. Nó biết các mẫu sóng mang; những hệ số dữ liệu đặt lên chúng mới là điều cần tìm.

## 2. Trực giao nghĩa là “nhân rồi cộng bằng 0”

Với hai tín hiệu thực đang xét trên khoảng thời gian hữu ích $T_u$:

$$
\int_0^{T_u}s_1(t)s_2(t)\,dt=0.
$$

Ta nhân hai sóng tại từng thời điểm rồi cộng kết quả trên cả khoảng $T_u$. Các phần dương và âm triệt tiêu nhau.

Điều này không có nghĩa hai sóng cộng trực tiếp sẽ biến mất, hoặc tích của chúng bằng 0 tại mọi thời điểm.

Ví dụ:

$$
s_1(t)=\sin\left(\frac{2\pi t}{T_u}\right),\qquad
s_2(t)=\sin\left(\frac{4\pi t}{T_u}\right).
$$

Trong cùng khoảng $T_u$, hai sóng lần lượt chạy đúng một và hai chu kỳ. Dùng công thức nhân hai sin:

$$
s_1(t)s_2(t)=\frac12\left[
\cos\left(\frac{2\pi t}{T_u}\right)
-\cos\left(\frac{6\pi t}{T_u}\right)
\right].
$$

Mỗi hàm cos bên phải hoàn thành số nguyên chu kỳ nên tích phân trên khoảng đó bằng 0.

## 3. Máy thu dùng tính trực giao thế nào?

Trong ví dụ lý tưởng, chưa xét nhiễu và tác động của kênh, máy thu muốn lấy $a$ nên nhân tín hiệu tổng với mẫu $s_1$ rồi tích phân:

$$
\begin{aligned}
\int_0^{T_u}x(t)s_1(t)\,dt
&=a\int_0^{T_u}s_1^2(t)\,dt
+b\int_0^{T_u}s_2(t)s_1(t)\,dt\\
&=a\frac{T_u}{2}+b\cdot0.
\end{aligned}
$$

Đóng góp của $b$ triệt tiêu trong phép đo. Chia kết quả cho $T_u/2$ sẽ lấy lại $a$. Muốn lấy $b$, làm tương tự với mẫu $s_2$.

Hệ số $T_u/2$ là năng lượng của các mẫu sin biên độ 1 trong ví dụ này. Công thức tổng quát là chia kết quả đối chiếu cho năng lượng của mẫu cần đo.

Trong biểu diễn tín hiệu phức của OFDM, phép đối chiếu dùng liên hợp phức của mẫu. FFT ở máy thu thực hiện hiệu quả các phép phân tích tương ứng trên nhiều sóng mang.

## 4. “Mỗi sóng cách nhau nguyên lần f” có đúng không?

Đúng nếu $f$ ở đây là tần số cơ bản $1/T_u$. Nói chính xác, độ chênh tần số giữa hai sóng mang khác nhau trên lưới OFDM là số nguyên khác 0 lần $1/T_u$.

Khoảng cách thường dùng giữa hai sóng mang liền kề:

$$
\Delta f=\frac{1}{T_u}.
$$

Các tần số được đặt theo lưới:

$$
f_k=f_0+k\Delta f,\qquad k=0,1,2,\ldots
$$

Ví dụ $T_u=1\,\text{ms}$ thì $\Delta f=1\,\text{kHz}$:

| Sóng mang | Tần số minh họa | Số chu kỳ trong 1 ms |
|---|---:|---:|
| 1 | 10 kHz | 10 |
| 2 | 11 kHz | 11 |
| 3 | 12 kHz | 12 |

Hai sóng liền kề chênh đúng một chu kỳ trong $T_u$. Sóng 1 và sóng 3 chênh hai chu kỳ.

Không cần tần số sóng sau gấp đôi hoặc gấp ba sóng trước. Quy tắc nói về **độ chênh tần số**. Với lưới sóng mang phức của OFDM, điều kiện này bảo đảm trực giao trên cửa sổ hữu ích khi đồng bộ đúng; ví dụ sin ở trên là trường hợp minh họa đơn giản.

## 5. Tu có phải tổng thời gian gửi toàn bộ bit không?

$T_u$ là **thời gian hữu ích của một ký hiệu OFDM**. Một ký hiệu OFDM chứa một nhóm dữ liệu được gửi đồng thời trên nhiều sóng mang con.

Trong ví dụ có sáu bit và mỗi sóng mang mang một bit:

| Cách truyền | Thời gian mỗi nhánh mang một bit | Thời gian gửi nhóm sáu bit |
|---|---:|---:|
| Truyền nối tiếp | $T$ | $6T$ |
| Sáu sóng mang OFDM truyền đồng thời | $T_u=6T$ | $T_u=6T$ |

Trong ví dụ này, cả nhóm sáu bit được truyền trong $T_u$. OFDM không tự làm tốc độ tăng sáu lần trong phép so sánh này.

Nếu bản tin dài hơn, cần nhiều ký hiệu OFDM liên tiếp. Vì vậy $T_u$ không phải thời gian gửi toàn bộ bản tin. Trong thực tế, một sóng mang có thể mang nhiều bit trên một ký hiệu nhờ QPSK hoặc QAM.

Nếu thêm tiền tố vòng CP:

$$
T_{\text{ký hiệu}}=T_u+T_{\text{CP}}.
$$

Công thức khoảng cách sóng mang vẫn dùng phần hữu ích:

$$
\Delta f=\frac{1}{T_u}.
$$

## 6. Vì sao phổ chồng lấn mà vẫn tách được?

Xét phần hữu ích của sóng mang trong cửa sổ chữ nhật dài $T_u$, phổ có dạng sinc. Khi các sóng mang cách nhau $1/T_u$, tâm phổ của một sóng mang nằm tại các điểm 0 của phổ những sóng mang khác.

Đó là cách nhìn trong miền tần số của tính trực giao. Máy thu phân tích đúng cửa sổ thời gian và đúng lưới tần số sẽ lấy được từng hệ số dữ liệu dù phổ chồng lấn. Sai lệch tần số hoặc đồng bộ không phù hợp có thể phá tính trực giao và gây nhiễu giữa các sóng mang.

## Những điều cần nhớ

- Các sóng mang truyền đồng thời; mỗi sóng mang mang một hệ số dữ liệu trong một ký hiệu OFDM.
- Trực giao là tính chất của phép đối chiếu trên một khoảng thời gian xác định.
- Khoảng cách sóng mang thường dùng là $\Delta f=1/T_u$.
- $T_u$ là thời gian hữu ích của một ký hiệu OFDM, không gồm CP và không phải toàn bộ bản tin.
