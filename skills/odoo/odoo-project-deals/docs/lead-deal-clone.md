# Lead → Deal Auto-Clone Pattern

## Use Case
When a Lead task reaches a "finalized" stage, automatically clone it into a Deal task
in a separate project. The clone copies all custom fields, product lines, and attachments.

## Pattern: write() Hook + Selective Clone

```python
class ProjectTaskLeadDealClone(models.Model):
    _inherit = 'project.task'

    # Config: set these via ir.config_parameter or subclass override
    _LEAD_PROJECT_XMLID = 'my_module.project_lead_default'
    _DEAL_PROJECT_XMLID = 'my_module.project_deal_default'
    _FINAL_STAGE_NAME   = 'finalizado'  # Stage name that triggers clone

    def write(self, vals):
        old_stages = {t.id: t.stage_id.name for t in self}
        result = super().write(vals)
        if 'stage_id' in vals:
            for task in self:
                old = old_stages.get(task.id, '')
                new = task.stage_id.name or ''
                if (new.lower() == self._FINAL_STAGE_NAME
                        and old.lower() != self._FINAL_STAGE_NAME):
                    task._clone_to_deal()
        return result

    def _is_lead_task(self):
        """True if this task belongs to the lead project."""
        lead_project = self.env.ref(self._LEAD_PROJECT_XMLID, raise_if_not_found=False)
        return lead_project and self.project_id == lead_project

    def _clone_to_deal(self):
        """Clone lead task → deal task. Idempotent: skips if deal already exists."""
        self.ensure_one()
        if not self._is_lead_task():
            return
        if self._deal_already_exists():
            return

        deal_project = self.env.ref(self._DEAL_PROJECT_XMLID, raise_if_not_found=False)
        if not deal_project:
            return

        clone_vals = self._build_clone_vals(deal_project)
        deal_task = self.env['project.task'].create(clone_vals)
        self._clone_product_lines(deal_task)
        self._clone_attachments(deal_task)
        self.message_post(body=f"Deal task created: <a href='/web#id={deal_task.id}'>#{deal_task.name}</a>")

    def _deal_already_exists(self):
        """Check by origin reference to prevent double-clone."""
        return self.search_count([
            ('demo_origin_lead_id', '=', self.id),
        ]) > 0

    def _build_clone_vals(self, deal_project):
        """Return dict of field values for the new deal task. Override to add fields."""
        return {
            'name': self.name,
            'project_id': deal_project.id,
            'company_id': self.company_id.id,
            'partner_id': self.partner_id.id,
            'description': self.description,
            'demo_customer_name': self.demo_customer_name,
            'demo_customer_email': self.demo_customer_email,
            'demo_salesperson_id': self.demo_salesperson_id.id,
            'demo_contract_start': self.demo_contract_start,
            'demo_origin_lead_id': self.id,  # back-reference to prevent re-clone
            'stage_id': self._get_initial_deal_stage(deal_project).id,
        }

    def _get_initial_deal_stage(self, deal_project):
        return self.env['project.task.type'].search([
            ('project_ids', 'in', deal_project.id),
        ], order='sequence', limit=1)

    def _clone_product_lines(self, deal_task):
        for line in self.demo_product_line_ids:
            line.copy({'task_id': deal_task.id})

    def _clone_attachments(self, deal_task):
        attachments = self.env['ir.attachment'].search([
            ('res_model', '=', self._name),
            ('res_id', '=', self.id),
        ])
        for att in attachments:
            att.copy({'res_id': deal_task.id})
```

## Required: Origin Field on Lead Model

```python
# Add to the lead task model (prevents double-clone)
demo_origin_lead_id = fields.Many2one(
    'project.task', string='Origin Lead', readonly=True, copy=False)
```

## Notes

- `_FINAL_STAGE_NAME` should match stage `name` exactly (case-insensitive compare shown above).
- Use `ir.config_parameter` instead of class attributes if you need runtime configurability.
- `_deal_already_exists()` guard is critical — write() can be called multiple times.
- `copy=False` on `demo_origin_lead_id` prevents the field from being inherited if deal task is duplicated.
