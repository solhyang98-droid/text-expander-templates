# Chăm sóc khách hàng

## /xinchao

```text
Chào anh/chị {input:Tên},
cảm ơn anh/chị đã liên hệ với [Tên công ty]. Chúng tôi đang xử lý yêu cầu của anh/chị và sẽ phản hồi sớm nhất.
```

## /giaohang

```text
Chào anh/chị {input:Tên},
đơn hàng của anh/chị đã được gửi đi hôm nay.
Đơn vị vận chuyển: {input:Đơn vị vận chuyển}
Mã vận đơn: {input:Mã vận đơn}
```

## /giaotre

```text
Chào anh/chị {input:Tên},
chúng tôi xin lỗi vì đơn hàng của anh/chị bị giao chậm.
Lý do: {menu:Lý do=nhà cung cấp giao hàng chậm;số lượng đơn hàng tăng cao;thời gian sản xuất kéo dài}
Ngày gửi hàng dự kiến: {date+3:EEEE, dd/MM/yyyy}. Chúng tôi sẽ gửi mã vận đơn ngay khi hàng được gửi đi.
```

## /hoantien

```text
Yêu cầu hoàn tiền của quý khách đã được xử lý.
Mã đơn hàng: {input:Mã đơn hàng}
Số tiền sẽ được hoàn về phương thức thanh toán ban đầu trong vòng {menu:Thời gian=1-2;3-5;5-10} ngày làm việc.
```

## /thongtin

```text
Để hỗ trợ quý khách nhanh hơn, vui lòng gửi cho chúng tôi:
1) mã đơn hàng hoặc email tài khoản
2) điều quý khách mong muốn và điều đã xảy ra
3) ảnh chụp màn hình, nếu có
```

## /doihang

```text
Chúng tôi đã nhận được yêu cầu đổi trả hàng của quý khách.
Mã đơn hàng: {input:Mã đơn hàng}
Lý do: {menu:Lý do=sai kích cỡ;sai màu;sản phẩm bị lỗi;giao nhầm sản phẩm}
Vui lòng gửi ảnh sản phẩm, chúng tôi sẽ hướng dẫn cách gửi trả.
```

## /hethang

```text
Sản phẩm quý khách hỏi ({input:Sản phẩm}) hiện đã hết hàng. Rất xin lỗi vì sự bất tiện này.
Chúng tôi sẽ báo ngay cho quý khách khi có hàng trở lại.
```

## /camon

```text
Chào anh/chị {input:Tên},
cảm ơn anh/chị rất nhiều vì đã để lại đánh giá! Ý kiến của anh/chị rất quý giá với chúng tôi.
```

## /ngoaigio

```text
Bộ phận chăm sóc khách hàng hiện đã hết giờ làm việc.
Chúng tôi trả lời tin nhắn theo thứ tự và sẽ liên hệ lại với quý khách {menu:Phản hồi=vào sáng mai;vào ngày làm việc tiếp theo}.
```

---
https://pineshortcut.com/vi/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
