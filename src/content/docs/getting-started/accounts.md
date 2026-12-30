---
title: Accounts
description: What works without an account, what needs one, and how to delete an account
---

You can build a pipeline in Adagio without an account. You need an account to
save a pipeline in Adagio and to run one from the editor.

## The editor without an account

Open [app.adagio.run/editor](https://app.adagio.run/editor), or choose **Try
the editor without an account** on the sign-in or sign-up page. If you are
already signed in, that address takes you to the app instead.

Without an account you can:

- add actions, connect them, and set their parameters
- open an `.adg` file from your computer: open the **Pipeline actions** menu
  beside the pipeline name and choose **Open…**
- download the pipeline as an `.adg` file and run it with the
  [CLI](/running/cli/)
- drop a `.qza` or `.qzv` file on the canvas to see how it was made. See
  [Opening a result file](/building/canvas/#opening-a-result-file).

What is different from the editor you get when signed in:

- The **Plugins** tab lists official and supported plugins only. Community and
  private plugins need an account. A file that uses another plugin still opens
  with all of its steps, but you cannot add more steps from that plugin.
- **Save** and **Run** open a prompt to sign in or create an account. The
  prompt also offers **Download pipeline**.
- Nothing is saved to Adagio. The pipeline exists only in your browser tab.

### Your pipeline is kept in the browser tab

The pipeline stays in the tab while the tab is open. A refresh or the Back
button returns to the same pipeline. Closing the tab discards it, so download
the pipeline if you want to keep it.

### Signing in from the editor

Choose **Sign in** in the lower-left corner of the editor, or **Sign in** or
**Create an account** in the Save or Run prompt. Once you are signed in, in the
same browser tab, Adagio saves the pipeline to your account and opens it in the
editor.

If you turn back instead, **Try the editor without an account** on the sign-in
or sign-up page returns to the pipeline you left.

## Deleting your account

1. Open **Settings → Profile** and choose **Delete account…**. In Adagio
   Desktop the link reads **Open in browser** and opens the page in your
   browser.
2. Enter your password and type `DELETE`. An account that signs in with
   Google, Apple or GitHub has no Adagio password and is asked only for
   `DELETE`.
3. Choose **Delete my account**.

Adagio signs you out, and the sign-in page says that your account has been
deleted. A wrong password deletes nothing.

Deleting your account permanently removes:

- your pipelines and analyses, including anything in Trash
- your run history and the logs Adagio keeps for it
- your Runtime Servers, including this account's connection to Adagio Desktop
- your private plugins, plugin tokens and AI assistant connections

Plugins you published stay in the catalog without your name, so that other
people's pipelines keep working. To remove one, unpublish it before you delete
your account.

Files on your own computers are not touched. This cannot be undone.

Adagio refuses to delete an account while one of its runs is in progress or
waiting to start. Stop the run, then delete the account.
