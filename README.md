# OFDM — Ghi chú học bằng tiếng Việt

Tài liệu hệ thống lại phần trao đổi về ý tưởng OFDM, multipath, tính trực giao và cách máy thu tách dữ liệu trên từng sóng mang con. Các ví dụ số được chọn để dễ hình dung; đây là ghi chú diễn giải, không phải bản chép lời video.

Video đang học: [What is OFDM? and Why is it Used? — Iain Explains Signals, Systems, and Digital Comms](https://www.youtube.com/watch?v=-xdcndtzrFc).

## 1. Ý tưởng của OFDM

OFDM là viết tắt của Orthogonal Frequency Division Multiplexing: ghép kênh phân chia theo tần số trực giao.

Thay vì truyền dữ liệu nối tiếp thật nhanh trên một sóng mang, OFDM chia dữ liệu cho nhiều sóng mang con có tần số khác nhau. Các nhánh truyền đồng thời, mỗi nhánh có tốc độ ký hiệu thấp hơn nên mỗi ký hiệu kéo dài hơn.

Trong ví dụ đơn giản, một ký hiệu trên mỗi sóng mang con mang một bit. Trong hệ thống thực tế, một ký hiệu QPSK hoặc QAM có thể mang nhiều bit. Vì vậy, cách nói chính xác là “kéo dài thời gian ký hiệu”, không phải lúc nào cũng là kéo dài một bit riêng lẻ.

Ví dụ có sáu bit, mỗi bit ban đầu chiếm thời gian T:

| Cách truyền | Số nhánh hoạt động đồng thời | Thời gian dành cho mỗi bit trong ví dụ | Thời gian gửi đủ sáu bit |
|---|---:|---:|---:|
| Nối tiếp trên một sóng mang | 1 | T | 6T |
| Song song trên sáu sóng mang con | 6 | 6T | 6T |

OFDM không tự làm tốc độ tăng sáu lần trong phép so sánh này. Nó dùng sáu nhánh chậm hơn để giữ cùng lượng dữ liệu trong cùng thời gian, chưa tính phần phụ trợ.

Máy phát cộng tất cả các sóng mang con thành một tín hiệu chung để phát. Máy thu nhận hỗn hợp đó rồi tìm dữ liệu trên từng sóng mang con.

## 2. Sóng mang con khác tần số nhưng phát cùng lúc

“Sóng sau có tần số cao hơn” nói về thứ tự các sóng trong hình, không có nghĩa sóng đó được phát muộn hơn.

Trên từng sóng mang con, các ký hiệu dữ liệu vẫn nối tiếp theo thời gian:

| Sóng mang con | Khối thời gian thứ nhất | Khối thời gian thứ hai |
|---|---|---|
| Tần số f1 | A1 | B1 |
| Tần số f2 | A2 | B2 |
| Tần số f3 | A3 | B3 |

Trong khối thứ nhất, A1, A2 và A3 được truyền đồng thời. Sau đó cả ba nhánh chuyển sang khối tiếp theo. Mỗi nhánh giữ tần số sóng mang của mình; dữ liệu điều khiển biên độ hoặc pha của sóng đó.

## 3. Vì sao thời gian ký hiệu dài giúp đối phó multipath?

Multipath xảy ra khi máy thu nhận tín hiệu qua nhiều đường: đường trực tiếp và các đường phản xạ. Các đường có độ dài khác nhau tạo ra các bản sao đến lệch thời gian.

Xét riêng một nhánh đang truyền A rồi B. Giả sử bản phản xạ đến muộn hơn bản trực tiếp một giây. Đây là con số minh họa; độ trễ thực tế thường nhỏ hơn rất nhiều.

Ngay khi B bắt đầu đến qua đường trực tiếp, đường phản xạ vẫn mang A. Một giây sau, đường phản xạ mới chuyển sang mang B.

| Thời gian ký hiệu B | Thời gian B bị A của đường phản xạ chồng vào | Phần thời gian còn lại không bị A chồng vào |
|---|---:|---:|
| 1 giây | 1 giây, tức toàn bộ B | 0 giây |
| 6 giây | 1 giây, tức 1/6 của B | 5 giây |

Thời gian bị chồng lấn tuyệt đối không giảm. Tỷ lệ thời gian bị ký hiệu trước chồng vào giảm khi ký hiệu hiện tại dài hơn. Khi chuyển B sang C, rồi C sang D, hiện tượng tương tự lặp lại.

OFDM làm mỗi nhánh truyền chậm hơn để ký hiệu dài hơn, đồng thời dùng nhiều nhánh song song để duy trì tốc độ dữ liệu tổng thể.

### Giới hạn của cách hình dung này

OFDM không làm các đường phản xạ biến mất. Ngay cả khi hai đường cùng mang B, chúng có thể lệch pha và làm tín hiệu mạnh lên hoặc yếu đi. Khoảng thời gian không bị A chồng vào không đồng nghĩa với tín hiệu hoàn toàn không bị méo.

Chỉ kéo dài ký hiệu chưa loại bỏ hoàn toàn nhiễu giữa các ký hiệu. OFDM thực tế thường thêm cyclic prefix (CP): sao chép phần cuối của ký hiệu lên đầu. Với CP đủ dài so với độ trễ tương đối lớn nhất của các đường đáng kể, đồng bộ phù hợp và kênh gần như không đổi trong một ký hiệu, máy thu có thể bỏ CP và xử lý phần hữu ích mà không bị ký hiệu trước lấn vào. Ảnh hưởng biên độ và pha của kênh vẫn cần được ước lượng và cân bằng.

## 4. Các sóng mang con cách nhau bao nhiêu?

Gọi Tu là thời gian hữu ích của một ký hiệu OFDM, không bao gồm CP. Khoảng cách thông dụng giữa hai sóng mang con liền kề là:

$$
\Delta f=\frac{1}{T_u}.
$$

Vì số chu kỳ bằng tần số nhân thời gian, ta có:

$$
\Delta f\,T_u=1.
$$

Nghĩa là sóng mang con kế tiếp chạy thêm đúng một chu kỳ trong cùng khoảng Tu.

Trong hình minh họa bắt đầu từ một chu kỳ:

| Sóng mang con | Số chu kỳ trong Tu | Tần số minh họa |
|---|---:|---:|
| 1 | 1 | 1/Tu |
| 2 | 2 | 2/Tu |
| 3 | 3 | 3/Tu |

Nếu Tu = 1 ms, khoảng cách tần số là 1 kHz. Bảng trên là ví dụ băng gốc đơn giản; sóng vô tuyến thực tế còn được đặt quanh tần số mang của hệ thống.

Chênh nhau 2, 3 hoặc một số nguyên chu kỳ khác cũng thỏa điều kiện trực giao của lưới sóng mang OFDM lý tưởng. Chọn một chu kỳ cho các sóng liền kề giúp xếp chúng sát nhau. Tính trực giao phụ thuộc vào đúng khoảng thời gian quan sát và điều kiện đồng bộ.

## 5. Trực giao nghĩa là gì?

Với hai tín hiệu thực trên khoảng đang xét, trực giao nghĩa là nhân chúng tại từng thời điểm rồi cộng trên toàn khoảng thì được 0. Với tín hiệu liên tục, phép cộng đó là tích phân:

$$
\int_0^{T_u}s_1(t)s_2(t)\,dt=0.
$$

Điều này không có nghĩa hai tín hiệu bằng 0, không chồng lên nhau, hoặc tích của chúng bằng 0 tại mọi thời điểm. Nó có nghĩa các đóng góp dương và âm triệt tiêu khi cộng trên toàn khoảng.

### Ví dụ bốn giá trị

| | Mẫu 1 | Mẫu 2 | Mẫu 3 | Mẫu 4 |
|---|---:|---:|---:|---:|
| A | 1 | 1 | -1 | -1 |
| B | 1 | -1 | 1 | -1 |
| A nhân B | 1 | -1 | -1 | 1 |

Cộng hàng cuối được 1 - 1 - 1 + 1 = 0, nên hai dãy trực giao theo phép nhân rồi cộng này.

Ngược lại, nhân A với chính A rồi cộng được 1 + 1 + 1 + 1 = 4. Máy thu dùng sự khác biệt giữa “đối chiếu với tín hiệu khác” và “đối chiếu với chính mẫu đó” để tách dữ liệu.

### Ví dụ trực tiếp với hai sóng sin

Xét thời gian t tính bằng giây, trong khoảng từ 0 đến 1 giây:

$$
s_1(t)=\sin(2\pi t),\qquad s_2(t)=\sin(4\pi t).
$$

Hai sóng lần lượt chạy một và hai chu kỳ. Dùng công thức nhân hai sin:

$$
\begin{aligned}
I&=\int_0^1\sin(2\pi t)\sin(4\pi t)\,dt\\
&=\frac12\int_0^1[\cos(2\pi t)-\cos(6\pi t)]\,dt\\
&=\frac12\left[\frac{\sin(2\pi t)}{2\pi}-\frac{\sin(6\pi t)}{6\pi}\right]_0^1\\
&=0.
\end{aligned}
$$

Các giá trị sin tại hai đầu mút đều bằng 0. Hai sóng trực giao trên khoảng một giây này.

## 6. Máy thu dùng trực giao để tách hai sóng như thế nào?

Máy thu biết trước các mẫu sóng mang. Thứ chưa biết là những hệ số dữ liệu đặt lên các mẫu đó.

Trong ví dụ lý tưởng, chưa xét nhiễu và tác động của kênh, tín hiệu nhận là:

$$
r(t)=a\,s_1(t)+b\,s_2(t).
$$

Để tìm a, máy thu nhân r với mẫu s1 rồi tích phân trên cùng khoảng từ 0 đến 1:

$$
\begin{aligned}
\int_0^1r(t)s_1(t)\,dt
&=a\int_0^1s_1^2(t)\,dt+b\int_0^1s_2(t)s_1(t)\,dt\\
&=a\times\frac12+b\times0\\
&=\frac a2.
\end{aligned}
$$

Phần của sóng 2 triệt tiêu vì trực giao. Phần của sóng 1 còn lại vì tích phân bình phương của nó bằng 1/2. Do đó:

$$
\boxed{a=2\int_0^1r(t)s_1(t)\,dt},\qquad
\boxed{b=2\int_0^1r(t)s_2(t)\,dt}.
$$

Ví dụ nếu r = 3s1 + 2s2:

| Mẫu dùng để đối chiếu | Kết quả tích phân | Dữ liệu sau khi nhân 2 |
|---|---:|---:|
| s1 | 1,5 | a = 3 |
| s2 | 1 | b = 2 |

Hệ số nhân 2 đến từ năng lượng 1/2 của các mẫu sin trong ví dụ cụ thể này. Công thức tổng quát là chia kết quả đối chiếu cho năng lượng của mẫu:

$$
a=\frac{\int r(t)s_1(t)\,dt}{\int s_1^2(t)\,dt}.
$$

Các tích phân phải lấy trên cùng khoảng mà các mẫu trực giao. Khi dùng tín hiệu phức, phép đối chiếu dùng liên hợp phức của mẫu. FFT ở máy thu OFDM thực hiện hiệu quả việc phân tích tín hiệu thành các hệ số trên lưới sóng mang; IFFT ở máy phát tổng hợp tín hiệu từ các hệ số đó.

## 7. Những điểm cần nhớ

- Nhiều sóng mang con khác tần số được phát đồng thời; trên từng sóng mang, các ký hiệu vẫn nối tiếp theo thời gian.
- Ký hiệu dài hơn làm độ trễ multipath chiếm phần nhỏ hơn so với thời gian ký hiệu.
- Khoảng cách tần số thông dụng là 1/Tu; Tu là thời gian hữu ích, không gồm CP.
- Trực giao nghĩa là tích vô hướng bằng 0 trên khoảng xét.
- Máy thu nhân tín hiệu hỗn hợp với mẫu cần đo rồi cộng: các mẫu trực giao khác không góp vào kết quả đó.
- Trực giao không tự loại bỏ mọi tác động của kênh. Đồng bộ, CP và cân bằng kênh là các phần cần thiết của hệ thống thực tế.

## Tài liệu tham khảo

- [Video gốc: What is OFDM? and Why is it Used?](https://www.youtube.com/watch?v=-xdcndtzrFc)
- [MathWorks — OFDM modulation: thời gian ký hiệu và cyclic prefix](https://www.mathworks.com/help/comm/ref/ofdmmod.html)
- [MathWorks — Introduction to OFDM](https://www.mathworks.com/help/comm/gs/introduction-to-ofdm.html)
- [MathWorks — OFDM Resource Grid and Channel Estimation](https://www.mathworks.com/help/comm/ug/ofdm-channel-estimation.html)
