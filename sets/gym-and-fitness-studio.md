# Gym and fitness studio

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /trialok

```text
Hi {input:name},
Your trial {menu:session=class;gym visit;personal training session} is booked!
Date: {input:date}
Time: {input:time}
Please bring water, a towel and comfortable clothes, and arrive 10 minutes early to sign in.
```

## /classbooked

```text
Hi {input:name}, you are booked into {input:class name} on {input:date} at {input:time}.
If you cannot make it, please cancel at least {menu:hours=2;12;24} hours before so someone on the waitlist can join.
```

## /classchange

```text
Hi {input:name},
Please note a change to {input:class name} on {input:date}:
{menu:change=New time;New instructor;New room;Class canceled}: {input:details}
We are sorry for any inconvenience.
```

## /memrenew

```text
Hi {input:name},
Your {input:membership type} membership ends on {input:end date}.
To keep training without a break, you can renew {menu:how=at the front desk;online;by replying to this message}. Let us know if you have any questions.
```

## /newmember

```text
Hi {input:name},
Welcome to [Company]! Your membership starts on {input:start date}, and your member number is {input:member number}.
If you would like a tour of the equipment, just ask any staff member.
```

## /gymhours

```text
[Company] is open:
Weekdays: {input:weekday hours}
Weekends: {input:weekend hours}
Holiday hours may differ.
Address: [Address]
```

## /classfull

```text
Hi {input:name}, {input:class name} on {input:date} is full. We have added you to the waitlist and will message you if a spot opens up.
```

## /memhold

```text
Hi {input:name},
Your membership is on hold from {input:start date} to {input:end date} and will restart on {input:restart date}.
We look forward to seeing you back!
```

## /missedyou

```text
Hi {input:name},
We have not seen you at [Company] for a while and wanted to check in. Is there anything we can do to help you get back into your routine?
Here is our current class schedule: {input:link}
```

## /ptfirst

```text
Hi {input:name},
Thank you for your interest in personal training. Your first session with {input:trainer name} is on {input:date and time}.
Please fill in the short goals form before you arrive: {input:link}
```

## /gymclosed

```text
[Company] will be closed on {input:date} for {menu:reason=a public holiday;equipment maintenance;a private event}.
We are sorry for the inconvenience and look forward to seeing you again soon.
```

---
Use this set in one click: https://pineshortcut.com/en/templates/fitness?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
