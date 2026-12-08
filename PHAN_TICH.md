# PHÂN TÍCH VÀ THIẾT KẾ — AHAMOVE ROUTE CLI

## 1. Mô hình dữ liệu và mục tiêu

Lộ trình là một list chứa tên các điểm dừng theo thứ tự giao hàng. Mỗi tên sau khi bỏ khoảng trắng hai đầu phải dài từ 1 đến 40 ký tự. `make_route()` trả về bản sao của dữ liệu mẫu:

```text
[Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]
```

Người dùng nhập vị trí từ 1; chỉ số list Python bắt đầu từ 0. Do đó vị trí `pos` tương ứng chỉ số `pos - 1`. Các tên trùng nhau vẫn là các điểm dừng độc lập; không tự động xóa trùng.

Tách hai lớp: `lo_trinh.py` xử lý nghiệp vụ, trả kết quả hoặc phát sinh `ValueError`; `main.py` nhận dữ liệu, gọi nghiệp vụ, in thông báo và lặp menu. Không dùng `input()` hoặc `print()` trong các hàm nghiệp vụ.

## 2. Input/Output và xử lý dữ liệu biên

| Chức năng | Input | Output bình thường | Dữ liệu biên và xử lý |
|---|---|---|---|
| 1. Xem | Lộ trình hiện tại | Chuỗi đánh số từng điểm, nối bằng ` -> ` | Rỗng: `Lộ trình rỗng.`; một điểm: chỉ in `1. <tên>`. Không thay đổi list. |
| 2. Chèn | Vị trí `pos`, tên mới | `insert_stop` sửa list tại chỗ và trả số điểm dịch; CLI in `Đã chèn vào vị trí <i> (dịch <k> điểm).` | Đầu: dịch n; cuối: dịch 0; list rỗng: chèn vị trí 1, dịch 0; tên trống/quá 40 ký tự hoặc vị trí sai: báo lỗi, list không đổi. |
| 3. Xóa | Vị trí `pos` | `remove_stop` trả `(tên đã xóa, số điểm dịch)` và sửa list tại chỗ; CLI in `Đã xóa <tên> (dịch <k> điểm).` | Đầu: dịch n−1; cuối: dịch 0; một điểm: xóa thành list rỗng; list rỗng: lỗi khoảng 1 đến 0; vị trí sai: list không đổi. |
| 4.1. Đảo | Lộ trình | `reverse_route` trả số lần đổi chỗ; CLI in `Đã đảo ngược (<s> lần đổi chỗ).` | Rỗng hoặc một điểm: 0 lần đổi chỗ, giữ nguyên. |
| 4.2. Xoay | Lộ trình và vị trí bắt đầu k | `rotate_route` trả số lần đổi chỗ; CLI in `Đã xoay (<s> lần đổi chỗ).` | k=1: giữ nguyên, 0 lần đổi chỗ; k=n: đưa điểm cuối lên đầu; rỗng hoặc k sai: báo lỗi khoảng vị trí; 200.000 điểm: mục tiêu dưới 2 giây, bộ nhớ phụ O(1). |
| 5. Thoát | Chọn `5` | `Chúc tài xế giao hàng thuận lợi!` | Kết thúc vòng lặp. |

### Thông báo lỗi

Với n là số điểm hiện tại:

| Trường hợp | Thông báo CLI |
|---|---|
| Vị trí chèn ngoài 1..n+1 | `Lỗi: Vị trí phải từ 1 đến <n+1>` (thay bằng giá trị thực) |
| Vị trí xóa hoặc xoay ngoài 1..n | `Lỗi: Vị trí phải từ 1 đến <n>` |
| Xóa hoặc xoay khi list rỗng | `Lỗi: Vị trí phải từ 1 đến 0` |
| Vị trí không chuyển được sang số nguyên | `Lỗi: Vị trí phải là số nguyên` |
| Tên rỗng sau khi strip hoặc dài quá 40 | `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự` |
| Menu phụ sai | `Lựa chọn không hợp lệ.` |
| Menu chính sai | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Mọi lỗi `ValueError` được bắt trong vòng lặp menu; chương trình in thông báo rồi quay lại menu chính. Với chèn, đọc tên trước khi kiểm tra khoảng vị trí trong hàm nghiệp vụ để khớp luồng nhập mẫu. Vị trí không phải số nguyên được báo ngay khi đọc. Không sửa list trước khi hoàn thành kiểm tra vị trí và tên. Tên trống khi xem list rỗng không phải lỗi; thông báo `Lộ trình rỗng.` là lựa chọn thiết kế vì đề không quy định câu hiển thị cụ thể cho trường hợp xem list rỗng.

## 3. Luồng chương trình

```text
Bắt đầu
    route = make_route()
    Lặp:
        In menu chính
        Thử đọc lựa chọn:
            1: In lộ trình đã đánh số
            2: Đọc vị trí và tên
               Gọi insert_stop; in số điểm dịch
            3: Đọc vị trí
               Gọi remove_stop; in tên và số điểm dịch
            4: In menu phụ; đọc thao tác
               1: Gọi reverse_route; in số lần đổi chỗ
               2: Đọc k; gọi rotate_route; in số lần đổi chỗ
               Khác: In lỗi lựa chọn menu phụ
            5: In lời chúc; thoát vòng lặp
            Khác: In lỗi lựa chọn menu chính
        Nếu ValueError: In "Lỗi: " + thông báo lỗi
        Nếu EOF hoặc Ctrl+C: kết thúc an toàn
Kết thúc
```

### 3.1. Chèn điểm dừng

```text
insert_stop(route, pos, name):
    n = độ dài route
    Kiểm tra 1 <= pos <= n + 1
    name = check_name(name)
    Thêm một ô trống vào cuối route
    shifts = 0
    Với i chạy từ n giảm đến pos:
        route[i] = route[i - 1]
        shifts = shifts + 1
    route[pos - 1] = name
    Trả shifts
```

Ví dụ: `[A, B, C]`, chèn X ở vị trí 2. Sau khi thêm ô trống: `[A, B, C, _]`. Gán chỉ số 3 từ 2: `[A, B, C, C]`; gán chỉ số 2 từ 1: `[A, B, B, C]`; đặt X vào chỉ số 1: `[A, X, B, C]`. Dịch 2 điểm. Nếu dịch từ trái sang phải, B ghi đè C trước khi C được chuyển và dữ liệu C sẽ mất. Bất biến: sau mỗi lần dịch, phần bên phải chỉ số đang xử lý đã ở đúng vị trí mới.

### 3.2. Xóa điểm dừng

```text
remove_stop(route, pos):
    n = độ dài route
    Kiểm tra 1 <= pos <= n
    removed_name = route[pos - 1]
    shifts = 0
    Với i chạy từ pos - 1 đến n - 2:
        route[i] = route[i + 1]
        shifts = shifts + 1
    Bỏ ô cuối bằng pop() không tham số
    Trả (removed_name, shifts)
```

Ví dụ: `[A, B, C, D]`, xóa B ở vị trí 2: lưu B; dịch C sang trái được `[A, C, C, D]`; dịch D sang trái được `[A, C, D, D]`; bỏ ô cuối được `[A, C, D]`. Dịch 2 điểm. Nếu dịch từ phải sang trái, D có thể ghi đè C trước khi C được chuyển. Bất biến: các ô từ vị trí xóa đến trước chỉ số đang xử lý đã chứa đúng phần tử kế tiếp ban đầu.

`pop()` không tham số được phép theo docstring gốc; chỉ bỏ ô cuối, không dịch phần tử phía sau. Không dùng `pop(i)` hoặc `insert()`.

### 3.3. Đảo đoạn và đảo toàn bộ

```text
reverse_range(route, i, j):
    swaps = 0
    Trong khi i < j:
        Đổi chỗ route[i], route[j]
        i = i + 1
        j = j - 1
        swaps = swaps + 1
    Trả swaps

reverse_route(route):
    Trả reverse_range(route, 0, len(route) - 1)
```

Hai đầu của đoạn được đặt đúng vị trí sau mỗi lần hoán đổi. Khi hai chỉ số gặp hoặc vượt nhau thì mọi cặp đã được đổi đúng. Đoạn có m phần tử cần floor(m/2) lần đổi chỗ; đoạn rỗng hoặc một phần tử cần 0 lần. Đảo toàn bộ dùng cùng thuật toán, không sao chép list.

### 3.4. Xoay bằng ba lần đảo đoạn

```text
rotate_route(route, k):
    n = độ dài route
    Kiểm tra 1 <= k <= n
    Nếu k == 1: trả 0
    s = reverse_range(route, 0, k - 2)
    s = s + reverse_range(route, k - 1, n - 1)
    s = s + reverse_range(route, 0, n - 1)
    Trả s
```

Với k=1, không cần đảo hai lần một đoạn giống nhau nên trả 0 ngay. Với k>1, thực hiện đúng ba lần đảo đoạn theo gợi ý đề. Các hàm chỉ sử dụng chỉ số, bộ đếm và giá trị tạm khi hoán đổi; không tạo list mới hay cắt lát trong các thao tác nghiệp vụ.

## 4. Chi phí dịch khi chèn và xóa

Giả sử trước thao tác có n điểm. Chọn vị trí giữa đại diện `p = floor(n/2) + 1` với n >= 2.

| Vị trí | Vị trí chèn | Số điểm dịch khi chèn | Vị trí xóa | Số điểm dịch khi xóa |
|---|---:|---:|---:|---:|
| Đầu | 1 | n | 1 | n−1 |
| Giữa | p | n−p+1 = ceil(n/2) | p | n−p = ceil(n/2)−1 |
| Cuối | n+1 | 0 | n | 0 |

Công thức tổng quát: chèn tại pos dịch `n−pos+1` điểm; xóa tại pos dịch `n−pos` điểm. Không tính thao tác thêm ô, ghi tên mới hay bỏ ô cuối là một lần dịch. Với n=5: chèn đầu/giữa/cuối lần lượt 5/3/0; xóa đầu/giữa/cuối lần lượt 4/2/0.

| Hàm | Thời gian | Bộ nhớ phụ thuật toán |
|---|---|---|
| `make_route` | O(1) vì dữ liệu mẫu cố định 5 điểm | O(1) với mẫu cố định |
| `check_name` | O(L) với L là độ dài tên thô | O(L) cho chuỗi đã strip, nếu phải tạo mới |
| `insert_stop` | O(n−pos+1) lần dịch; O(1+n−pos+1) chi phí trung bình, chưa tính kiểm tra tên | O(1) cho vòng dịch, ngoài ô mới, chuỗi tên và vùng cấp phát của list |
| `remove_stop` | O(1+n−pos); cuối list O(1) trung bình | O(1) cho vòng dịch, không tính việc cấp phát lại nội bộ |
| `reverse_range` | O(m) với đoạn m điểm | O(1) |
| `reverse_route` | O(n) | O(1) |
| `rotate_route` | O(n) khi k>1; O(1) khi k=1 | O(1) |
| Xem lộ trình | O(n+T) với T là tổng độ dài chuỗi xuất | O(T+n) cho định dạng và ghép chuỗi |

Chèn đầu và xóa đầu có độ phức tạp tuyến tính; chèn/xóa cuối có chi phí trung bình hằng số. Python list có thể cấp phát lại vùng chứa tham chiếu khi tăng hoặc giảm kích thước, nên một lần `append()` hoặc `pop()` riêng lẻ có thể tốn O(n); số điểm dịch nghiệp vụ vẫn đúng theo công thức. Không nhầm bộ nhớ nội bộ của list với một list phụ do thuật toán tạo ra.

## 5. Chạy tay rotate_route với 5 điểm, k = 3

Ký hiệu:

- A = Kho Quận 1
- B = Chợ Bến Thành
- C = Nhà thờ Đức Bà
- D = Landmark 81
- E = Thảo Điền

n = 5, k = 3 (chỉ số bắt đầu là 2). Đoạn đầu có 2 điểm, đoạn sau có 3 điểm.

| Bước | Đoạn (chỉ số 0-based, gồm hai đầu) | List sau bước | Số đổi chỗ bước này | Tổng |
|---|---|---|---:|---:|
| Ban đầu | — | A, B, C, D, E | 0 | 0 |
| 1 | 0..1 | B, A, C, D, E | 1 | 1 |
| 2 | 2..4 | B, A, E, D, C | 1 | 2 |
| 3 | 0..4 | C, D, E, A, B | 2 | 4 |

Chi tiết bước 3: đổi chỗ chỉ số 0 và 4 được `[C, A, E, D, B]`; đổi chỗ 1 và 3 được `[C, D, E, A, B]`. Chỉ số 2 không đổi.

Kết quả hiển thị:

```text
Đã xoay (4 lần đổi chỗ).
1. Nhà thờ Đức Bà -> 2. Landmark 81 -> 3. Thảo Điền -> 4. Kho Quận 1 -> 5. Chợ Bến Thành
```

### Vì sao đúng?

Gọi X là đoạn gồm k−1 điểm trước điểm k và Y là đoạn từ điểm k đến cuối. Ban đầu list là XY; cần chuyển thành YX.

- Đảo đoạn X: XᴿY.
- Đảo đoạn Y: XᴿYᴿ.
- Đảo cả list: (XᴿYᴿ)ᴿ = (Yᴿ)ᴿ(Xᴿ)ᴿ = YX.

Hai lần đảo trên mỗi đoạn khôi phục thứ tự tương đối ban đầu; việc đảo toàn bộ chuyển đoạn Y lên trước X. Ký hiệu X, Y chỉ dùng trong chứng minh, không phải list phụ trong code.

### Số lần đổi chỗ theo n

Với k>1, đặt a=k−1 và b=n−k+1, a+b=n:

```text
S(n,k) = floor(a/2) + floor(b/2) + floor(n/2)
```

- n lẻ: S=n−1 (a và b khác tính chẵn lẻ).
- n chẵn, a và b đều chẵn: S=n.
- n chẵn, a và b đều lẻ: S=n−1.
- k=1: S=0 do bỏ qua các phép đảo không cần thiết.

Ví dụ n=5, k=3: S=1+1+2=4. Sau khi chèn thêm một điểm vào lộ trình mẫu, n=6, k=3: S=1+2+3=6, khớp kịch bản CLI. Với n=200.000 và k=100.001: a=b=100.000, S=50.000+50.000+100.000=200.000. Đảo toàn bộ (không xoay) chỉ cần floor(n/2) lần đổi chỗ.

### So với cắt lát

Cách `route[k-1:] + route[:k-1]` cũng cho đúng thứ tự nhưng tạo hai list lát cắt và list kết quả, dùng O(n) bộ nhớ phụ và O(n) thời gian. Nếu chỉ gán lại biến `route`, đối tượng list gốc mà bên gọi giữ không được cập nhật. Gán lát cắt toàn bộ có thể giữ đối tượng gốc nhưng vẫn cần list tạm O(n), và vi phạm yêu cầu không cắt lát. Ba lần đảo cập nhật đúng đối tượng list gốc, thời gian O(n), bộ nhớ phụ O(1).

## 6. Kiểm thử và xác nhận

Chạy `python kiem_tra.py` tại thư mục bài làm. Kết quả thực nghiệm:

```text
ĐẠT      | chèn điểm dừng, đếm số điểm dịch
ĐẠT      | xóa điểm dừng, đếm số điểm dịch
ĐẠT      | đảo ngược bằng hai chỉ số
ĐẠT      | xoay lộ trình tại chỗ
ĐẠT      | xoay 200.000 điểm
ĐẠT      | chạy thử main.py với các thao tác mẫu
Kết quả: 6/6 mục đạt
```

Đo riêng phép xoay 200.000 điểm: khoảng 0,022 giây trên môi trường kiểm thử, thấp hơn giới hạn 2 giây. Điểm đầu là 100000, điểm cuối 99999, số đổi chỗ là 200000. Thời gian có thể thay đổi tùy máy.

Kiểm tra bổ sung mọi vị trí xoay với n từ 1 đến 39 và mọi vị trí chèn/xóa với n từ 0 đến 39; xác nhận nội dung, số lần dịch/đổi chỗ và định danh list vẫn giữ nguyên. Cắt lát chỉ dùng trong đoạn kiểm tra bổ sung để tạo kết quả đối chiếu, không dùng trong nghiệp vụ. Hàm `make_route` giữ nguyên cách sao chép mẫu được cung cấp sẵn.

Nguồn khởi đầu: https://github.com/cuongtm191221/it301-bai-tap-ve-nha/tree/main/session-06-thuc-hanh-cli/bai-04. Bộ kiểm tra được chép lại từ nội dung tệp gốc đọc qua GitHub (đủ 176 dòng, không thay đổi các điều kiện kiểm tra); không xác minh được đồng nhất từng byte vì môi trường không tải trực tiếp được tệp raw.
