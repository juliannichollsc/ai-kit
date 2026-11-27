---
name: odoo-documents-enterprise
description: >
  Patterns for integrating with the Odoo 18 Enterprise Documents module. Covers:
  creating folder hierarchies programmatically, linking ir.attachment to
  documents.document, get-or-create folder pattern for per-record organization,
  uploading contract PDFs to a structured folder, company-scoped document access,
  and the relationship between ir.attachment and documents.document. Use when
  storing generated PDFs, signed contracts, customer documents, or any file
  that needs to appear in the Documents app organized by company/project/record.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
  globs: "**/{document,attachment,contract,pdf}*.{py,xml}"
---
# Odoo Documents Enterprise

## Quick Reference

| Pattern | Location | When to Use |
|---------|----------|-------------|
| Get-or-create folder | this file | One folder per project/task/customer |
| Link attachment to document | this file | After PDF generation |
| Folder hierarchy | this file | Root → Sub → Record level nesting |
| Company-scoped access | this file | Documents visible only to own company |
| Manifest dependency | this file | Add `documents` to depends |

## 1. Key Models

| Model | Purpose |
|-------|---------|
| `documents.document` | A file or shortcut in the Documents app |
| `documents.folder` | Container folder in Documents |
| `ir.attachment` | Binary file (base Odoo); document wraps it |

`documents.document` has `attachment_id` (M2O `ir.attachment`) — the actual file.
`documents.folder` has `parent_folder_id` for nesting.

## 2. Get-or-Create Folder Hierarchy

```python
def _get_or_create_folder(self, parent_folder, name):
    """Get existing folder by name under parent, or create it."""
    self.ensure_one()
    folder = self.env['documents.folder'].search([
        ('name', '=', name),
        ('parent_folder_id', '=', parent_folder.id),
        ('company_id', '=', self.company_id.id),
    ], limit=1)
    if not folder:
        folder = self.env['documents.folder'].create({
            'name': name,
            'parent_folder_id': parent_folder.id,
            'company_id': self.company_id.id,
        })
    return folder

def _get_record_folder(self):
    """Build: Root → Category → Record-specific folder."""
    self.ensure_one()
    ICP = self.env['ir.config_parameter'].sudo()
    root_folder_id = int(ICP.get_param('my_module.documents_root_folder_id', 0))

    root = self.env['documents.folder'].browse(root_folder_id)
    if not root.exists():
        # Fallback: create root folder if not configured
        root = self.env['documents.folder'].create({
            'name': 'Service Operations',
            'company_id': self.company_id.id,
        })
        ICP.set_param('my_module.documents_root_folder_id', root.id)

    # Level 2: category folder (e.g., project name)
    category_folder = self._get_or_create_folder(root, self.project_id.name)

    # Level 3: record folder (e.g., "Customer Name - Task ID")
    record_folder = self._get_or_create_folder(
        category_folder, f'{self.partner_id.name} - {self.id}')

    return record_folder
```

## 3. Link ir.attachment to documents.document

```python
def _attach_to_documents(self, attachment):
    """Create a documents.document entry wrapping an existing ir.attachment."""
    self.ensure_one()
    folder = self._get_record_folder()

    # Check if already linked
    existing = self.env['documents.document'].search([
        ('attachment_id', '=', attachment.id),
    ], limit=1)
    if existing:
        return existing

    return self.env['documents.document'].create({
        'name': attachment.name,
        'attachment_id': attachment.id,
        'folder_id': folder.id,
        'company_id': self.company_id.id,
        'partner_id': self.partner_id.id,
    })
```

## 4. Full Contract Upload Pattern

```python
def action_generate_and_store_contract(self):
    """Generate PDF report, save as ir.attachment, link to Documents."""
    self.ensure_one()

    # 1. Generate PDF via QWeb report
    pdf_content, _ = self.env['ir.actions.report']._render_qweb_pdf(
        'my_module.report_service_contract', self.ids)

    # 2. Create ir.attachment
    attachment = self.env['ir.attachment'].create({
        'name': f'Contract_{self.name}_{fields.Date.today()}.pdf',
        'type': 'binary',
        'datas': base64.b64encode(pdf_content),
        'res_model': self._name,
        'res_id': self.id,
        'mimetype': 'application/pdf',
    })

    # 3. Link to Documents app
    doc = self._attach_to_documents(attachment)
    return doc
```

## 5. Access Tags (Optional)

Control which Documents users can see a file:

```python
def _attach_to_documents(self, attachment):
    folder = self._get_record_folder()
    # Get or create an access tag for this document type
    tag = self.env['documents.tag'].search([
        ('name', '=', 'Contract'),
        ('sequence_id.name', '=', 'Service'),
    ], limit=1)
    return self.env['documents.document'].create({
        'name': attachment.name,
        'attachment_id': attachment.id,
        'folder_id': folder.id,
        'company_id': self.company_id.id,
        'tag_ids': [(4, tag.id)] if tag else [],
    })
```

## 6. Manifest

```python
'depends': ['project', 'documents', 'base'],
# documents is Enterprise — if not installed, module fails to install
```

## 7. Data — Configure Root Folder

```xml
<!-- data/documents_config.xml — run after install -->
<odoo>
  <data noupdate="1">
    <record id="documents_root_folder" model="documents.folder">
      <field name="name">Service Operations</field>
      <field name="company_id" ref="base.main_company"/>
    </record>
    <record id="param_root_folder" model="ir.config_parameter">
      <field name="key">my_module.documents_root_folder_id</field>
      <field name="value" ref="documents_root_folder"/>
    </record>
  </data>
</odoo>
```

## Anti-Patterns

| Anti-Pattern | Correct |
|---|---|
| Create `documents.document` without `folder_id` | Always set `folder_id` — orphan documents are invisible |
| Create duplicate document records | Search by `attachment_id` first |
| Hardcode folder IDs | Store root folder ID in `ir.config_parameter` |
| Use `documents` module without Enterprise license | Gate the feature with `env['ir.module.module'].search([('name','=','documents'),('state','=','installed')])` |
| Store `res_model/res_id` on `documents.document` | Use `attachment_id` → `ir.attachment` stores `res_model/res_id` |

## See Also

- `odoo-project-deals` skill — project.task model that holds documents
- `odoo-payments` skill — contract generation triggers document storage
- `odoo-security-roles` skill — folder-level access rules in Documents
