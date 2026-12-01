# InvoiceFlow AI — Automated B2B Invoice Follow-Up & Google Sheets AR Suite (n8n + OpenAI)

**Stop chasing overdue B2B invoices manually.**
Built by **[ShipFlow](https://shipflow.gumroad.com)**, **InvoiceFlow AI Lite** is a free, open-source n8n workflow that scans your Google Sheets invoice ledger every morning at 9 AM, filters unpaid overdue invoices (`Days_Overdue >= 1`), and drafts polite payment reminders using `gpt-4o-mini`.

![InvoiceFlow AI Pro by ShipFlow](./assets/invoiceflow_pro_banner.jpg)

---

## Lite (Free Open Source) vs. Pro vs. Agency

| Feature | Lite (Free) | Pro ($69) | Agency ($149) |
| :--- | :---: | :---: | :---: |
| Daily 9 AM Overdue Invoice Scanner | Yes | Yes | Yes |
| GPT-4o-mini Reminder Drafter | Polite Only | 4-Stage Tone Escalation | 4-Stage Tone Escalation |
| 3-Day Cooldown Guard (No Double-Emailing) | — | Yes | Yes |
| Automatic Gmail Draft Creation | — | Yes | Yes |
| Ledger Sync + `FollowUp_Log` Audit Trail | — | Yes | Yes |
| Slack / Discord High-Risk AR Alerts | — | Yes | Yes |
| Production Dead-Letter Error Handler | — | Yes | Yes |
| Full-Bleed **LUXE Google Sheets Cashflow Dashboard** | — | Yes | Yes |
| Unlimited White-Label Client Installs | — | — | Yes |

> **Launch Offer (25% Off):** Get **InvoiceFlow AI Pro** for **25% off** with code **`LAUNCH25`**:
> **[Download InvoiceFlow AI Pro on Gumroad](https://shipflow.gumroad.com/l/invoiceflow-pro/LAUNCH25)**

---

## 3-Step Quick Start (Lite)

1. **Create Your Google Sheet Ledger:**
   Open `https://sheets.new`, rename `Sheet1` to `Invoices_Ledger`, and import [`Invoices_Demo_Data.csv`](./Invoices_Demo_Data.csv).
2. **Import the n8n Workflow:**
   Import [`00_InvoiceFlow_Lite_FREE_Funnel.json`](./00_InvoiceFlow_Lite_FREE_Funnel.json) into your n8n workspace.
3. **Connect Credentials & Run:**
   Add your Google Sheets OAuth2 credential (paste your Sheet ID) + OpenAI API credential, then click **Execute Workflow**.

---

## License
MIT License — see [`LICENSE`](./LICENSE).
