# Compatibility and known limitations · v1.4.1

The toolkit is built for a current desktop version of Microsoft Excel with automatic calculation. Excel for the web, Mac, Google Sheets, screen readers and printers have not been fully tested.

## Before opening the files

1. Compare the SHA-256 of the Practitioner ZIP with the checksum on the release page. Extract all files together.
2. Dropdowns, date entry and calculations need **Enable Editing**. Select it only on a copy you trust, if your organization allows it. In Protected View, the three dots beside the tabs may stop partway. The small arrows at the lower left and **All tabs** on Start Here still work.
3. Start the blank workbook in `Reporting setup`. Enter the reporting date in B8 and organization ID in B9. Seven mapping rows that come filled in ask for that date at first. Each register has 100 prepared rows (6 to 105), and rows below that are not supported. Don't change an ID once you have used it, sort whole tables, and type only in input columns.

## Read these limits before interpreting any result

| Result | What to check manually |
| --- | --- |
| Complete / Valid | A failed test counts as done. A finished workflow does not mean that you conform, that somebody approved it or that the control works. Look at the scope, dates, sources, approvals and operating tests yourself. |
| Links checked | The records agree with each other. Check that the named person really did the review, that the evidence was valid when it was used and that the review supports the retest. If several things happened on one day, check the order. |
| Excluded controls | The workbook can't read what a decision says. An Approved record whose text rejects the exclusion still counts and lowers the eligible total. Open every decision and check who approved it. |
| Recorded open high or critical | A finding marked Closed leaves this count even when its closure has no support. Look at Closures needing review as well, and compare both with the findings register. Clearing the state of a finding can also remove its warning. |
| Unavailable | A control ID that is missing or repeated, or a control linked to a row that does not exist, holds back the first three Dashboard totals. Open findings and overdue actions are still counted. |
| Reviewed | Open the original document and check its version, status, period and date. Take a closer look if the document is retired or was reviewed before it took effect. |

**Pasted data.** The dropdowns accept only listed values, but pasting can replace them. The checks report a value that is not on the list, extra spaces included, and a cell that holds only spaces. They cannot tell whether a listed value or a name is true. Compare imported records with their source.

**More than one scope.** Two scopes can each have an open decision on the same criterion. Check the rows as well as the totals.

**Working rules.** Give all versions of one document the same Artifact ID, and give other documents a different one. Write separate findings for a design failure and an operating failure, because they need different retests. A document link can lead outside the workbook, so look at the address before you open it.

See [public releases](CHANGELOG.md) for the version history and [verification scope](VERIFICATION.md) for the checks performed.
