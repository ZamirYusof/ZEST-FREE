# TodoMVC task management

Generate a manual test suite for the [TodoMVC demo hosted by Playwright](https://demo.playwright.dev/todomvc/). Copy the text inside the block into your ZEST FREE message, replacing the feature placeholder. Run the generated scenarios on the demo site.

```text
Title: Manage a TodoMVC task list

Description:
As a person managing a to-do list, I want to add, edit, complete, filter, and clear tasks so I can track what still needs attention. I want my list to remain available after refreshing the page.

Test setup:
- Site: https://demo.playwright.dev/todomvc/
- No sign-in is required. Start each scenario with an empty list in a fresh browser session or set up the tasks specified by the scenario.
- Sample task titles: Write release notes and Review test suite. For editing, change Write release notes to Publish release notes.

Navigation:
1. Open the demo, select What needs to be done?, type a task title, and press Enter.
2. To edit a task, double-click its title, replace the text, and press Enter.
3. To mark a task complete, click the checkbox next to its title.
4. Use All, Active, and Completed below the list to change which tasks are shown.
5. Select Clear completed below the list to remove completed tasks.

Acceptance criteria:
AC1. Entering a non-blank title and pressing Enter adds an unchecked task. Adding the two sample tasks shows both titles and an active count of 2.
AC2. Pressing Enter after entering only spaces does not add a task or change the active count.
AC3. Double-clicking a task title and saving a replacement with Enter displays the new title in place of the original. The other task remains unchanged.
AC4. With two active tasks, checking one task marks it complete and reduces the active count to 1.
AC5. With one active and one completed task, Active shows only the active task, Completed shows only the completed task, and All shows both.
AC6. With one active and one completed task, Clear completed removes the completed task. The active task remains visible under All, and the active count stays at 1.
AC7. Refreshing the page after completing a task preserves its title and completed state.
```
