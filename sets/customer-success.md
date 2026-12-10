# Customer success

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /checkin

```text
Hi {input:name},
It has been {menu:time=a week;two weeks;a month} since your team started using [Company]. How is everything going so far?
If there is anything I can help with, just reply to this message.
```

## /onboardcall

```text
Hi {input:name},
Welcome aboard! I am [Your name], your customer success manager. I would like to schedule a short onboarding call to help your team get set up.
Would {date+2:EEEE} or {date+3:EEEE} work for you?
```

## /renewal

```text
Hi {input:name},
Your {input:plan} subscription renews on {input:renewal date}. No action is needed if you would like to continue.
If you want to change your plan or have questions before then, I am happy to help.
```

## /newfeature

```text
Hi {input:name},
We have just released {input:feature name}:
{textarea:what it does}
You can try it now at {input:link}. I would love to hear what you think.
```

## /bizreview

```text
Hi {input:name},
I would like to set up a {menu:review=quarterly;yearly} review to look at how your team is using [Company] and plan the next steps.
Does {input:date and time} work for you?
```

## /inactive

```text
Hi {input:name},
I noticed your team has not signed in for a while. Is anything getting in the way?
I would be glad to set up a quick call to help you get more out of [Company].
```

## /feedback

```text
Hi {input:name},
We are always working to improve, and your opinion matters. Would you take two minutes to share your feedback?
{input:survey link}
```

## /escalated

```text
Hi {input:name},
Thank you for your patience. I have shared this issue with our {input:team} team and marked it as a priority.
I will update you by {date+1:EEEE, yyyy-MM-dd}, or sooner if we have news.
```

## /sorrytogo

```text
Hi {input:name},
We are sorry to see you go. Your subscription will stay active until {input:end date}.
If you have a moment, could you tell us what we could have done better? Your feedback helps us improve.
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
