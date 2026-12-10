# IT help desk

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /ticket

```text
Hi {input:name}, your request has been received (ticket {input:ticket number}).
We will reply {menu:reply time=within 4 hours;within one business day;within two business days}.
```

## /repro

```text
Hi {input:name}, to find the cause, please send the following:
1) Your operating system and the app version
2) The steps that lead to the problem
3) A screenshot or the exact error message
```

## /outage

```text
[Service notice] Since {time:HH:mm} on {date:yyyy-MM-dd}, {input:service} has not been working properly.
We are looking into the cause and will post the next update {menu:next update=in 30 minutes;in one hour;when it is fixed}.
```

## /restored

```text
[Resolved] {input:service} has been working normally since {time:HH:mm}.
Cause: {textarea:cause}
We are sorry for the trouble.
```

## /maint

```text
[Maintenance] Planned maintenance takes place on {date+1:EEEE, yyyy-MM-dd} from {input:start time} to {input:end time}.
During this time {input:what is affected} will not be available.
```

## /password

```text
We cannot see your password, so we cannot change it for you.
Please use the password reset link on the sign-in page to set a new one.
```

## /closing

```text
This request looks resolved, so we will close the ticket on {date+3:yyyy-MM-dd}.
If the problem comes back before then, just reply to this message.
```

## /review

```text
{menu:type=Suggestion;Question;Must fix}: {cursor}
```

## /standup

```text
{date:yyyy-MM-dd} ({weekday}) stand-up
- Yesterday: {textarea:yesterday}
- Today: {textarea:today}
- Blocked by: {input:blocked by=nothing}
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
