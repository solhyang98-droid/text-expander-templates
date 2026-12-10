# Nonprofit and fundraising

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /donthanks

```text
Dear {input:donor name},
Thank you for your generous gift of {input:amount} to [Company]. Your support helps us {input:what the gift supports}.
We are truly grateful to have you with us.
```

## /receipt

```text
Dear {input:donor name},
Your donation receipt for {input:amount}, received on {input:date received}, is attached. Please keep it for your records.
If any details are incorrect, just reply to this message and we will correct it.
```

## /volshift

```text
Hi {input:volunteer name},
Thank you for signing up to volunteer! Here are your shift details:
Event: {input:event}
Date: {input:date}
Time: {input:time}
Place: {input:place}
Please let us know if you can no longer make it.
```

## /volremind

```text
Hi {input:volunteer name}, a quick reminder about your volunteer shift tomorrow, {date+1:EEEE, yyyy-MM-dd}, at {input:time}. Please check in with {input:contact person} when you arrive. Thank you!
```

## /eventinvite

```text
Dear {input:name},
You are warmly invited to {input:event name} on {input:date} at {input:place}.
{textarea:about the event}
Please RSVP by {date+7:EEEE, yyyy-MM-dd}.
```

## /monthlythanks

```text
Dear {input:donor name},
Thank you for setting up a monthly gift of {input:amount}. Regular support like yours helps us plan ahead.
You can change or stop your gift at any time by replying to this message.
```

## /impact

```text
Dear {input:donor name},
Here is a short update on what your support made possible {menu:period=this month;this quarter;this year}:
{textarea:highlights}
Thank you for being part of this work.
```

## /volthanks

```text
Hi {input:volunteer name},
Thank you for giving your time at {input:event} on {input:date}. Your help made a real difference.
We hope to see you again soon!
```

## /inkind

```text
Dear {input:donor name},
Thank you for donating {input:items}. We received them on {date:yyyy-MM-dd}, and they will go to {input:program}.
We are grateful for your kindness.
```

## /giftchange

```text
Dear {input:donor name},
We have updated your recurring gift as you asked.
New amount: {input:new amount}
Starting from: {input:start date}
Thank you for your continued support.
```

## /sponsor

```text
Dear {input:name},
I am reaching out from [Company] about {input:event or program}. We are looking for partners to help {input:goal}.
Would you be open to a short call {menu:time=this week;next week} to talk about how we could work together?
```

---
Use this set in one click: https://pineshortcut.com/en/templates/nonprofit?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
