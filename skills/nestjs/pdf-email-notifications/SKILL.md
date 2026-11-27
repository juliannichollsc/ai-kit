---
name: pdf-email-notifications
description: >
  Covers the notifications pipeline: Puppeteer HTML-to-PDF generation in
  InvoicePdfService, Handlebars email templates via @nestjs-modules/mailer in
  EmailService with ECONNRESET retry, and how NotificationsService orchestrates
  both using Promise.all + NotFoundException guards.
  Use when modifying a transactional statement email, adding new PDF templates,
  changing email transport config, or building any feature that generates and
  sends documents to users.
  Apply when touching notifications/, email/, or pdf/ directories.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# PDF + Email Notifications Pattern

## Module structure

```
notifications/
  notifications.controller.ts
  notifications.service.ts      ← orchestrator: fetch data → PDF → send email
  notifications.module.ts
  dto/
  interfaces/
  pdf/
    invoice-pdf.service.ts      ← Puppeteer: HTML string → Buffer
    assets/                     ← SVG logo + PNG watermark (loaded at startup)
  email/
    email.service.ts            ← @nestjs-modules/mailer: sends with attachment
    email.module.ts             ← MailerModule.forRootAsync wiring
    adapters/handlebars.adapter.ts
    templates/                  ← .hbs template files
```

---

## InvoicePdfService — HTML to PDF Buffer

Generates a PDF from an HTML string using Puppeteer. Assets (logo, watermark) are
loaded once on module init as base64 data URIs to avoid fs reads on every request:

```typescript
@Injectable()
export class InvoicePdfService implements OnModuleInit {
  private logoBase64: string;
  private watermarkBase64: string;

  onModuleInit() {
    const assetsDir = join(__dirname, 'assets');
    const logoSvg = readFileSync(join(assetsDir, 'logo_black.svg'));
    const watermarkPng = readFileSync(join(assetsDir, 'watermark_1.png'));
    this.logoBase64 = `data:image/svg+xml;base64,${logoSvg.toString('base64')}`;
    this.watermarkBase64 = `data:image/png;base64,${watermarkPng.toString('base64')}`;
  }

  async generatePdf(group: IStatementGroup, periodLabel: string): Promise<Buffer> {
    const html = this.buildHtml(group, periodLabel);
    const browser = await puppeteer.launch({
      args: ['--no-sandbox', '--disable-setuid-sandbox'],  // required in Docker/Linux
    });
    try {
      const page = await browser.newPage();
      await page.setContent(html, { waitUntil: 'load' });
      const pdf = await page.pdf({
        format: 'A4',
        landscape: true,
        margin: { top: '10mm', bottom: '10mm', left: '8mm', right: '8mm' },
        printBackground: true,
      });
      return Buffer.from(pdf);
    } finally {
      await browser.close();  // always close, even on error
    }
  }
}
```

**HTML escaping:** always run user data through `esc()` before injecting into HTML:
```typescript
function esc(value: unknown): string {
  return String(value ?? '')
    .replace(/&/g, '&amp;').replace(/</g, '&lt;')
    .replace(/>/g, '&gt;').replace(/"/g, '&quot;');
}
```

Use `val()` for nullable fields that should show a placeholder when missing:
```typescript
function val(value: string | number | null | undefined): string {
  if (value === null || value === undefined || value === '') return PLACEHOLDER;
  return esc(value);
}
```

---

## EmailService — send with attachment + retry

Uses `@nestjs-modules/mailer`. Retries up to 2 times on `ECONNRESET` with linear
back-off (1s, 2s):

```typescript
async sendStatement(
  to: string,
  userName: string,
  periodLabel: string,
  pdfBuffer: Buffer,
): Promise<void> {
  const maxRetries = 2;
  let lastError: Error;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      await this.mailer.sendMail({
        to,
        subject: `Statement - ${periodLabel}`,
        template: 'statement',       // → templates/statement.hbs
        context: { userName, periodLabel },     // variables injected into the template
        priority: 'high',
        attachments: [{
          filename: `statement-${periodLabel}.pdf`,
          content: pdfBuffer,
          contentType: 'application/pdf',
        }],
      });
      return;
    } catch (error) {
      lastError = error as Error;
      if (attempt < maxRetries && lastError.message?.includes('ECONNRESET')) {
        await new Promise(r => setTimeout(r, 1000 * (attempt + 1)));
        continue;
      }
      throw lastError;
    }
  }
  throw lastError;
}
```

---

## EmailModule — MailerModule wiring

SMTP config is read from env vars at startup via `ConfigService`:

```typescript
MailerModule.forRootAsync({
  useFactory: (config: ConfigService) => ({
    transport: {
      host: config.get('EMAIL_HOST'),
      port: config.get<number>('EMAIL_PORT'),
      secure: config.get('EMAIL_SECURE') === 'true',
      auth: { user: config.get('EMAIL_USER'), pass: config.get('EMAIL_PASS') },
      tls: { rejectUnauthorized: false },
      pool: false,
      connectionTimeout: 10_000,
      greetingTimeout: 10_000,
      socketTimeout: 30_000,
    },
    defaults: { from: config.get('EMAIL_FROM') },
    template: {
      dir: join(__dirname, 'templates'),
      adapter: handlebarsAdapter,
      options: { strict: true },
    },
    verifyTransporters: true,
  }),
  inject: [ConfigService],
})
```

**Required env vars:** `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_SECURE`, `EMAIL_USER`,
`EMAIL_PASS`, `EMAIL_FROM`. Add all to `joi.validation.ts` and every `env/*.env`.

---

## NotificationsService — orchestration pattern

Fetches all required data in parallel, guards against missing records before
generating the document:

```typescript
const [invoiceWithCustomer, statementRows, globalDiscountRows] = await Promise.all([
  this.orderLinesRepository.findInvoiceWithCustomer(invoiceId, customerId),
  this.statementsRepository.findStatementByInvoiceId(invoiceId),
  this.statementsRepository.findGlobalDiscountsByInvoiceIds([invoiceId]),
]).catch((error) => {
  this.logger.error('NotificationsService->sendStatement fetch', error);
  throw error;
});

if (!invoiceWithCustomer) throw new NotFoundException(`Factura ${invoiceId} no encontrada`);
if (statementRows.length === 0) throw new NotFoundException(`No hay líneas de pedido`);

// map raw rows → typed objects, then generate + send
const pdfBuffer = await this.invoicePdfService.generatePdf(group, periodLabel);
await this.emailService.sendStatement(email, name, label, pdfBuffer);
```

Pattern rules:
- Use `Promise.all` for independent data fetches — never sequential awaits for unrelated queries
- Validate all required data before the expensive Puppeteer step
- Wrap only the PDF+send step in a separate try/catch with a contextual log

---

## Cross-module repository injection in NotificationsModule

`NotificationsModule` uses `OrderLinesRepository` from a different domain.
Register the entity in `forFeature` and add the repository class to `providers`:

```typescript
@Module({
  imports: [
    TypeOrmModule.forFeature([OrderLine], EDataBases.primary),
    StatementsModule,   // exports StatementsRepository
    EmailModule,
  ],
  providers: [
    NotificationsService,
    InvoicePdfService,
    OrderLinesRepository,  // ← declared here, not imported from its own module
  ],
})
export class NotificationsModule {}
```

Use this approach when you need a repository but not the full module's service.
When you need the service too, import the module and let it export the service.

---

## Checklist: adding a new document type

- [ ] New `I<Doc>Group` interface in `interfaces/`
- [ ] `InvoicePdfService.buildHtml` extended or a new service created following the same pattern
- [ ] All user data escaped via `esc()` / `val()` before HTML injection
- [ ] `browser.close()` in a `finally` block — never skip it
- [ ] Template `.hbs` file added under `email/templates/` for the email body
- [ ] New env vars documented in `joi.validation.ts` and all `env/*.env` files
- [ ] `Promise.all` for parallel data fetches; `NotFoundException` guards before PDF generation
