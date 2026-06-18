# Oracle Fusion Expenses — Forcing Null Default on the Template Field via Page Composer

> **Module:** Oracle Fusion Expenses
> **Tool:** Page Composer
> **Sandbox:** XX_EXPENSES
> **Layer:** Site
> **Published by:** leandro.cavalheiro

---

## Background

Oracle Fusion Expenses **requires a default Expense Template to be configured for every user**. This is intentional system behavior — Templates drive expense type rules, policy validations, and approval routing. Oracle's standard UX pre-fills the Template field to reduce friction during expense entry.

This project documents an unusual client request that ran counter to that design: **force the Template field to always render as blank**, so users must make a conscious selection every time they create an expense item.

---

## Business Problem

On the **Create Expense Item** screen, the Template field was rendering with a pre-filled default value (e.g., "VENDAS"). Users were submitting expenses without verifying the template, causing incorrect categorization, approval failures, and rework.

Since Oracle enforces a system-level default for this field, there is no standard functional configuration to disable it at the UI level. The solution required a **Site-level override via Page Composer**, targeting the ADF component binding directly.

---

## Solution

Using Page Composer in Sandbox mode, the `Value` property of the `ExpenseTemplateId` component was cleared — overriding the system default with a null render on every page load.

**Target binding:**
```el
#{bindings.ExpenseTemplateId.inputValue}
```

**Override:** Value property cleared (empty), forcing the component to initialize with no pre-selected value.

---

## Implementation Steps

1. Go to **Tools → Sandboxes** and activate a sandbox with the **User Interface** layer (`XX_EXPENSES`).
2. Navigate to **Expenses → Create Expense Item**.
3. Open **Tools → Edit Pages → Edit Layer: Site**.
4. Click **Select** in Page Composer toolbar, then click the **Template** field.
5. In the property panel, find the **Value** property showing `#{bindings.ExpenseTemplateId.inputValue}`.
6. Click the dropdown → **Expression Builder** → delete the expression → **OK**.
7. Close Page Composer and validate: Template field should now be blank.
8. Publish the sandbox via **Tools → Sandboxes → Published Sandboxes**.

> ⚠️ Do **not** modify the `Visible` property. It contains a multi-condition EL expression controlling field visibility based on read-only state, audit mode, and expense type. Leave it unchanged.

---

## Before vs. After

| State | Template Field Behavior |
|---|---|
| Before | Pre-filled with system default (e.g., "VENDAS") |
| After | Blank — user must select manually |

---

## Properties Reference

| Property | Original Value | Override |
|---|---|---|
| `Value` | `#{bindings.ExpenseTemplateId.inputValue}` | *(cleared / null)* |
| `Visible` | Complex EL expression | **Unchanged** |
| `Unselected Label` | *(default)* | **Unchanged** |

---

## Sandbox Details

```
Sandbox Name : XX_EXPENSES
Context      : Site
Published On : 24/08/2020
Published By : leandro.cavalheiro
```

---

## Related Projects

| Repository | Description |
|---|---|
| [oracle-fusion-ap-access-control](https://github.com/Lwcavalheiro/oracle-fusion-ap-access-control) | AP access control via Page Composer + Job Roles |
| [oracle-approvals-prepayment-skip-rule](https://github.com/Lwcavalheiro/oracle-approvals-prepayment-skip-rule) | BPM workflow skip rule for prepayment handling |
| [oracle-ebs-concurrent-monitor](https://github.com/Lwcavalheiro/oracle-ebs-concurrent-monitor) | EBS R12 concurrent program monitoring system |

---

**Tags:** `oracle-fusion` `expenses` `page-composer` `expression-language` `sandbox` `ui-customization` `oracle-cloud`
