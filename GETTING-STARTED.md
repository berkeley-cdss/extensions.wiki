# Setting up extensions tooling
The steps to implementing the extensions tool for your course largely consists of three parts:
1. **Configuring Slack** - Creating a Slack webhook and receiving any notifications regarding new extensions
2. **Configuring Google Forms/Sheets** - Creating copies of the provided Google Form and Sheets templates, and configuring them to receive and process any incoming extensions
3. **Configuring Gradescope or Pensieve (Optional)** - Additional configuration to the Google Sheets allowing extensions to be reflected on the corresponding Gradescope and/or Pensieve assignments

>[!TIP]
>If you have questions, check out the [FAQ](https://github.com/berkeley-cdss/extensions/blob/master/FAQ.md) or ask in either in the `#software-extensions` or `#software-support` slack channel on EECS Crossroads.

It takes ~30 minutes to onboard your class onto this tool, and that time pays off as soon as your first extension requests start rolling in :)

Feel free to follow along the video walkthrough made by Edwin, or the instructions down below!

[Walkthrough Part 1](https://youtu.be/LjqirY4ojKo)

[Walkthrough Part 2](https://youtu.be/WzKk2hUBRT4)


## Part 1: Configuring Slack

_Estimated Time: 10 minutes_

<details>
<summary>Creating a Slack channel and webhook</summary>

You'll need to be a Slack admin in your workspace to follow these steps.

1. Create a Slack channel (ours is named `extension-bot`). Potentially sensitive student information may be accessible in this channel, so we recommend making the channel private and adding those who are approved to manage/view accommodations and DSP information to the channel.
2. [Create a Slack webhook](https://api.slack.com/messaging/webhooks), and point it towards your newly created channel. Feel free to skip past all of the reading and follow these steps:
   - Click "Create your Slack App".
   - Select "From scratch" and enter a name. We named ours "ExtensionBot". Select your workspace.
   - Click "Incoming Webhooks" in the sidebar, activate incoming webhooks, scroll down, and create a new web hook.
   - Note the URL. We'll need it later.

</details>

## Part 2: Configuring Google Forms/Sheets

_Estimated Time: 20 minutes_

<details><summary>Cloning the Form and Sheet</summary>

1. Make a copy of [this spreadsheet](https://docs.google.com/spreadsheets/d/17u8VkAefOeiaW8ryMlC8kid8_HOhu3jN-VhXdYtU75s/edit?usp=sharing). Make sure to rename appropriately e.g. "DATA 8 FA24 Extensions Backend"
2. Delete the “Form Responses” sheet within the spreadsheet.
   - _If you are unable to delete the "Form Responses", make sure to unlink the Google Form (Tools > Manage Form > Unlink form)_ 
3. Share the spreadsheet with [extensions-sandbox@appspot.gserviceaccount.com](mailto:extensions-sandbox@appspot.gserviceaccount.com). This allows our hosted cloud function to read/write to your sheet. (If you're self-hosting, this should be your service account email.)
4. Make a copy of [this form](https://docs.google.com/forms/d/11_ilehVDnTOpIDasEhKMP_Ljfni5JOdQcbioHVrs0_E/edit). Make sure to rename it. Close the form template, so you don't accidentally edit it.
5. On the form, in the "Responses" tab, configure the form responses to be written to the Extensions Backend spreadsheet.
   - This should create a new tab within the Extensions Backend sheet.
   - Rename the tab to “Form Responses”.
6. **Set the header of the next empty column of the Form Responses sheet to "Rerun"**. (This will be column N if you do not add or delete questions from the form.) Then, select all of the rows of that column, and insert a checkbox using "Insert" => "Checkbox".
   - Simply clicking on the column to select all rows _will not work_, be sure to manually select all rows in order to be able to insert the checkboxes.

</details>

<details><summary>Configuring Apps Script</summary>

On the **Spreadsheet**, open the **Extensions => Apps Script** menu option.

   - Rename the script to "DATA 000 FA00 Extension Requests Script". 

   - Click on "Triggers" in the sidebar (the little clock icon).

   - Add a **onFormSubmit** trigger that looks like this:
     ![img](GETTING_STARTED.assets/0Ur-tyYJ95715JEYTO3McmVlv8UXtcuSj448PzjfeVY1SWfRJO7X6lSl6_S5bWEsb2pa8WHg75BhFNfvNx65NZG9IbZv_QxrN3l3aZBqY97EDJLBS8tcW1ktBP9fwqZ512G5Tsy3-3315320.png)

</details>

<details><summary>Configuring Roster</summary>

The **Spreadsheet/Roster** tab can hold your entire roster or be configured "on-demand" (when a student submits an extension request). If a student submits several requests, their roster record will be updated in-place; no new roster record will be created.

If you'd like to add student emails (and optionally DSP status), feel free to. The `notes` column on this sheet is for your own use.

</details>

<details><summary>Configuring Assignments</summary>

1. On the **Spreadsheet/Assignments** tab set up a row for each assignment:
   - Enter the assignment name
   - Choose a unique assignment ID
   - Set a due date in YYYY-MM-DD format
   - Set the partner status (either "Yes" or "No")
   - (See Part 3 for more information) Add a link to the Gradescope assignment if it has been created and you would like to use Flextensions to automatically input extensions to Gradescope. 
     
2. Ensure the following on the **Spreadsheet/Roster** tab:

    - Each assignment has a single column
    - The column headers match the unique assignment ID's in the **Spreadsheet/Assignments** tab

3. On the **Google Form**, update the assignment options to match the assignment names in the **Spreadsheet/Assignments** tab.

</details>

<details><summary>Configuring Form Questions</summary>

If you'd like to edit any of the Google form question descriptions, feel free to do so.  Once you've finalized the Google form, check the **Spreadsheet/Form Questions** tab to ensure that the question/key pairings are valid. You will likely need to paste this formula `=TRANSPOSE('Form Responses'!A1:X1)` into cell A2 if you don't see a valid mapping between the questions asked on the Google form and the variable names or see an error message like `#REF!`. If you need to make edits to this tab, you may rearrange the `keys` column, but you should ensure all variables are present.

</details>

<details><summary>Configuring Environment Variables</summary>

Finally, configure **Spreadsheet/Environment Variables** as desired.
   - Set the Course Name in row 2. Please format like "Data 000".
   - Rows 3 through 7 pertain to emails. The `EMAIL_FROM` field can be any email, but it should be formatted as "Sender Name <some-email@berkeley.edu>".
   - Row 8 is where you should paste your `SLACK_ENDPOINT` .
   - The `SLACK_ENDPOINT` webhook (row 8) pipes all debug logs to your #extension-bot Slack channel.
   - Rows 9 through 12 should be adjusted according to your preferences for auto approval.
   - If you want anyone tagged on Slack when extension requests come in, add their Slack ID(s) to row 13.
   - Update row 14 with a link for the spreadsheet you're currently editing.
   - The remaining rows are if you'd like to integrate with Gradescope or Pensieve (see the next part).

</details>

<details><summary>Protecting Your Sheet from Accidental Edits</summary>

Edit-protect everything that's not supposed to change to avoid mysterious errors later in the semester:
- **Data** --> **Protect sheets and ranges**
  - Use **Add a sheet or range** repeatedly
  - For each protected thing, click **Set Permissions** --> **Show a warning when editing this range** --> **Done**
  - Protect the range **Roster!A1:U1**
  - Protect the sheet **Form Questions**
  - Protect the sheet **Assignments**
  - Protect the sheet **Environment Variables**

</details>

## Part 3: Configuring Gradescope and/or Pensieve (Optional)

*Estimated Time: 5 minutes*

If you'd like your approved extensions to be reflected in Gradescope (using the assignment "extensions" feature), you'll need to configure a staff account. We recommend using a SPA so no individual's Gradescope credentials are exposed.

<details><summary>Gradescope Set Up</summary>

1. [Add an alias of your SPA email address as an instructor to the current semester's Gradescope course.](https://guides.gradescope.com/hc/en-us/articles/21926598776333-Adding-Students-and-Staff#h_01HGTS4J4MAYWHKVAXFYFZGT8F)
2. You will likely need to [reset your Gradescope password](https://www.gradescope.com/reset_password) for that account. Note this down
3. Paste the email/password combination in the `GRADESCOPE_EMAIL` and `GRADESCOPE_PASSWORD` environment variables. Also set cell B15 on **Spreadsheet/Environment Variables** to "Yes". 
4. Add Gradescope assignment URL's to each assignment under the `gradescope` column of the "Assignments" sheet.  The link format should be like: https://www.gradescope.com/courses/COURSE_ID/assignments/ASSIGNMENT_ID/extensions. You can find the unique link for each assignment by clicking the "Extensions" tab on the left sidebar when you're viewing an assignment on Gradescope.

</details>

<details><summary>Pensieve Set Up</summary>

1. Get access to the Pensieve API by contacting Pensieve. You should get a support contact when your class is onboarded. API access is tied to courses and you will need to have already logged into Pensieve at least once in order for them to add you to the API allowed list.
2. Once you have API access, you can generate an API key. Log in to Pensieve, click your name in the left navigation bar. From there you should click "Generate API Key". Note down the key.
3. Enable Pensieve extensions by setting cell B18 on **Spreadsheet/Environment Variables** to "Yes". Set `PENSIEVE_EMAIL` and `PENSIEVE_API_KEY` environment variables with the email used to generate the API key obtained in step 2 and the API key itself.
4. Add Pensieve assignment URL's to each assignment under the `pensieve` column of the "Assignments" sheet. Both student and teacher links to an assignment URL which contains class_id and assignment_id are good for this.

</details>
