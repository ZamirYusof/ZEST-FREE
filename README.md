# ZEST FREE

Turn a plain-language feature description into manual software test scenarios in ChatGPT Free. You can start with a short description and add acceptance criteria if you have them.

## Getting started

### Option 1: Upload `prompt.md`

1. Open [`prompt.md`](prompt.md) on GitHub and click the download icon at the top right of the file view.
2. Open a new chat at [ChatGPT](https://chatgpt.com/). Click **+** next to the message box, choose **Add photos & files**, and select the downloaded `prompt.md`.
3. Copy the message below into the same chat. Replace the bracketed line with your feature description or the text from the [fictional guest checkout example](examples/guest-checkout.md). Send the message with the file attached.

```text
Use the ZEST FREE instructions in the attached prompt.md to generate manual test scenarios for the feature description below. Follow the attached instructions for CSV output.

BEGIN FEATURE
[Paste your feature title, description, and any acceptance criteria here.]
END FEATURE
```

If uploads are unavailable or you reach your upload limit, use the copy-and-paste option below.

### Option 2: Copy and paste the generator prompt

1. Open the [generator prompt](prompt.md) and copy the text inside the code block.
2. Open a new chat at [ChatGPT](https://chatgpt.com/). Paste the prompt into the message box and leave it unsent.
3. Replace the bracketed placeholder at the bottom with the text from the [fictional guest checkout example](examples/guest-checkout.md). Keep the two delimiter lines around your description, then send the message.

### How ZEST FREE designs tests

ZEST FREE applies the relevant black-box test design techniques from the [ISTQB Foundation Level syllabus, section 4.2](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=39). The results include a short note linking the techniques used to example scenario IDs.

| Technique | How it helps | Checkout example |
| --- | --- | --- |
| Equivalence partitioning | Pick a representative value from each group expected to behave the same way. | Compare a valid email with a blank email while the other required fields are valid. |
| Boundary value analysis | Test where a rule changes. | Check shipping at RM99.99, RM100.00, and RM100.01. |
| Decision table testing | Check the combinations of conditions that drive different outcomes. | With delivery details complete, compare approved and declined payment. With a required field blank, verify that placing the order is blocked. |
| State transition testing | Check what changes after an event and what the user can do next. | Decline a payment, verify that the cart and delivery details are retained, then retry with a different card. |

### Check and save your test suite

1. Check the generated scenarios for guest access, all four required fields, shipping at RM99.99, RM100.00, and RM100.01, and approved and declined payments with a retry. The prompt aims for 5–10 scenarios for a feature of this size. The count can vary when ChatGPT splits a flow into separate scenarios.
2. If ChatGPT provides a download, save it as `ZEST_completeguestcheckout.csv`. If it returns a CSV code block, use the block's copy button, paste the contents into a plain-text editor, and save as UTF-8 with that filename. In Windows Notepad, choose **All files** under **Save as type** to avoid adding `.txt`. Open the file in Excel or another spreadsheet app. If it opens in one column, import it with a comma delimiter.

For a feature of your own, replace the placeholder with what the user does, the business rules, and what should happen on success or failure. A title helps name the CSV. If ChatGPT asks for missing details, answer in that conversation.

## Data and limitations

Use fictional or approved, anonymized descriptions. Content you share in chat goes to ChatGPT and is subject to your account's [data controls](https://help.openai.com/en/articles/7730893-data-controls-faq). ZEST FREE requires only a text chat.

Generated scenarios can vary between runs. Check them against the feature before use. Downloadable CSV availability depends on the session and its tool limits. The CSV text fallback works in an ordinary text chat. See the [ChatGPT Free Tier FAQ](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq).

## ZEST PRO

**ZEST PRO is currently in development.**

ZEST PRO builds on the same test design techniques with more evidence, repeatable test setup, and a coverage audit.

| During generation | ZEST FREE | ZEST PRO |
| --- | --- | --- |
| Evidence and scope | Uses the description and acceptance criteria you supply. | Can also use work items and selected pull-request changes through supported integrations. It confirms the test scope and identifies evidence gaps before generation. |
| Test setup and regression coverage | Derives scenarios from the stated behavior. | Can use selected team context for navigation, define reusable test data and reset steps, and target neighboring flows affected by the change. |
| Coverage checks | Links scenarios to requirements and shows which techniques were used. | Audits the generated suite for missing coverage, duplicates, unsupported outcomes, and high-risk regressions. |
| CSV output | Provides a simple CSV with one row per scenario. | Provides a structured export with separate actions and expected results for each step, with validation when the local helper is available. |

ZEST PRO also adds standalone test suite review, native skill installation, team configuration, and advanced integrations.
