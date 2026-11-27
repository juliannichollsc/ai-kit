# Staging Table Pattern: Form → project.task Sync

## Purpose
Decouple public form input from the domain model. Form creates a lightweight
staging record; a separate action/cron syncs it into the real `project.task`.

## Staging Model

```python
class MyFormRequest(models.Model):
    _name = 'my.form.request'
    _description = 'Form Request (Staging)'
    _order = 'create_date desc'

    # Identity
    name        = fields.Char(string='Customer Name', required=True)
    email       = fields.Char(string='Email')
    phone       = fields.Char(string='Phone')
    company_id  = fields.Many2one('res.company', default=lambda s: s.env.company)

    # Sync state
    state       = fields.Selection([
        ('pending', 'Pending'), ('synced', 'Synced'), ('error', 'Error')
    ], default='pending', tracking=True)
    task_id     = fields.Many2one('project.task', string='Synced Task', readonly=True)
    sync_error  = fields.Text(readonly=True)

    # Domain fields (mirror what project.task will need)
    sale_type       = fields.Selection([
        ('one_time', 'One-time'), ('subscription', 'Subscription')
    ])
    product_line_ids = fields.One2many(
        'my.form.request.line', 'request_id', string='Products')

    def action_sync_to_task(self):
        """Sync pending requests → project.task. Call from button or cron."""
        for req in self.filtered(lambda r: r.state == 'pending'):
            try:
                task = req._create_task()
                req._sync_lines_to_task(task)
                req.write({'state': 'synced', 'task_id': task.id, 'sync_error': False})
            except Exception as e:
                req.write({'state': 'error', 'sync_error': str(e)})

    def _create_task(self):
        self.ensure_one()
        project = self.env.ref('my_module.project_default')
        return self.env['project.task'].create({
            'name': f'{self.name} — {self.sale_type}',
            'project_id': project.id,
            'company_id': self.company_id.id,
            'demo_customer_name': self.name,
            'demo_customer_email': self.email,
        })

    def _sync_lines_to_task(self, task):
        for line in self.product_line_ids:
            self.env['project.task.product.line'].create({
                'task_id': task.id,
                'name': line.product_name,
                'qty': line.qty,
                'unit_price': line.unit_price,
            })


class MyFormRequestLine(models.Model):
    _name = 'my.form.request.line'
    _description = 'Form Request Product Line'

    request_id   = fields.Many2one('my.form.request', ondelete='cascade')
    product_name = fields.Char(required=True)
    qty          = fields.Float(default=1.0)
    unit_price   = fields.Float()
    company_id   = fields.Many2one(related='request_id.company_id', store=True)
```

## Cron for Auto-Sync

```xml
<!-- data/cron.xml -->
<record id="cron_sync_form_requests" model="ir.cron">
  <field name="name">Sync Form Requests to Tasks</field>
  <field name="model_id" search="[('model', '=', 'my.form.request')]"/>
  <field name="state">code</field>
  <field name="code">model.search([('state', '=', 'pending')]).action_sync_to_task()</field>
  <field name="interval_number">1</field>
  <field name="interval_type">hours</field>
  <field name="numbercall">-1</field>
  <field name="active">True</field>
</record>
```

## Controller Integration

```python
def _create_staging_record(self, values, post):
    company = self._get_target_company()
    req = request.env['my.form.request'].sudo().create({
        'name': values['name'],
        'email': values['email'],
        'phone': values['phone'],
        'company_id': company.id,
        'sale_type': values.get('sale_type', 'traditional'),
    })
    # Optionally trigger immediate sync (or let cron handle it)
    req.action_sync_to_task()
    return req
```
