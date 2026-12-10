# 業務與預約

## /jieshao

```text
{input:客戶姓名} 您好：
感謝您對[公司名稱]的關注。很樂意透過一次簡短的通話為您介紹產品。
請問{date+2:M月d日（E）}或{date+3:M月d日（E）}哪天比較方便？
```

## /baojia

```text
{input:客戶姓名} 您好：
附件為您需要的報價單。
服務項目：{input:服務項目}
價格：{input:價格}
報價有效期限：{date+14:yyyy年M月d日}
```

## /genjin

```text
{input:客戶姓名} 您好：
不知道您是否已看過我們{input:報價日期}寄出的報價？如有任何問題，歡迎隨時與我聯絡。
```

## /yuyue

```text
{input:客戶姓名} 您好：
與您確認會議安排：
日期：{input:日期}
時間：{input:時間}
地點或連結：{input:地點或連結}
```

## /gaiqi

```text
{input:客戶姓名} 您好：
很抱歉，我需要更改我們的會議時間。請問{input:新的日期與時間}您方便嗎？
```

## /zhengli

```text
{input:客戶姓名} 您好：
感謝您今天撥冗。以下是我們討論內容的重點整理：
{cursor}
```

## /tixing

```text
{input:客戶姓名} 您好：
提醒您，我們約在明天{date+1:M月d日（E）}{input:時間}見面。如有異動，請隨時告知。
```

## /dingdan

```text
{input:客戶姓名} 您好：
感謝您的訂購（訂單編號：{input:訂單編號}）。準備出貨時我們會立即通知您。
```

## /qianming

```text
敬祝 商祺
[姓名]
[公司名稱]
電話：[電話]
```

---
https://pineshortcut.com/zh-hant/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
