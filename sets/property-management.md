# Property management

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /moveinfo

```text
Hi {input:tenant name},
Welcome to {input:property}! Here are the details for your move-in on {input:move-in date}:
Keys: {menu:keys=pick up at the office;in the lockbox;handed over at the unit}
Parking: {input:parking}
Please take photos of the unit on move-in day and send us any issues within {menu:days=3;5;7} days.
```

## /repairok

```text
Hi {input:tenant name},
Thank you for reporting the problem with {input:issue} in unit {input:unit}. We have logged your request and will contact you by {date+1:EEEE, yyyy-MM-dd} to arrange a time for the repair.
If it gets worse, especially with water, gas or electricity, please call [Phone] right away.
```

## /rentdue

```text
Hi {input:tenant name}, a friendly reminder that rent for {input:month} is due on {input:due date}.
Amount: {input:amount}
If you have already paid, please ignore this message. Thank you!
```

## /leaserenew

```text
Hi {input:tenant name},
Your lease for {input:property} ends on {input:lease end date}, and we would be glad to have you stay.
Please let us know by {date+14:yyyy-MM-dd} whether you would like to renew, and we will send you the renewal terms.
```

## /entrynotice

```text
Hi {input:tenant name},
We need to enter unit {input:unit} for {menu:reason=a scheduled repair;a routine inspection;a smoke alarm check;pest control}.
Date: {input:date}
Time window: {input:time window}
You do not need to be home. If this time does not work for you, please reply and we will find another.
```

## /repairdone

```text
Hi {input:tenant name}, the repair for {input:issue} was completed on {date:yyyy-MM-dd}. If anything is still not working, please reply to this message and we will take another look.
```

## /rentlate

```text
Hi {input:tenant name},
Our records show that rent for {input:month} ({input:amount}) has not been received yet.
Could you let us know when we can expect payment? If you have already paid, please send the payment details so we can update our records.
```

## /moveout

```text
Hi {input:tenant name},
Here is the checklist for your move-out on {input:move-out date}:
1) Remove all belongings and clean the unit
2) Return all keys and access cards
3) Send us your forwarding address
We will also schedule a final walk-through with you. Please reply with a time that suits you.
```

## /shutoff

```text
Dear residents,
The {menu:service=water;electricity;gas;elevator;internet} will be off on {input:date} from {input:start time} to {input:end time} for {input:reason}.
We are sorry for the inconvenience. Questions: [Phone]
```

## /afterhours

```text
Thank you for your message. Our office is closed right now, and we will reply {menu:reply time=tomorrow morning;on the next business day}.
For a fire or a gas smell, call your local emergency number first. For urgent repairs such as flooding, please call [Phone].
```

## /unitavail

```text
Hi {input:name}, thank you for your interest in {input:property}.
The unit is available from {input:available date}. Rent: {input:rent} per month.
Would you like to schedule a viewing? Please send two or three times that suit you.
```

---
Use this set in one click: https://pineshortcut.com/en/templates/property-manager?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
