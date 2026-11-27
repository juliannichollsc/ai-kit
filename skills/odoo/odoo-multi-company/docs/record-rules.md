# Record Rule Reference Patterns

## 1. Standard Global Multi-Company (Every Model)

```xml
<record id="rule_{model}_multi_company" model="ir.rule">
  <field name="name">{Model}: Multi-Company</field>
  <field name="model_id" search="[('model', '=', '{model.name}')]"/>
  <field name="global" eval="True"/>
  <field name="domain_force">
    ['|', ('company_id', '=', False), ('company_id', 'in', company_ids)]
  </field>
</record>
```

`('company_id', '=', False)` allows legacy/shared records with no company. Always include.

---

## 2. Department Isolation (Group-Scoped)

Restricts access to tasks/projects belonging to a specific department.
Uses `&` to combine company check + department identifier.

```xml
<record id="rule_task_dept_alpha" model="ir.rule">
  <field name="name">Tasks: Alpha Dept Users</field>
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

**Note:** `ilike` allows partial match. Use `=` for exact project name match.

---

## 3. Inverse Department Rule (Hide Alpha from Beta Users)

```xml
<record id="rule_task_hide_alpha_from_beta" model="ir.rule">
  <field name="name">Tasks: Hide Alpha from Beta Users</field>
  <field name="model_id" ref="project.model_project_task"/>
  <field name="groups" eval="[(4, ref('my_module.group_beta_user'))]"/>
  <field name="domain_force">
    ['!', ('project_id.name', 'ilike', 'Alpha')]
  </field>
  <field name="perm_read" eval="True"/>
</record>
```

---

## 4. Multi-Company + Department Combined

```xml
<field name="domain_force">
  ['&amp;',
    '|', ('company_id', '=', False), ('company_id', 'in', company_ids),
    ('project_id.tag_ids.name', 'ilike', 'alpha')]
</field>
```

---

## 5. Calendar.event / Appointment OR-NULL Pattern

For models where `company_id` may be False (events without a company):

```xml
<field name="domain_force">
  ['|', ('company_id', '=', False), ('company_id', 'in', company_ids)]
</field>
```

---

## 6. Portal User Rule

Restrict portal users to only see their own records:

```xml
<record id="rule_my_model_portal" model="ir.rule">
  <field name="name">My Model: Portal Own Only</field>
  <field name="model_id" search="[('model', '=', 'my.model')]"/>
  <field name="groups" eval="[(4, ref('base.group_portal'))]"/>
  <field name="domain_force">
    ['|', ('partner_id', '=', user.partner_id.id),
          ('partner_id.commercial_partner_id', '=', user.partner_id.commercial_partner_id.id)]
  </field>
  <field name="perm_read" eval="True"/>
  <field name="perm_write" eval="False"/>
  <field name="perm_create" eval="False"/>
  <field name="perm_unlink" eval="False"/>
</record>
```

---

## 7. Shared Model — Read-Only for External Users

```xml
<!-- Model shared between departments; external group gets read-only -->
<record id="rule_shared_model_external_read" model="ir.rule">
  <field name="name">Shared Model: External Read Only</field>
  <field name="model_id" search="[('model', '=', 'shared.base.model')]"/>
  <field name="groups" eval="[(4, ref('my_module.group_external_user'))]"/>
  <field name="domain_force">[(1, '=', 1)]</field>
  <field name="perm_read" eval="True"/>
  <field name="perm_write" eval="False"/>
  <field name="perm_create" eval="False"/>
  <field name="perm_unlink" eval="False"/>
</record>
```

---

## Rule Loading in security_rules.xml Header

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
  <data>
    <!-- Rules defined here reference groups — so security_groups.xml must load first -->
    ...
  </data>
</odoo>
```
