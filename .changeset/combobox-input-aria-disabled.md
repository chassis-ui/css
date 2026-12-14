---
'@chassis-ui/css': patch
---

Combobox no longer sets `aria-disabled` on the toggle of an input trigger, a wrapper without a role where the attribute is not allowed. The disabled input carries the state; a button trigger keeps `aria-disabled="true"`.
