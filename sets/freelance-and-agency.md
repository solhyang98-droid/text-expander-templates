# Freelance and agency

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /inquiry

```text
Hi {input:name}, thank you for your message. I would be glad to help with {input:project}.
To prepare a quote, could you tell me the deadline, the budget range and where the work will be used?
```

## /estimate

```text
Hi {input:name}, here is my quote.
Work: {input:scope of work}
Price: {input:price}
Delivery: {input:delivery date}
This quote is valid until {date+14:yyyy-MM-dd}.
```

## /kickoff

```text
Hi {input:name}, thank you for confirming. I will start on {input:start date} and send the first draft by {input:draft date}.
To begin, I need: {textarea:what I need}
```

## /draft

```text
Hi {input:name}, the {menu:version=first draft;revised draft;final version} is ready: {input:link}
Please send your comments by {date+3:EEEE, yyyy-MM-dd} so we stay on schedule.
```

## /bill

```text
Hi {input:name}, invoice {input:invoice number} for {input:project} is attached.
Amount: {input:amount}
Payment is due by {date+14:yyyy-MM-dd}. Thank you for working with me.
```

## /revision

```text
Thank you for the comments. The quote includes {menu:rounds=one round;two rounds;three rounds} of revisions. I will send the updated version by {input:date}.
```

## /extra

```text
The change you asked for is outside the agreed scope. I can do it for an additional {input:extra price}, and it would add {input:extra time} to the schedule. Shall I go ahead?
```

## /busy

```text
Thank you for thinking of me. I am fully booked until {input:date}. If your schedule allows, I would be glad to start after that.
```

## /sign

```text
Best regards,
[Your name]
[Company]
[Email] | [Phone]
[Website]
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
