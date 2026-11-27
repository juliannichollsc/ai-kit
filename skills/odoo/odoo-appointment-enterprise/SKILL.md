---
name: odoo-appointment-enterprise
description: >
  Patterns for extending the Odoo 18 Enterprise Appointment module. Covers:
  extending appointment.type, appointment.resource, and calendar.event; portal
  user ↔ resource linking; appointment status lifecycle with webhook callbacks;
  portal technician group; and the sale.order → appointment.invite → project.task
  pipeline. Use when customizing appointment scheduling, linking portal users to
  resources, or integrating appointments with sales and projects.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
  globs: "**/{appointment,calendar,schedule,resource,slot}*.{py,xml,js}"
---
# Odoo Appointment Enterprise

## Quick Reference

| Pattern | Location | When to Use |
|---------|----------|-------------|
| Extend appointment.type | this file | Add service config / webhook fields |
| Portal user ↔ resource | this file | Technician sees own appointments |
| Appointment status lifecycle | this file | Custom status + webhook on change |
| Sale → Appointment → Task | `docs/sale-appointment-task.md` | E-commerce service-visit pipeline |

## 1. Extending appointment.type

```python
class AppointmentTypeExtension(models.Model):
    _inherit = 'appointment.type'

    # Service identifier for external API bridging
    service_external_id = fields.Char(string='External Service ID', index=True)
    # SQL UNIQUE to prevent duplicate API mappings
    _sql_constraints = [
        ('unique_service_external_id',
         'UNIQUE(service_external_id)',
         'External Service ID must be unique.')
    ]

    # Webhook for status change notifications
    status_webhook_url = fields.Char(string='Status Webhook URL')

    # Allowed statuses per service type (JSON list)
    allowed_statuses = fields.Text(
        string='Allowed Statuses (JSON)',
        default='["pending", "in_progress", "rescheduled", "cancelled", "done"]',
        help='JSON array of allowed appointment_status values')

    # company_id: inherited from appointment.type in Enterprise
```

## 2. Portal User ↔ Resource Linking

```python
class AppointmentResourcePortal(models.Model):
    _inherit = 'appointment.resource'

    # Link a portal user to this resource (1:1 — technician mapping)
    portal_user_id = fields.Many2one(
        'res.users', string='Portal User',
        domain=[('share', '=', True)],
        copy=False)

    _sql_constraints = [
        ('unique_portal_user',
         'UNIQUE(portal_user_id)',
         'This portal user is already linked to a resource.')
    ]
```

```xml
<!-- security/security_rules.xml -->
<record id="rule_calendar_event_technician" model="ir.rule">
  <field name="name">Appointments: Technician Sees Own</field>
  <field name="model_id" ref="calendar.model_calendar_event"/>
  <field name="groups" eval="[(4, ref('my_module.group_field_technician'))]"/>
  <field name="domain_force">
    [('appointment_resource_ids.portal_user_id', '=', user.id)]
  </field>
  <field name="perm_read" eval="True"/>
  <field name="perm_write" eval="True"/>
  <field name="perm_create" eval="False"/>
  <field name="perm_unlink" eval="False"/>
</record>

<!-- Global multi-company on calendar.event -->
<record id="rule_calendar_event_company" model="ir.rule">
  <field name="name">Calendar Event: Multi-Company</field>
  <field name="model_id" ref="calendar.model_calendar_event"/>
  <field name="global" eval="True"/>
  <field name="domain_force">
    ['|', ('company_id', '=', False), ('company_id', 'in', company_ids)]
  </field>
</record>
```

## 3. Appointment Status on calendar.event

```python
class CalendarEventStatus(models.Model):
    _inherit = 'calendar.event'

    appointment_status = fields.Selection([
        ('pending',      'Pending'),
        ('in_progress',  'In Progress'),
        ('rescheduled',  'Rescheduled'),
        ('cancelled',    'Cancelled'),
        ('done',         'Done'),
    ], string='Appointment Status', default='pending', tracking=True)

    def write(self, vals):
        if 'appointment_status' in vals:
            old_statuses = {ev.id: ev.appointment_status for ev in self}
        result = super().write(vals)
        if 'appointment_status' in vals:
            self._notify_status_change(old_statuses)
        return result

    def _notify_status_change(self, old_statuses):
        for event in self:
            old = old_statuses.get(event.id)
            new = event.appointment_status
            if old == new:
                continue
            appt_type = event.appointment_type_id
            webhook_url = (appt_type.status_webhook_url
                          or self.env['ir.config_parameter'].sudo().get_param(
                              'appointment.default_status_webhook_url'))
            if webhook_url:
                self._post_status_webhook(webhook_url, event, old, new)

    def _post_status_webhook(self, url, event, old_status, new_status):
        import threading
        payload = {
            'appointment_id': event.id,
            'old_status': old_status,
            'new_status': new_status,
            'appointment_type_id': event.appointment_type_id.id,
            'service_external_id': event.appointment_type_id.service_external_id,
        }
        def _send():
            try:
                import requests
                requests.post(url, json=payload, timeout=10)
            except Exception:
                pass
        threading.Thread(target=_send, daemon=True).start()
```

## 4. Portal Technician Group

```xml
<record id="group_field_technician" model="res.groups">
  <field name="name">Field Technician</field>
  <field name="implied_ids" eval="[(4, ref('base.group_portal'))]"/>
</record>
```

## 5. Manifest

```python
'depends': ['appointment', 'portal', 'calendar', 'base'],
'data': [
    'security/security_groups.xml',
    'security/security_rules.xml',
    'security/ir.model.access.csv',
    'data/appointment_config.xml',
    'views/appointment_type_views.xml',
    'views/calendar_event_views.xml',
]
```

## Anti-Patterns

| Anti-Pattern | Correct |
|---|---|
| Hard-link portal user to `appointment.resource` via `user_id` only | Also check if `resource.user_id` or `portal_user_id` per use case |
| Blocking webhook call in `write()` | Use `threading.Thread(daemon=True)` |
| Global rule on `calendar.event` without OR-NULL | Events without company break — always OR-NULL |
| Override `_get_appointment_slots()` without `super()` | Always call `super()` first, filter the result |
| SQL UNIQUE on `service_external_id` with NULL values | NULL doesn't violate UNIQUE in PostgreSQL — safe |

## See Also

- `docs/sale-appointment-task.md` — sale.order → appointment.invite → project.task
- `odoo-security-roles` skill — portal group patterns
- `odoo-api-integration` skill — base REST client for webhook sender
