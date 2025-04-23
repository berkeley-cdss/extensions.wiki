This page describes the configuration ("environment variables") for the flextensions too.

## Coming Soon

| Config Name | Required? | Description | Default Value | Default Behavior
|:------------|:---------:|:-------------:|:------------|:------------|
| `COURSE_NAME` | ✅ | The course name shows up in the email send as name. | `PLEASE SET A COURSENAME` |
| `EMAIL_REPLY_TO` | ✅ | The email's reply-to address. Student's reply email to auto-extension email will be sent here.  | `PLEASE CONTACT COURSE STAFF ` |  |
| `EMAIL_FROM` | ⬜️ | The email address to send extension email from, formatted as `Some Name <some_email@berkeley.edu>` (must be an `@berkeley.edu` email). | `[COURSE_NAME] <[COURSE_NAME]@berkeley.edu>` | 
| `EMAIL_CC` | ⬜️ | Zero or more comma-separated emails to be CC'd. | | |
| `EMAIL_SIGNATURE` | ⬜️ | The email's signature | |
| `EMAIL_SUBJECT` | ⬜️ | The email's subject line | `[CS 000] Extension Request Update` |
| `SLACK_ENDPOINT` | ⬜️ | Slack webhook for the extensions-bot channel|  |  |
| `AUTO_APPROVE_THRESHOLD` | ⬜️ | The maximum number of days to auto-approve extension requests. Set to zero to force all extensions to be manually approved. | 1 | Extension Request for 1 day will be automatically approved.|
| `AUTO_APPROVE_THRESHOLD_DSP` | ⬜️ | The maximum number of days to auto-approve extension requests for students with DSP accommodations for assignment extensions. | 1 | DSP Extension Request for 1 day will be automatically approved. |
| `AUTO_APPROVE_ASSIGNMENT_THRESHOLD` | ⬜️ | The maximum number of (form-wise per submission) extensions to auto-approve. | 1 | Each request auto-approves and extends maximum one assignment. |
| `MAX_TOTAL_REQUESTED_EXTENSIONS_THRESHOLD` | ⬜️ | The maximum number of (global per student) extensions to auto-approve before forcing all future extensions to be manually approved. | 3 | Students can get automatic extension for maximum 3 assignments. |
| `SLACK_TAG_LIST` | ⬜️ | Zero or more comma-separated list of Slack User ID's you want to tag in "Action Required" messages. |  |  |
| `SPREADSHEET_URL` | ⬜️ | The URL of the extension spreadsheet (only for accessibility purposes)  |  | |
| `EXTEND_GRADESCOPE_ASSIGNMENTS` | ⬜️ | Whether to enable the Gradescope assignment extension feature | `No`| Assignment is not automatically extended on Gradescope. | 
| `GRADESCOPE_EMAIL` | ⬜️ | Email of a gradescope staff account with permission to manage assignments |  | Assignment is not automatically extended on Gradescope. |
| `GRADESCOPE_PASSWORD` | ⬜️ | Password of a gradescope staff account with permission to manage assignments |  | Assignment is not automatically extended on Gradescope.