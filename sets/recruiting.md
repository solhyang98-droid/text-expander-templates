# Recruiting

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /outreach

```text
Hi {input:name},
I came across your profile and your experience in {input:field} stood out. We are hiring a {input:role} at [Company], and I think you could be a great fit.
Would you be open to a short call {menu:time=this week;next week}?
```

## /applied

```text
Hi {input:name},
Thank you for applying for the {input:role} position at [Company]. We have received your application and will be in touch by {date+14:yyyy-MM-dd}.
```

## /interview

```text
Hi {input:name},
We would like to invite you to an interview for the {input:role} position.
Date and time: {input:date and time}
Format: {menu:format=video call;phone call;in person}
Location or link: {input:location or link}
Please confirm by {date+2:EEEE, yyyy-MM-dd}.
```

## /decline

```text
Hi {input:name},
Thank you for your interest in the {input:role} position and for the time you spent with us. After careful consideration, we have decided to move forward with other candidates.
We appreciate your interest in [Company] and wish you every success.
```

## /offer

```text
Hi {input:name},
I am happy to let you know that we would like to offer you the {input:role} position. The offer letter is attached.
Please review it and let me know your decision by {date+5:EEEE, yyyy-MM-dd}. I am glad to answer any questions.
```

## /offerfollow

```text
Hi {input:name},
I wanted to follow up on the offer we sent on {input:date sent}. Do you have any questions I can help with before you decide?
```

## /nextround

```text
Hi {input:name},
Thank you for interviewing with us. We would like to invite you to the next step: {input:next step}.
Please send a few times that work for you {menu:when=this week;next week}.
```

## /afterinterview

```text
Hi {input:name}, thank you for taking the time to speak with us today. We will share an update by {date+7:EEEE, yyyy-MM-dd}.
```

## /newtime

```text
Hi {input:name}, I am sorry, we need to move your interview. Would {input:new date and time} work for you?
```

## /references

```text
Hi {input:name},
As a next step, could you send the names and contact details of {menu:count=two;three} professional references? Please let them know they may hear from us.
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
