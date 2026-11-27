# Website Lead Form → crm.lead Pipeline

## Overview
Public form submission that creates a `crm.lead` scoped to a specific company.
Includes company guard, duplicate check by email, and tag assignment.

## Controller

```python
from odoo import http
from odoo.http import request

class LeadCaptureController(http.Controller):

    @http.route('/lead/form', type='http', auth='public', website=True)
    def lead_form(self, **kwargs):
        error = self._guard_company()
        if error:
            return error
        return request.render('my_module.lead_form_template', {
            'errors': {}, 'values': {}
        })

    @http.route('/lead/form/submit', type='http', auth='public',
                methods=['POST'], website=True, csrf=True)
    def lead_form_submit(self, **kwargs):
        error = self._guard_company()
        if error:
            return error
        errors, values = self._validate(kwargs)
        if errors:
            return request.render('my_module.lead_form_template',
                                  {'errors': errors, 'values': values})
        self._create_lead(values)
        return request.render('my_module.lead_form_success_template', {})

    def _guard_company(self):
        Company = request.env['res.company'].sudo()
        target = Company._get_alpha_company()
        if not target or request.website.company_id != target:
            return request.render('base.http_error', {'status_code': 403}, status=403)
        return None

    def _validate(self, post):
        errors, values = {}, {}
        for f in ['contact_name', 'email_from', 'phone']:
            v = (post.get(f) or '').strip()
            values[f] = v
            if not v:
                errors[f] = 'Required field.'
        if values.get('email_from') and '@' not in values['email_from']:
            errors['email_from'] = 'Invalid email.'
        return errors, values

    def _create_lead(self, values):
        Company = request.env['res.company'].sudo()
        company = Company._get_alpha_company()
        # Duplicate guard
        existing = request.env['crm.lead'].sudo().search_count([
            ('email_from', '=', values['email_from']),
            ('company_id', '=', company.id),
        ])
        if existing:
            return  # silently skip duplicate; log if needed
        request.env['crm.lead'].sudo().create({
            'name': f"Web Lead: {values['contact_name']}",
            'contact_name': values['contact_name'],
            'email_from': values['email_from'],
            'phone': values['phone'],
            'company_id': company.id,
            'team_id': self._get_default_team(company),
        })

    def _get_default_team(self, company):
        team = request.env['crm.team'].sudo().search([
            ('company_id', '=', company.id)], limit=1)
        return team.id if team else False
```

## QWeb Template Snippet

```xml
<template id="lead_form_template" name="Lead Form">
  <t t-call="website.layout">
    <form action="/lead/form/submit" method="post">
      <input type="hidden" name="csrf_token" t-att-value="request.csrf_token()"/>

      <div t-att-class="'form-group' + (' has-error' if errors.get('contact_name') else '')">
        <label>Full Name</label>
        <input name="contact_name" t-att-value="values.get('contact_name', '')"
               class="form-control" required="required"/>
        <span t-if="errors.get('contact_name')" class="help-block"
              t-esc="errors['contact_name']"/>
      </div>

      <div t-att-class="'form-group' + (' has-error' if errors.get('email_from') else '')">
        <label>Email</label>
        <input name="email_from" type="email"
               t-att-value="values.get('email_from', '')" class="form-control"/>
        <span t-if="errors.get('email_from')" class="help-block"
              t-esc="errors['email_from']"/>
      </div>

      <button type="submit" class="btn btn-primary">Submit</button>
    </form>
  </t>
</template>
```
