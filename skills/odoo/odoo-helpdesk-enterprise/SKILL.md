---
name: odoo-helpdesk-enterprise
description: >
  Patterns for extending the Odoo 18 Enterprise Helpdesk module. Covers:
  extending helpdesk.ticket and helpdesk.team, portal manager role with
  team-scoped ir.rule, custom ticket type subtypes (IT vs operational),
  and base.automation + ir.actions.server for auto-assignment on ticket
  create. Use when customizing helpdesk ticket fields, team workflows,
  portal access for managers/users, or automated assignment logic.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
  globs: "**/{helpdesk,ticket,team}*.{py,xml,csv}"
---
# Odoo Helpdesk Enterprise

## Quick Reference

| Pattern | Location | When to Use |
|---------|----------|-------------|
| Extend helpdesk.ticket | this file | Add domain-specific ticket fields |
| Portal manager group | this file | Team managers see all their team tickets |
| Ticket subtype master | this file | Categorization models for ticket types |
| base.automation auto-assign | `docs/automation-pattern.md` | On-create auto-subscribe/assign |

## 1. Extending helpdesk.ticket

```python
from odoo import models, fields, api

class HelpdeskTicketExtension(models.Model):
    _inherit = 'helpdesk.ticket'

    # Category-driven subtypes (drive form visibility)
    ticket_category = fields.Selection([
        ('it', 'IT'),
        ('operations', 'Operations'),
        ('general', 'General'),
    ], string='Category', tracking=True)

    # IT subtype (M2O to master table)
    it_req_type_id   = fields.Many2one('helpdesk.it.req.type', string='IT Type',
                                        tracking=True)
    it_incident_id   = fields.Many2one('helpdesk.it.incident', string='Incident',
                                        tracking=True)
    requires_pc      = fields.Boolean(related='it_req_type_id.requires_pc')
    pc_name          = fields.Char(string='PC Name')

    # Operations subtype
    ops_problem_id   = fields.Many2one('helpdesk.ops.problem', string='Problem Type',
                                        tracking=True)

    # Common petitioner fields (for web/portal submissions)
    petitioner_name  = fields.Char(string='Petitioner Name', tracking=True)
    petitioner_email = fields.Char(string='Petitioner Email', tracking=True)

    # company_id: already exists on helpdesk.ticket in Enterprise
```

## 2. Subtype Master Models

```python
class HelpdeskItReqType(models.Model):
    _name = 'helpdesk.it.req.type'
    _description = 'IT Requirement Type'
    name        = fields.Char(required=True)
    requires_pc = fields.Boolean(default=False)
    company_id  = fields.Many2one('res.company', default=lambda s: s.env.company)

class HelpdeskOpsProblem(models.Model):
    _name = 'helpdesk.ops.problem'
    _description = 'Operations Problem Type'
    name       = fields.Char(required=True)
    color      = fields.Integer(string='Color Index', default=0)
    company_id = fields.Many2one('res.company', default=lambda s: s.env.company)
```

## 3. Portal Manager Role

Team-scoped portal manager: sees all tickets from their teams.

```python
class HelpdeskTeamPortalManager(models.Model):
    _inherit = 'helpdesk.team'

    portal_manager_ids = fields.Many2many(
        'res.users', 'helpdesk_team_portal_manager_rel',
        'team_id', 'user_id', string='Portal Managers',
        domain=[('share', '=', True)])

class ResUsersPortalManager(models.Model):
    _inherit = 'res.users'
    managed_team_ids = fields.Many2many(
        'helpdesk.team', 'helpdesk_team_portal_manager_rel',
        'user_id', 'team_id', string='Managed Teams')
```

```xml
<!-- security/security_groups.xml -->
<record id="group_helpdesk_portal_manager" model="res.groups">
  <field name="name">Helpdesk Portal Manager</field>
  <field name="implied_ids" eval="[(4, ref('base.group_portal'))]"/>
</record>

<!-- security/security_rules.xml -->
<record id="rule_ticket_portal_manager" model="ir.rule">
  <field name="name">Tickets: Portal Manager Team Scope</field>
  <field name="model_id" ref="helpdesk.model_helpdesk_ticket"/>
  <field name="groups" eval="[(4, ref('my_module.group_helpdesk_portal_manager'))]"/>
  <field name="domain_force">
    [('team_id', 'in', user.managed_team_ids.ids)]
  </field>
  <field name="perm_read" eval="True"/>
  <field name="perm_write" eval="True"/>
  <field name="perm_create" eval="False"/>
  <field name="perm_unlink" eval="False"/>
</record>

<!-- Portal user sees only own tickets -->
<record id="rule_ticket_portal_own" model="ir.rule">
  <field name="name">Tickets: Portal User Own Only</field>
  <field name="model_id" ref="helpdesk.model_helpdesk_ticket"/>
  <field name="groups" eval="[(4, ref('base.group_portal'))]"/>
  <field name="domain_force">[('partner_id', '=', user.partner_id.id)]</field>
  <field name="perm_read" eval="True"/>
</record>
```

## 4. base.automation Auto-Assign on Create

```xml
<!-- data/helpdesk_automation.xml -->
<record id="action_subscribe_team_managers" model="ir.actions.server">
  <field name="name">Subscribe Team Portal Managers</field>
  <field name="model_id" ref="helpdesk.model_helpdesk_ticket"/>
  <field name="state">code</field>
  <field name="code">
managers = record.team_id.portal_manager_ids
if managers:
    partner_ids = managers.mapped('partner_id').ids
    record.message_subscribe(partner_ids=partner_ids)
  </field>
</record>

<record id="automation_it_ticket_create" model="base.automation">
  <field name="name">On IT Ticket Created: Subscribe Managers</field>
  <field name="model_id" ref="helpdesk.model_helpdesk_ticket"/>
  <field name="trigger">on_create</field>
  <field name="filter_domain">[('ticket_category', '=', 'it')]</field>
  <field name="action_server_ids" eval="[(4, ref('action_subscribe_team_managers'))]"/>
</record>
```

## 5. Manifest Dependencies

```python
'depends': ['base', 'web', 'helpdesk', 'website_helpdesk', 'base_automation', 'portal'],
'data': [
    'security/security_groups.xml',   # 1. groups
    'security/security_rules.xml',    # 2. ir.rule
    'security/ir.model.access.csv',   # 3. ACL
    'data/helpdesk_teams_data.xml',   # 4. seed teams
    'data/helpdesk_stages_data.xml',  # 5. seed stages
    'data/helpdesk_automation.xml',   # 6. automations
    'views/helpdesk_ticket_views.xml',
]
```

## Anti-Patterns

| Anti-Pattern | Correct |
|---|---|
| Depend on `helpdesk.group_helpdesk_user` in domain | Create own portal group; enterprise groups differ by install |
| Hardcode team name in ir.rule domain | Use team field on user (`user.managed_team_ids`) |
| `automation` before groups/rules in manifest | Always load security before automations |
| Portal manager unlink on tickets | Portal managers should never have `perm_unlink` |

## See Also

- `docs/automation-pattern.md` — full base.automation XML patterns
- `odoo-security-roles` skill — general security/group patterns
