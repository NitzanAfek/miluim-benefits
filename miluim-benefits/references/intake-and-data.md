# Intake and data sources

## Intake checklist (ask once, short)
1. Form 3010 (PDF). Full range, from 2023. It lists every service period, order type (צו 8 or other) and days.
2. אישור 39ב for last year (for the tax credit points). Available from the miluim site in January.
3. Activity tier (מדרג) for each period, and combat formation yes or no. If unknown, the miluim payslips show the tier per day.
4. Unit designation for business grants: front (0 to 2) or rear (3 to 4). Home guard counts as rear. Ask the unit if unknown.
5. Children: birth dates. Spouse: salaried, self-employed, not working, on maternity leave (birth date).
6. Work: salaried (employer, payroll contact), self-employed (עוסק פטור / מורשה, accountant), or both. For a business: opening date, is it active, last invoice date, why activity changed, and which turnover-grant periods were already filed.
7. Service still ongoing? Expected end date.
8. What they already got (or permission to read the personal area).
9. Where receipts live: which email account, bit, PayBox, bank, WhatsApp.

## Where each piece of data lives
| Data | Where | How to read it |
|---|---|---|
| Service days, tier per day, grants paid, requests and their status, Reserve Fund caps | miluim.idf.il personal area (user logs in) | Pages are rendered by JavaScript: plain web fetch returns nothing. Read with the browser (page text, or `document.body.innerText`). Export to a local markdown file without ID or bank numbers |
| Vacation vouchers, Fighter balance, card transactions | Cal reservist card site (user logs in) | Read balances per voucher and their expiry |
| Reserve pay claimed by the employer | Bituach Leumi employer portal (employer side) | Ask payroll for screenshots of the claims list |
| Previous Tax Authority grants, decisions, appeals | Tax Authority personal area, "צפייה בנתוני תביעה קיימת"; decision letters arrive by email from taxes.gov.il | Read the claim list: request number, period, status, amount paid or offset |
| VAT turnover per period | Tax Authority VAT system, "דוחות מע"מ" | Read each period's zero-rated and taxable sales, and note corrections and their dates |
| Receipts | Email, bit, PayBox, bank, WhatsApp | See queries below |

## Email search for receipts
Search each account separately (personal accounts are often a second Gmail login). Run several narrow queries rather than one big one, and read the attachments: the amount is often only in the PDF.
- Providers' billing systems: `from:(sumit OR greeninvoice OR morning OR icount OR ezcount OR invoice4u OR cardcom OR grow)`
- Words: `קבלה OR חשבונית` combined with one of: `טיפול`, `עיסוי`, `פסיכולוג`, `רפלקסולוגיה`, `דיקור`, `CBT`, `קלינאית`, `ריפוי בעיסוק`, `קייטנה`, `בייביסיטר`, `אינסטלטור`, `חשמלאי`, `מנעולן`, `טכנאי`, `הדברה`
- Date bound from `after:2023/10/07`.
- Payment apps: bit and PayBox confirmations (screenshots in WhatsApp or photos), bank transfers with "עבור: טיפול".
Watch for false hits: receipts the user's own business issued (income, not expense), assessments that are not treatment, and claims already rejected.

## Reading form 3010 and 39ב
- 3010 shows periods, order type and day counts. It may lag the personal area by days or weeks: the personal area is usually more current. When they differ, use the personal area for planning and regenerate 3010 later for payroll.
- In continuous service every calendar day counts, not only shift days.
- 39ב shows qualifying days for the tax credit points of the following tax year.

## Collecting from a spouse or a helper
When the spouse or their assistant collects receipts, give them a brief with: the service periods (babysitter and repairs count only inside them), the categories and what proof each needs, where to search, and the output (one folder per section plus one table: section, expense date, matching service period, paid to, amount, payment method, file name, what is missing). Tell them to collect only, not submit or send anything.
