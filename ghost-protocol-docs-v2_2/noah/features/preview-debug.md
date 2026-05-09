Source: https://docs.trynoah.ai/features/preview-debug.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Preview & Debug

Noah gives you a live preview of your app and built-in tools to debug issues — all without leaving the platform. You can see your app in real time, catch errors as they happen, and fix them with a single click.

<Frame caption="Noah's IDE with chat, file explorer, and code editor">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/browser-testing-2.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=3e37ea8c36db8a1ef7ee37a6cfa3901a" alt="Screenshot showing Noah's full IDE with chat panel, file explorer, code editor, Code Diff and Rollback buttons" width="2868" height="1446" data-path="images/browser-testing-2.png" />
</Frame>

The workspace includes:

1. **Code Editor** — View and edit your code directly. Highlighted sections show recent changes. Click **Ask Noah** on any line to get AI help on specific code.
2. **File Explorer** — Browse your project's full file structure
3. **Chat Panel** — See Noah's edits, use **Code Diff** to review changes and **Rollback** to revert. Quick actions like **Add Features** and **Add Footer** are available at the bottom.

## Live Preview

When you build a web app, Noah shows a live preview so you can see every change instantly. The preview updates in real time as you iterate with prompts or edit code directly.

From the preview, you can:

* See your full web app running in the browser
* Interact with buttons, forms, and navigation
* Test wallet connections and blockchain interactions
* View your app at different screen sizes

## Console & Error Detection

Noah includes a **Console** panel at the bottom of the preview that captures runtime errors and logs. When something goes wrong, Noah detects it automatically.

<Frame caption="Error detection with Fix with AI option">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/browser-testing.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=20c79b149298626226966808db48e930" alt="Screenshot showing Noah's error dialog with Open Console and Fix with AI buttons" width="2100" height="388" data-path="images/browser-testing.png" />
</Frame>

### Cannot Preview Your Code?

If an error occurs while trying to run the preview, Noah shows a clear error dialog with two options:

* **Open Console** — view the full error details and logs to understand what went wrong
* **Fix with AI** — let Noah automatically diagnose and fix the issue for you

<Tip>
  Click **Fix with AI** to have Noah analyze the error, identify the root cause, and apply a fix — all in one step.
</Tip>

### What Happens When You Click Fix with AI

When you click **Fix with AI**, the error is automatically sent to the chat. Noah reads the error, identifies the root cause, edits the affected file, and confirms the fix — all without any manual input.

<Frame caption="Fix with AI: error sent to chat, Noah diagnoses and fixes the code">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/browser-testing-3.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=f5a48c0f8fadf289a0a0b1c622080553" alt="Screenshot showing Noah receiving an error in chat, making an edit to src/pages/Index.tsx, and confirming the fix" width="1158" height="1162" data-path="images/browser-testing-3.png" />
</Frame>

In this example:

1. The error is sent to chat — *"The code returns the following error: Compilation error occurred..."*
2. Noah thinks and identifies the issue in `src/pages/Index.tsx`
3. Makes 1 edit — *"Fixed. Reverted the syntax error back to valid code."*
4. Runs **Checking for errors** to verify the fix worked

## What You Can Debug

Noah's preview and console tools help you catch and fix common issues:

* **Build errors** — syntax issues, missing imports, or broken dependencies
* **Runtime errors** — crashes, undefined variables, or failed API calls
* **Smart contract integration issues** — wallet connection problems, transaction failures, or incorrect program calls
* **UI/UX issues** — layout problems, broken links, or missing components

## How Debugging Works

<Steps>
  <Step title="Build or Edit Your App">
    Describe what you want or make changes in the code editor. Noah updates the preview in real time.
  </Step>

  <Step title="Check the Preview">
    Interact with your app in the live preview to verify behavior.
  </Step>

  <Step title="Spot an Error">
    If something breaks, the Console panel or error dialog will alert you with details.
  </Step>

  <Step title="Fix with AI or Manually">
    Click **Fix with AI** to let Noah handle it, or open the Console to debug manually. You can also describe the issue in the chat.
  </Step>
</Steps>

## Code Diff & Rollback

After Noah makes changes, you can:

* **Code Diff** — review exactly what was changed before accepting
* **Rollback** — revert to the previous version if the change didn't work as expected

These options appear at the bottom of the chat after Noah applies edits.

## Best Practices

<AccordionGroup>
  <Accordion title="Test frequently">
    Check the preview after each major change. Catching issues early is faster than debugging a chain of changes.
  </Accordion>

  <Accordion title="Use Fix with AI for quick fixes">
    For common errors like missing imports or typos, **Fix with AI** usually resolves the issue instantly.
  </Accordion>

  <Accordion title="Check the Console for details">
    When Fix with AI doesn't resolve the issue, open the Console to see the full error stack trace. Share the error details with Noah in the chat for a targeted fix.
  </Accordion>

  <Accordion title="Test smart contract integrations on Devnet">
    Always connect to Devnet when testing wallet and contract interactions. This prevents real token loss while debugging.
  </Accordion>
</AccordionGroup>

## FAQ

<AccordionGroup>
  <Accordion title="Does the preview update automatically?">
    Yes. The preview updates in real time as you make changes through prompts or the code editor.
  </Accordion>

  <Accordion title="What does Fix with AI do?">
    It analyzes the error from the Console, identifies the root cause, and applies a fix to your code automatically.
  </Accordion>

  <Accordion title="Can I test wallet connections in the preview?">
    Yes. You can connect a wallet (like Phantom) in the preview and test blockchain interactions directly.
  </Accordion>

  <Accordion title="Can I rollback changes?">
    Yes. After Noah makes edits, you'll see a **Rollback** option to revert to the previous version.
  </Accordion>
</AccordionGroup>
