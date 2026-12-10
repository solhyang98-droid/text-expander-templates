# HR and people

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /firstday

```text
Hi {input:name},
Welcome to [Company]! We are excited to have you join us.
Start date: {input:start date}
Time and place: {input:time and place}
Please bring a photo ID. {input:manager} will meet you when you arrive.
```

## /onboard

```text
Hi {input:name},
To complete your onboarding, please finish the following by {date+7:EEEE, yyyy-MM-dd}:
{textarea:tasks}
Let me know if you have any questions.
```

## /leaveok

```text
Hi {input:name},
Your {menu:leave type=vacation;sick leave;personal leave;parental leave} request from {input:start date} to {input:end date} has been approved.
Please make sure your work is handed over before you go.
```

## /policy

```text
Hi all,
A quick reminder about our {input:policy name} policy:
{textarea:key points}
The full policy is available at {input:link}. Please reach out to HR with any questions.
```

## /timesheet

```text
Hi {input:name}, a friendly reminder to submit your timesheet for {input:period} by {date+1:EEEE, yyyy-MM-dd}. Thank you!
```

## /leaveno

```text
Hi {input:name},
Thank you for your leave request for {input:dates}. Unfortunately, we cannot approve it as submitted because:
{textarea:reason}
Could we find other dates that work? I am happy to talk it through.
```

## /perfreview

```text
Hi {input:name},
Your {menu:review=performance review;probation review;one-year check-in} is scheduled for {input:date and time}.
Please fill in the self-assessment by {date+3:EEEE, yyyy-MM-dd} before we meet.
```

## /newhire

```text
Hi all,
Please join me in welcoming {input:name}, who joins us as {input:role} on {input:start date}. Feel free to say hello!
```

## /offboard

```text
Hi {input:name},
As your last day ({input:last day}) approaches, here is what we need from you:
1) Return your laptop and badge
2) Hand over your work to {input:handover person}
3) Complete the exit survey
Thank you for everything you have contributed.
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
