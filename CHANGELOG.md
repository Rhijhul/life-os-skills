# Changelog

Newest first. One entry per release: date, version, what changed.

## Personal Finance Dashboard v1.9 · 10-Dec-2026

- **Saving closes the month:** "Save <Month>" on a past month also closes it (`status: closed`, `closed_on`). A saved record is a frozen copy for reference and the Notion export; nothing calculates from it.
- **Month picker labels itself:** plain year numbers and month names without a year; a past month not yet saved shows "· to close", the current month "· now" (listed even before its figures exist), the next month "· next" (also when it falls in the next year). No typing, no dates to set.
- **Reopen works:** reopening a reviewed section writes an explicit open entry, so the section can be reviewed again online and offline.
- **Loans review:** the month's checked loan balance is `months.loan_outstanding` (from the loan statement), compared with `loans/home.outstanding`.
- **Tax:** new "Employer tax sheet (salary only)" row from the employer's monthly tax projection (`tax.employer`): taxable salary, tax, still to deduct and the monthly TDS to March. Year-to-date gross alignment with the payslip.
- **Like for like:** "Wealth added this month" adjusts an earlier total saved on a different basis; partial card months compare only the cards that are in for both months (a ₹0 card counts as in).
- **Goal reserve and emergency fund:** regular monthly adds come from `settings.main.ef_plan` / `travel_plan`, so a one-off extra stays in its month.
- **Cash flow:** compact summary cards; both charts grow to fill their panels (resize-aware). One-line Month-by-month note on Overview.
- **Notion export:** the monthly-records parent and yearly pages come from `settings.main.notion_records` (no hard-coded ids).
- **Docs and scripts:** SOP schema for `ef_plan`/`travel_plan`, `notion_records`, `loan_outstanding`, `closed_on`, `tax.employer`, review `kind` and Reopen, partial card months; picker rules; SKILL rules 15–16. Sample data adds an employer tax sheet, monthly plans and a loan balance.

## Personal Finance Dashboard v1.8 · 28-Nov-2026

- **Monthly record (new, To-do):** one compact panel per month (last saved date, salary-account check status, up to three items that need you) and one button, "Save <Month Year>". It stores a copy of the month's figures, dated balances for every account, each card's bill and paid status and the check status in `records/<YYYY-MM>`; saving again replaces it. Works while the statement is pending; saved automatically from the 10th if you forget. Review details and the Notion export sit behind one Details control.
- **Months open themselves:** on the 1st the page creates the new month from last month's fixed items and a salary already reported for it (`months.next_salary`); a weekly task can do it if the page was not opened.
- **Forecast vs actual:** each month is compared with the latest forecast saved before it began (Actual only when none); the page saves a fresh forecast once in the last week of every month. The duplicate "Save this forecast" button is gone; "Save current forecast as baseline" stays as optional.
- **Reconciliation, simplified:** one salary-account statement per month (`months.stmt`) with opening and closing balances; other accounts are balance-only; card payments matched to bills by card and bill month (bill and debit kept separate, small differences not flagged); one status line and corrections only for items that need you. Budget-month labels for salary and rent ("Oct payslip (pays Nov)").
- **Review evidence:** `review.<section>.cov` records what was checked and the value checked, so a later change flags only that item; "received" is kept apart from "checked".
- **Investments:** fund XIRR column (Gain → Total return), first-buy pills, one-line pills on tiles with hover/tap text; PPF maturity pill.
- **Tax:** "Still needed for this year" is collapsible (closed by default) and holds the not-tax-advice note.
- **Docs and scripts:** SOP schema for `stmt`, `review`, `next_salary`, `records`, `bank.hist_at`; month opening, monthly record and reconciliation views; monthly documents list; SKILL rules 13–14; `validate_data.py` checks `records` and `stmt`.

## Personal Finance Dashboard v1.7 · 20-Nov-2026

- **Income → Salary journey (new):** from offer, appraisal and promotion letters (`settings.main.salary_journey`). Tiles for current CTC, growth per year (CAGR), last raise and since joining the current employer; views Timeline (step chart with markers by kind), By year (CTC at year end by employer, "Flat" years with a reason) and Raises (one bar per change, negatives below zero); 3Y / 5Y / 10Y / All window; hover, tap and arrow-key readout; works offline.
- **Month rule:** a month record is the money available to spend that month; salary credited at the end of the previous month belongs to it, reimbursements paid with a salary belong to the month after. Income shows one line: "Credited end <prev>, for <month> · incl. ₹X other money in".
- **Tax:** brought-forward losses (`losses_cf` with `cat` spec / stcl / ltcl) are applied in the estimate as the law allows. Capital gains rows get gain/loss bars, a brought-forward row and an LTCG bar showing what absorbed this year's gains and the tax-free room left before 31 March. Losses carried forward show as one bar per type with the last usable year. The tax table fills its column.
- **Investments:** By market cap and By sleeve split their panel 50:50; Results verdict bar carries data labels.
- **Overview:** Money moments cards have equal heights; Cash flow side-panel amounts right-aligned.
- **Docs and scripts:** SOP schema (salary_journey, losses_cf, month rule), Income and Tax views, onboarding asks for the full ITR and salary letters; `validate_data.py` checks `salary_journey` and `losses_cf`. Sample data adds a fictional salary journey, carried-forward losses and intraday.

## Personal Finance Dashboard v1.6 · 19-Nov-2026

- **Card spend = full statements.** Money anyone pays you back is Other money in for the month it arrives; no tagging or matching to card months. Forecast card payments use the median of recent (bills − money received back).
- **Money in moves the bank balance:** an actual receipt dated on or after the account's balance date adds to that account; editing or deleting it moves the balance back (online and offline). Savings shows "+ ₹X money in since".
- **Cards → Spending:** 3M / 6M / 12M period toggle; new **Credit limits** panel (total limit, last billed, credit utilisation with Healthy / Fine / High, one row per issuer with an equal-length bar, hover readout and editable limit). New `settings.main.card_limits`.
- **Statement items:** optional category *EMIs, fees & cashback* so every statement adds up to its bill; left out of milestones, top merchants and biggest purchases.
- **Trends:** card bills by card and due month (from `cards.bills`); click opens that statement.
- **Benefits & targets** redesigned (summary tiles, one card per issuer, two columns); gold style on All cards, Card detail, Benefits and Rewards; Rewards worth shows value and % of wallet.
- **Savings:** locked accounts keep the standard card size ("Locker lien" / "Locked deposit" tag).
- **Tax:** returns can carry `everified`, `status` and `ack`; optional `tax_refund_plan` note; `tds.q26as`.
- **Fixes:** Card detail no longer sticks on lifetime-free cards; card year label for cycle-day cards.
- **Docs and scripts:** SOP schema and views updated, SKILL rule 12 and master-prompt rules for full-statement spend; `validate_data.py` checks `card_limits` and warns on legacy `covers_card`. Sample data adds credit limits and an Other money in entry; the sample shows Salary + Other income only (no rent).

## Personal Finance Dashboard v1.5.1 · 18-Nov-2026

- **Cash flow:** the minimum buffer is editable at the top right of the buffer chart ("Minimum buffer ₹…"). It saves to `settings.main.bank_floor` (offline: this browser) and updates the summary cards, the minimum line, the salary-account floor on Savings and the Overview checks at once.
- **Docs:** SOP for the editable minimum; sample dashboard, screenshot and zip refreshed.

## Personal Finance Dashboard v1.5 · 18-Nov-2026

- **Cash flow ahead (new section):** recorded months plus a forecast to the financial-year end (31 March), with a 3M / 6M / YTD history window, year select and calendar spacing.
  - **Summary cards:** *Restore minimum buffer* (top-up needed to bring the salary account back to its minimum, dated; opens Savings), *Monthly adjustment needed* (average forecast gap, or average surplus; opens the assumptions), *Extra spending room* (one-off spending today that keeps the minimum through the forecast; selects the limiting month).
  - **Charts:** monthly surplus / shortfall (Recorded and Forecast bands, hover readout, click to select) and the salary-account buffer line (recorded after-bills figures, latest bank balance, month-end forecast, minimum line; hover and click).
  - **Month panel:** money in and out for the selected month. Salary, other income, mutual funds and stocks are the same month records Income and Investments use, so edits show everywhere; forecast months take one-month overrides.
  - **Other money in:** new `inflows/*` collection; each receipt is editable; a receipt that repays a card payment is matched to that payment's month and counts once.
  - **Adjust assumptions** drawer: raise month and %, SIP step-up % and start month, future stock buying, card-spend averaging; live preview, Apply (saves a dated forecast copy) and Reset. New `settings.main.cf`.
- **Cards:** statements update card totals the day they arrive (month marked "so far" until complete).
- **Savings:** new account need `locked` (e.g. a fixed deposit under a lien), never counted as spare cash.
- **Sidebar:** nav fills the full height; the next year is listed (greyed) in the year picker until its first month.
- **Docs and scripts:** SOP schema for `inflows` and `settings.cf`, Cash flow view 4.3b, onboarding question and checklist items; SKILL rule 12 (one monthly record, shared everywhere); `validate_data.py` checks `inflows`, `cf` and the `locked` need. Sample profile shows "Other income" instead of rent.

## Personal Finance Dashboard v1.4 · 17-Nov-2026

- **Bills:** next month's card bills show under this month as soon as their statements arrive, with a Paid tick for paying early and reminders 3 days before each due date, across the month change.
- **Month picker:** the next month appears as "<Mon> · next" once its first bill is in (trial); the page still opens on the current month, and empty sections say when they start.
- **Overview:** Needs attention moved to the top of To-do, with a count badge on the To-do link, so the Overview is shorter.
- **Wealth:** "Where the money is" bar is interactive (hover/tap readout, card highlight, click to card); the Cash group has its own accent colour.
- **Layout:** sidebar spacing scales with window height so it never scrolls; action chips and labels stay on one line; GoldBEES row matches the stocks.
- **Docs:** SOP for the next-month bills, upcoming month, Needs attention placement, sidebar spacing and the interactive bar.

## Personal Finance Dashboard v1.3 · 17-Nov-2026

- **Savings accounts (new):** one slim card per bank with a click-to-edit balance and what it must hold (salary floor, petty cash, emergency fund, next EMI, a deposit held for someone, or nothing); Total / Earmarked / Available tiles and a share bar. New collection `bank/*`.
- **Overview:** first card is now "Spare cash": free money per account and a "Move ₹X to <salary account>" line; Needs attention pills (bills due, accounts short, low floor, stale balances, expiring points, renewals, review due, tax refund pending); Net worth tile; shorter tile text.
- **Net worth (new section):** financial assets + home − loans in a 50:50 card, interactive rows (hover detail, click through to Investments / Loans), editable home value, net worth by month columns with values. Savings balances now feed the emergency fund and a new "Other bank cash" line in the Cash class.
- **Tax (new):** tax-year estimate under the new regime (2026-27 slabs, 87A rebate, cess), capital-gains set-off and LTCG exemption meter, TDS by month, past returns, losses carried forward, refund alert. New collection `tax/fy*`.
- **Retirement:** "Today vs plan" on one concise line; tracked corpus chart on a real time axis.
- **Optional yearly charge** (e.g. a bank locker fee) held in the EMI account in season, with Bills ticks (`settings.sbi_locker`).
- **Docs and scripts:** SOP schema 2.15–2.16 and views 4.16–4.17, onboarding and monthly steps for balances and tax; SKILL rules 10–11; `validate_data.py` checks `bank` and `tax`.

## Personal Finance Dashboard v1.2 · 16-Nov-2026

- **Cards → Rewards:** points wallet with ₹ per point for each redemption route, one row per points account, editable balances, a "Record a redemption" form (vouchers, transfers to partners, statement credit), expiry list, which-card-for-which-spend, points by statement and cashback by statement. New collection `rewards/main`.
- **Insurance:** Combined view works with any insurer (uses the first term and health policy that have a history).
- **Fixes:** Retirement panel no longer scrolls sideways on phones; card colours and names fall back cleanly for any card id; the term cover tile names the insurer from the data.
- **Docs:** SOP schema 2.14 (`rewards/main`), Rewards view, monthly rewards step, onboarding question for points; SKILL rule "one row per points account".

## Personal Finance Dashboard v1.1 · 15-Nov-2026

- **Performance vs benchmark** for mutual funds and US stocks: 3M / 6M / 12M / Since bought, one row per holding against its own index; "since bought" puts the same buys into the index on the same dates.
- **Retirement at 60:** chart fills the panel; half-yearly check (every May and Nov) with saved plan line, actual dots, beat/miss columns and a review table (`invest/planreview`); tighter layout; settings open independently.
- **Mutual funds:** Equity vs debt donut under By category.
- **Bills:** monthly insurance premium gets a tick; any overdue item flips the month status.
- **Insurance:** Combined premiums view; card details collapsed; financial-year premium history.
- **Money moments:** donuts replaced by split bars; every card opens its section.
- **Layout:** Light / Dark switch (Light default), PPF & NPS bars always visible, dotted separators between stacked charts, holdings by account expanded.
- **Docs:** SOP and SKILL rules for per-fund benchmarks and short notes; refresh steps for the new fields.

## Personal Finance Dashboard v1.0 · 14-Nov-2026

- First public release.
