# Customer support

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /greet

```text
Hi {input:customer name}, thank you for contacting [Company]. I am looking into this now and will get back to you shortly.
```

## /shipped

```text
Hi {input:customer name}, your order has shipped today.
Carrier: {input:carrier}
Tracking number: {input:tracking number}
```

## /delay

```text
Hi {input:customer name}, I am sorry, your order is taking longer than expected.
Reason: {menu:reason=a supplier delay;a high number of orders;extra production time}
We expect to ship it by {date+3:EEEE, yyyy-MM-dd}. I will send the tracking number as soon as it ships.
```

## /refund

```text
Your refund has been approved.
Order number: {input:order number}
The money goes back to your original payment method within {menu:refund time=1 to 2;3 to 5;5 to 10} business days.
```

## /moreinfo

```text
To look into this, I need a little more information:
1) Your order number or account email
2) What you expected to happen and what happened instead
3) A screenshot, if you have one
```

## /return

```text
Your return request has been received.
Order number: {input:order number}
Reason: {menu:reason=wrong size;wrong color;damaged item;wrong item sent}
Please reply with a photo of the item and I will send the return instructions.
```

## /outofstock

```text
The item you asked about ({input:item}) is out of stock right now. I am sorry for the trouble.
I will let you know as soon as it is available again.
```

## /thanks

```text
Hi {input:customer name}, thank you for taking the time to leave a review. It means a lot to our team.
```

## /closed

```text
Our support desk is closed for today.
We answer messages in the order they arrive and will reply {menu:reply time=tomorrow morning;on the next business day}.
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
