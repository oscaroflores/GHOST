Source: https://docs.trynoah.ai/integrations/netlify.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Netlify

> Connect Netlify to Noah so you can deploy your web app directly from the DApp Publish flow.

Netlify integration lets Noah deploy your DApp’s frontend to a Netlify site with a few clicks. Once connected, you can use the **DApp Publish** flow to build and publish your app without managing deploy keys or CI yourself.

## Connect Netlify to Noah

You connect Netlify from **Settings → Integration**.

<Steps>
  <Step title="Open Settings and go to Integration">
    In Noah, click your profile name in the top-left and choose **Settings**. In the Settings dialog, select the **Integration** tab on the left.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/setting-integration-modal.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=cabf4ee72acff02d78bb404f551b82be" alt="Settings Integration tab showing Netlify with a Connect button" width="3024" height="1722" data-path="images/setting-integration-modal.png" />
  </Step>

  <Step title="Start the Netlify connection">
    In the **Integrations** list, find **Netlify** and click **Connect**.

    A **Connect with Netlify** dialog opens with a summary of what the integration does. Click **Connect** to continue.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/connect-netlify-modal.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=02f3162077eac8e400370e0d04a595c6" alt="Connect with Netlify dialog with a Connect button" width="3024" height="1722" data-path="images/connect-netlify-modal.png" />
  </Step>

  <Step title="Authorize Noah AI in Netlify">
    A Netlify **Authorize Application** page opens in your browser.

    * Review the permissions Netlify shows for the app
    * Click **Authorize** to grant Noah AI access to create and manage your Netlify site

          <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/authorise-netlify-screen.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=cb4998c90e20b4422884d47a8c29536d" alt="Netlify Authorize Application screen with Authorize and Deny buttons" width="3022" height="1704" data-path="images/authorise-netlify-screen.png" />
  </Step>

  <Step title="Confirm the connection in Noah">
    After authorizing, you are redirected back to Noah. A confirmation dialog shows **Netlify Linked Successfully**.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/netlify-connected-modal.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=082bce0c1ada688c9d7eb6e8d321fca7" alt="Netlify Linked Successfully confirmation dialog inside Noah" width="3024" height="1722" data-path="images/netlify-connected-modal.png" />
  </Step>
</Steps>

<Note>
  After Netlify is connected, Noah can create and update a Netlify site for your
  DApp. Use the [DApp Publish](/deploy-and-host/dapp-publish) flow to deploy
  your frontend.
</Note>

## Next steps

* Open your DApp project in Noah and use **Publish → Web App** to deploy to Netlify
* Use **Redeploy** from the DApp Publish modal whenever you ship UI changes
* Manage advanced site settings (custom domains, redirects, etc.) from the Netlify dashboard

## FAQ

<AccordionGroup>
  <Accordion title="What happens if I click Deny on the Netlify screen?">
    If you click **Deny** on the Netlify authorization page, the connection will not be created. Return to **Settings → Integration**, click **Connect** on Netlify again, and this time choose **Authorize** in Netlify.
  </Accordion>

  <Accordion title="The Netlify authorization window did not open. What should I do?">
    Check if your browser blocked pop-ups or if a new tab opened in the
    background. If you still do not see the Netlify page, try clicking **Connect**
    again or use a different browser.
  </Accordion>

  <Accordion title="Can I disconnect Netlify later?">
    Yes. From **Settings → Integration**, find **Netlify** and click **Disconnect**. This removes Noah's access but does not delete your existing Netlify site.
  </Accordion>
</AccordionGroup>
