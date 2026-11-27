---
name: odoo-project-deals
description: >
  Patterns for extending project.task to represent deals, service contracts,
  and multi-stage work orders in Odoo 18. Covers: field prefixing conventions,
  One2many product/payment/visit lines on tasks, Lead→Deal auto-cloning on
  stage transition, staging table pattern for form → task sync, and computed
  financial fields. Use when building service project flows, deal management
  on tasks, or multi-step work order systems.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
  globs: "**/{project,deal,task,lead_task}*.{py,xml}"
---
# Odoo Project & Deals

## Quick Reference

| Pattern | Location | When to Use |
|---------|----------|-------------|
| Extend project.task | this file | Adding domain fields to tasks |
| Lead→Deal clone on stage | `docs/lead-deal-clone.md` | Auto-copy task when lead finalizes |
| Product lines on task | this file | Itemized products/services per task |
| Visit history | this file | Scheduled/done/cancelled visit log |
| Staging table sync | `docs/staging-table-pattern.md` | Form submission → project.task |
| Financial summary | this file | Total price, paid amount computed |

## 1. Project.task Field Extension (Prefix Convention)

Use a **module-specific prefix** for all custom fields — prevents collisions when multiple modules extend the same model.

```python
class ProjectTaskDeal(models.Model):
    _inherit = 'project.task'

    # Prefix: module abbreviation (e.g., 'demo_' for demo_sales, 'svc_' for a services module)
    demo_customer_name  = fields.Char(string='Customer Name', tracking=True)
    demo_customer_email = fields.Char(string='Customer Email', tracking=True)
    demo_salesperson_id = fields.Many2one('res.users', string='Salesperson', tracking=True)
    demo_contract_start = fields.Date(string='Contract Start', tracking=True)
    demo_contract_end   = fields.Date(string='Contract End', tracking=True)
    demo_payment_plan   = fields.Selection([
        ('one_time', 'One-time'), ('installments', 'Installments'), ('subscription', 'Subscription')
    ], string='Payment Plan', tracking=True)

    # One2many lines
    demo_product_line_ids = fields.One2many(
        'project.task.product.line', 'task_id', string='Products')
    demo_payment_line_ids = fields.One2many(
        'project.task.payment', 'task_id', string='Payments')
    demo_visit_ids = fields.One2many(
        'project.task.visit', 'task_id', string='Visits')

    # Totals computed
    demo_total_price = fields.Monetary(
        string='Total Price', currency_field='currency_id',
        compute='_compute_demo_total_price', store=True)
    demo_total_paid = fields.Monetary(
        string='Total Paid', currency_field='currency_id',
        compute='_compute_demo_total_paid', store=True)
    currency_id = fields.Many2one(
        related='company_id.currency_id', store=True)

    @api.depends('demo_product_line_ids.subtotal')
    def _compute_demo_total_price(self):
        for task in self:
            task.demo_total_price = sum(task.demo_product_line_ids.mapped('subtotal'))

    @api.depends('demo_payment_line_ids.amount', 'demo_payment_line_ids.state')
    def _compute_demo_total_paid(self):
        for task in self:
            task.demo_total_paid = sum(
                p.amount for p in task.demo_payment_line_ids if p.state == 'done'
            )
```

## 2. Product Line Model

```python
class ProjectTaskProductLine(models.Model):
    _name = 'project.task.product.line'
    _description = 'Task Product Line'

    task_id     = fields.Many2one('project.task', ondelete='cascade', required=True)
    product_id  = fields.Many2one('product.product', string='Product')
    name        = fields.Char(string='Description', required=True)
    qty         = fields.Float(string='Qty', default=1.0)
    unit_price  = fields.Monetary(string='Unit Price', currency_field='currency_id')
    subtotal    = fields.Monetary(string='Subtotal', currency_field='currency_id',
                                  compute='_compute_subtotal', store=True)
    currency_id = fields.Many2one(related='task_id.currency_id')
    company_id  = fields.Many2one(related='task_id.company_id', store=True)

    @api.depends('qty', 'unit_price')
    def _compute_subtotal(self):
        for line in self:
            line.subtotal = line.qty * line.unit_price
```

## 3. Visit History Model

```python
class ProjectTaskVisit(models.Model):
    _name = 'project.task.visit'
    _description = 'Task Visit'
    _order = 'visit_date desc'

    task_id     = fields.Many2one('project.task', ondelete='cascade', required=True)
    visit_date  = fields.Datetime(string='Visit Date', required=True)
    technician_id = fields.Many2one('res.users', string='Technician')
    state       = fields.Selection([
        ('scheduled', 'Scheduled'), ('done', 'Done'), ('cancelled', 'Cancelled')
    ], default='scheduled', tracking=True)
    notes       = fields.Text()
    company_id  = fields.Many2one(related='task_id.company_id', store=True)
```

## 4. Stage-Based Lifecycle Computation

```python
    @api.depends('stage_id.name')
    def _compute_lifecycle_state(self):
        """Map stage names to domain lifecycle states — adjust stage_name_map per deployment."""
        stage_name_map = {
            'new': 'lead', 'qualified': 'lead', 'proposal': 'active',
            'in_progress': 'active', 'done': 'closed', 'cancelled': 'closed',
        }
        for task in self:
            stage_key = (task.stage_id.name or '').lower().replace(' ', '_')
            task.demo_lifecycle = stage_name_map.get(stage_key, 'lead')
```

## 5. Manifest Template

```python
'depends': ['project', 'mail', 'base'],  # never cross-depend on other custom modules
'data': [
    'security/security_groups.xml',
    'security/security_rules.xml',
    'security/ir.model.access.csv',
    'views/project_task_views.xml',
    'views/project_task_product_line_views.xml',
]
```

## Anti-Patterns

| Anti-Pattern | Correct |
|---|---|
| Hardcode `stage_id.id` in code | Use `stage_id.name` or `ir.config_parameter` |
| `_name = 'custom.deal'` standalone | `_inherit = 'project.task'` |
| No field prefix (e.g. `customer_name`) | Always prefix: `demo_customer_name` |
| `@api.depends('task_id')` without sub-path | Use `@api.depends('product_line_ids.subtotal')` |
| Many2many without explicit `relation=` | Always set `relation=`, `column1=`, `column2=` |

## See Also

- `docs/lead-deal-clone.md` — complete write-hook cloning pattern
- `docs/staging-table-pattern.md` — staging model for async form→task sync
- `odoo-crm-extensions` skill — crm.lead patterns that feed into tasks
- `odoo-website-forms` skill — form submission → staging table
