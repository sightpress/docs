# Add a code example

**For:** contributors, editors and admins. **You need:** permission to edit the page: **Edit own pages** for your own
drafts, or **Edit any page** for other pages. To start a page, see
[Write and publish a page](write-and-publish-a-page.md).

This guide shows you how to put an example of code, or of commands to type, on a page. For example, in a guide for
your users. You can show the same example in up to ten programming languages. Readers choose between them with tabs.

!!! note "Which version this guide describes"

    The Code block comes with version 0.6.

## Add the code

1. Open the page in the editor and go to the **Content** section.
2. In **Type of block to add**, choose **Code**, then choose **Add block**.
3. In **Programming language**, choose the language of the example, such as **Python**, **HTML** or **Shell
   session** for commands typed in a terminal. Choose **Plain text** for anything else.
4. In **Code**, paste the example. It is shown exactly as you write it: spaces and line breaks are kept, and nothing
   in it ever runs.
5. If you like, fill in:
    - **Name of the version**, the name on its tab. The name of the language is used when this is empty.
    - **File name**, when the example is a whole file.
    - **Lines to highlight**, as numbers and ranges, for example `3-5,9`.
    - **Caption**, shown under the code for everyone.
6. To show the same example in another language, choose **Add a version** and fill it in the same way. Each version
   gets its own tab.
7. Tick **Show line numbers** or **Wrap long lines instead of scrolling sideways** if you want them.
8. Choose **Save page**.

## What visitors get

- Tabs that work with the arrow keys, <kbd>Home</kbd> and <kbd>End</kbd>. When a reader picks a language, the other
  code examples on the website show the same one. The choice stays in their browser: there is no cookie, and nothing
  is sent.
- A **Copy** button that says when the code is copied. From a Shell session, only the commands are copied, not their
  output. Line numbers are never copied.
- Colours with enough contrast in light and dark mode. Nothing depends on colour alone: highlighted lines have a
  border, and screen readers say "highlighted".
- Without JavaScript, every version is on the page, after its name.

Before you publish, the checks stop two versions with the same name. See the
[blocks reference](../reference/blocks.md#code) for every option.
