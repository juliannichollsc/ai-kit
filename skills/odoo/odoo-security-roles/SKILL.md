---
name: odoo-security-roles
description: >
  Patterns for Odoo 18 security: custom groups in XML, ACL in ir.model.access.csv,
  ir.rule record rules (global and group-scoped), portal user access control,
  shared table permissions without cross-module hard dependencies, and the
  strict manifest load order for security files. Use when creating any new
  model, defining user roles, restricting data visibility, or configuring
  portal/public access in any custom addon.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
  globs: "**/{security,groups,rules,access}*.{xml,csv,py}"
---
# Odoo Security & Roles

## Quick Reference

| Pattern | Location | When to Use |
|---------|----------|-------------|
| Custom group definition | this file | New user role/department group |
| ACL for new model | this file | Grant CRUD to a group |
| Global multi-company rule | this file | Every new `_name` model |
| Shared table ACL (no cross-dep) | this file | Two modules on same base model |
| Department isolation rule | `docs/isolation-rules.md` | Hide data by department |

## 1. Security Group Definition

```xml
<!-- security/security_groups.xml -->
<odoo>
  <data>
    <record id="module_category" model="ir.module.category">
      <field name="name">My Department</field>
      <field name="sequence">20</field>
    </record>

    <!-- Base user: read-only -->
    <record id="group_my_dept_user" model="res.groups">
      <field name="name">User</field>
      <field name="category_id" ref="module_category"/>
      <field name="implied_ids" eval="[(4, ref('base.group_user'))]"/>
    </record>

    <!-- Manager: full access -->
    <record id="group_my_dept_manager" model="res.groups">
      <field name="name">Manager</field>
      <field name="category_id" ref="module_category"/>
      <field name="implied_ids" eval="[(4, ref('group_my_dept_user'))]"/>
    </record>
  </data>
</odoo>
```

## 2. ACL in ir.model.access.csv

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_my_model_user,my.model user,model_my_model,group_my_dept_user,1,0,0,0
access_my_model_manager,my.model manager,model_my_model,group_my_dept_manager,1,1,1,1
```

### Shared Table ACL (No Cross-Module Dependency)

When two modules share a base model (e.g., `project.task.deal.service`) and must not depend on each other:

```xml
<!-- Use search instead of hardcoded external ID -->
<record id="access_shared_model_dept_a" model="ir.model.access">
  <field name="name">shared.model dept-a</field>
  <field name="model_id" search="[('model', '=', 'shared.base.model')]"/>
  <field name="group_id" ref="my_module.group_my_dept_user"/>
  <field name="perm_read" eval="True"/>
  <field name="perm_write" eval="True"/>
  <field name="perm_create" eval="True"/>
  <field name="perm_unlink" eval="False"/>
</record>
```

## 3. Record Rules

### Standard Multi-Company (Global — Every Model)

```xml
<record id="rule_my_model_company" model="ir.rule">
  <field name="name">My Model: Multi-Company</field>
  <field name="model_id" search="[('model', '=', 'my.model')]"/>
  <field name="global" eval="True"/>
  <field name="domain_force">
    ['|', ('company_id', '=', False), ('company_id', 'in', company_ids)]
  </field>
</record>
```

### Group-Scoped Rule (Department Isolation)

```xml
<record id="rule_my_model_dept_only" model="ir.rule">
  <field name="name">My Model: Dept A Only</field>
  <field name="model_id" search="[('model', '=', 'my.model')]"/>
  <field name="groups" eval="[(4, ref('my_module.group_my_dept_user'))]"/>
  <field name="domain_force">
    ['&amp;',
      ('company_id', 'child_of', user.company_ids.ids),
      ('project_id.name', 'ilike', 'DeptA')]
  </field>
  <field name="perm_read" eval="True"/>
  <field name="perm_write" eval="True"/>
  <field name="perm_create" eval="True"/>
  <field name="perm_unlink" eval="True"/>
</record>
```

## 4. Menu Visibility by Group

```xml
<record id="menu_my_dept_root" model="ir.ui.menu">
  <field name="name">My Department</field>
  <field name="groups" eval="[(4, ref('my_module.group_my_dept_user'))]"/>
  <field name="sequence">50</field>
</record>
```

## 5. Mandatory Manifest Load Order

```python
# __manifest__.py — ALWAYS in this order
'data': [
    'security/security_groups.xml',   # 1. Groups first
    'security/security_rules.xml',    # 2. ir.rule (references groups)
    'security/ir.model.access.csv',   # 3. ACL (references groups)
    'views/my_views.xml',             # 4. Views last
    'data/my_data.xml',
]
```

## 6. Python-Level Group Check

```python
from odoo.exceptions import AccessError

def _check_manager_access(self):
    if not self.env.user.has_group('my_module.group_my_dept_manager'):
        raise AccessError("Requires manager access.")
```

## Anti-Patterns

| Anti-Pattern | Correct |
|---|---|
| `model_id:id` cross-ref to another custom module in CSV | Use `model_id` XML with `search=` attribute |
| Groups XML loaded after views | Always: groups → rules → ACL → views |
| Global rule without OR-NULL | Add `('company_id', '=', False)` branch for legacy data |
| Department rule without company check | Use `&` to combine company AND dept filter |
| ACL `perm_unlink=1` for base users | Only managers should have unlink |
| Skip security file for a new model | Every `_name` model needs ACL minimum |

## See Also

- `docs/isolation-rules.md` — full department isolation rule examples
- `odoo-multi-company` skill — company flags and OR-NULL rule template
- `odoo-project-deals` skill — task model requiring department-scoped rules
