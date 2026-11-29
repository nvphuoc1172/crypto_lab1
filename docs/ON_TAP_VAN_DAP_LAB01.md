# Ôn tập vấn đáp Lab01 — Số nguyên tố và trao đổi khóa Diffie–Hellman

Đối chiếu với `docs/Lab01.pdf` và mã nguồn hiện tại ngày 22/11/2026. Tài liệu gồm phần trình bày trong 15 phút và phần tra cứu để trả lời câu hỏi sâu về code. Các ví dụ số nhỏ dùng để giải thích, không phải toàn bộ đầu ra của chế độ `--test`.

## 1. Đọc nhanh trước khi vào vấn đáp

**Câu mở đầu khoảng 45 giây:**

> Nhóm xây dựng chương trình mô phỏng trao đổi khóa Diffie–Hellman với số nguyên 512 bit bằng C++14. Nền tảng là kiểu số lớn 512 bit và tích trung gian 1024 bit. Nhóm dùng bình phương–nhân kết hợp Montgomery để tính lũy thừa mô-đun; tự cài Miller–Rabin để kiểm tra nguyên tố và sinh safe prime p=2q+1. Khóa riêng được lấy mẫu đều trong [2,p−2] bằng rejection sampling từ PRNG SHAKE128. Chương trình kiểm tra tham số, tính khóa công khai, tính hai bí mật chung và xử lý các giá trị suy biến. Nhóm có test riêng cho số học, PRNG, nguyên tố, khóa riêng và luồng DH; đây là mô phỏng học tập, chưa phải giao thức bảo mật hoàn chỉnh.

**Mười ý phải nhớ:**

1. `uint512_t = 8 × uint64_t`; `digits[0]` là limb thấp nhất.
2. Tích hai số 512 bit cần tới 1024 bit; bỏ phần cao trước khi lấy dư sẽ sai.
3. `modular_exponentiation` duyệt bit số mũ **từ cao xuống thấp**; mẫu đề bài có thể duyệt theo hướng khác nhưng cùng nguyên lý.
4. Montgomery dùng với modulus lẻ; giữ số trong miền Montgomery suốt một lần lũy thừa.
5. Safe prime: **cả `p` và `q=(p−1)/2` phải nguyên tố**, không chỉ `p`.
6. Miller–Rabin cho probable prime, không cấp chứng nhận nguyên tố tuyệt đối.
7. Khóa riêng nằm trong `[2,p−2]`, không bắt buộc có đúng 512 bit và không bắt buộc hai khóa khác nhau.
8. `main` tìm phần tử sinh toàn nhóm; không mặc định `g=2` luôn đúng.
9. `a=q` vẫn là khóa riêng trong miền nhưng tạo public key `p−1`; demo phải lấy mẫu lại.
10. DH tạo bí mật chung; chưa mã hóa dữ liệu, chưa xác thực và vẫn có nguy cơ người đứng giữa.

## 2. Kịch bản trình bày trong 15 phút

| Thời gian | Nội dung nên nói | File mở khi minh họa |
| --- | --- | --- |
| 0–1 phút | Mục tiêu, bốn task và kiến trúc chung | `main_dh.cpp`, `dh_sample.h` |
| 1–3 phút | Biểu diễn số lớn; carry, borrow, tích 1024 bit | `u512_sample.h/.cpp` |
| 3–5 phút | Bình phương–nhân; lý do tối ưu Montgomery | `dh_sample.cpp` |
| 5–8 phút | Miller–Rabin và cách sinh safe prime | `prime_sample.cpp` |
| 8–10 phút | Entropy, SHAKE128, rejection sampling | `prng.cpp`, `private_key.cpp` |
| 10–13 phút | DH, chọn g, xử lý biên, ví dụ số nhỏ | `main_dh.cpp`, `dh_exchange.cpp` |
| 13–15 phút | Test, cách chạy, giới hạn và trả lời câu hỏi | `test_dh_exchange.cpp`, các test còn lại |

Nếu giảng viên hỏi xen kẽ, ưu tiên giải thích được luồng chính và lý do của từng bước; các mục sau là tài liệu tra cứu, không cần đọc hết trong 15 phút.

### Phân công bốn task theo nhóm đã xác nhận

| Task theo đề | Thành viên | MSSV | Điểm cần nắm chắc |
| --- | --- | --- | --- |
| 1. Lũy thừa mô-đun | Lê Nguyễn Minh Nhật | 23120068 | Bình phương–nhân, Montgomery, tránh tràn |
| 2. Sinh safe prime | Nguyễn Thanh Khánh Hà | 23120037 | Miller–Rabin, sàng nhỏ, p=2q+1 |
| 3. Sinh private key | Nguyễn Thanh Phong | 23120154 | SHAKE128, seed, lấy mẫu đều |
| 4. Hoàn thiện DH | Nguyễn Văn Phước | 23120074 | Chọn g, public/shared secret, xử lý biên |

Đây là phân công task, không phải kết luận về tác giả từng dòng code. Mọi người nên hiểu cả luồng và phần kiểm thử/tích hợp dùng chung.

## 3. Đề yêu cầu gì, nhóm đã làm ở đâu?

| Yêu cầu | Triển khai hiện tại |
| --- | --- |
| Lũy thừa mô-đun hiệu quả trên số lớn | `modular_exponentiation` trong `dh_sample.cpp` |
| Tự sinh và kiểm tra nguyên tố; p và (p−1)/2 nguyên tố | `prime_sample.cpp`; Miller–Rabin và sàng chia thử |
| Modulus ít nhất 512 bit | Demo mặc định sinh đúng 512 bit; kiểu hiện tại hỗ trợ tối đa 512 bit |
| Sinh khóa riêng trong [2,p−2] | Hai overload `generate_private_key` trong `private_key.cpp` |
| Alice/Bob trao đổi giá trị công khai và có cùng bí mật | `main_dh.cpp` điều phối; `perform_dh_exchange` thực hiện |
| C/C++ từ C++14 trở xuống | Makefile và `build.ps1` chọn `-std=c++14` |
| Mô tả số lớn, kiểm tra nguyên tố, DH, cách chạy và tự đánh giá | Báo cáo nhóm; các ghi chú kỹ thuật trong `docs/reports/` |

Phần tìm hiểu số ngẫu nhiên được đề nêu là nội dung cộng điểm trong báo cáo. Nhóm đã có wrapper PRNG và nguồn seed hệ điều hành. Thư viện SHAKE/SHA3 được cung cấp trong mã mẫu; không nhận là nhóm tự phát minh hay tự viết toàn bộ Keccak. Số học lớn và logic sinh/kiểm tra nguyên tố nằm trong code của dự án, không dùng GMP/NTL để thực hiện thay.

### Bản đồ mã nguồn

Các đường dẫn dưới đây tính từ `prng_sample/`:

| File | Trách nhiệm và điểm cần chỉ ra |
| --- | --- |
| `src/u512_sample.h/.cpp` | Kiểu 512/1024 bit, toán tử, parse hex, nhân/lấy dư, Montgomery |
| `src/dh_sample.h` | API lũy thừa, nguyên tố, safe prime, private key |
| `src/dh_sample.cpp` | Chỉ cài lũy thừa mô-đun; không định nghĩa private key lần nữa |
| `src/prime_sample.cpp` | Sinh bit, lấy mẫu cơ sở, sàng, Miller–Rabin, prime/safe prime |
| `src/private_key.cpp` | Sinh khóa riêng có/không truyền PRNG context |
| `src/dh_exchange.h/.cpp` | Kết quả DH, nguồn khóa có thể thay cho test, validation và retry |
| `src/main_dh.cpp` | Seed, tham số, tìm g, gọi exchange, in kết quả |
| `lib/fips202/fips202.c/.h` | SHAKE/SHA3 và trạng thái Keccak từ thư viện mẫu |
| `lib/fips202/prng.cpp/.h` | `randombytes`, `prng_seed`, `prng_next_u16/u32/u64` |
| `src/main_prng.cpp` | Demo PRNG, tách khỏi chương trình DH |
| `src/test_*.cpp`, `tests/prng_test.cpp` | Các executable kiểm thử độc lập |
| `build.ps1`, `Makefile` | Liên kết đúng module, build/test Windows và Linux |

```text
Entropy hệ điều hành → seed → SHAKE128/PRNG
                                │
          ┌─────────────────────┴────────────────────┐
          ↓                                          ↓
    sinh q, p=2q+1                            sinh khóa riêng a,b
          ↓                                          ↓
    Miller–Rabin                         A=g^a mod p, B=g^b mod p
          ↓                                          ↓
    kiểm tra p/q, tìm g                K_A=B^a mod p, K_B=A^b mod p
          └───────────────────────────────→ kiểm tra và trả kết quả

Các phép toán trên dùng: số lớn → nhân mô-đun → lũy thừa mô-đun.
```

## 4. Hệ thống xử lý số lớn

### 4.1. Biểu diễn và các toán tử cơ bản

`uint512_t` có `uint64_t digits[8]`, với:

```text
x = digits[0] + digits[1]·2^64 + ... + digits[7]·2^448
0 ≤ x ≤ 2^512−1
```

Đây là little-endian **theo thứ tự limb**, không có nghĩa chuỗi hex được in ngược. `to_hex()` duyệt limb cao xuống thấp; mỗi chữ số hex ứng với 4 bit, nên tối đa 128 chữ số hex cho 512 bit.

- Constructor mặc định xóa toàn bộ limb; constructor từ `uint64_t` chỉ đặt limb thấp.
- Cộng/trừ đi từ limb thấp lên cao, truyền carry/borrow; so sánh đi từ limb cao xuống thấp.
- Cộng/trừ thường wrap modulo `2^512`: `(2^512−1)+1=0`, `0−1=2^512−1`.
- `bit(i)`/`set_bit(i)` dùng limb `i/64`, vị trí `i%64`. Đọc ngoài miền trả `false`; ghi ngoài miền không làm gì.
- Dịch chia thành số limb `shift/64` và phần bit `shift%64`. Dịch từ 512 trở lên cho 0; tránh dịch một giá trị 64 bit đúng 64 vị trí.
- `from_hex` từ chối chuỗi rỗng, ký tự sai hoặc quá 128 chữ số; `operator<<` xuất dạng hex.

**Ví dụ carry:** limb thấp `0xffffffffffffffff` cộng 1 thành 0 và chuyển 1 lên limb tiếp theo, tức `2^64`.

### 4.2. Vì sao cần `uint1024_t`?

Với `a,b < 2^512`, tích có thể gần `2^1024`; vì vậy `uint1024_t` dùng 16 limb 64 bit. Nếu chỉ giữ 512 bit thấp của `a*b` rồi `% p`, phần bị mất có thể làm sai kết quả.

`uint1024_t::mul` dùng nhân schoolbook. Khi có `__int128`, một tích limb 64×64 và carry được tính trong kiểu 128 bit. Nhánh portable chia thành limb 32 bit để mỗi bước vừa trong `uint64_t`; điều này giúp build trên compiler thiếu `__int128`. `__int128` là phần mở rộng compiler, không phải kiểu chuẩn bắt buộc của C++14.

`uint1024_t::mod` dùng chia nhị phân: duyệt bit từ cao xuống thấp, cập nhật `rem = 2*rem + bit`, rồi trừ modulus nếu `rem >= modulus`. Bất biến sau mỗi bước là `0 <= rem < modulus`. Vì trước trừ giá trị nhỏ hơn `2*modulus`, mỗi bước chỉ cần tối đa một lần trừ. Phần dư được giữ trong kiểu rộng để không mất carry.

`add_mod`/`sub_mod` còn xử lý đầu vào chưa chuẩn hóa. Không đồng nhất phép cộng wrap 512 bit với cộng modulo `p`. Modulus bằng 0 bị từ chối bằng `std::invalid_argument`.

## 5. Task 1 — Lũy thừa mô-đun

### 5.1. Bình phương–nhân từ bit cao xuống thấp

Mục tiêu: tính `base^exp mod mod` mà không xây dựng toàn bộ lũy thừa. Với `mod > 1`, logic tương đương:

```text
result = 1
cur = base mod mod
for bit số mũ từ cao xuống thấp:
    result = result² mod mod
    if bit == 1:
        result = result·cur mod mod
return result
```

**Chứng minh ngắn:** sau khi xử lý tiền tố số mũ có giá trị `e`, giữ `result=base^e mod mod`. Đọc bit `b` tiếp theo biến tiền tố thành `2e+b`; bình phương và nhân thêm cơ số khi `b=1` chính là tính `base^(2e+b)`.

Ví dụ `3^10 mod 1000`, `10=(1010)₂`:

| Bit vừa đọc | Tiền tố số mũ | Kết quả sau bước |
| --- | --- | --- |
| 1 | 1 | 3 |
| 0 | 2 | 9 |
| 1 | 5 | 243 |
| 0 | 10 | 49 |

Với số mũ dài `k` bit, có `k` lần bình phương và tối đa `k` lần nhân thêm. Độ phức tạp là `O(k)` **phép nhân mô-đun**, không phải `O(k)` thao tác CPU; mỗi phép nhân/lấy dư số lớn vẫn có chi phí riêng. Cách nhân lặp theo giá trị số mũ cần số bước tỷ lệ với số mũ và quá chậm.

### 5.2. Montgomery trong code

Chọn `R=2^512`; biểu diễn số `x` thành `x̄=xR mod n`. Montgomery multiplication tính:

```text
Mont(ā,b̄) = ā·b̄·R⁻¹ mod n = (ab)R mod n
```

Vì thế kết quả vẫn ở miền Montgomery, có thể nhân tiếp. Điều kiện `gcd(R,n)=1` tương đương `n` lẻ ở đây; `n=1` được xử lý riêng.

Trong `uint512_montgomery_t`:

1. Chuẩn bị hệ số `−n⁻¹ mod 2^32` bằng lặp Newton và `R² mod n` bằng 1024 lần nhân đôi mô-đun.
2. `to_montgomery(x)` chuẩn hóa x rồi nhân với `R²` qua phép Montgomery.
3. `multiply_montgomery` nhân rộng rồi REDC. REDC dùng radix `2^32`, triệt từng word thấp để thay phép chia lớn bằng thao tác word và dịch.
4. `from_montgomery` nhân Montgomery với 1 thường để bỏ hệ số R.

`modular_exponentiation` tạo **một context cho cả vòng lũy thừa**, chuyển `1` và cơ số vào miền, rồi chuyển ra cuối cùng. Không dùng `1` thường làm đơn vị trong miền này. Modulus chẵn đi qua nhánh nhân/lấy dư thông thường.

Ví dụ minh họa với R nhỏ hơn code: `n=23, R=32`, `7̄=17`, `9̄=12`; nhân Montgomery được `15`, chuyển ra được `17 = 7*9 mod 23`.

**Giới hạn tối ưu hiện tại:** `uint1024_t::mul_mod` tạo context mới cho mỗi lần gọi khi modulus lẻ. Vòng bình phương trong witness Miller–Rabin gọi API này; có thể cải thiện bằng cách tái sử dụng context xuyên suốt witness/các vòng. Không khẳng định code đã cache Montgomery cho toàn bộ quá trình sinh prime.

### 5.3. Trường hợp đặc biệt

| Đầu vào | Hành vi hiện tại |
| --- | --- |
| `mod=0` | Ném `std::invalid_argument` |
| `mod=1` | Trả 0, kể cả số mũ bằng 0 |
| `exp=0`, `mod>1` | Trả 1; `0^0` cũng theo quy ước lập trình này |
| Cơ số lớn hơn modulus | Được giảm về miền dư |
| Modulus lẻ >1 | Montgomery |
| Modulus chẵn >1 | Nhân rộng và lấy dư thông thường |

## 6. Task 2 — Kiểm tra nguyên tố và sinh safe prime

### 6.1. Vì sao không chỉ dùng Fermat hoặc chia thử đến căn n?

Chia thử đến căn n không khả thi cho 512 bit. Fermat là điều kiện cần nhưng không đủ; có hợp số như số Carmichael `561` vượt qua kiểm tra Fermat với mọi cơ sở nguyên tố cùng nhau với nó. Miller–Rabin kiểm tra cấu trúc các lần bình phương, mạnh hơn Fermat. [Ghi chú Miller–Rabin của Ben Lynn, Stanford](https://crypto.stanford.edu/pbc/notes/numbertheory/millerrabin.html).

### 6.2. Thuật toán Miller–Rabin và cách đọc hàm witness

Với n lẻ >3, phân tích `n−1=d·2^s`, d lẻ:

```text
chọn a ngẫu nhiên đều trong [2,n−2]
x = a^d mod n
if x == 1 hoặc x == n−1: vòng này vượt qua
else:
    lặp s−1 lần:
        x = x² mod n
        if x == n−1: vòng này vượt qua
        if x == 1: kết luận hợp số
    nếu chưa gặp n−1: kết luận hợp số
```

Trong code, **`miller_rabin_witness(...) == true` nghĩa là tìm được dấu hiệu hợp số**; ngược với `is_probable_prime(...) == true`. Đây là điểm dễ đọc nhầm.

Với số nguyên tố, bình phương lặp liên hệ tới `a^(n−1)=1 mod n`; căn bậc hai của 1 chỉ có ±1. Nếu chuỗi đi về 1 qua một giá trị không phải ±1, đó là dấu hiệu hợp số. Không cần phân tích n thành thừa số để kết luận.

Ví dụ `n=21`: `20=5·2²`, chọn `a=2`; `x=2^5 mod 21=11`, bình phương thành 16; không gặp 1 ở đầu hoặc 20 trong chuỗi nên loại. Đây là minh họa witness; code thực tế có thể loại 21 sớm ngay ở sàng chia hết cho 3.

Đối với **một hợp số lẻ cố định**, nếu các cơ sở được lấy đều và độc lập, xác suất vượt qua t vòng không quá `4^(−t)`; 40 vòng tương ứng `2^(−80)`. Đây là cận xác suất của phép thử dưới giả thiết lấy mẫu, không phải chứng minh nguyên tố hay tự động là xác suất toàn bộ bộ sinh trả ra hợp số. [Nguồn về cận từng vòng](https://crypto.stanford.edu/pbc/notes/numbertheory/millerrabin.html).

### 6.3. Những nhánh thực tế trong `is_probable_prime`

1. `n<2` → false; 2 và 3 → true.
2. Số chẵn và số chia hết cho prime nhỏ → false.
3. Danh sách sàng gồm các prime lẻ từ 3 đến 251. Nếu n đúng bằng prime đang xét thì không loại nhầm.
4. Sau các kiểm tra sớm, `ctx==NULL` hoặc `rounds==0` → false.
5. Tách `n−1`, lấy cơ sở bằng `random_below(n−3)+2`, chạy các witness; không gặp witness mới trả true.

Do API còn kiểm tra tham số, kết quả false có thể là đầu vào không hợp lệ, không nhất thiết là chứng minh n hợp số. Với n=2/3, nhánh true diễn ra trước kiểm tra context và rounds.

### 6.4. Sinh prime thường và safe prime

`generate_prime(ctx,bitsize,rounds)` lấy ứng viên, đặt bit cao nhất để đúng số bit và bit thấp nhất để số lẻ; kiểm tra lặp đến khi đạt. Miền bitsize là 2–512; context rỗng hoặc rounds=0 trả 0.

`generate_safe_prime(ctx,bitsize)`:

```text
kiểm tra ctx != NULL và 3 <= bitsize <= 512
lặp:
    sinh q có bitsize−1 bit, đặt bit cao nhất và bit thấp nhất
    p = 2q+1
    kiểm tra p đúng bitsize bit
    sàng chia thử đồng thời q và p
    nếu q và p đều qua Miller–Rabin 40 vòng: trả p
```

Với `bitsize=512`, q có 511 bit và p có 512 bit. Sinh một prime p bất kỳ rồi tính `(p−1)/2` chưa đủ; q cũng phải vượt qua kiểm tra nguyên tố. Ví dụ p=23, q=11 là safe prime; p=31 nguyên tố nhưng q=15 hợp số nên không safe.

Safe prime làm nhóm nhân modulo p có bậc `p−1=2q`, các bậc con chỉ là 1, 2, q, 2q; nhờ đó việc kiểm tra phần tử sinh và loại nhóm con nhỏ đơn giản hơn. Không đồng nhất từ “safe” với đủ an toàn ở mọi kích thước.

Việc tìm prime/safe prime là tìm kiếm xác suất, **không có timeout hay giới hạn số ứng viên** trong code hiện tại. Mốc 128 lần của exchange không giới hạn thời gian sinh prime. Sàng nhỏ giúp loại ứng viên rẻ trước khi thực hiện lũy thừa tốn chi phí.

## 7. PRNG, entropy và Task 3 — Sinh private key

### 7.1. Seed hệ điều hành khác đầu ra PRNG

- `randombytes`: Windows dùng `CryptAcquireContext`/`CryptGenRandom` và giải phóng provider; Linux dùng `getrandom`, đọc tiếp nếu thiếu byte và thử lại khi `EINTR`.
- `prng_seed`: `shake128_init` → `shake128_absorb(seed)` → `shake128_finalize`.
- `prng_next_u64`: squeeze 8 byte tiếp theo rồi ghép little-endian. Các lệnh gọi tiếp tục cùng trạng thái, không seed lại mỗi lần.

SHAKE128 là XOF có đầu ra dài tùy yêu cầu, được định nghĩa trong [NIST FIPS 202](https://csrc.nist.gov/pubs/fips/202/final). Bản thân XOF có tính xác định: cùng seed và cùng lịch sử squeeze sẽ cho cùng chuỗi. Muốn khó dự đoán cần seed khó dự đoán; kéo dài đầu ra không tự sinh thêm entropy.

Seed ở demo thường là 32 byte lấy từ hệ điều hành. `--test` dùng `const uint8_t seed[32]={42};`: byte đầu là 42, 31 byte còn lại bằng 0, **không phải mọi byte đều bằng 42**. Fixed seed phục vụ tái lập test, không dùng để bảo vệ khóa thật. Seed 256 bit, đầu ra 512 bit và mức an toàn mật mã là ba khái niệm khác nhau.

Wrapper `randombytes` có `outlen` kiểu `uint8_t`, nên một lần yêu cầu tối đa 255 byte. Độ dài 0 chấp nhận con trỏ NULL; lỗi entropy thì `abort`, không fallback sang `rand()`. Riêng `seed_from_system` trong main trả false để main báo lỗi và thoát 1. Không nói cả hai đường đều xử lý lỗi bằng cùng cơ chế.

### 7.2. Rejection sampling trong `private_key.cpp`

Khoảng `[2,p−2]` có **p−3 giá trị**. Code lấy r đều trong `[0,p−4]`, sau đó trả `r+2`:

```text
nếu ctx == NULL hoặc p < 5: trả 0
range = p−3
bits = bit_length(range−1)
lặp:
    candidate = 0
    lấy ceil(bits/64) limb từ PRNG
    mask các bit dư ở limb cuối nếu bits%64 != 0
    nếu candidate >= range: bỏ và lấy lại
trả candidate+2
```

`bits` ở đây là `bit_length(range−1)`, còn helper `random_below` trong module prime dùng `limit.bit_length()`. Cả hai có thể lấy mẫu đều sau khi loại; cách của private key tránh lấy thừa một bit khi range là lũy thừa của 2.

Ví dụ p=13: range=10, lấy 4 bit cho 0–15; chấp nhận 0–9, rồi cộng 2 thành 2–11. Mỗi đầu ra hợp lệ có đúng một tiền ảnh được chấp nhận. Xác suất chấp nhận là `range/2^bits > 1/2`, nên số lần thử kỳ vọng nhỏ hơn 2, nhưng không có giới hạn cứng cho vòng lặp này.

**Vì sao không `random % range`?** Ví dụ r đều từ 0 đến 7 và range=3: phần dư 0,1 có ba tiền ảnh; phần dư 2 chỉ có hai. Rejection sampling bỏ 6,7 trước khi quy về miền ba giá trị, tránh modulo bias. Nếu kích thước nguồn chia hết range thì phép `%` không bị lệch; không khẳng định `%` luôn sai.

### 7.3. Các điểm biên cần giải thích

- `p<5` bị từ chối theo hợp đồng hiện tại. p=4 có khoảng một giá trị nhưng không phải modulus nguyên tố mà API hướng tới; p=5 là prime nhỏ nhất được hỗ trợ.
- Hàm **không tự kiểm tra p nguyên tố**, kể cả p>=5; caller chịu trách nhiệm. Nó cũng không phát hiện được context chưa seed.
- `bits=512` nghĩa là dùng đủ 8 limb. Điều kiện `bits%64!=0` tránh truy cập `digits[8]` và tránh dịch 64 bit để tạo mask.
- Trả 0 là dấu hiệu lỗi vì khóa hợp lệ luôn >=2.
- Hai overload: nhận `ctx` để dùng chung luồng/test tái lập; chỉ nhận p thì tự lấy seed hệ điều hành và tạo context cục bộ.
- a và b độc lập vẫn có thể bằng nhau. Assertion `a!=b` trong ca seed cố định chỉ kiểm tra bộ dữ liệu cụ thể, không phải điều kiện DH.

## 8. Task 4 — Trao đổi khóa Diffie–Hellman

### 8.1. Công thức và ý nghĩa công khai/bí mật

```text
Tham số công khai: p, g
Alice giữ a: A = g^a mod p  → gửi A
Bob giữ b:   B = g^b mod p  → gửi B
Alice: K_A = B^a mod p
Bob:   K_B = A^b mod p
K_A = g^(ba) mod p = g^(ab) mod p = K_B
```

Trong code, Alice và Bob được mô phỏng trong một tiến trình; việc “gửi” là dùng giá trị của bên kia trong phép tính. Chưa có socket hay trao đổi giữa hai máy.

Ví dụ tự tính: p=23, g=5, a=6, b=15 → A=8, B=19 → K_A=K_B=2. Đây là ví dụ lý thuyết, không phải hứa rằng `dh --test` sinh đúng a/b này.

Người nghe lén biết p,g,A,B. Tìm a từ A là bài toán logarit rời rạc; trực tiếp tính g^(ab) từ hai public key là bài toán Computational Diffie–Hellman. Giải được logarit rời rạc thì giải được trường hợp DH tương ứng, nhưng không nên nói hai bài toán đã được chứng minh tương đương trong mọi nhóm.

### 8.2. `main_dh.cpp` chọn g như thế nào?

Sau khi sinh p, code tính q=(p−1)/2 và kiểm tra lại cả p/q. Với p safe và q lẻ, bậc của phần tử khác 0 chỉ có thể là 1,2,q,2q. Code duyệt g từ 2 đến p−2 và yêu cầu:

```text
g² mod p != 1
g^q mod p != 1
```

Điều kiện thứ nhất loại bậc 1/2; điều kiện thứ hai loại bậc 1/q. Còn bậc 2q, tức phần tử sinh toàn nhóm. Trường hợp safe prime nhỏ p=5 có q=2 vẫn được hai điều kiện này chọn phần tử bậc 4. Không cần yêu cầu bản thân g là số nguyên tố.

Với p=23, g=2 có bậc 11 nên không đạt lựa chọn **toàn nhóm** của demo; g=5 đạt. Dùng nhóm con bậc q là một thiết kế DH khác có thể hợp lệ; không kết luận g=2 luôn sai trong mọi giao thức. Khi so với RFC phải phân biệt lựa chọn nhóm này.

### 8.3. Vai trò của `perform_dh_exchange`

`main` chịu trách nhiệm xác minh safe prime và g. `perform_dh_exchange` kiểm tra miền rồi thực hiện trao đổi, không tự chứng minh lại các tính chất nhóm:

1. Xóa `out` ngay khi vào hàm để thất bại không để lộ kết quả thành công cũ.
2. Từ chối context/nguồn khóa NULL, p<5, g ngoài `[2,p−2]`.
3. Lấy cả a,b, kiểm tra thuộc `[2,p−2]`; nguồn sinh trả sai miền → thất bại ngay.
4. Tính A,B; nếu ngoài `[2,p−2]` → sinh lại **cả cặp**.
5. Tính K_A,K_B; khác nhau → thất bại ngay để lộ lỗi, không retry che lỗi.
6. Nếu bí mật bằng nhau nhưng ngoài `[2,p−2]` → thử cặp khác.
7. Thành công mới gán kết quả và `attempts`; mặc định thử tối đa 128 cặp. Hết lượt trả false, kết quả vẫn rỗng.

Struct kết quả chứa public key, hai bí mật và số lượt; không chứa a,b. Điều này **không có nghĩa code đã xóa an toàn a,b khỏi bộ nhớ** sau khi dùng.

### 8.4. Tại sao khóa hợp lệ vẫn có thể bị retry?

Với p=23, q=11, g=5:

```text
a=11 thuộc [2,21]
A=5^11 mod 23=22=p−1
```

Public p−1 có bậc 2 và có thể dẫn đến bí mật chỉ còn ±1, nên demo loại. Không sửa hàm sinh khóa để loại q; giữ hợp đồng lấy mẫu đều của Task 3, xử lý điều kiện giao thức ở exchange.

Test ép chuỗi a,b=`(11,2)` rồi `(2,3)`: lượt đầu bị loại; lượt hai A=2, B=10, K=8 nên thành công và `attempts=2`.

Nhánh bí mật bằng 1 còn được ép bằng p=31, g=3, a=3, b=10: public 27/25 nhưng bí mật 1. **31 là prime nhưng không safe prime**, vì q=15; đây chỉ là fixture test nhánh bảo vệ, không phải tham số mà main thật chấp nhận.

Với safe prime hợp lệ, phần tử sinh đúng và public đã lọc, kiểm tra bí mật suy biến chủ yếu là bảo vệ bổ sung. Code vẫn giữ nó để tránh nhận kết quả yếu khi tiền điều kiện bị vi phạm.

## 9. Kiểm thử: nói rõ kiểm tra gì và chứng minh được đến đâu

| Bộ kiểm tra | Nội dung thực tế |
| --- | --- |
| `src/test_u512.cpp` | Carry/borrow qua nhiều limb; wrap 512 bit; bit 63/64/511 và ngoài miền; dịch; hex; tích/lấy dư; 3^10 mod 1000=49; Fermat với prime đã biết |
| `src/test_prime.cpp` | Đối chiếu số học nhỏ với phép tính máy; prime/composite/Carmichael đã biết; prime 16 bit; safe prime 5 bit và 3 bit; đầu vào lỗi |
| `test-prime --safe512` | Sinh p đúng 512 bit, kiểm tra lại p/q bằng Miller–Rabin 8 vòng trong test; bộ sinh bên trong vẫn dùng 40 vòng |
| `src/test_private_key.cpp` | NULL/p nhỏ, tái lập cùng seed, hai đầu miền ở p=5, độ rộng 5/64/65/128/511/512 bit và DH nhỏ |
| `src/test_private_key_extended.cpp` | Mẫu thống kê 20.000 khóa với p=7; miền khóa 512 bit; overload seed OS; DH với modulus cố định |
| `src/test_dh_exchange.cpp` | a=q/b=q, retry thành công, hết lượt và xóa kết quả cũ, bí mật 1, NULL, ngân sách 0, nguồn khóa trả 0 |
| `tests/prng_test.cpp` | `randombytes(NULL,0)`, canary quanh buffer, so wrapper u16/u32/u64 với cùng byte stream SHAKE128, seed từ OS |
| `src/test_regressions.cpp` | Modulo 64 bit lớn, add/sub chưa chuẩn hóa, hex sai, modulus 0 và regression PRNG |
| `dh --test` | Luồng tích hợp với p=23, seed cố định, in hai bí mật để đối chiếu |
| `dh` không đối số | Luồng mặc định: entropy OS → safe prime 512 bit → chọn g → exchange |

Test thống kê kiểm tra tần suất trong ngưỡng, không chứng minh tính ngẫu nhiên an toàn. So wrapper với SHAKE giúp kiểm tra ghép byte và trạng thái, không thay thế bộ kiểm định độc lập toàn bộ thư viện SHAKE. Test sinh prime rồi kiểm tra lại bằng cùng Miller–Rabin cũng không phải chứng nhận độc lập.

Các test dùng `assert`; không build với `-DNDEBUG`. Không chỉ kiểm tra hai bí mật bằng nhau: một lỗi trả luôn 0 cũng làm hai bên “bằng nhau”, nên cần known-answer, kiểm tra miền và các test tầng số học.

**Trạng thái bằng chứng:** repo có log PASS lịch sử và các lượt build thành công; một số lượt chạy trước đây bị Windows App Control chặn. Lần soạn tài liệu này đọc/đối chiếu code, không chạy lại toàn bộ test, không khẳng định vừa PASS trên mọi nền tảng. Khi trình bày kết quả, dùng đúng log và môi trường nhóm thực tế có.

## 10. Demo nhanh, build và tính tương thích

### Windows PowerShell, từ thư mục gốc repo

```powershell
# Chỉ build: tạo 9 executable trong prng_sample/bin/
powershell -NoProfile -ExecutionPolicy Bypass -File .\prng_sample\build.ps1
if ($LASTEXITCODE -ne 0) { throw 'Build failed' }

# Demo ngắn phù hợp cho buổi vấn đáp
.\prng_sample\bin\dh.exe --test

# Bộ test thường + kiểm tra sinh safe prime 512 bit
powershell -NoProfile -ExecutionPolicy Bypass -File .\prng_sample\build.ps1 -Test -TestSafe512
if ($LASTEXITCODE -ne 0) { throw 'Build/test failed' }

# Luồng thật 512 bit: có thể mất thời gian sinh tham số
.\prng_sample\bin\dh.exe
```

### Linux/WSL, từ `prng_sample/`

```sh
make all && ./bin/dh --test
make test && ./bin/test-prime --safe512 && ./bin/dh
```

Windows có GNU Make dùng `mingw32-make test`. Windows cần MinGW g++/PowerShell; Linux cần g++/GNU Make. Không gom mọi `.cpp` vào cùng executable vì có nhiều main. Linux build bằng toolchain riêng; binary Windows không dùng thay binary Linux.

Windows link `-ladvapi32` để dùng CryptoAPI; Linux dùng `getrandom`. `NOMINMAX` tránh macro Windows đụng tên C++; nhánh nhân 32 bit giúp compiler thiếu `__int128`. Code entropy hiện chỉ hỗ trợ Windows và Linux; không khẳng định đã hoàn tất MSVC/macOS chỉ vì có vài nhánh tiền xử lý tương thích.

Đề yêu cầu C++14 trở xuống nên script chọn rõ `-std=c++14`; không dùng tính năng chỉ có từ C++17. Bỏ `-std` thì phiên bản mặc định phụ thuộc compiler và phiên bản compiler, không mặc định luôn là C++11. App Control chặn `.exe` là lỗi quyền thực thi, không phải test thất bại do thuật toán; PowerShell `ExecutionPolicy Bypass` không tự vượt được App Control.

Demo mặc định không in private key hoặc bí mật, chỉ in p,q,g, public và thông báo kết quả; `--test` in bí mật để học. Tham số dòng lệnh lạ làm main in hướng dẫn và thoát 1. Thành công có exit code 0 và dòng:

```text
Diffie-Hellman succeeded: shared secrets match.
```

Chuẩn bị demo ngắn và log 512 bit trước buổi hỏi để không dành phần lớn 15 phút chờ sinh prime; không dùng log thay thế bằng chứng rằng chương trình đang chạy khi giảng viên yêu cầu chạy trực tiếp.

## 11. Ứng dụng, giới hạn và hướng cải thiện

### 11.1. Ví dụ ứng dụng để đáp ứng phần lý thuyết của đề

Trong TLS 1.3, trao đổi (EC)DHE có thể cung cấp bí mật chung; HKDF dẫn xuất các khóa, còn cơ chế xác thực gắn trao đổi với danh tính. Sau đó dữ liệu được bảo vệ bằng mã hóa đối xứng. Đây là ví dụ ứng dụng DH, không có nghĩa chương trình Lab đã cài TLS. [RFC 8446, đặc biệt mục 7.1](https://www.rfc-editor.org/rfc/rfc8446.html#section-7.1).

### 11.2. Những giới hạn phải trả lời thẳng

| Giới hạn | Cách trả lời/hướng cải thiện |
| --- | --- |
| 512 bit là mức kích thước theo bài tập | Không coi là bảo mật triển khai thực tế; các nhóm FFDHE trong RFC 7919 bắt đầu từ 2048 bit. Muốn tăng cần mở rộng số lớn, không chỉ đổi số 512 trong main |
| Chưa xác thực đối tác | Người đứng giữa có thể thay public key và tạo hai bí mật riêng; cần giao thức xác thực |
| Chưa có KDF hoặc mã hóa dữ liệu | Không dùng trực tiếp giá trị shared secret làm khóa AES mà bỏ bước thiết kế dẫn xuất khóa |
| Không constant-time | Nhánh theo bit số mũ và vòng lặp phụ thuộc dữ liệu có thể lộ thông tin qua thời gian; cần thuật toán và thư viện phù hợp |
| Chưa quản lý/xóa bí mật an toàn | Biến cục bộ và struct vẫn giữ dữ liệu nhạy cảm trong bộ nhớ; cần xử lý vòng đời và zeroization |
| Sinh prime không có ngân sách thời gian | Có thể thêm giới hạn, hủy tác vụ và đo thời gian; không báo hoàn tất chỉ dựa vào 128 lượt exchange |
| Test chưa bao phủ mọi lỗi/nền tảng | Thêm kiểm thử lỗi entropy, CI Windows/Linux, kiểm tra độc lập số học và primality |
| Montgomery setup còn lặp lại ở một số API | Tái sử dụng context và benchmark bằng dữ liệu thực tế trước khi kết luận nhanh hơn bao nhiêu |

Nguồn đối chiếu nhóm FFDHE: [RFC 7919](https://www.rfc-editor.org/rfc/rfc7919.html#appendix-A). Bản 2048 bit của chuẩn cũng vượt giới hạn kiểu 512 bit hiện tại. Việc sinh safe prime mới cho từng lần chạy phục vụ mục tiêu Lab; các nhóm chuẩn là lựa chọn tham số trong giao thức khác, không phải tính năng repo đã triển khai.

## 12. Câu hỏi ngắn để tập trả lời

| Câu hỏi | Ý trả lời cốt lõi |
| --- | --- |
| Vì sao không dùng `long long`? | Không đủ chứa số 512 bit; dùng mảng limb và toán tử tự cài |
| 512 bit có phải 512 chữ số thập phân? | Không; tối đa 128 chữ số hex, khoảng 155 chữ số thập phân |
| Vì sao phải lấy dư sau mỗi phép nhân? | Giữ toán hạng ở miền hữu hạn và tránh tạo lũy thừa khổng lồ; tích vẫn cần vùng rộng hoặc giảm chuyên dụng |
| Bất biến của square-and-multiply? | Result là cơ số mũ bằng tiền tố bit số mũ đã xử lý, modulo n |
| Vì sao Montgomery không dùng cho modulus chẵn? | R là lũy thừa 2, modulus chẵn không có nghịch đảo theo R |
| Có phải mọi lệnh `mul_mod` đều tái dùng context? | Không; vòng lũy thừa tái dùng, API `mul_mod` riêng vẫn có chi phí tạo context |
| Prime và safe prime khác nhau? | Safe prime còn yêu cầu (p−1)/2 nguyên tố |
| Vì sao sàng không loại n=3? | Số chia hết prime nhỏ nhưng đúng bằng prime đó vẫn có thể nguyên tố |
| 40 vòng có chắc 100%? | Không; cận sai cho một hợp số cố định là 2^−80 dưới giả thiết cơ sở phù hợp |
| `is_probable_prime` false luôn nghĩa hợp số? | Không; còn có trường hợp context/rounds không hợp lệ |
| Vì sao đặt bit cao và bit thấp khi sinh q? | Đúng độ dài và số lẻ; chưa đủ bảo đảm nguyên tố |
| Vì sao không dùng `rand()` hoặc seed thời gian? | Không thiết kế đủ khó dự đoán cho khóa mật mã; dùng entropy hệ điều hành |
| SHAKE có sinh thêm entropy không? | Không; mở rộng chuỗi xác định từ seed |
| Sinh a,b bằng cùng context có ổn không? | Các lần squeeze nối tiếp cho các mẫu từ cùng luồng; không reset cùng seed cho từng bên |
| Khóa riêng luôn đủ 512 bit? | Không; p đủ 512 bit, còn khóa được lấy đều trong miền của p |
| p=4 có khoảng [2,2], sao từ chối? | Hợp đồng API hiện tại chọn p>=5 và caller cung cấp modulus prime |
| Hai private key bằng nhau có phải lỗi? | Không; độc lập không kéo theo chắc chắn khác nhau |
| `a=q` sao không loại từ generator? | Generator giữ phân phối/miền theo đề; exchange lọc public suy biến |
| Có cần g nguyên tố hoặc g=2 không? | Không; cần đúng bậc theo nhóm lựa chọn; main kiểm tra bằng hai lũy thừa |
| Public key có được công khai không? | Có, gồm p,g,A,B; a,b và shared secret phải giữ bí mật |
| Vì sao hai bên có cùng bí mật? | Cùng bằng g^(ab) modulo p |
| Nếu hai bí mật khác nhau, retry được không? | Code trả lỗi ngay để không che lỗi số học/logic |
| `perform_dh_exchange` tự kiểm tra p prime không? | Không; đó là tiền điều kiện do main xác minh |
| Vì sao test dùng p=31? | Cố ý dùng prime không-safe để ép nhánh secret=1; không phải tham số demo thật |
| Vậy code đã là giao thức an toàn chưa? | Chưa; còn kích thước, xác thực, KDF, side-channel và quản lý bí mật |

## 13. Những câu không nên nói nhầm

- “Nhóm tự viết toàn bộ thư viện SHAKE” → thư viện được cung cấp, nhóm tích hợp/sửa wrapper và xây các module bài tập.
- “Miller–Rabin chứng minh p nguyên tố tuyệt đối” → probable prime theo phép thử xác suất.
- “Test thống kê chứng minh PRNG an toàn” → chỉ kiểm tra hiện tượng trong mẫu hữu hạn.
- “a và b phải khác nhau” → có thể trùng; kiểm tra cụ thể theo seed không phải hợp đồng chung.
- “Mặc định g=2 luôn là phần tử sinh” → main tìm và kiểm tra g.
- “128 lần là giới hạn cho toàn chương trình” → chỉ giới hạn số cặp exchange.
- “Thay bitsize=2048 là chạy được” → kiểu số hiện tại chỉ tới 512 bit.
- “Đã chạy được trên mọi OS/compiler” → chỉ nêu môi trường đã xác nhận, tách build khỏi runtime.
- “Hai giá trị bằng nhau là đủ để chứng minh đúng” → còn cần known-answer, miền hợp lệ và kiểm thử nền tảng.
- “DH tự xác thực và mã hóa dữ liệu” → Lab chỉ mô phỏng tạo bí mật chung.

## 14. File nên mở sẵn và nguồn tra cứu

Mở theo thứ tự: [main_dh.cpp](../prng_sample/src/main_dh.cpp) → [dh_exchange.cpp](../prng_sample/src/dh_exchange.cpp) → [private_key.cpp](../prng_sample/src/private_key.cpp) → [prime_sample.cpp](../prng_sample/src/prime_sample.cpp) → [dh_sample.cpp](../prng_sample/src/dh_sample.cpp) → [u512_sample.cpp](../prng_sample/src/u512_sample.cpp). Nếu được hỏi cách ép lỗi, mở [test_dh_exchange.cpp](../prng_sample/src/test_dh_exchange.cpp).

Nguồn chính là [đề Lab01](Lab01.pdf) và code được liên kết ở trên. Có thể tra thêm:

- [Ben Lynn, Stanford — Primality Tests](https://crypto.stanford.edu/pbc/notes/numbertheory/millerrabin.html): Fermat và Miller–Rabin.
- [NIST FIPS 202](https://csrc.nist.gov/pubs/fips/202/final): SHAKE/SHA3.
- [RFC 7919](https://www.rfc-editor.org/rfc/rfc7919.html): nhóm FFDHE chuẩn; không đồng nhất cấu hình này với nhóm toàn bậc trong demo.
- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.html): ví dụ DH trong TLS và dẫn xuất khóa.

Trước khi vào buổi hỏi, thử tự giải thích không nhìn tài liệu: biểu diễn limb → bình phương–nhân → Miller–Rabin → safe prime → rejection sampling → chọn g → tính hai bí mật → xử lý q và retry. Nếu nối được chuỗi này, bạn đã nắm được cấu trúc cốt lõi của đồ án.
