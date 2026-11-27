# base.automation + ir.actions.server Patterns

## Trigger Types (Odoo 18)

| Trigger value | When it fires |
|---|---|
| `on_create` | After record created |
| `on_write` | After record written (use `filter_pre_domain` for before-write check) |
| `on_create_or_write` | Both create and write |
| `on_unlink` | Before deletion |
| `on_stage_set` | When `stage_id` field changes (project/helpdesk) |
| `on_time` | Date-based trigger (use `trigger_field_ids`) |

## Pattern 1: On-Create Subscription

```xml
<record id="action_subscribe_managers" model="ir.actions.server">
  <field name="name">Subscribe Team Managers to Ticket</field>
  <field name="model_id" ref="helpdesk.model_helpdesk_ticket"/>
  <field name="state">code</field>
  <field name="code">
managers = record.team_id.portal_manager_ids
if managers:
    partner_ids = managers.mapped('partner_id').ids
    record.message_subscribe(partner_ids=partner_ids)
  </field>
</record>

<record id="auto_subscribe_on_create" model="base.automation">
  <field name="name">Helpdesk: Subscribe Managers on Create</field>
  <field name="model_id" ref="helpdesk.model_helpdesk_ticket"/>
  <field name="trigger">on_create</field>
  <field name="filter_domain">[('team_id.name', '!=', False)]</field>
  <field name="action_server_ids" eval="[(4, ref('action_subscribe_managers'))]"/>
</record>
```

## Pattern 2: On-Write with Pre-Filter (State Change)

```xml
<record id="action_notify_on_done" model="ir.actions.server">
  <field name="name">Notify When Ticket Done</field>
  <field name="model_id" ref="helpdesk.model_helpdesk_ticket"/>
  <field name="state">code</field>
  <field name="code">
if record.stage_id.is_close:
    record.message_post(
        body="Ticket has been resolved.",
        message_type='comment',
        subtype_xmlid='mail.mt_note',
    )
  </field>
</record>

<record id="auto_notify_on_close" model="base.automation">
  <field name="name">Helpdesk: Notify on Close</field>
  <field name="model_id" ref="helpdesk.model_helpdesk_ticket"/>
  <field name="trigger">on_write</field>
  <field name="filter_pre_domain">[('stage_id.is_close', '=', False)]</field>
  <field name="filter_domain">[('stage_id.is_close', '=', True)]</field>
  <field name="action_server_ids" eval="[(4, ref('action_notify_on_done'))]"/>
</record>
```

## Pattern 3: On-Create with Team Filter

```xml
<record id="auto_it_team" model="base.automation">
  <field name="name">IT Team: Auto-Assign on Create</field>
  <field name="model_id" ref="helpdesk.model_helpdesk_ticket"/>
  <field name="trigger">on_create</field>
  <field name="filter_domain">[('ticket_category', '=', 'it')]</field>
  <field name="action_server_ids" eval="[(4, ref('action_subscribe_managers'))]"/>
</record>
```

## Pattern 4: ir.cron (Scheduled, Not Event-Based)

Use `ir.cron` instead of `base.automation` when you need time-based execution
independent of record events.

```xml
<record id="cron_check_sla" model="ir.cron">
  <field name="name">Helpdesk: Check SLA Breach</field>
  <field name="model_id" ref="helpdesk.model_helpdesk_ticket"/>
  <field name="state">code</field>
  <field name="code">model.search([
    ('stage_id.is_close', '=', False),
    ('sla_deadline', '&lt;', datetime.datetime.now()),
  ]).write({'sla_breached': True})</field>
  <field name="interval_number">30</field>
  <field name="interval_type">minutes</field>
  <field name="numbercall">-1</field>
  <field name="active">True</field>
</record>
```

## Notes

- `filter_domain` is evaluated on the CURRENT state of the record
- `filter_pre_domain` is evaluated on the state BEFORE the write
- `base.automation` runs in the same transaction as the triggering operation
- Multiple `action_server_ids` execute in sequence (use `(4, ref(...))` to append)
- Avoid long-running operations in automation code — use cron for bulk work
