---
name: odoo-website-forms
description: >
  Patterns for building public-facing Odoo 18 website form controllers.
  Covers: company guard validation, multi-step form handling, file/photo
  upload as binary attachments, form field validation with inline errors,
  staging table pattern for async form → model sync, JSON response format,
  recaptcha integration, and duplicate submission prevention. Use when
  building any public-facing lead capture form, service request form, or
  customer intake form on Odoo website.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
  globs: "**/{controller,form,website}*.{py,xml,js}"
---
# Odoo Website Forms

## Quick Reference

| Pattern | Location | When to Use |
|---------|----------|-------------|
| Company guard | this file | Validate request targets correct company |
| File upload (binary) | this file | ID photos, documents on form submit |
| Field validation with errors | this file | Inline error messages back to form |
| Staging table sync | `docs/staging-table-pattern.md` | Decouple form input from domain model |
| Duplicate prevention | this file | Prevent duplicate submissions |
| JSON response helper | this file | AJAX form submit |

## 1. Base Controller Structure

```python
import base64
import json
import logging
from odoo import http
from odoo.http import request

_logger = logging.getLogger(__name__)

class PublicLeadFormController(http.Controller):
    _FORM_TEMPLATE = 'my_module.lead_form_template'

    # --- Company Guard ---
    def _get_target_company(self):
        """Override to return the expected company for this form."""
        Company = request.env['res.company'].sudo()
        return Company._get_alpha_company()  # from odoo-multi-company pattern

    def _ensure_correct_company(self):
        company = self._get_target_company()
        if not company:
            return request.render('base.http_error', {'status_code': 503}, status=503)
        if request.website.company_id != company:
            return request.render('base.http_error', {'status_code': 403}, status=403)
        return None

    # --- GET ---
    @http.route('/alpha/request', type='http', auth='public', website=True)
    def form_page(self, **kwargs):
        error = self._ensure_correct_company()
        if error:
            return error
        return request.render(self._FORM_TEMPLATE, {'errors': {}, 'values': {}})

    # --- POST ---
    @http.route('/alpha/request/submit', type='http', auth='public',
                methods=['POST'], website=True, csrf=True)
    def form_submit(self, **kwargs):
        error = self._ensure_correct_company()
        if error:
            return error

        errors, values = self._validate_fields(kwargs)
        if errors:
            return request.render(self._FORM_TEMPLATE, {'errors': errors, 'values': values})

        self._create_staging_record(values, kwargs)
        return request.render('my_module.lead_form_success_template', {})
```

## 2. Field Validation

```python
    def _validate_fields(self, post):
        errors = {}
        values = {}

        required = ['name', 'email', 'phone']
        for field in required:
            val = (post.get(field) or '').strip()
            values[field] = val
            if not val:
                errors[field] = 'Este campo es requerido.'

        email = values.get('email', '')
        if email and '@' not in email:
            errors['email'] = 'Ingresa un correo válido.'

        return errors, values
```

## 3. File Upload (Binary Attachments)

```python
    def _handle_file_upload(self, staging_record, post, field_name, attach_name):
        """Attach an uploaded file to a staging record."""
        file_data = post.get(field_name)
        if not file_data or not hasattr(file_data, 'read'):
            return
        raw = file_data.read()
        if not raw:
            return
        request.env['ir.attachment'].sudo().create({
            'name': attach_name,
            'datas': base64.b64encode(raw),
            'res_model': staging_record._name,
            'res_id': staging_record.id,
            'mimetype': getattr(file_data, 'content_type', 'application/octet-stream'),
        })
```

## 4. Staging Record Creation

```python
    def _create_staging_record(self, values, post):
        company = self._get_target_company()
        staging = request.env['my.form.request'].sudo().create({
            'name': values['name'],
            'email': values['email'],
            'phone': values['phone'],
            'company_id': company.id,
            'state': 'pending',
        })
        # Handle up to 3 file uploads
        for i in range(1, 4):
            self._handle_file_upload(staging, post, f'id_photo_{i}', f'ID Photo {i}')
        return staging
```

## 5. AJAX / JSON Response Variant

```python
    @http.route('/alpha/request/submit-json', type='json',
                auth='public', methods=['POST'], csrf=False)
    def form_submit_json(self, **kwargs):
        error = self._ensure_correct_company()
        if error:
            return {'success': False, 'error': 'Invalid company'}

        errors, values = self._validate_fields(kwargs)
        if errors:
            return {'success': False, 'errors': errors}

        staging = self._create_staging_record(values, kwargs)
        return {'success': True, 'id': staging.id}
```

## 6. Duplicate Submission Prevention

```python
    def _check_duplicate(self, email, company_id):
        existing = request.env['my.form.request'].sudo().search_count([
            ('email', '=', email),
            ('company_id', '=', company_id),
            ('state', 'not in', ['cancelled', 'rejected']),
        ])
        return existing > 0
```

## Anti-Patterns

| Anti-Pattern | Correct |
|---|---|
| No company guard on public route | Always call `_ensure_correct_company()` first |
| Write directly to domain model from controller | Use staging model; sync async |
| `sudo()` without scope limit | Use `sudo()` only for specific operations, not whole controller |
| Read uploaded file without `hasattr(file, 'read')` | Check `hasattr` — POST can send empty string |
| `csrf=False` on data-mutating POST | Only disable CSRF for webhook endpoints, not forms |
| Catch-all `except Exception` in controller | Log with `_logger.exception`, return error response |

## See Also

- `docs/staging-table-pattern.md` — full staging model + sync action
- `odoo-multi-company` skill — company helper methods used in guards
- `odoo-project-deals` skill — task model that staging records sync into
- `odoo-api-integration` skill — outbound API calls triggered after form sync
