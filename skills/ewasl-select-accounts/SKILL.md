---
name: ewasl-select-accounts
description: Resolve an eWasl workspace, brand, or social destination for browsing or drafting. Use when an account name is ambiguous or the user asks which destinations are available.
---

# Select a workspace and accounts

- Use `list_workspaces` to resolve the requested workspace. If multiple permitted
  workspaces match, ask the user which one they mean. Pass its `workspaceId` to
  later tools and keep it fixed. Resolve a requested brand using `list_brands`
  if that tool is available.
- Use `list_connections` in that workspace. Inspect further pages when needed
  before concluding an account is absent. Match the platform and handle or
  name. Pick only eWasl account IDs returned in this workspace. If a requested
  brand assignment or account cannot be established, offer the permitted
  choices and ask the user to select one.
- Explain a permission error as access denied and a timeout as unavailable.
  Distinguish available stored credentials, a reconnect request, and verified
  provider delivery. Follow a returned reconnection link only when it applies
  to the capability the user requested.

## العربية

حدّد مساحة العمل، ثم اعرض الحسابات المسموح بها داخلها. عند تشابه الأسماء
اطلب اختيار الحساب بذكر المنصة والمعرّف. أعد الاتصال فقط إذا كان ذلك يحل
المشكلة المتعلقة بالإجراء المطلوب.
