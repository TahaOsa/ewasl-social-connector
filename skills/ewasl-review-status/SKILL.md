---
name: ewasl-review-status
description: Prepare an eligible eWasl post for authenticated website approval or check its saved action receipt. Use for publish or schedule requests, approval status, and interrupted execution recovery.
---

# Review and recover one action

- Check the actual tool list. If `prepare_post` is unavailable, offer a saved
  draft and send the user to [eWasl](https://app.ewasl.com) for publishing.
  If preparation is supported, require the intended content, destinations,
  ordered media and the exact timestamp and zone for scheduling. Use the
  returned authenticated website review link for that exact proposal.
  If eWasl reports that a destination cannot prepare the proposal, describe
  the restriction and keep the draft available. Ask before changing any
  destination.
- Website approval is required. A chat message or an interactive control that
  merely opens the link cannot approve a proposal. If the host exposes
  `get_action_status`, look up the same proposal and workspace after approval,
  expiry or a lost response. Proceed with an already requested publication
  only when the server confirms approval for the exact proposal and
  `commit_post` is available. Re-preview changes to the content or settings.
- Report the saved receipt per destination. “Queued” or “scheduled” signals
  later execution. Report partial, failed and verification-required outcomes
  with their recovery step. Keep the same proposal or post ID for recovery.
  A missing response does not authorize a second publication.

## العربية

اعرض رابط المراجعة الموثّق للإجراء المحدد. بعد موافقة المستخدم داخل موقع
eWasl، تحقّق من حالة الطلب نفسه. وضّح لكل حساب إن كان منشوراً، مجدولاً،
ناجحاً جزئياً، فاشلاً، أو يحتاج إلى تحقّق.
