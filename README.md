# FormForge API

Form rendering API — convert JSON form definitions to beautiful, interactive HTML forms with validation and multiple themes.

## Quick Start

```bash
# Get your free API key
curl -X POST https://formforge-api.vercel.app/api/signup \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com"}'

# Render a form
curl -X POST https://formforge-api.vercel.app/api/json-to-form \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Contact Form",
    "fields": [
      {"name": "email", "type": "email", "label": "Email", "required": true},
      {"name": "name", "type": "text", "label": "Full Name"},
      {"name": "message", "type": "textarea", "label": "Message"}
    ],
    "theme": "modern"
  }'
```

## Features

- **10 field types**: text, email, number, textarea, select, checkbox, radio, date, tel, url
- **3 themes**: modern (clean/minimal), corporate (professional blue), playful (rounded/colorful)
- **Built-in validation**: Required fields, email format, number ranges
- **Accessible**: ARIA labels, keyboard navigation, screen reader support
- **Zero dependencies**: Self-contained HTML/CSS output
- **Responsive**: Mobile-first design

## Pricing

| Tier | Rate Limit | Price |
|------|-----------|-------|
| Free | 20 forms/day | $0 |
| Builder | 300 forms/day | $14/month |
| Enterprise | Unlimited | $39/month |

## API Reference

### POST /api/json-to-form

Converts a JSON form definition into a fully styled, interactive HTML form.

### POST /api/signup

Create a free-tier API key.

## Related Products

- [DocForge API](https://docforge-api.vercel.app) — Document format conversion (Markdown, CSV, JSON, TXT to HTML)
- [ReportForge API](https://reportforge-api.vercel.app) — Professional report generation from CSV/JSON data

## License

MIT
