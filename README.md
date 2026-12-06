# ZEST FREE

Turn a plain-language feature description into manual software test scenarios in ChatGPT Free. You can start with a short description and add acceptance criteria if you have them.

## Getting started

### Choose a demo

| Demo work item | What you’ll test | Expected CSV filename |
| --- | --- | --- |
| [SauceDemo checkout](examples/saucedemo-checkout.md) | Cart, checkout validation, totals, cancellation, and order confirmation | `ZEST_completeaswaglabscheckout.csv` |
| [TodoMVC task management](examples/todomvc-task-management.md) | Adding and editing tasks, completion, filters, clearing completed tasks, and refresh persistence | `ZEST_manageatodomvctasklist.csv` |

### Take the ZEST FREE challenge

Can you spot a test ZEST FREE misses? Pick either demo and put your test design skills to the test.

1. Write your own scenarios before seeing the generated suite. Include the steps and expected result for each scenario.
2. Give ZEST FREE the same demo work item using either option below.
3. Compare both suites against the acceptance criteria. Which edge cases did each catch? Are any steps hard to follow or expected results unsupported by the work item?
4. Pick a scenario that appears in only one suite and run it on the demo site. See what it reveals about the feature.

### Option 1: Upload `zestfree.md`

1. Open [`zestfree.md`](zestfree.md) on GitHub and click the download icon at the top right of the file view.
2. Open a new chat at [ChatGPT](https://chatgpt.com/). Click **+** next to the message box, choose **Add photos & files**, and select the downloaded `zestfree.md`.
3. Copy the message below into the same chat. Replace the bracketed line with your feature description or the text from your [chosen demo work item](#choose-a-demo). Send the message with the file attached.

```text
Use the ZEST FREE instructions in the attached zestfree.md and generate the complete manual test suite for the feature below. When the requirements are sufficient, start your reply with one fenced CSV code block containing every scenario and this header:
Scenario ID,Title,Requirement,Preconditions,Test Data,Steps,Expected Result
Every row must include numbered executable steps and an observable expected result supported by the work item. Show the full CSV in this reply, even if you also attach a downloadable copy. Skip dashboards, scenario overviews, and follow-up buttons.

BEGIN FEATURE
[Paste your feature title, description, and any acceptance criteria here.]
END FEATURE
```

If uploads are unavailable, or the reply only lists scenario titles, use the copy-and-paste option below.

### Option 2: Copy and paste the generator prompt

1. Open the [generator prompt](zestfree.md) and copy the text inside the code block.
2. Open a new chat at [ChatGPT](https://chatgpt.com/). Paste the prompt into the message box and leave it unsent.
3. Replace the bracketed placeholder at the bottom with the text from your [chosen demo work item](#choose-a-demo). Keep the two delimiter lines around your description, then send the message.

### How ZEST FREE designs tests

ZEST FREE applies the relevant black-box test design techniques from the [ISTQB Foundation Level syllabus, section 4.2](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=39). The results include a short note linking the techniques used to example scenario IDs.

| Technique | How it helps | Checkout example |
| --- | --- | --- |
| Equivalence partitioning | Pick a representative value from each group expected to behave the same way. | Compare a filled first name with a blank first name while the other required fields are filled. |
| Boundary value analysis | Test where a rule changes. | Check shipping at RM99.99, RM100.00, and RM100.01 in the [fictional checkout example](examples/guest-checkout.md). |
| Decision table testing | Check the combinations of conditions that drive different outcomes. | Check that completing all three checkout fields opens the overview and that leaving each field blank triggers its own error. |
| State transition testing | Check what changes after an event and what the user can do next. | Cancel from the information page to return to the cart with the item retained. Finish from the overview to reach confirmation and clear the cart. |

### Check and save your test suite

1. Check that the suite covers each acceptance criterion in your chosen work item. Every scenario should include numbered steps and an expected result.
2. The reply should start with the full CSV. If ChatGPT also provides a download, save it using the filename for your chosen demo above. To save the inline CSV, use the block's copy button, paste the contents into a plain-text editor, and save as UTF-8 with that filename. In Windows Notepad, choose **All files** under **Save as type** to avoid adding `.txt`. Open the file in Excel or another spreadsheet app. If it opens in one column, import it with a comma delimiter.
3. Open the site linked in your chosen work item and run the generated steps using its test data.

For a feature of your own, replace the placeholder with what the user does, the business rules, and what should happen on success or failure. A title helps name the CSV. If ChatGPT asks for missing details, answer in that conversation.

**Optional thinking setting.** Start with the default ChatGPT setting for the demos. For a work item with interacting business rules, many edge cases, or several state changes, try **Think** in the desktop message box or **Think harder** in the mobile **+** menu, if available. Check the resulting scenarios against the acceptance criteria either way. See the [ChatGPT Free Tier FAQ](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq).

## Data and limitations

Use fictional or approved, anonymized descriptions. Content you share in chat goes to ChatGPT and is subject to your account's [data controls](https://help.openai.com/en/articles/7730893-data-controls-faq). ZEST FREE requires only a text chat.

Generated scenarios can vary between runs. Check them against the feature before use. Downloadable CSV availability depends on the session and its tool limits. The CSV text fallback works in an ordinary text chat. See the [ChatGPT Free Tier FAQ](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq).

## ZEST PRO

**ZEST PRO is currently in development.**

ZEST PRO is designed to be a smarter version of ZEST FREE that works alongside you like a senior QA, helping you decide what matters most to test.
