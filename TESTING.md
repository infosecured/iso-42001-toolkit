# Test the toolkit · v1.4.1

Not sure whether the toolkit behaves as it should on your computer? Try these tasks on a practice copy, alone or with a colleague. Anyone else who tests should get their own copy from the [official link](https://infosecured.ai/iso-42001-toolkit/). Note your Excel build, your screen size, how long each task took and where you needed help. If you see something other than the expected outcome, tell us.

Review [known limitations](COMPATIBILITY.md) and [feedback terms](FEEDBACK.md) first. Use fictional data only.

## Tasks and expected outcomes

| # | Task | Expected outcome |
|---|---|---|
| 1 | Open **Example**. | No repair dialog or error other than the normal download warning. Opens on **Start Here**; the tab strip shows **About InfoSecured.ai**, **Start Here**, **Dashboard** in that order. Dashboard shows 31 design assessed (44% of 70 eligible), 22 fully implemented, 39 without an evidence ID, 4 **Recorded open high/critical**, 4 overdue actions, and a red “Closures needing review: 1”. Data integrity says **Check 38 rows**. |
| 1a | Click **About InfoSecured.ai** (Start Here, row 4, right), then the right button at the bottom (**Start Your AIMS** in the Toolkit, **Open the Bank Example** in the Example). To test the embedded logo, try this step offline if permitted. Reconnect before checking web links. | The intro shows the InfoSecured logo (no broken-image box), the product name with v1.4.1, two lines about the workbook, and six lines: Created by, Published by, Updates, License, More guides and Contact. Below them are the copyright note, the outlined feedback link and two buttons; nothing overlaps. The right button returns to the task list, and **Toolkit Home** opens infosecured.ai. Print preview of the intro fits one page. |
| 1b | Look at the eight buttons at the upper left of any register, then click two of them and come back. | All eight are the same size and in the same place on every sheet: Start Here, Dashboard, AI systems, Risks, Controls (SoA), Evidence, Tests, Findings. The button for the tab you are on is dark navy with white text; on other tabs of that work area it is a darker blue. Visited buttons stay readable. Below the title, row 3 shows the next steps for that sheet and row 4 shows All tabs, Reopen a record, Find evidence and Trace a finding. |
| 1e | On Start Here, choose step 1, then use only **Next** until you reach the Dashboard. | You pass 16 tabs. Each shows its step number (1 to 10) under the title, and Back returns to the previous tab. |
| 1f | From any register, select **All tabs**. | The list of tabs is in view from its heading. The color beside each tab matches the tab strip. Note which row is at the top of your window if it is not the heading. |
| 1c | In the Example, open 33_Assessments. Without help, say which columns are required and which row has a problem. | Required columns have gold headers. TST-RAB-0002 has an amber ID, and Record check (column V) says *Missing test period*. |
| 1d | On 27_SoA, hover over a few criterion IDs in column B. Sort the table by Selection and hover again. | A short summary appears for each criterion and stays with its row after sorting. |
| 1g | On Start Here, select the four links under **Help on infosecured.ai** (rows 19 to 22, left). On the About tab, select **License**. | Each opens the matching page on infosecured.ai. |
| 1h | In a test copy of the Example, delete the control ID in 28_Control_Delivery, cell A77, and look at the Dashboard. Then undo. | Data integrity says **Check IDs on tab 28**, and the first three numbers say **Unavailable**. Undo brings back 31, 22 and 39. |
| 2 | From Start Here, find the missing AML operating evidence, who owns the follow-up, and what management kept restricted. | Read the operating test → TST-RAB-0002, conclusion *Insufficient evidence* (vendor logs not supplied). Finding FND-RAB-0001, open, High. Action ACT-HRB-0003, owner Vendor Risk Manager, status Blocked. Decision GDEC-RAB-0001 keeps restrictions; production deployment not accepted. |
| 3 | On 33_Assessments, scroll to the last column (V, Record check) and the last record row, then return to the task list. | The menu in columns A–B and the header rows stay visible at the far right and bottom. **Start Here** (upper left) returns to the task list in one click. |
| 4 | Find evidence: criterion 4.1, scope All, match 1, then 2, then 3. | Match 1: EVR-DMO-0001, *IMP-RAB-0101 / Design*; first control IMP-RAB-0101. Match 2: EVR-DMO-0001-O, *IMP-RAB-0101 / Operating*; second control IMP-DMO-0100, “No evidence ID”, document owner *None (no evidence ID)*. Match 3: both lists say there is no match at that number. |
| 5 | Reopen a record: choose Finding, FND-RAB-0001, Open record. Save, close, reopen. Sort the whole Findings table by Finding ID descending. Open record again. | The selection survives reopening and remains available when you return to Start Here. After sorting, Open record lands on the FND-RAB-0001 row. Changing the type to Action without changing the ID shows “Check record ID”. |
| 5a | Open the blank Toolkit. Click **Choose an ID** with the ID empty. Enter a missing ID on a test copy, then click **Check record ID**. Clear the type and click **Choose a type**. | The first two links select F20 and the last selects C20. No file prompt appears. No local program or browser opens. |
| 5b | In the Example, click **Example only** in 30 Evidence Index, then return to Start Here and click the operating test. | The first link selects column P in the same row. The operating test opens TST-RAB-0002. |
| 5c | Change the Example reporting cutoff in Reporting setup B8 on a copy. Then clear it. | Start Here keeps the fictional case date of 5 October 2026. The Dashboard follows the input and displays Set reporting date when B8 is cleared. |
| 6 | Try **Decisions**, **Glossary** and **Field guide** in the row **Look something up** on Start Here. | Each opens its tab in the same workbook. No link in either workbook points to a file on your computer. |
| 7 | Open a fresh copy of **Toolkit**. Look at the dashboard before entering anything. | The reporting area and the Overdue actions tile read **Set reporting date**; no 1899 or 1900 date appears. |
| 8 | In the Toolkit, enter reporting date 5 Oct 2026 and an organization, one scope, one system and use, complete criterion 4.1 (SEL-ISO-0001), add the control, the document and its design review. Save, close, reopen, continue. | All entries and the Reopen a record selection are still there. Record state on 28 shows *Inputs complete*. |
| 8a | Follow Level 2 of the tutorial exactly as printed, in a fresh copy of the blank Toolkit. Record the time for each step. | After Step 10, no ID in tabs 04, 10, 11, 15, 16, 23, 28, 30, 31, 33, 35 or 36 is amber. The Dashboard shows 1 design assessed, 1 fully implemented, and 0 for the other three numbers. |
| 8b | In the same copy, delete the Reviewer of TST-LUM-0001, then put it back. | The ID turns amber and Record check says *Missing Reviewer*. Both clear when the value is back. |
| 9 | Record an Effective design test and a Deficient operating test. Add a High finding and an open action due 20 Oct 2026. Then change the reporting date to 18 Dec 2026. | At 5 Oct: Design assessed 1 of 70; Recorded open high/critical 1; overdue actions 0. At 18 Dec: overdue actions 1. Clearing the date returns **Set reporting date**. |
| 10 | Close the finding citing the **design** test as the closure test. | Closure check shows an exception; Dashboard shows a red “Closures needing review: 1” even though Recorded open high/critical falls to 0. |
| 11 | Close the action with its own registered, approved evidence ID; register a second evidence ID for the retest document (Approved, owner, approver, version, location, effective and review dates, lifecycle Current); record an operating retest after the action that cites the finding, action and that evidence ID; review that evidence for the retest period; set the finding's closure test and review. | Closure check shows *Links checked*; “Closures needing review: 0”. |
| 12 | On the retest document in 30, delete the Accountable owner. Then restore it and set Document lifecycle to Superseded. | Each time the closure check names the evidence defect (for example “Retest evidence SEI-…: owner missing”) and the red closure warning returns. |
| 13 | Print preview Findings and the Evidence index. | Every record and column (including Closure check and Closure evidence review ID) appears; pages fit the page width; header rows repeat. |
| 14 | Repeat tasks 1, 5, 7 and 12 on any other Excel platform you use, if available. | Same results, or the difference is recorded as a limitation. |

## Check pasted data

On a separate copy after task 11, paste the word Unresolved with one trailing space into the contradiction column (M) of the retest review in tab 31. Record check says *Invalid Contradiction*, the closure check says *Check the cited evidence review*, and the red closure warning returns. Undo, then replace the reviewer with a single space. Record check says *Only spaces in a cell* and the closure warning returns again. Discard that test copy.

## Record for each task

Task number, Excel version and build, start and end time, pauses longer than 30 seconds, help requested (none expected), observed result, and whether it matched the expected outcome.

## Send your results

Use the [feedback page](https://infosecured.ai/iso-42001-toolkit/feedback/) or a public [Test report](https://github.com/infosecured/iso-42001-toolkit/issues/new/choose). Read [feedback terms](FEEDBACK.md) first. Include the task numbers, your Excel version and build, and for any failed task the expected and observed result. Use fictional records only.
