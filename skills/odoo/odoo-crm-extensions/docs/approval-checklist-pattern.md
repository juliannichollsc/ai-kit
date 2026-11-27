# Approval Checklist Workflow Pattern

## Use Case
Multi-stage approval chain attached to a lead (or any parent record).
Each subprocess is configurable by admin; users advance state per line.

## Full Boilerplate

### Models

```python
# models/crm_subprocess.py
from odoo import models, fields, api
from odoo.exceptions import UserError

class CrmSubprocessConfig(models.Model):
    _name = 'crm.subprocess.config'
    _description = 'Subprocess Configuration'
    _order = 'sequence, id'

    name       = fields.Char(required=True)
    sequence   = fields.Integer(default=10)
    active     = fields.Boolean(default=True)
    company_id = fields.Many2one('res.company', default=lambda s: s.env.company)
    group_id   = fields.Many2one('res.groups', string='Responsible Group',
                                 help="If set, only users in this group can approve")

class CrmSubprocessLine(models.Model):
    _name = 'crm.subprocess.line'
    _description = 'Subprocess Line'
    _order = 'config_id'

    lead_id    = fields.Many2one('crm.lead', ondelete='cascade', required=True, index=True)
    config_id  = fields.Many2one('crm.subprocess.config', required=True)
    name       = fields.Char(related='config_id.name', store=True)
    state      = fields.Selection([
        ('pending', 'Pending'),
        ('in_progress', 'In Progress'),
        ('approved', 'Approved'),
        ('blocked', 'Blocked'),
    ], default='pending', tracking=True)
    approved_by = fields.Many2one('res.users', readonly=True)
    approved_on = fields.Datetime(readonly=True)
    notes       = fields.Text()
    company_id  = fields.Many2one(related='lead_id.company_id', store=True)

    def action_approve(self):
        for line in self:
            group = line.config_id.group_id
            if group and not self.env.user.has_group(
                    f'{group.category_id.name.lower()}.{group.name.lower()}'):
                raise UserError("You don't have permission to approve this subprocess.")
            line.write({
                'state': 'approved',
                'approved_by': self.env.uid,
                'approved_on': fields.Datetime.now(),
            })

    def action_block(self):
        self.write({'state': 'blocked'})

    def action_reset(self):
        self.write({'state': 'pending', 'approved_by': False, 'approved_on': False})
```

### Lead Extension

```python
class CrmLeadSubprocessMixin(models.Model):
    _inherit = 'crm.lead'

    x_checklist_line_ids = fields.One2many(
        'crm.subprocess.line', 'lead_id', string='Subprocesses')

    x_subprocess_status = fields.Selection([
        ('none', 'No Subprocesses'),
        ('pending', 'Pending'),
        ('approved', 'All Approved'),
        ('blocked', 'Blocked'),
    ], compute='_compute_subprocess_status', store=True, tracking=True)

    @api.depends('x_checklist_line_ids.state')
    def _compute_subprocess_status(self):
        for lead in self:
            lines = lead.x_checklist_line_ids
            if not lines:
                lead.x_subprocess_status = 'none'
            elif any(l.state == 'blocked' for l in lines):
                lead.x_subprocess_status = 'blocked'
            elif all(l.state == 'approved' for l in lines):
                lead.x_subprocess_status = 'approved'
            else:
                lead.x_subprocess_status = 'pending'

    def action_populate_subprocesses(self):
        """Populate lines from active config records for this company."""
        configs = self.env['crm.subprocess.config'].search([
            ('active', '=', True),
            ('company_id', '=', self.company_id.id),
        ])
        for lead in self:
            existing_ids = lead.x_checklist_line_ids.mapped('config_id').ids
            for config in configs:
                if config.id not in existing_ids:
                    self.env['crm.subprocess.line'].create({
                        'lead_id': lead.id,
                        'config_id': config.id,
                    })
```

### Views

```xml
<!-- views/crm_subprocess_views.xml -->
<odoo>
  <record id="view_subprocess_line_list" model="ir.ui.view">
    <field name="name">crm.subprocess.line.list</field>
    <field name="model">crm.subprocess.line</field>
    <field name="arch" type="xml">
      <list string="Subprocesses" editable="bottom">
        <field name="name" readonly="1"/>
        <field name="state" widget="badge"
               decoration-success="state == 'approved'"
               decoration-danger="state == 'blocked'"
               decoration-info="state == 'in_progress'"/>
        <field name="approved_by" readonly="1"/>
        <field name="approved_on" readonly="1"/>
        <field name="notes"/>
        <button name="action_approve" string="Approve" type="object"
                icon="fa-check" invisible="state == 'approved'"/>
        <button name="action_block" string="Block" type="object"
                icon="fa-ban" invisible="state == 'blocked'"/>
      </list>
    </field>
  </record>

  <!-- Embed in crm.lead form -->
  <record id="view_crm_lead_subprocess_inherit" model="ir.ui.view">
    <field name="name">crm.lead.subprocess.form.inherit</field>
    <field name="model">crm.lead</field>
    <field name="inherit_id" ref="crm.crm_lead_all_leads"/>
    <field name="arch" type="xml">
      <notebook position="inside">
        <page string="Subprocesses" name="subprocesses">
          <field name="x_subprocess_status" widget="statusbar" readonly="1"/>
          <field name="x_checklist_line_ids"
                 widget="one2many_list"
                 view_mode="list">
            <list>
              <field name="name"/>
              <field name="state"/>
              <field name="notes"/>
            </list>
          </field>
        </page>
      </notebook>
    </field>
  </record>
</odoo>
```

### Data — Seed Config

```xml
<!-- data/subprocess_config.xml -->
<odoo>
  <data noupdate="1">
    <record id="subprocess_config_credit_check" model="crm.subprocess.config">
      <field name="name">Credit Check</field>
      <field name="sequence">10</field>
    </record>
    <record id="subprocess_config_requirements_review" model="crm.subprocess.config">
      <field name="name">Requirements Review</field>
      <field name="sequence">20</field>
    </record>
    <record id="subprocess_config_contract_sign" model="crm.subprocess.config">
      <field name="name">Contract Signed</field>
      <field name="sequence">30</field>
    </record>
  </data>
</odoo>
```
