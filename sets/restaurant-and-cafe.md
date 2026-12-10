# Restaurant and café

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /table

```text
Hi {input:guest name}, your table at [Company] is booked.
Date: {input:date}
Time: {input:time}
Guests: {input:number of guests}
If your plans change, please call us at [Phone].
```

## /openhours

```text
[Company] is open {input:opening days}, from {input:opening time} to {input:closing time}.
Address: [Address]
Phone: [Phone]
```

## /fullhouse

```text
Thank you for your request. I am sorry, we are fully booked at that time.
We still have a table at {input:other time}. Would you like me to reserve it for you?
```

## /allergy

```text
Thank you for telling us about the {input:allergy or diet}. I have passed this on to the kitchen.
Please remind your server when you arrive so we can take good care of you.
```

## /pickup

```text
Hi {input:name}, your order is confirmed and will be ready for pickup at {input:pickup time}.
Pickup address: [Address]
```

## /group

```text
Thank you for your group booking request. To prepare an offer, please tell us:
1) The date and time
2) The number of guests
3) Any dietary needs
```

## /latetable

```text
Hi {input:guest name}, we hold your table for {menu:holding time=10;15;20} minutes after the booked time. If you are running late, please call us at [Phone].
```

## /menulink

```text
You can see our current menu at [Website]. If you have a question about a dish, I am happy to help.
```

## /guestthanks

```text
Hi {input:guest name}, thank you for visiting [Company] and for your kind review. We hope to welcome you again soon.
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
