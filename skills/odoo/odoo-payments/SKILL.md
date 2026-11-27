---
name: odoo-payments
description: >
  Patterns for payment processing in Odoo 18 custom addons. Covers: PayPal
  and Stripe REST API integration, invoice creation and deduplication by
  reference, subscription/recurring payment handling, payment link generation,
  payment confirmation webhook, auto-cancel duplicate invoices, and portal
  payment page. Use when building any payment flow, invoice automation,
  subscription management, or payment gateway integration in Odoo.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
  globs: "**/{payment,invoice,subscription,billing}*.{py,xml}"
---
# Odoo Payments & Invoicing

## Quick Reference

| Pattern | Location | When to Use |
|---------|----------|-------------|
| Invoice deduplication | this file | Prevent double-invoicing by reference |
| Payment link generation | this file | Send PayPal/Stripe link to customer |
| Subscription N months | `docs/subscription-pattern.md` | Create recurring payment schedule |
| Webhook confirmation | this file | Confirm payment via incoming webhook |
| Auto-cancel old invoice | this file | Cancel prior invoice for same ref |
| Payment state machine | this file | pending → confirmed → failed states |

## 1. Invoice Creation with Deduplication

```python
from odoo import models, fields, api
from odoo.exceptions import UserError
import logging

_logger = logging.getLogger(__name__)

class PaymentManager(models.Model):
    _name = 'payment.manager'
    _description = 'Payment Manager'

    name            = fields.Char(string='Reference', required=True, index=True)
    partner_id      = fields.Many2one('res.partner', required=True)
    amount          = fields.Monetary(string='Amount', currency_field='currency_id')
    currency_id     = fields.Many2one('res.currency', default=lambda s: s.env.company.currency_id)
    company_id      = fields.Many2one('res.company', default=lambda s: s.env.company)
    invoice_id      = fields.Many2one('account.move', string='Invoice', readonly=True)
    state           = fields.Selection([
        ('pending', 'Pending'), ('invoiced', 'Invoiced'),
        ('confirmed', 'Confirmed'), ('failed', 'Failed'),
    ], default='pending')

    def action_create_invoice(self):
        self.ensure_one()
        self._cancel_duplicate_invoices()
        invoice = self.env['account.move'].create({
            'move_type': 'out_invoice',
            'partner_id': self.partner_id.id,
            'company_id': self.company_id.id,
            'ref': self.name,
            'invoice_line_ids': [(0, 0, {
                'name': f'Payment: {self.name}',
                'quantity': 1,
                'price_unit': self.amount,
            })],
        })
        invoice.action_post()
        self.write({'invoice_id': invoice.id, 'state': 'invoiced'})
        return invoice

    def _cancel_duplicate_invoices(self):
        """Cancel any existing posted invoice for the same reference."""
        existing = self.env['account.move'].search([
            ('ref', '=', self.name),
            ('move_type', '=', 'out_invoice'),
            ('state', '=', 'posted'),
            ('id', '!=', self.invoice_id.id if self.invoice_id else 0),
        ])
        for inv in existing:
            _logger.info("Cancelling duplicate invoice %s for ref %s", inv.name, self.name)
            inv.button_cancel()
```

## 2. Payment Link Generation (PayPal / Stripe)

```python
    def _generate_payment_link(self, provider='paypal'):
        """Generate external payment link. Override per provider."""
        if provider == 'paypal':
            return self._generate_paypal_link()
        elif provider == 'stripe':
            return self._generate_stripe_link()
        raise UserError(f"Unknown payment provider: {provider}")

    def _generate_paypal_link(self):
        base_url = self.env['ir.config_parameter'].sudo().get_param(
            'payment.paypal_base_url', 'https://www.paypal.com/cgi-bin/webscr')
        paypal_email = self.env['ir.config_parameter'].sudo().get_param(
            'payment.paypal_email', '')
        return (
            f"{base_url}?cmd=_xclick"
            f"&business={paypal_email}"
            f"&item_name={self.name}"
            f"&amount={self.amount}"
            f"&currency_code={self.currency_id.name}"
            f"&custom={self.id}"
            f"&return={self._get_confirmation_url()}"
        )

    def _get_confirmation_url(self):
        base = self.env['ir.config_parameter'].sudo().get_param('web.base.url', '')
        return f"{base}/payment/confirm/{self.id}"
```

## 3. Payment Confirmation Webhook

```python
import json
from odoo import http
from odoo.http import request

class PaymentWebhookController(http.Controller):

    @http.route('/payment/webhook', type='http',
                auth='none', methods=['POST'], csrf=False)
    def payment_webhook(self, **kwargs):
        try:
            payload = json.loads(request.httprequest.data)
        except (json.JSONDecodeError, TypeError):
            return request.make_response('Bad Request', status=400)

        payment_id = payload.get('custom') or payload.get('invoice_id')
        status     = payload.get('payment_status', '')

        manager = request.env['payment.manager'].sudo().browse(int(payment_id or 0))
        if not manager.exists():
            return request.make_response('Not Found', status=404)

        if status in ('Completed', 'COMPLETED', 'succeeded'):
            manager.write({'state': 'confirmed'})
            manager.invoice_id.sudo()._register_payment_from_webhook(payload)
        elif status in ('Failed', 'FAILED', 'canceled'):
            manager.write({'state': 'failed'})

        return request.make_response('OK', status=200)
```

## 4. Subscription (N Months)

```python
    def action_create_subscription(self, months=12):
        """Create N invoices, one per month, for recurring payment."""
        from dateutil.relativedelta import relativedelta
        invoices = []
        for i in range(months):
            due_date = fields.Date.today() + relativedelta(months=i)
            inv = self.env['account.move'].create({
                'move_type': 'out_invoice',
                'partner_id': self.partner_id.id,
                'company_id': self.company_id.id,
                'ref': f'{self.name}-{i+1:02d}',
                'invoice_date_due': due_date,
                'invoice_line_ids': [(0, 0, {
                    'name': f'Month {i+1}: {self.name}',
                    'quantity': 1,
                    'price_unit': self.amount / months,
                })],
            })
            inv.action_post()
            invoices.append(inv)
        return invoices
```

## Anti-Patterns

| Anti-Pattern | Correct |
|---|---|
| Invoice without dedup check | Call `_cancel_duplicate_invoices()` first |
| Hardcode PayPal/Stripe URL | Use `ir.config_parameter` |
| No `csrf=False` on webhook | External callers can't get CSRF token |
| `action_post()` in rollback-prone transaction | Wrap in `env.cr.savepoint()` |
| Subscription with `timedelta(days=30)` | Use `relativedelta(months=1)` |

## See Also

- `docs/subscription-pattern.md` — recurring payment with renewal cron
- `odoo-api-integration` skill — base REST client for payment providers
- `odoo-website-forms` skill — portal payment page controller
