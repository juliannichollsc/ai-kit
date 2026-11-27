# Subscription & Recurring Payment Pattern

## Use Case
Create N monthly invoices for a customer contract (e.g., 12-month service agreement).
Track which invoices are paid; auto-flag contract for renewal when approaching end date.

## Models

```python
from odoo import models, fields, api
from dateutil.relativedelta import relativedelta

class ServiceContract(models.Model):
    _name = 'service.contract'
    _description = 'Service Contract'

    name           = fields.Char(required=True)
    partner_id     = fields.Many2one('res.partner', required=True)
    company_id     = fields.Many2one('res.company', default=lambda s: s.env.company)
    start_date     = fields.Date(required=True)
    end_date       = fields.Date(required=True)
    monthly_amount = fields.Monetary(currency_field='currency_id')
    currency_id    = fields.Many2one(related='company_id.currency_id')
    state          = fields.Selection([
        ('draft', 'Draft'), ('active', 'Active'),
        ('renewal', 'Renewal Pending'), ('expired', 'Expired'),
    ], default='draft', tracking=True)
    invoice_ids    = fields.One2many('account.move', 'contract_id', string='Invoices')
    invoice_count  = fields.Integer(compute='_compute_invoice_count')

    @api.depends('invoice_ids')
    def _compute_invoice_count(self):
        for c in self:
            c.invoice_count = len(c.invoice_ids)

    def action_activate_and_create_invoices(self):
        """Create all monthly invoices for the contract duration."""
        self.ensure_one()
        months = self._compute_months()
        for i in range(months):
            due_date = self.start_date + relativedelta(months=i)
            inv = self.env['account.move'].create({
                'move_type': 'out_invoice',
                'partner_id': self.partner_id.id,
                'company_id': self.company_id.id,
                'invoice_date_due': due_date,
                'contract_id': self.id,
                'ref': f'{self.name}-{i+1:02d}/{months}',
                'invoice_line_ids': [(0, 0, {
                    'name': f'{self.name} — Month {i+1}',
                    'quantity': 1,
                    'price_unit': self.monthly_amount,
                })],
            })
            inv.action_post()
        self.write({'state': 'active'})

    def _compute_months(self):
        delta = relativedelta(self.end_date, self.start_date)
        return delta.years * 12 + delta.months + (1 if delta.days > 0 else 0)

    def action_check_renewals(self):
        """Cron: flag contracts expiring within 30 days."""
        today = fields.Date.today()
        threshold = today + relativedelta(days=30)
        expiring = self.search([
            ('state', '=', 'active'),
            ('end_date', '<=', threshold),
            ('end_date', '>=', today),
        ])
        expiring.write({'state': 'renewal'})
```

## Extend account.move to Add contract_id

```python
class AccountMove(models.Model):
    _inherit = 'account.move'
    contract_id = fields.Many2one('service.contract', string='Contract', index=True)
```

## Cron Job

```xml
<record id="cron_check_contract_renewals" model="ir.cron">
  <field name="name">Check Contract Renewals</field>
  <field name="model_id" search="[('model', '=', 'service.contract')]"/>
  <field name="state">code</field>
  <field name="code">model.search([('state', '=', 'active')]).action_check_renewals()</field>
  <field name="interval_number">1</field>
  <field name="interval_type">days</field>
  <field name="numbercall">-1</field>
  <field name="active">True</field>
</record>
```

## Payment Status Tracking

```python
    @api.depends('invoice_ids.payment_state')
    def _compute_payment_summary(self):
        for contract in self:
            invoices = contract.invoice_ids.filtered(lambda i: i.move_type == 'out_invoice')
            contract.total_invoiced = sum(invoices.mapped('amount_total'))
            contract.total_paid = sum(
                inv.amount_total for inv in invoices
                if inv.payment_state in ('paid', 'in_payment')
            )
            contract.total_pending = contract.total_invoiced - contract.total_paid
```

## Notes

- Use `relativedelta(months=i)` not `timedelta(days=30*i)` — prevents date drift
- Always `action_post()` invoices immediately; draft invoices don't appear in reports
- `contract_id` on `account.move` enables the Smart Button counter in the form view
- Renewal detection runs daily; email template can notify salesperson on state change
