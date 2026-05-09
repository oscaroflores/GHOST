Source: https://docs.trynoah.ai/deploy-and-host/dapp-publish.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# DApp Publish

> Publish your DApp web UI to Netlify directly from Noah, from first connection to live URL.

<Warning>
  You must connect your Netlify account to Noah before you can publish a DApp.
  If Netlify isn’t connected, Noah will prompt you to connect it and you won’t
  be able to finish deployment until setup is complete. For more details, see
  the [Netlify docs](/integrations/netlify).
</Warning>

Publish your DApp’s **web UI** to Netlify directly from Noah. After deployment, you get a live URL you can share, and you can redeploy anytime to ship updates.

## Overview

DApp Publish deploys your project’s frontend to Netlify. If your UI depends on a smart contract, deploy the contract first so the published app points at the correct program and network.

## Prerequisites

Before you can publish your DApp UI, make sure the following requirements are met:

* **Netlify is connected (required)**: Noah needs access to create and update a Netlify site for your DApp.
* **Your DApp UI is ready**: you can preview it inside Noah.
* **(Recommended) Your smart contract is deployed**: publish the contract first if your UI needs an on-chain Program ID.

<Tip>
  If your project includes a smart contract, publish the contract first via
  [Smart Contract Publish](./program-publish) so your UI can reference the
  correct program.
</Tip>

## Publish your DApp

<Steps>
  <Step title="Open the Publish modal">
    Open your DApp in Noah (so you can see the live preview), then click **Publish** in the top-right to open the **Publish Your DApp** modal.

    Make sure the **Web App** tab is selected (not **Smart Contract**).

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/publish-modal.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=795d44be8417390ecc2ab08b74def14b" alt="Publish Your DApp modal before deployment" width="3024" height="1722" data-path="images/publish-modal.png" />
  </Step>

  <Step title="Confirm your Netlify connection">
    At the top of the **Web App** tab, confirm your Netlify account is connected and ready.

    If Netlify is not connected, follow the in-app prompts to sign in and authorize Noah (this is a one-time setup). Then return to the **Publish Your DApp** modal.
  </Step>

  <Step title="Deploy your web app">
    Click **Deploy** to start the deployment.

    Noah will build your frontend and deploy it to a Netlify site in your connected Netlify account.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/dapp-building-modal.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=e35a24c280cf28b24308fc47bdb6a65d" alt="DApp build and deploy in progress" width="3024" height="1722" data-path="images/dapp-building-modal.png" />
  </Step>

  <Step title="Copy the published URL and redeploy updates">
    When deployment succeeds, the modal shows your **Published URL**.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/dapp-deployed-modal.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=3f24c559792fc916a47b92ecb166794d" alt="DApp successfully deployed to Netlify with live URL" width="3024" height="1722" data-path="images/dapp-deployed-modal.png" />

    Use **Redeploy** any time you make changes to your UI. Redeploying rebuilds and updates the same Netlify site, keeping the URL consistent.
  </Step>
</Steps>

## Troubleshooting and tips

<AccordionGroup>
  <Accordion title="Netlify isn’t connected">
    If you see Netlify prompts or connection errors, complete the in-app Netlify connection flow, then return to **Publish Your DApp** and try again.
  </Accordion>

  <Accordion title="Build errors">
    If the build fails, check the build output in Noah, fix the underlying issue
    in your project, then click **Deploy** again.
  </Accordion>

  <Accordion title="The URL doesn’t show the latest changes">
    After redeploying, Netlify may take a short moment to serve the latest
    version. Refresh, or open the Published URL in a new tab after a few seconds.
  </Accordion>

  <Accordion title="The DApp can’t reach the smart contract">
    Confirm the contract is deployed to the same network your UI is using, and that your app references the correct Program ID.
  </Accordion>
</AccordionGroup>

Once your DApp is live, keep iterating in Noah: update the UI, verify changes in preview, and use **Redeploy** whenever you’re ready to ship.
