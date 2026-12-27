# Leave Requests (UiPath REFramework)

Reads Data\Input\LeaveRequests.xlsx, decides one leave request per transaction, writes each result to
Data\Output\LeaveResults.xlsx straight away, and emails one summary at the end.

## Setup
1. Orchestrator: create a Credential asset named LeaveRequests_Email (email address + app password).
2. Data\Config.json: set SummaryRecipient (and SmtpServer/SmtpPort if not Gmail).
3. Run Main.xaml.

## Workflows
- DecideRequest.xaml: the leave rules
- RecordResult.xaml: writes Status and NewBalance for one request
- SendSummaryEmail.xaml: counts per status and sends the workbook
- Tests\DecideRequestTestCase.xaml: data-driven test (6 rows)
