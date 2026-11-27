# Department Isolation Rules Reference

## Architecture
Two independent department modules share Odoo base models (project.task, project.project).
Each department gets its own security rules to prevent cross-department data access.

## Rule Design Principles

1. **Company check first** — always combine with `company_id child_of user.company_ids`
2. **Project identifier** — use project tag, name, or a custom boolean field
3. **Implied groups** — department user implies base.group_user; rules layer on top
4. **Permissions are additive** — two rules for the same group with different domains are OR'd

## Pattern A: Identify by Project Custom Boolean

Add a boolean to `project.project`:

```python
class ProjectProject(models.Model):
    _inherit = 'project.project'
    is_alpha_dept = fields.Boolean(default=False)
    is_beta_dept = fields.Boolean(default=False)
```

Rules become cleaner:

```xml
<record id="rule_task_alpha_dept" model="ir.rule">
  <field name="name">Tasks: Alpha Department</field>
  <field name="model_id" ref="project.model_project_task"/>
  <field name="groups" eval="[(4, ref('alpha_module.group_alpha_user'))]"/>
  <field name="domain_force">
    ['&amp;',
      ('company_id', 'child_of', user.company_ids.ids),
      ('project_id.is_alpha_dept', '=', True)]
  </field>
  <field name="perm_read" eval="True"/>
  <field name="perm_write" eval="True"/>
  <field name="perm_create" eval="True"/>
  <field name="perm_unlink" eval="True"/>
</record>
```

## Pattern B: Two Modules, Identical Base Model, No Cross-Dep

Module `dept_a` and `dept_b` both extend `project.task.deal.service`.
Neither depends on the other. Each grants access via XML (not CSV external ID).

```xml
<!-- In dept_a/security/security_rules.xml -->
<record id="access_deal_service_dept_a" model="ir.model.access">
  <field name="name">deal.service dept-a</field>
  <field name="model_id" search="[('model', '=', 'project.task.deal.service')]"/>
  <field name="group_id" ref="dept_a.group_dept_a_user"/>
  <field name="perm_read" eval="True"/>
  <field name="perm_write" eval="True"/>
  <field name="perm_create" eval="True"/>
  <field name="perm_unlink" eval="False"/>
</record>

<!-- In dept_b/security/security_rules.xml -->
<record id="access_deal_service_dept_b" model="ir.model.access">
  <field name="name">deal.service dept-b</field>
  <field name="model_id" search="[('model', '=', 'project.task.deal.service')]"/>
  <field name="group_id" ref="dept_b.group_dept_b_user"/>
  <field name="perm_read" eval="True"/>
  <field name="perm_write" eval="False"/>
  <field name="perm_create" eval="False"/>
  <field name="perm_unlink" eval="False"/>
</record>
```

## Pattern C: Exclude Department Data From Other Groups

```xml
<!-- Prevent beta users from seeing alpha tasks -->
<record id="rule_task_hide_alpha_from_beta" model="ir.rule">
  <field name="name">Tasks: Hide Alpha from Beta</field>
  <field name="model_id" ref="project.model_project_task"/>
  <field name="groups" eval="[(4, ref('beta_module.group_beta_user'))]"/>
  <field name="domain_force">
    ['!', ('project_id.is_alpha_dept', '=', True)]
  </field>
  <field name="perm_read" eval="True"/>
  <field name="perm_write" eval="True"/>
  <field name="perm_create" eval="True"/>
  <field name="perm_unlink" eval="True"/>
</record>
```

## Checklist: New Department Module

- [ ] Group defined in `security/security_groups.xml`
- [ ] Global multi-company rule on every new model
- [ ] Department isolation rule on `project.task` and `project.project`
- [ ] Menu items gated by department group
- [ ] No `depends` on sibling department module
- [ ] Shared model ACL via XML `search=` (not CSV external ID)
