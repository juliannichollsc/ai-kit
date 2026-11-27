# Sale Order → Appointment Invite → Project Task Pipeline

## Flow
1. Customer places e-commerce order with product requiring an on-site service visit
2. `sale.order.action_confirm()` creates `appointment.invite`
3. Appointment invite sends email with scheduling link to customer
4. After appointment is booked, a `project.task` is created for the field service team

## Models to Extend

```python
from odoo import models, fields, api

class ProductTemplateServiceVisit(models.Model):
    _inherit = 'product.template'
    requires_service_visit = fields.Boolean(default=False)

class SaleOrderServiceVisit(models.Model):
    _inherit = 'sale.order'

    service_visit_invite_ids = fields.One2many(
        'appointment.invite', 'sale_order_id', string='Service Visit Invites')
    service_visit_event_id = fields.Many2one(
        'calendar.event', string='Service Visit Appointment',
        compute='_compute_service_visit_event', store=True)

    @api.depends('service_visit_invite_ids.calendar_event_ids')
    def _compute_service_visit_event(self):
        for order in self:
            events = order.service_visit_invite_ids.mapped('calendar_event_ids')
            order.service_visit_event_id = events[:1] if events else False

    def action_confirm(self):
        result = super().action_confirm()
        self._create_service_visit_invites()
        return result

    def _create_service_visit_invites(self):
        for order in self:
            products_needing_visit = order.order_line.filtered(
                lambda l: l.product_id.product_tmpl_id.requires_service_visit
            )
            if not products_needing_visit:
                continue
            appt_type = self._get_service_visit_appointment_type()
            if not appt_type:
                continue
            invite = self.env['appointment.invite'].create({
                'appointment_type_id': appt_type.id,
                'sale_order_id': order.id,
            })
            # Send scheduling email to customer
            invite.action_send_mail(order.partner_id.ids)

    def _get_service_visit_appointment_type(self):
        xmlid = 'my_module.appointment_type_service_visit_default'
        return self.env.ref(xmlid, raise_if_not_found=False)
```

## Extend appointment.invite to Link sale.order

```python
class AppointmentInviteSale(models.Model):
    _inherit = 'appointment.invite'

    sale_order_id = fields.Many2one('sale.order', string='Sale Order',
                                    ondelete='set null', index=True)
```

## Create project.task When Appointment Is Booked

```python
class CalendarEventTaskCreate(models.Model):
    _inherit = 'calendar.event'

    def write(self, vals):
        result = super().write(vals)
        # When appointment is confirmed (partner added), create task
        if 'partner_ids' in vals:
            self._create_service_visit_task_if_needed()
        return result

    def _create_service_visit_task_if_needed(self):
        for event in self:
            if not event.appointment_type_id:
                continue
            invites = self.env['appointment.invite'].search([
                ('calendar_event_ids', 'in', event.id),
                ('sale_order_id', '!=', False),
            ])
            for invite in invites:
                order = invite.sale_order_id
                if not order:
                    continue
                # Check if task already exists
                existing = self.env['project.task'].search([
                    ('demo_sale_order_id', '=', order.id)
                ], limit=1)
                if not existing:
                    self._create_service_visit_task(event, order)

    def _create_service_visit_task(self, event, order):
        project = self.env.ref('my_module.project_service_visit_default',
                               raise_if_not_found=False)
        if not project:
            return
        self.env['project.task'].create({
            'name': f'Visit: {order.name} — {order.partner_id.name}',
            'project_id': project.id,
            'company_id': order.company_id.id,
            'partner_id': order.partner_id.id,
            'date_deadline': event.start_datetime,
            'demo_sale_order_id': order.id,
        })
```

## Required Field on project.task

```python
class ProjectTaskSaleLink(models.Model):
    _inherit = 'project.task'
    demo_sale_order_id = fields.Many2one('sale.order', string='Sale Order',
                                       index=True, copy=False)
```
