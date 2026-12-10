# 接案與工作室

## /tian

```text
{input:客戶姓名} 您好：
感謝您的詢問。附件是「{input:專案}」的提案，包含工作範圍、時程與費用。
確認後我可以在{date+7:yyyy年M月d日}開始進行。
```

## /qingkuan

```text
{input:客戶姓名} 您好：
附件為本次的請款單。
請款單編號：{input:請款單編號}
金額：{input:金額}
付款期限：{date+14:yyyy年M月d日}。匯款帳戶資料請見請款單。
```

## /cuikuan

```text
{input:客戶姓名} 您好：
編號{input:請款單編號}的請款單（付款期限：{input:付款期限}）目前尚未收到款項。
麻煩您於近日安排付款。若已付款，請忽略此訊息。
```

## /jiaojian

```text
{input:客戶姓名} 您好：
「{input:專案}」的成果已完成：
{input:連結}
報價包含{menu:修改次數=一次修改;兩次修改}。期待您的回饋。
```

## /jindu

```text
{input:客戶姓名} 您好：
「{input:專案}」的進度更新：
- 已完成：{textarea:已完成}
- 下一步：{input:下一步}
目前依計畫進行，預計如期交件（{input:交件日期}）。
```

## /xuqiu

```text
為了提供準確的報價，請告訴我：
1）具體需要做什麼、用途為何
2）希望的交件時間
3）大致預算
4）幾個您喜歡的參考範例
```

## /ewai

```text
這項需求超出原先約定的工作範圍。我很樂意協助，需另外收費{input:金額}，交件時間延後{input:天數}天。請問可以嗎？
```

## /waichu

```text
感謝您的來信。我在{input:返回日期}前不在辦公室，回來後會盡快回覆您。
如有急事，請來電：[電話]
```

## /xiexie

```text
{input:客戶姓名} 您好：
感謝您在「{input:專案}」的愉快合作！如果您滿意，歡迎將我推薦給身邊的朋友。
```

---
https://pineshortcut.com/zh-hant/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
