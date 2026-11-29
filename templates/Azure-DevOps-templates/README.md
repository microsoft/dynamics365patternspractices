# Azure DevOps template for the Microsoft business process catalog

This folder contains the current Azure DevOps template and archived templates and Python automation for configuring an Azure DevOps project for the Microsoft business process catalog. Learn about the templates at [Set up Azure DevOps with the Business Process Catalog](https://learn.microsoft.com/en-us/dynamics365/guidance/business-processes/about-configure-azure-devops-july) on the Microsoft Learn website.

Download the latest version of the business process catalog from [https://aka.ms/businessprocesscatalog](https://aka.ms/businessprocesscatalog).

## Current template - November 2026

Download [ADO template guidelines - NOV 2026.xlsx](<ADO template guidelines - NOV 2026.xlsx>), the November 2026 template. This is the exact supplied November workbook, without regeneration or changes to its cells, formatting, or package contents.

There is no separate current Preview workbook or unversioned workbook. The original first-release Python scripts are historical and are archived with their original workbooks, not published as current November automation. Existing bookmarks and locally configured workbook paths using an older root filename must be updated to the November filename.

The SHA-256 of the supplied November workbook is:

```text
ec864b1fc072a19ae4369ddbd7e79b4de74caf05006dac8ac71c06ac4fdb3d7a
```

November adds Fit gap status, Gap solution approach, and Business approval state applicability to Integration and Migration, and Article status applicability to Task. Article status adds and defaults to `00 - Not applicable`. Module adds `Rental management (Preview)`, and Products adds Copilot Cowork, Microsoft 365 Copilot, Microsoft Purview, Microsoft Priva, and Visio, and renames Copilot Studio to Microsoft Copilot Studio. Area paths and teams add collaboration, legal, and rental entries, and Case to resolution becomes Contact to resolution.

The November workbook passes ZIP integrity, XML parsing, internal relationship-target and content-type checks. All eight worksheets load with openpyxl in normal and data-only modes, without warnings, formula cells, or error cells. The existing targeted template discovery, area-path, and work-item applicability tests also pass. These are workbook and parser checks, not validation of a live Azure DevOps setup or import; no Azure DevOps deployment was performed.

**Publication hold:** The supplied November workbook's Work item types table, `Table24` in `xl/tables/table1.xml`, declares range `A1:FZ44` (182 columns), but its `tableColumns` count and actual column definitions are both 176. This structural mismatch remains unresolved to preserve the supplied bytes. Do not merge or publish this release until the source workbook is corrected and revalidated. A successful openpyxl load does not establish that Microsoft Excel will open the file without repair.

## Historical versions

The superseded root workbooks are retained unchanged for historical reference only:

| Archived workbook | SHA-256 |
| --- | --- |
| [October 2026](<Archive/October/ADO template guidelines - OCT 2026.xlsx>) | `f7aaa138df1462f4625a1606c7338bc5f547fbb7fc603500d76688db3ded64c2` |
| [Pre-October default](<Archive/pre-OCT-2026/ADO template guideline.xlsx>) | `08c25cbf2614c766ebfc27c62d0c2d20fd2b656cc89b274e0d2102532eba9d3d` |
| [Pre-October Preview](<Archive/pre-OCT-2026/ADO template guideline (Preview).xlsx>) | `62b1cd64f97992b73b3ef56088004aab89961974285923fe05cb23a693a31af2` |

The four original first-release scripts are preserved under `Archive/pre-OCT-2026/` alongside those workbooks:

- [1 - Creation](<Archive/pre-OCT-2026/1_ADO_Creation_Script (Preview).py>)
- [2 - Page layout](<Archive/pre-OCT-2026/2_ADO_Page_Layout_Script_Threaded (Preview).py>)
- [3 - Teams and areas](<Archive/pre-OCT-2026/3_ADO_Teams_Areas_Script (Preview).py>)
- [4 - Backlog configuration](<Archive/pre-OCT-2026/4_ADO_Backlog_Config_Script (Preview).py>)

Their original relative workbook setting, `ADO template guideline (Preview).xlsx`, resolves to the archived Preview workbook in the same folder. These scripts and workbooks are historical reference material, not the current November release.

The October workbook is archived under `Archive/October/` with its filename and contents unchanged. The complete [July package](Archive/July/README.md), including its [July workbook](<Archive/July/ADO template guideline (July).xlsx>), scripts, and supporting files, is archived under `Archive/July/` with file contents unchanged. The root November workbook is the proposed current template, subject to the publication hold above; do not substitute archived workbooks into a current setup.
