---
name: ewasl-draft-repurpose
description: Write, adapt, or save an unpublished eWasl draft with selected destinations and media. Use for new captions, rewriting an existing post, or repurposing user-provided material.
---

# Write and save a draft

- Reply in the requested language, preserving names, factual claims and
  published quotations. For repurposing, read a permitted source with
  `get_post` or use the text the user supplied. Produce a new version in
  conversation. Confirm the intended workspace, destination IDs and media
  order when they are unclear.
- Use `create_draft` only when the user asks to save. Pass the workspace,
  permitted account IDs, caption, authorized media URLs when wanted, and a
  new UUID v4 as `operationId`. An interrupted save uses that same ID and
  identical inputs on retry. A changed proposal gets a new ID.
- Describe a returned draft ID as “saved as draft”. If saving is denied,
  keep the draft text in the conversation so the user can copy or revise it.
  If publication is requested, use the host's verified approval workflow
  or direct the user to eWasl to review it.

## العربية

أعد الصياغة باللغة التي اختارها المستخدم مع حفظ الحقائق والأسماء. عند طلب
الحفظ، اعرض رقم المسودة وحالتها بوضوح. أعد استخدام معرّف العملية نفسه
والبيانات نفسها إذا انقطع طلب الحفظ.
