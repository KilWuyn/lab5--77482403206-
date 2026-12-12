# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): PASS (206/206 phep nhan dung)
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta: phep nhan 13 x 11 (0x000d x 0x000b), ghi chu kỳ cnt và thời điểm t bạn thấy acc lệch khỏi make trace do dùng b[cnt] thay vì mplier[0]
- Vi sao smoke test khong thay: smoke test giữ nguyên a, b sau khi gửi yêu cầu nên b[cnt] không bị thay đổi trong lúc CALC
- Dong RTL sai va cach sua: dòng 57 rtl/mul16.sv dùng if (b[cnt]) thay vì if (mplier[0]); sửa thành if (mplier[0])

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS (206/206)                 |                                          |
| 2   | PASS (206/206)                 |                                          |
| 3   | FAIL (93/206 sai)              |                                          |
| 4   | FAIL (204/206 sai)             |                                          |
| 5   | PASS (206/206)                 |                                          |

## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:
