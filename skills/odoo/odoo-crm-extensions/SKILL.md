---
name: odoo-crm-extensions
description: >
  Patterns for extending crm.lead and building CRM-adjacent workflows in Odoo 18.
  Covers: field extensions on crm.lead, approval checklist workflows (subprocess chains),
  stage-triggered actions, website lead capture, duplicate detection by company,
  and Zoho/external CRM field migration. Use when building custom lead qualification
  flows, approval subprocesses on leads, or external form → CRM lead pipelines.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
  globs: "**/{crm,lead,checklist,pipeline}*.{py,xml}"
---
# Odoo CRM Extensions

## Quick Reference

| Pattern | File | When to Use |
|---------|------|-------------|
| Extend crm.lead fields | this file | Adding custom fields to leads |
| Approval checklist workflow | `docs/approval-checklist-pattern.md` | Multi-stage approval on a lead |
| Stage-triggered on_write | this file | Auto-action when lead reaches stage |
| Website lead capture | `docs/website-lead-form.md` | Public form → crm.lead |
| Duplicate detection | this file | Prevent duplicate leads by company |

## 1. Extending crm.lead

Always inherit `crm.lead`; never create standalone lead-like models.

```python
class CrmLeadExtension(models.Model):
    _inherit = 'crm.lead'

    # Group related fields with tracking=True for chatter
    x_contract_number = fields.Char(string='Contract #', tracking=True)
    x_delivery_date   = fields.Date(string='Delivery Date', tracking=True)
    x_payment_plan    = fields.Selection([
        ('one_time', 'One-time'), ('installments', 'Installments'), ('subscription', 'Subscription')
    ], string='Payment Plan', tracking=True)
    x_assigned_user   = fields.Many2one('res.users', string='Assigned User')
    x_notes           = fields.Text(string='Internal Notes')

    # Computed status from subprocess lines (see approval checklist pattern)
    x_subprocess_status = fields.Selection([
        ('pending', 'Pending'), ('approved', 'Approved'), ('blocked', 'Blocked')
    ], compute='_compute_subprocess_status', store=True)

    @api.depends('x_checklist_line_ids.state')
    def _compute_subprocess_status(self):
        for lead in self:
            lines = lead.x_checklist_line_ids
            if not lines:
                lead.x_subprocess_status = 'pending'
            elif all(l.state == 'approved' for l in lines):
                lead.x_subprocess_status = 'approved'
            elif any(l.state == 'blocked' for l in lines):
                lead.x_subprocess_status = 'blocked'
            else:
                lead.x_subprocess_status = 'pending'
```

## 2. Approval Checklist Subprocess (Config + Lines)

Config model defines subprocess types; Lines track per-lead progress.

```python
class CrmSubprocessConfig(models.Model):
    _name = 'crm.subprocess.config'
    _description = 'CRM Subprocess Configuration'
    _order = 'sequence, id'

    name     = fields.Char(required=True)
    sequence = fields.Integer(default=10)
    active   = fields.Boolean(default=True)
    company_id = fields.Many2one('res.company', default=lambda s: s.env.company)

class CrmSubprocessLine(models.Model):
    _name = 'crm.subprocess.line'
    _description = 'CRM Subprocess Line'

    lead_id   = fields.Many2one('crm.lead', required=True, ondelete='cascade')
    config_id = fields.Many2one('crm.subprocess.config', required=True)
    state     = fields.Selection([
        ('pending', 'Pending'), ('in_progress', 'In Progress'),
        ('approved', 'Approved'), ('blocked', 'Blocked')
    ], default='pending', tracking=True)
    notes     = fields.Text()
    company_id = fields.Many2one(related='lead_id.company_id', store=True)
```

## 3. Stage-Triggered On-Write Hook

```python
class CrmLeadStageHook(models.Model):
    _inherit = 'crm.lead'

    def write(self, vals):
        old_stages = {lead.id: lead.stage_id for lead in self}
        result = super().write(vals)
        if 'stage_id' in vals:
            self._on_stage_changed(old_stages)
        return result

    def _on_stage_changed(self, old_stages):
        target_stage_name = 'Won'  # parametrize via ir.config_parameter
        for lead in self:
            if (lead.stage_id.name == target_stage_name
                    and old_stages.get(lead.id) != lead.stage_id):
                lead._trigger_post_won_actions()

    def _trigger_post_won_actions(self):
        """Override this in submodules for extensibility."""
        self.ensure_one()
```

## 4. Duplicate Detection by Company

```python
@api.constrains('email_from', 'company_id')
def _check_duplicate_lead(self):
    for lead in self:
        if not lead.email_from:
            continue
        domain = [
            ('email_from', '=', lead.email_from),
            ('company_id', '=', lead.company_id.id),
            ('id', '!=', lead.id),
            ('active', 'in', [True, False]),
        ]
        if self.search_count(domain):
            raise ValidationError(
                f"A lead with email {lead.email_from} already exists for this company."
            )
```

## 5. Manifest Dependencies

```python
# __manifest__.py
'depends': ['crm', 'mail', 'base'],  # never depend on other custom CRM modules
'data': [
    'security/security_groups.xml',
    'security/security_rules.xml',
    'security/ir.model.access.csv',
    'data/crm_subprocess_config.xml',
    'views/crm_lead_views.xml',
    'views/crm_subprocess_views.xml',
]
```

## Anti-Patterns

| Anti-Pattern | Correct Approach |
|---|---|
| `_name = 'custom.lead'` standalone model | `_inherit = 'crm.lead'` always |
| Stage detection by `stage_id.id` (hardcoded) | Match by `stage_id.name` or `ir.config_parameter` |
| `search()` inside `write()` loop | Collect ids first, single `search()` outside loop |
| Cross-module depends on other CRM custom module | Only depend on `crm`, `mail`, `base` |
| Duplicate fields without `tracking=True` | Add tracking for audit trail in chatter |

## See Also

- `docs/approval-checklist-pattern.md` — full approval checklist config/line/view boilerplate
- `docs/website-lead-form.md` — public controller → crm.lead pipeline
- `odoo-security-roles` skill — record rules for crm.lead by company
- `odoo-website-forms` skill — public form controller patterns
