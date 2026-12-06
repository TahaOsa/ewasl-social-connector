---
name: ewasl-analytics
description: Explain eWasl organic performance with filters, freshness, and coverage. Use for post analytics, workspace summaries, or comparisons over time.
---

# Report measured analytics

- Confirm the workspace and time window. When asked about one post, resolve
  the exact permitted post ID using `get_post` if needed and pass it to
  `get_performance`. Check that all returned rows belong to that post. An
  unexpected row makes that result unusable until the filter is confirmed.
- Preserve workspace, post, platform, date and time zone filters on each page.
  Use `get_analytics_overview` for a lifetime workspace overview. For comparisons,
  keep the measured metric and date windows comparable.
- Report a measured zero as zero. Use “unavailable” for null measurements and
  “partial coverage” when only some destinations are measured. Include provider
  measurement time when returned. A fetch timestamp alone does not prove that
  provider metrics are fresh.

## العربية

اطلب بيانات المنشور المحدد ضمن مساحة العمل والفترة المختارتين. اذكر الصفر
عندما يكون مقاساً، واستخدم «غير متاح» للقياس المفقود و«تغطية جزئية» عند
غياب نتائج بعض الحسابات.
