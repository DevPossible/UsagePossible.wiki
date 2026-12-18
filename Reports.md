# Reports

A report sums up a period: total spend, spend and utilisation by account, and the alerts raised in
the period. Everyone can open **Reports**, generate a report and download any report; only admins
schedule reports.

## Generate a report

Choose **From** and **To** (both days are included; the form proposes last month) and select
**Generate now**. The report is kept in history at once, titled "Spend and utilisation, 1 Oct 2026
to 31 Oct 2026". A period whose end is before its start is refused.

Tick **Include the agent's interpretation** for a short summary with one or two suggestions,
written by the LLM from the report's figures only and marked "written by the UsagePossible agent".
It needs the [agent](Assistant). Without it, or when the model fails, the report is still made, without the
interpretation, and says why.

## What a report holds

- **Total spend** in your install's currency, the same figures as [Spend](Spend) in its **Spread**
  view.
- **By account**: plan fees, usage charges and their total; utilisation, the share of the primary
  limit window used over the period (shown as "—" without readings); and the plan fees **paid but
  unused**.
- **Alerts**: each alert raised in the period, from 00:00 UTC on the first day to the end of the
  last day, with its time, severity and message.
- The **interpretation**, when it was asked for and could be written.

## History, viewing and downloads

History lists the latest 50 reports, newest first, with their period and when they were made.
Older reports are kept.

- **View** opens the report inside UsagePossible, with **Print**, **Download PDF** and **Download
  CSV**. Its address, `#/reports/<id>`, can be bookmarked or shared with anyone who can sign in.
- **PDF** is an A4 document, named `usagepossible-<first day>.pdf`.
- **CSV** is `usagepossible-<first day>.csv`: one line per account and a total line, then the
  alerts and the interpretation when there are any. Cells a spreadsheet would run as a formula are
  written as text.

On the desktop, downloads are saved in your Downloads folder.

## Scheduled reports

An admin adds a schedule under **Scheduled reports**: a name, **Monthly, on the 1st** or **Weekly,
on Monday**, a channel to send it to (or none, for history only) and whether to include the
interpretation. A schedule cannot be edited; delete it and add it again. Deleting a schedule keeps
the reports it made.

Scheduled reports run at 06:00 UTC for the period just ended: a monthly report on 1 November covers
October, a weekly report on a Monday covers the Monday to Sunday before. A schedule added on the
1st (or on a Monday) first runs a period later. **Run now** makes a schedule's report for the
period just ended at once and sends it, without moving its next run.

If UsagePossible was stopped past a run time, each schedule runs once when it starts again, for the
period just ended; earlier missed periods are not made.

### Sending

With a channel, the message's subject is the report's title and its text says "Your UsagePossible
report for 1 Oct to 31 Oct 2026 is ready."

- An **email** channel gets the PDF attached. On a server, choose **A link to the report** to send a
  link that opens it in UsagePossible instead; that needs `USAGEP_PUBLIC_URL` (see
  [Notifications](Notifications#reports-as-a-link)). Without it, and always on the desktop, the PDF
  is attached.
- Other channels get the message only.

A message that cannot be sent waits in the outbox like any other (see
[Notifications](Notifications)). The report stays in history either way.

## Licensing

Reports are in the free edition, scheduled reports included (see [Free and Licensed](Free-and-Licensed)).
