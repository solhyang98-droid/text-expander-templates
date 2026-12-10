# 餐廳與咖啡廳

## /dingwei

```text
{input:客人姓名} 您好：
您的訂位已確認：
日期：{input:日期}
時間：{input:時間}
人數：{input:人數}
期待您的光臨！
```

## /tixing

```text
{input:客人姓名} 您好：
提醒您明天{date+1:M月d日（E）}{input:時間}的訂位。
若行程有變，請提前告知，以便我們將座位安排給其他客人。
```

## /yingye

```text
營業時間：
週一至週五：{input:平日營業時間}
週六、週日：{input:週末營業時間}
公休日：{input:公休日}
```

## /keman

```text
{input:客人姓名} 您好：
很抱歉，該時段已經客滿。
我們可以為您安排{input:其他時間}的座位，或幫您登記候位。請問哪一種比較方便？
```

## /guomin

```text
當然可以！若有食物過敏或飲食禁忌，請告訴我們。
服務人員會為您推薦合適的餐點。
```

## /tuancan

```text
我們為團體客人（{input:人數}位以上）提供套餐。
菜單與價格請見附件。請至少提前{menu:提前時間=48 小時;一週}訂位。
```

## /waidai

```text
{input:客人姓名} 您好：
感謝您的訂購！大約{menu:分鐘=20;30;45}分鐘後即可到店取餐。
```

## /haoping

```text
{input:客人姓名}，謝謝您的好評！很高興您用餐愉快，期待您再次光臨！
```

## /gongxiu

```text
日期：{input:日期}
本店當天因{menu:原因=店休;整修;包場活動}暫停營業。
敬請見諒。
```

---
https://pineshortcut.com/zh-hant/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
