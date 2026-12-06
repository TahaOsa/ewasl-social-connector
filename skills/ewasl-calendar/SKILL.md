---
name: ewasl-calendar
description: Show scheduled eWasl posts for a selected workspace and date range. Use for calendar review, publishing plans, or a question about when a post is due.
---

# Read the calendar

- Resolve the user's workspace and time zone. Convert phrases such as “tomorrow”
  to local dates. If the time zone would change the answer and is unknown,
  ask the user to specify it.
- Use `list_posts` with `status: SCHEDULED`, `scheduledFrom`, `scheduledTo`,
  and `timezone`. Use an exclusive end and timestamps with offsets. Prefer
  `show_calendar` for a card only if the host exposes it and its inputs cover
  the requested dates. Keep the same workspace, range and filters on later
  pages.
- Return date, time zone, status and destination names where available. An
  empty result means no visible scheduled posts in that range. Report a
  service error separately and keep all calendar reads side-effect free.

## العربية

اعرض المنشورات المجدولة في مساحة العمل حسب التاريخ والمنطقة الزمنية. وضّح
الفترة المطلوبة، وفرّق بين تقويم فارغ وتعذّر تحميل التقويم.
