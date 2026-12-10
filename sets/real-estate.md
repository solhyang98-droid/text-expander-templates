# Real estate

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /listing

```text
Hello, thank you for contacting [Company].
The property you asked about ({input:property}) is {menu:status=available;under offer;no longer available}.
If you tell me your budget and preferred moving date, I can also suggest similar properties.
```

## /viewing

```text
Please send me two or three dates and times that suit you for a viewing, and I will arrange it with the owner.
```

## /viewok

```text
Hi {input:name}, your viewing is confirmed.
Date: {input:date}
Time: {input:time}
Meeting point: {input:meeting point}
If your plans change, please let me know at least one day before.
```

## /afterview

```text
Hi {input:name}, thank you for coming to the viewing today. If you have more questions or would like to see other properties, just let me know.
```

## /papers

```text
The documents needed depend on the type of contract. I will send you the full list separately. Please bring a photo ID in any case.
```

## /pricecheck

```text
I will ask the owner about the price and get back to you {menu:reply time=later today;tomorrow morning;within two days}.
```

## /signing

```text
Here are the details for signing the contract.
Date: {input:date}
Time: {input:time}
Place: [Company], [Address]
```

## /photos

```text
Would you like more photos of the {menu:part=living room;kitchen;bathroom;outside area;whole property}? I can send them today.
```

## /onsite

```text
I am showing a property right now and cannot answer in detail. I saw your message at {time:HH:mm} and will get back to you as soon as I am finished.
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
