# Sales and scheduling

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /intro

```text
Hi {input:name}, thank you for your interest in [Company]. I would be glad to show you how it works.
Would a short call on {date+2:EEEE} or {date+3:EEEE} suit you?
```

## /quote

```text
Hi {input:name}, here is the quote you asked for.
Item: {input:item}
Price: {input:price}
This quote is valid until {date+14:yyyy-MM-dd}.
```

## /followup

```text
Hi {input:name}, I wanted to follow up on the quote I sent on {input:date sent}. Do you have any questions I can help with?
```

## /meeting

```text
Hi {input:name}, this confirms our meeting.
Date: {input:date}
Time: {input:time}
Place or link: {input:place or link}
```

## /resched

```text
Hi {input:name}, I am sorry, I need to move our meeting. Would {input:new date and time} work for you?
```

## /recap

```text
Hi {input:name}, thank you for your time today. Here is a short summary of what we agreed:
{cursor}
```

## /invoice

```text
Hi {input:name}, invoice {input:invoice number} is attached. The amount is {input:amount} and payment is due by {date+30:yyyy-MM-dd}.
```

## /reminder

```text
Hi {input:name}, a friendly reminder that invoice {input:invoice number} was due on {input:due date}. Please let me know if you need another copy.
```

## /away

```text
Thank you for your message. I am out of the office until {input:return date} and will reply when I am back.
For urgent matters, please contact {input:contact}.
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
