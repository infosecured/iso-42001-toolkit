# Verification scope · v1.4.1

The workbooks are designed for desktop Excel. The publisher ran these automated checks on 25 December 2026 in LibreOffice Calc and with Microsoft's Open XML SDK. They test the workbook's own rules. Nobody outside InfoSecured.ai has audited it.

| Check | Result |
| --- | --- |
| Full recalculation, stored values compared | No differences in 12,590 Toolkit and 12,596 Example formulas |
| Regression suite | 3,036 checks in 46 scenarios passed |
| Closure rules | 37 closure cases passed in each workbook |
| Date rules | 27 cases passed |
| Pasted data | Values with extra spaces, values outside the dropdown lists and cells with only spaces are flagged in every case tested |
| Office file format | No errors in the two workbooks or the ten Word templates |
| Links inside the workbooks | 891 in the Toolkit and 884 in the Example; every target exists |

The worked Example contains 70 eligible criteria, 31 assessed designs, 22 fully implemented criteria and 39 controls with no evidence ID. It records four open high or critical findings, four overdue actions, one closure needing review and 38 rows to check. The unfinished work is there on purpose.

These checks don't show that your judgments are right, that a control works or that every computer behaves the same. Not everything has been tested in desktop Excel, in browsers, with screen readers or on printers. Read the [known limitations](COMPATIBILITY.md).

Want to check it yourself? Use [the test tasks](TESTING.md) on a practice copy, and send what you find, with fictional examples only, through [the feedback page](https://infosecured.ai/iso-42001-toolkit/feedback/).
