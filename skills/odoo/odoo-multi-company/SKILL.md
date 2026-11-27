---
name: odoo-multi-company
description: >
  Patterns for multi-company isolation in Odoo 18 custom addons. Covers:
  company boolean flags on res.company with SQL UNIQUE constraints, helper
  methods to resolve specific companies, website request guards to prevent
  cross-company data leakage, OR-NULL record rules for legacy data, post_init
  hooks for idempotent company assignment, and department-level data isolation.
  Use whenever building any model, controller, or security rule in a
  multi-company Odoo deployment.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
  globs: "**/{res_company,multi_company,security}*.{py,xml,csv}"
---
# Odoo Multi-Company Patterns

## Quick Reference

| Pattern | Location | When to Use |
|---------|----------|-------------|
| Company flag on res.company | this file | Identify a specific business unit |
| Resolve company by flag | this file | Get specific company in service code |
| Website request guard | this file | Validate public form belongs to correct company |
| OR-NULL record rule | `docs/record-rules.md` | Multi-company ir.rule that allows legacy data |
| Post-init hook | `docs/post-init-hooks.md` | Idempotent company assignment at install |
| Department isolation rule | `docs/record-rules.md` | Hide tasks/projects by department |

## 1. Company Flags on res.company

Boolean flags + SQL UNIQUE ensure only one company holds a given role.

```python
class ResCompany(models.Model):
    _inherit = 'res.company'

    # Add one flag per business unit / department role
    is_alpha_division = fields.Boolean(default=False)
    is_beta_division  = fields.Boolean(default=False)

    _sql_constraints = [
        ('unique_alpha_division',
         'EXCLUDE (is_alpha_division WITH =) WHERE (is_alpha_division = TRUE)',
         'Only one company can be the Alpha Division.'),
        ('unique_beta_division',
         'EXCLUDE (is_beta_division WITH =) WHERE (is_beta_division = TRUE)',
         'Only one company can be the Beta Division.'),
    ]

    @api.model
    def _get_alpha_company(self):
        return self.search([('is_alpha_division', '=', True)], limit=1)

    @api.model
    def _get_beta_company(self):
        return self.search([('is_beta_division', '=', True)], limit=1)

    @api.model
    def _request_belongs_to(self, company):
        """True when the current website request targets `company`."""
        if not hasattr(self.env, 'req') or not company:
            return False
        from odoo.http import request
        return request.website.company_id == company

    @api.model
    def _render_wrong_company_page(self, expected_company):
        """Return a 403-style page when request targets the wrong company."""
        from odoo.http import request
        return request.render('base.http_error', {
            'status_code': 403,
            'status_message': f"This page is not available for your company.",
        }, status=403)
```

## 2. Website Request Guard (Controller)

```python
from odoo import http
from odoo.http import request

class PublicFormController(http.Controller):

    def _ensure_alpha_website(self):
        """Returns error response if request is not for the Alpha company."""
        Company = request.env['res.company'].sudo()
        alpha = Company._get_alpha_company()
        if not Company._request_belongs_to(alpha):
            return Company._render_wrong_company_page(alpha)
        return None

    @http.route('/alpha/lead', type='http', auth='public', website=True)
    def alpha_lead_form(self, **kwargs):
        error = self._ensure_alpha_website()
        if error:
            return error
        return request.render('my_module.alpha_lead_form_template', {})
```

## 3. company_id on Every New Model

```python
class MyDomainModel(models.Model):
    _name = 'my.domain.model'

    # Case A: Standalone model
    company_id = fields.Many2one(
        'res.company', string='Company',
        default=lambda self: self.env.company)

    # Case B: Related to project.task (read-only relay)
    # company_id = fields.Many2one(
    #     'res.company', related='task_id.company_id', store=True, readonly=True)
```

## 4. Standard Multi-Company Record Rule

**Always include** on every new model. Use OR-NULL to allow records with no company (legacy/shared data).

```xml
<record id="rule_my_model_multi_company" model="ir.rule">
    <field name="name">My Model: Multi-Company</field>
    <field name="model_id" search="[('model', '=', 'my.domain.model')]"/>
    <field name="global" eval="True"/>
    <field name="domain_force">
        ['|', ('company_id', '=', False), ('company_id', 'in', company_ids)]
    </field>
</record>
```

## 5. Department Isolation Rule

Prevents cross-department data leakage within the same Odoo instance.

```xml
<!-- Restrict project.task to Alpha division users only -->
<record id="rule_task_alpha_isolation" model="ir.rule">
    <field name="name">Tasks: Alpha Division Only</field>
    <field name="model_id" ref="project.model_project_task"/>
    <field name="groups" eval="[(4, ref('my_module.group_alpha_user'))]"/>
    <field name="domain_force">
        ['&amp;',
            ('company_id', 'child_of', user.company_ids.ids),
            ('project_id.name', 'ilike', 'Alpha')]
    </field>
    <field name="perm_read" eval="True"/>
    <field name="perm_write" eval="True"/>
    <field name="perm_create" eval="True"/>
    <field name="perm_unlink" eval="True"/>
</record>
```

## 6. Post-Init Hook (Idempotent Company Assignment)

```python
def post_init_hook(env):
    """Assign company_id to seed records. Safe to re-run."""
    Company = env['res.company']
    alpha = Company._get_alpha_company()
    if not alpha:
        return
    project = env.ref('my_module.default_alpha_project', raise_if_not_found=False)
    if project and not project.company_id:
        project.write({'company_id': alpha.id})
```

## Anti-Patterns

| Anti-Pattern | Correct |
|---|---|
| Hardcode company name in domain | Use flag helper `_get_alpha_company()` |
| No `company_id` on new model | Mandatory field on every `_name = '...'` model |
| Record rule without OR-NULL | Breaks legacy data with no company assigned |
| `is_alpha_division` without UNIQUE constraint | Two companies could both set the flag |
| Skip `_request_belongs_to` in public controllers | Cross-company data leak on public pages |

## See Also

- `docs/record-rules.md` — full ir.rule patterns including department isolation
- `docs/post-init-hooks.md` — idempotent hooks with env.ref patterns
- `odoo-security-roles` skill — groups XML and ACL patterns
- `odoo-website-forms` skill — controller guards using these helpers
