# Post-Init Hook Patterns

## Purpose
Run idempotent setup operations after module installation.
Use for: assigning company_id to seed projects, creating default records,
patching existing records with new fields.

## Pattern 1: Assign company_id to a seed project

```python
# __init__.py or hooks.py
def post_init_hook(env):
    """Idempotent: safe to run multiple times."""
    Company = env['res.company']
    target = Company._get_alpha_company()
    if not target:
        return

    # Assign company to a project defined in data/
    project = env.ref('my_module.project_alpha_default', raise_if_not_found=False)
    if project and not project.company_id:
        project.write({'company_id': target.id})

    # Assign company to all tasks of that project
    tasks = env['project.task'].search([
        ('project_id', '=', project.id),
        ('company_id', '=', False),
    ])
    if tasks:
        tasks.write({'company_id': target.id})
```

## Pattern 2: Register in __manifest__.py

```python
# __manifest__.py
'post_init_hook': 'post_init_hook',
```

## Pattern 3: Patch existing records (SQL for bulk)

```python
def post_init_hook(env):
    """Backfill company_id on existing records using SQL for performance."""
    Company = env['res.company']
    target = Company._get_alpha_company()
    if not target:
        return

    env.cr.execute("""
        UPDATE project_task
        SET company_id = %s
        WHERE project_id IN (
            SELECT id FROM project_project WHERE name ILIKE 'Alpha%%'
        ) AND company_id IS NULL
    """, [target.id])
    env.cr.execute("UPDATE project_project SET company_id = %s WHERE name ILIKE 'Alpha%%' AND company_id IS NULL", [target.id])
```

## Pattern 4: Conditional on first install only

```python
def post_init_hook(env):
    # env.ref raises on re-install if record was deleted; handle gracefully
    stages = [
        ('stage_new',        'New',         1),
        ('stage_in_progress','In Progress', 2),
        ('stage_done',       'Done',        3),
    ]
    Company = env['res.company']
    target = Company._get_alpha_company()

    for xmlid, name, seq in stages:
        existing = env.ref(f'my_module.{xmlid}', raise_if_not_found=False)
        if not existing:
            env['project.task.type'].create({
                'name': name,
                'sequence': seq,
                'project_ids': [(4, env.ref('my_module.project_alpha_default').id)],
            })

## Notes

- Always use `raise_if_not_found=False` in `env.ref()` calls inside hooks.
- Prefer Python-level writes over raw SQL when record count is small.
- Use raw SQL (`env.cr.execute`) for bulk backfills (> 1000 records).
- Never commit inside a post_init_hook — Odoo manages the transaction.
- Log with `import logging; _logger = logging.getLogger(__name__)` for visibility.
