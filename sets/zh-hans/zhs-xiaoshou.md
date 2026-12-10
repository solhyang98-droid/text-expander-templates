# 销售与预约

## /jieshao

```text
{input:客户姓名}，您好！
感谢您对[公司名称]的关注。我很乐意通过一次简短的通话为您演示产品。
您看{date+2:M月d日（E）}还是{date+3:M月d日（E）}方便？
```

## /baojia

```text
{input:客户姓名}，您好！
附件是您需要的报价单。
服务内容：{input:服务内容}
价格：{input:价格}
报价有效期至：{date+14:yyyy年M月d日}
```

## /genjin

```text
{input:客户姓名}，您好！
不知道您是否已经看过我们{input:报价日期}发送的报价？如有任何问题，欢迎随时联系我。
```

## /yuyue

```text
{input:客户姓名}，您好！
与您确认会面安排：
日期：{input:日期}
时间：{input:时间}
地点或链接：{input:地点或链接}
```

## /gaiqi

```text
{input:客户姓名}，您好！
很抱歉，我需要调整我们的会面时间。请问{input:新的日期和时间}您方便吗？
```

## /zongjie

```text
{input:客户姓名}，您好！
感谢您今天抽出时间。以下是我们沟通内容的简要总结：
{cursor}
```

## /tixing

```text
{input:客户姓名}，您好！
提醒您，我们约在明天{date+1:M月d日（E）}{input:时间}见面。如有变动，请随时告知。
```

## /dingdan

```text
{input:客户姓名}，您好！
感谢您的订购（订单号：{input:订单号}）。一切准备就绪后，我们会第一时间通知您。
```

## /qianming

```text
祝好！
[姓名]
[公司名称]
电话：[电话]
```

---
https://pineshortcut.com/zh-hans/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
