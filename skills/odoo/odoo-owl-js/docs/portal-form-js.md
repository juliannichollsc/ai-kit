# Portal Multi-Step Form JS Pattern

## Features
- Step-by-step wizard UI (no page reload)
- File upload with type/size validation
- AJAX submit with inline error display
- Loading state during submission

## Full Implementation

```javascript
// static/src/js/portal_form.js
'use strict';

(function () {
    const MAX_FILE_SIZE_MB = 5;
    const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp', 'application/pdf'];

    class MultiStepForm {
        constructor(formEl) {
            this.form = formEl;
            this.steps = Array.from(formEl.querySelectorAll('[data-step]'));
            this.currentStep = 0;
            this.fileInputs = [];
            this._init();
        }

        _init() {
            this._showStep(0);
            this.form.querySelectorAll('[data-next]').forEach(btn => {
                btn.addEventListener('click', () => this._nextStep());
            });
            this.form.querySelectorAll('[data-prev]').forEach(btn => {
                btn.addEventListener('click', () => this._prevStep());
            });
            this.form.querySelectorAll('input[type="file"]').forEach(input => {
                this.fileInputs.push(input);
                input.addEventListener('change', (e) => this._validateFile(e.target));
            });
            this.form.addEventListener('submit', (e) => this._submit(e));
        }

        _showStep(index) {
            this.steps.forEach((step, i) => {
                step.style.display = i === index ? 'block' : 'none';
            });
            this.currentStep = index;
            this._updateProgress();
        }

        _nextStep() {
            if (!this._validateCurrentStep()) return;
            if (this.currentStep < this.steps.length - 1) {
                this._showStep(this.currentStep + 1);
            }
        }

        _prevStep() {
            if (this.currentStep > 0) this._showStep(this.currentStep - 1);
        }

        _updateProgress() {
            const progress = this.form.querySelector('[data-progress]');
            if (progress) {
                progress.textContent = `Step ${this.currentStep + 1} of ${this.steps.length}`;
            }
        }

        _validateCurrentStep() {
            const step = this.steps[this.currentStep];
            let valid = true;
            step.querySelectorAll('[required]').forEach(field => {
                if (!field.value.trim()) {
                    this._showFieldError(field, 'This field is required.');
                    valid = false;
                } else {
                    this._clearFieldError(field);
                }
            });
            return valid;
        }

        _validateFile(input) {
            const file = input.files[0];
            if (!file) return true;
            const errorEl = input.parentElement.querySelector('.file-error');

            if (!ALLOWED_TYPES.includes(file.type)) {
                if (errorEl) errorEl.textContent = 'Invalid file type. Use JPG, PNG, or PDF.';
                input.value = '';
                return false;
            }
            if (file.size > MAX_FILE_SIZE_MB * 1024 * 1024) {
                if (errorEl) errorEl.textContent = `File must be under ${MAX_FILE_SIZE_MB}MB.`;
                input.value = '';
                return false;
            }
            if (errorEl) errorEl.textContent = '';
            return true;
        }

        _showFieldError(field, message) {
            let errorEl = field.parentElement.querySelector('.field-error');
            if (!errorEl) {
                errorEl = document.createElement('span');
                errorEl.className = 'field-error text-danger small';
                field.parentElement.appendChild(errorEl);
            }
            errorEl.textContent = message;
            field.classList.add('is-invalid');
        }

        _clearFieldError(field) {
            const errorEl = field.parentElement.querySelector('.field-error');
            if (errorEl) errorEl.textContent = '';
            field.classList.remove('is-invalid');
        }

        async _submit(e) {
            e.preventDefault();
            if (!this._validateCurrentStep()) return;

            const submitBtn = this.form.querySelector('[type="submit"]');
            const formData = new FormData(this.form);

            submitBtn.disabled = true;
            submitBtn.innerHTML = '<span class="spinner-border spinner-border-sm"></span> Sending...';

            try {
                const resp = await fetch(this.form.action, {
                    method: 'POST',
                    body: formData,
                    headers: { 'X-Requested-With': 'XMLHttpRequest' },
                });
                const data = await resp.json();

                if (data.success) {
                    window.location.href = data.redirect || '/service/success';
                } else {
                    this._showServerErrors(data.errors || {});
                }
            } catch (err) {
                this._showGlobalError('Network error. Please try again.');
            } finally {
                submitBtn.disabled = false;
                submitBtn.innerHTML = 'Submit';
            }
        }

        _showServerErrors(errors) {
            Object.entries(errors).forEach(([field, msg]) => {
                const input = this.form.querySelector(`[name="${field}"]`);
                if (input) this._showFieldError(input, msg);
            });
        }

        _showGlobalError(message) {
            let el = this.form.querySelector('.global-error');
            if (!el) {
                el = document.createElement('div');
                el.className = 'global-error alert alert-danger';
                this.form.prepend(el);
            }
            el.textContent = message;
        }
    }

    document.addEventListener('DOMContentLoaded', () => {
        document.querySelectorAll('.multi-step-form').forEach(form => {
            new MultiStepForm(form);
        });
    });
})();
```

## HTML Structure

```html
<form class="multi-step-form" t-att-action="'/service/submit'" method="post">
  <input type="hidden" name="csrf_token" t-att-value="request.csrf_token()"/>
  <div data-progress>Step 1 of 3</div>

  <div data-step="1">
    <div class="form-group">
      <label>Full Name</label>
      <input name="client_name" class="form-control" required="required"/>
    </div>
    <button type="button" data-next class="btn btn-primary">Next</button>
  </div>

  <div data-step="2" style="display:none">
    <div class="form-group">
      <label>ID Photo</label>
      <input name="id_photo" type="file" accept=".jpg,.png,.pdf"/>
      <span class="file-error text-danger small"></span>
    </div>
    <button type="button" data-prev class="btn btn-secondary">Back</button>
    <button type="button" data-next class="btn btn-primary">Next</button>
  </div>

  <div data-step="3" style="display:none">
    <button type="submit" class="btn btn-success">Submit</button>
  </div>
</form>
```
