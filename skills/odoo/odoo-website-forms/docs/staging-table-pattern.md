# Full Staging Table Pattern

## Why Use a Staging Table?

1. Public HTTP request completes fast (no heavy ORM operations)
2. Staging record stores raw input; sync to domain model happens async
3. Error in sync doesn't affect user experience
4. Retry failed syncs without re-submitting form

## Complete Example

### Staging Model

```python
class ServiceRequest(models.Model):
    _name = 'service.request'
    _description = 'Service Request (Form Staging)'
    _order = 'create_date desc'

    # Raw form data
    client_name  = fields.Char(required=True)
    client_email = fields.Char()
    client_phone = fields.Char()
    service_type = fields.Selection([
        ('setup', 'Setup'),
        ('maintenance', 'Maintenance'),
        ('repair', 'Repair'),
    ])
    notes        = fields.Text()
    company_id   = fields.Many2one('res.company')

    # Sync state
    state     = fields.Selection([
        ('pending', 'Pending'), ('synced', 'Synced'), ('error', 'Error')
    ], default='pending', index=True)
    task_id   = fields.Many2one('project.task', readonly=True)
    error_msg = fields.Text(readonly=True)

    # Product lines
    line_ids = fields.One2many('service.request.line', 'request_id')

    def action_sync(self):
        """Button-triggered or cron-triggered sync to project.task."""
        for req in self.filtered(lambda r: r.state == 'pending'):
            try:
                with req.env.cr.savepoint():
                    task = req._do_sync()
                    req.write({'state': 'synced', 'task_id': task.id, 'error_msg': False})
            except Exception as e:
                req.write({'state': 'error', 'error_msg': str(e)[:500]})

    def _do_sync(self):
        self.ensure_one()
        project = self.env.ref('my_module.service_project_default')
        task = self.env['project.task'].create({
            'name': f'{self.client_name} — {self.service_type}',
            'project_id': project.id,
            'company_id': self.company_id.id,
            'demo_customer_name': self.client_name,
            'demo_customer_email': self.client_email,
            'description': self.notes,
        })
        for line in self.line_ids:
            self.env['project.task.product.line'].create({
                'task_id': task.id,
                'name': line.product_name,
                'qty': line.qty,
                'unit_price': line.price,
            })
        return task


class ServiceRequestLine(models.Model):
    _name = 'service.request.line'
    _description = 'Service Request Line'

    request_id   = fields.Many2one('service.request', ondelete='cascade', required=True)
    product_name = fields.Char(required=True)
    qty          = fields.Float(default=1.0)
    price        = fields.Float()
    company_id   = fields.Many2one(related='request_id.company_id', store=True)
```

### Controller (Creates Staging Record)

```python
@http.route('/service/submit', type='http', auth='public', methods=['POST'],
            website=True, csrf=True)
def submit(self, **kwargs):
    error = self._ensure_correct_company()
    if error:
        return error

    errors, values = self._validate_fields(kwargs)
    if errors:
        return request.render('my_module.form_template', {'errors': errors, 'values': values})

    company = self._get_target_company()
    req = request.env['service.request'].sudo().create({
        'client_name': values['name'],
        'client_email': values['email'],
        'service_type': values['service_type'],
        'company_id': company.id,
    })

    # Parse JSON product lines if submitted via JS
    import json
    lines = json.loads(kwargs.get('lines_json', '[]'))
    for line in lines:
        request.env['service.request.line'].sudo().create({
            'request_id': req.id,
            'product_name': line.get('name', ''),
            'qty': float(line.get('qty', 1)),
            'price': float(line.get('price', 0)),
        })

    # Sync immediately or let cron handle it
    req.action_sync()
    return request.render('my_module.success_template', {})
```

### Cron for Error Retry

```xml
<record id="cron_retry_failed_requests" model="ir.cron">
  <field name="name">Retry Failed Service Requests</field>
  <field name="model_id" search="[('model', '=', 'service.request')]"/>
  <field name="state">code</field>
  <field name="code">
    model.search([('state', 'in', ['pending', 'error'])]).action_sync()
  </field>
  <field name="interval_number">2</field>
  <field name="interval_type">hours</field>
  <field name="numbercall">-1</field>
  <field name="active">True</field>
</record>
```
