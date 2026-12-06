# ZEST FREE

Turn a plain-language feature description into manual software test scenarios in ChatGPT Free. You can start with a short description and add acceptance criteria if you have them.

## Getting started

1. Open the [generator prompt](prompt.md) and copy the text inside the code block.
2. Open a new chat at [ChatGPT](https://chatgpt.com/). Paste the prompt into the message box and leave it unsent.
3. Replace the bracketed placeholder at the bottom with the text from the [fictional guest checkout example](examples/guest-checkout.md). Keep the two delimiter lines around your description, then send the message.
4. Check the generated scenarios for guest access, all four required fields, shipping at RM99.99, RM100.00, and RM100.01, and approved and declined payments with a retry. The prompt aims for 5–10 scenarios for a feature of this size. The count can vary when ChatGPT splits a flow into separate scenarios.
5. If ChatGPT provides a download, save it as `ZEST_completeguestcheckout.csv`. If it returns a CSV code block, use the block's copy button, paste the contents into a plain-text editor, and save as UTF-8 with that filename. In Windows Notepad, choose **All files** under **Save as type** to avoid adding `.txt`. Open the file in Excel or another spreadsheet app. If it opens in one column, import it with a comma delimiter.

For a feature of your own, replace the placeholder with what the user does, the business rules, and what should happen on success or failure. A title helps name the CSV. If ChatGPT asks for missing details, answer in that conversation.

## Data and limitations

Use fictional or approved, anonymized descriptions. Text you paste goes to ChatGPT and is subject to your account's [data controls](https://help.openai.com/en/articles/7730893-data-controls-faq). ZEST FREE requires only a text chat.

Generated scenarios can vary between runs. Check them against the feature before use. Downloadable CSV availability depends on the session and its tool limits. The CSV text fallback works in an ordinary text chat. See the [ChatGPT Free Tier FAQ](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq).

## ZEST PRO

Test suite review, native skill installation, team configuration, and advanced integrations are reserved for ZEST PRO.
