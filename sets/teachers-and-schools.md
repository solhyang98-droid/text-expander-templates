# Teachers and schools

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /welcome

```text
Dear parents and guardians,
Welcome to {input:class name}! I am looking forward to a great year with your child.
The best way to reach me is [Email]. I usually reply within one school day.
```

## /absence

```text
Dear {input:parent name},
{input:student name} was not in class today ({date:EEEE, yyyy-MM-dd}). Could you let me know the reason so I can update the attendance record?
If your child is unwell, I hope they feel better soon.
```

## /conference

```text
Dear {input:parent name},
I would like to meet with you to talk about {input:student name}'s progress.
Could you join me {menu:format=in person at school;by phone;by video call} on {input:date and time}? If that time does not work, please suggest another.
```

## /reportcard

```text
Dear parents and guardians,
Report cards for {input:term} are {menu:delivery=coming home with students today;now available online}.
If you have any questions, please reply to this message and we can find a time to talk.
```

## /supplies

```text
Reminder: on {date+1:EEEE}, students will need the following for {input:activity}:
{textarea:supplies}
Thank you for your help.
```

## /fieldtrip

```text
Dear parents and guardians,
Our class is going on a field trip to {input:place} on {input:date}.
Please sign and return the permission form by {date+5:EEEE, yyyy-MM-dd}.
```

## /missingwork

```text
Dear {input:parent name},
{input:student name} has not yet handed in {input:assignment}, which was due on {input:due date}.
It can still be turned in by {date+3:EEEE, yyyy-MM-dd}. Please let me know if there is anything I can do to help.
```

## /goodnews

```text
Dear {input:parent name},
I wanted to share some good news about {input:student name}:
{textarea:what happened}
Please let them know how proud I am.
```

## /concern

```text
Dear {input:parent name},
I am reaching out about {input:student name}. Lately I have noticed the following:
{textarea:what you noticed}
I would value your thoughts. Could we talk this week?
```

## /gotit

```text
Thank you for your message. I am teaching right now and will reply {menu:reply time=after school today;by the end of tomorrow}.
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
