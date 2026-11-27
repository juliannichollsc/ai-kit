# Webhook Ingestion Patterns

## 1. Full Webhook with HMAC Signature Validation

```python
import hashlib
import hmac
import json
from odoo import http
from odoo.http import request

class SecureWebhookController(http.Controller):

    @http.route('/webhook/my-service', type='http',
                auth='none', methods=['POST'], csrf=False)
    def receive(self, **kwargs):
        raw_body = request.httprequest.data

        # 1. Validate signature
        if not self._validate_signature(raw_body, request.httprequest.headers):
            return request.make_response('Unauthorized', status=401)

        # 2. Parse payload
        try:
            payload = json.loads(raw_body)
        except (json.JSONDecodeError, TypeError):
            return request.make_response('Bad Request', status=400)

        # 3. Dispatch
        event_type = payload.get('event_type', '')
        handler = getattr(self, f'_handle_{event_type}', None)
        if handler:
            try:
                handler(payload)
            except Exception:
                import logging
                logging.getLogger(__name__).exception(
                    "Error processing webhook event %s", event_type)
                return request.make_response('Internal Error', status=500)

        return request.make_response('OK', status=200)

    def _validate_signature(self, raw_body, headers):
        secret = request.env['ir.config_parameter'].sudo().get_param(
            'my_service.webhook_secret', '')
        if not secret:
            return True  # no secret configured = skip validation (dev mode)

        provided_sig = headers.get('X-Signature-256', '')
        expected_sig = 'sha256=' + hmac.new(
            secret.encode(), raw_body, hashlib.sha256).hexdigest()
        return hmac.compare_digest(provided_sig, expected_sig)

    def _handle_deal_created(self, payload):
        """Handle 'deal_created' event — create a project.task."""
        env = request.env
        project = env.ref('my_module.project_default', raise_if_not_found=False)
        if not project:
            return
        env['project.task'].sudo().create({
            'name': payload.get('deal_name', 'New Deal'),
            'project_id': project.id,
            'demo_customer_email': payload.get('customer_email'),
            'demo_external_id': payload.get('deal_id'),
        })

    def _handle_payment_confirmed(self, payload):
        """Handle 'payment_confirmed' event."""
        external_id = payload.get('deal_id')
        task = request.env['project.task'].sudo().search([
            ('demo_external_id', '=', external_id)
        ], limit=1)
        if task:
            task.write({'demo_payment_status': 'confirmed'})
```

## 2. Idempotency Key Pattern

Prevent processing the same webhook twice:

```python
    def _is_duplicate_event(self, event_id):
        return request.env['my.webhook.log'].sudo().search_count([
            ('event_id', '=', event_id)
        ]) > 0

    def _record_event(self, event_id, event_type):
        request.env['my.webhook.log'].sudo().create({
            'event_id': event_id,
            'event_type': event_type,
        })

# Minimal log model
class WebhookLog(models.Model):
    _name = 'my.webhook.log'
    _description = 'Webhook Event Log'

    event_id   = fields.Char(required=True, index=True)
    event_type = fields.Char()
    company_id = fields.Many2one('res.company', default=lambda s: s.env.company)

    _sql_constraints = [
        ('unique_event_id', 'UNIQUE(event_id)', 'Duplicate webhook event.')
    ]
```

## 3. Config Parameters for Webhook

```xml
<record id="param_webhook_secret" model="ir.config_parameter">
  <field name="key">my_service.webhook_secret</field>
  <field name="value"></field>
</record>
```

## Notes

- Always return 200 OK quickly — long processing should happen async via cron or queue.
- `auth='none'` is required for unauthenticated external webhooks.
- `csrf=False` is required — external callers cannot get a CSRF token.
- Log events to a model for replay/debugging capability.
