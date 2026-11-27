---
name: odoo-api-integration
description: >
  Patterns for integrating Odoo 18 custom addons with external REST APIs.
  Covers: injectable REST client via AbstractModel, ir.config_parameter for
  API credentials, payload builder pattern with override hooks, webhook
  ingestion controllers, safe-import for requests library, and error
  handling with graceful fallback. Use when connecting Odoo to any
  third-party service (CRM, payments, billing tools, scheduling APIs, etc.).
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
  globs: "**/{client,integration,webhook,api}*.{py,xml}"
---
# Odoo External API Integration

## Quick Reference

| Pattern | Location | When to Use |
|---------|----------|-------------|
| Injectable REST client | this file | Reusable API client as AbstractModel |
| Config parameter credentials | this file | Store API URL/token in ir.config_parameter |
| Payload builder with hooks | this file | Build request body, override per submodule |
| Webhook ingestion | `docs/webhook-pattern.md` | Receive external events via HTTP |
| Safe library import | this file | Use `requests` without install-time crash |
| Retry + timeout | this file | Robust outbound HTTP calls |

## 1. AbstractModel REST Client

```python
from odoo import models, fields, api
import logging

_logger = logging.getLogger(__name__)

# Safe import: module runs even if requests is not installed
try:
    import requests as http_client
    HAS_REQUESTS = True
except ImportError:
    HAS_REQUESTS = False
    _logger.warning("requests library not available — external API calls disabled")

TIMEOUT_DEFAULT = 30  # seconds

class ExternalApiClient(models.AbstractModel):
    """Reusable base for external REST API clients. Subclass per integration."""
    _name = 'external.api.client'
    _description = 'External API Client Base'

    # --- Configuration keys (override in subclass) ---
    _config_url_key   = 'external_api.base_url'
    _config_token_key = 'external_api.api_token'

    def _get_api_base_url(self):
        return self.env['ir.config_parameter'].sudo().get_param(self._config_url_key, '')

    def _get_api_token(self):
        return self.env['ir.config_parameter'].sudo().get_param(self._config_token_key, '')

    def _get_headers(self):
        return {
            'Content-Type': 'application/json',
            'Authorization': f'Bearer {self._get_api_token()}',
        }

    def _call(self, method, endpoint, payload=None, timeout=TIMEOUT_DEFAULT):
        if not HAS_REQUESTS:
            _logger.error("Cannot call %s: requests library missing", endpoint)
            return None
        url = f"{self._get_api_base_url().rstrip('/')}/{endpoint.lstrip('/')}"
        try:
            resp = http_client.request(
                method, url,
                json=payload,
                headers=self._get_headers(),
                timeout=timeout,
            )
            resp.raise_for_status()
            return resp.json() if resp.content else {}
        except http_client.exceptions.Timeout:
            _logger.error("Timeout calling %s %s", method, url)
        except http_client.exceptions.HTTPError as e:
            _logger.error("HTTP error calling %s: %s", url, e.response.text)
        except Exception as e:
            _logger.exception("Unexpected error calling %s: %s", url, e)
        return None
```

## 2. Concrete API Client with Payload Builder

```python
class ExternalApiClient(models.AbstractModel):
    _name = 'external.api.client'
    _inherit = 'external.api.client'
    _description = 'External REST API Client'

    _config_url_key   = 'external_api.base_url'
    _config_token_key = 'external_api.api_token'

    def _build_contract_payload(self, task):
        """Override this hook to add fields without touching the base method."""
        return {
            'contract_id': task.name,
            'customer_email': task.demo_customer_email,
            'start_date': str(task.demo_contract_start) if task.demo_contract_start else None,
            'total_amount': task.demo_total_price,
        }

    def submit_contract(self, task):
        payload = self._build_contract_payload(task)
        result = self._call('POST', '/contracts', payload)
        if result and result.get('id'):
            task.sudo().write({'demo_external_contract_id': result['id']})
        return result
```

## 3. ir.config_parameter Setup (XML data file)

```xml
<!-- data/api_config.xml -->
<odoo>
  <data noupdate="1">
    <record id="param_api_url" model="ir.config_parameter">
      <field name="key">external_api.base_url</field>
      <field name="value">https://api.example.com</field>
    </record>
    <record id="param_api_token" model="ir.config_parameter">
      <field name="key">external_api.api_token</field>
      <field name="value"></field>
    </record>
  </data>
</odoo>
```

## 4. Webhook Ingestion Controller

```python
import json
from odoo import http
from odoo.http import request

class WebhookController(http.Controller):

    @http.route('/webhook/external-service', type='http',
                auth='none', methods=['POST'], csrf=False)
    def receive_webhook(self, **kwargs):
        try:
            payload = json.loads(request.httprequest.data)
        except (json.JSONDecodeError, TypeError):
            return request.make_response('Bad Request', status=400)

        secret = request.httprequest.headers.get('X-Webhook-Secret', '')
        expected = request.env['ir.config_parameter'].sudo().get_param(
            'external.webhook_secret', '')
        if secret != expected:
            return request.make_response('Unauthorized', status=401)

        request.env['my.module.processor'].sudo()._process_webhook(payload)
        return request.make_response('OK', status=200)
```

## 5. Config Parameter Reference in __manifest__

```python
# __manifest__.py
'data': [
    # Always load config data last so models are already installed
    'data/api_config.xml',
]
```

## Anti-Patterns

| Anti-Pattern | Correct |
|---|---|
| Hardcode API URL in Python | `ir.config_parameter` always |
| `import requests` at module top | Wrap in try/except with `HAS_REQUESTS` flag |
| No timeout on requests call | Always pass `timeout=` |
| Raise exceptions from API method | Log + return None; let caller decide |
| CSRF-protected webhook route | `csrf=False` required for incoming webhooks |
| Store token in `ir.config_parameter` as plaintext in production | Document that ops must override the value after install |

## See Also

- `docs/webhook-pattern.md` — full webhook with HMAC signature validation
- `odoo-payments` skill — payment-specific API patterns (PayPal, Stripe)
- `odoo-website-forms` skill — outbound form submission to staging model
