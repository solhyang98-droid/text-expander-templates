# Salon and beauty

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /appt

```text
Hi {input:client name}, your appointment at [Company] is confirmed.
Service: {input:service}
Date: {input:date}
Time: {input:time}
```

## /remind

```text
Hi {input:client name}, this is a reminder of your appointment tomorrow, {date+1:EEEE, yyyy-MM-dd}, at {input:time}.
If you need to change it, please let us know today.
```

## /moveappt

```text
Hi {input:client name}, your appointment has been moved.
New date: {input:new date}
New time: {input:new time}
```

## /cancelrule

```text
You can cancel or change an appointment free of charge up to {menu:notice=24;48} hours before it starts. Please call [Phone] or reply to this message.
```

## /noshow

```text
Hi {input:client name}, we missed you at your appointment today. Would you like to book a new time? Reply to this message or call [Phone].
```

## /prices

```text
Thank you for asking. Our current price list is at [Website]. The final price can depend on {menu:depends on=hair length;the time needed;the products used}, and we always confirm it with you before we start.
```

## /firstvisit

```text
We look forward to your first visit to [Company]. Please arrive {menu:minutes=5;10;15} minutes early so we can talk about what you would like.
Address: [Address]
```

## /aftercare

```text
Thank you for visiting us today, {input:client name}. For the best result: {textarea:care advice}
If you have any questions, just reply to this message.
```

## /waitlist

```text
That time is already taken, but I have added you to the waiting list for {input:date}. I will message you right away if a place opens up.
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
