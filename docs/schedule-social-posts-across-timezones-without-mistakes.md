# How to Schedule Social Posts Across Time Zones Without Getting the Hour Wrong

You are in one city, your audience is in another, and the post has to go live at 9 a.m. their time. Most scheduling mistakes come from one of three things: a missing time zone, a clock change, or an AI assistant that guessed.

Here is how to avoid all three.

---

## Which time zone applies where

| Where you schedule | How the time is read |
|---|---|
| **Web workbench** | Your browser's time zone, shown next to the time picker |
| **REST API and CLI** | The offset you write in the time itself |
| **AI agent** | The city or time zone you name. If you name none, your workspace time zone |
| **Posting queue** | The time zone you chose for that account's weekly slots |

If you travel, check the time zone shown in the workbench before you schedule. It follows your computer.

---

## Write times with an offset

The API only accepts times that say which zone they belong to. `2027-02-10T09:00:00` is rejected because it could mean anything. These three are the same moment, and all of them work:

```text
2027-02-10T09:00:00-05:00   New York
2027-02-10T14:00:00Z        UTC
2027-02-10T22:00:00+08:00   Singapore
```

The time must also be in the future, and no more than a year ahead.

---

## Watch the clock changes

New York and London don't change their clocks on the same day. In 2027 the US moves forward on [March 14](https://www.timeanddate.com/time/change/usa/new-york?year=2027), and the UK and the EU on March 28. For two weeks, the usual gap between them is an hour shorter.

| 9 a.m. local time in | Until March 13 | March 14–27 | From March 28 |
|---|---|---|---|
| **New York** | 14:00 UTC | 13:00 UTC | 13:00 UTC |
| **London** | 09:00 UTC | 09:00 UTC | 08:00 UTC |
| **Tokyo** | 00:00 UTC | 00:00 UTC | 00:00 UTC |

So don't copy an offset from last month's script. Let the code work it out from the city:

```python
from datetime import datetime
from zoneinfo import ZoneInfo

when = datetime(2027, 3, 16, 9, 0, tzinfo=ZoneInfo("America/New_York"))
print(when.isoformat())   # 2027-03-16T09:00:00-04:00
```

---

## Ask an AI agent to schedule

Name the city, and ask the agent to repeat the time back before it schedules:

```text
Prepare this video for my YouTube and LinkedIn accounts.
Publish at 9:00 a.m. New York time on Tuesday, March 16, 2027.
Run a dry run first. Show me the time in New York, in UTC and in my own time zone.
Don't schedule until I say yes.
```

A dry run checks the post and doesn't schedule anything. If the agent can't find your time zone, it should ask instead of assuming.

To reach several regions, create one post per region with its own time. One post has one publishing time for all its accounts.

---

## Use the queue when the exact minute doesn't matter

Set weekly slots for an account, such as Monday and Thursday at 9 a.m. New York time. Then add posts to the queue and each account takes its own next free slot. You never type a time, so there is nothing to convert.

---

## If the time is wrong

You can move or cancel a post as long as publishing hasn't started. Once it has, the request is refused, because part of the post may already be public. Check your calendar the evening before a big launch, not five minutes before.

The Free plan holds up to five scheduled posts at a time. Paid plans have no such cap.

---

## Common mistakes

- **Writing "EST" all year.** New York is on EDT from March to November. Name the city instead.
- **Assuming a dry run booked the slot.** It only checks. You still need to confirm.
- **Trusting "tomorrow morning".** Near midnight, your tomorrow and your audience's may be different days. Give the date.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [Retry or reschedule a post](https://app.xingyuzhitong.com/guides/retry-failed-social-posts-reschedule-webhooks-api) · [CLI and REST API examples](https://app.xingyuzhitong.com/guides/single-file-cli-rest-api-social-scheduling) · [Pricing](https://app.xingyuzhitong.com/pricing)
