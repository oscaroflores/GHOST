Source: https://docs.trynoah.ai/deploy-and-host/program-publish.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Smart Contract Publish

> Deploy your smart contract to Solana devnet or mainnet directly from Noah.

## Overview

Use **Smart Contract Publish** to deploy your smart contract (program) to Solana and get the key outputs you need to integrate it elsewhere:

* **Contract address / Program ID**
* **Transaction hash**

There are two common deployment scenarios in Noah:

* **Case 1 — Standalone smart contract project**: you’re working in a smart-contract-only project and deploy from the top-bar **Deploy** button.
* **Case 2 — Smart contract inside a DApp**: you’re building a DApp and deploy the smart contract either from chat actions or from the Publish modal’s **Smart Contract** tab.

<Info>
  After a successful deployment, copy and save your **Program ID** and
  **Transaction Hash**. You’ll often need them to configure your frontend and
  verify on-chain activity later.
</Info>

## Prerequisites

* **Run tests first (recommended)**: make sure your contract compiles and tests pass before deploying.
* **Start with Devnet**: deploy to **Solana Devnet** first to validate behavior safely before deploying to **Solana Mainnet**.
* **Be ready to back up addresses**: after deployment, Noah shows the contract address and transaction hash. Save them somewhere safe for later use.

## Case 1: Publish a standalone smart contract project

This flow applies when your project is focused only on the smart contract (no DApp UI publishing involved).

<Steps>
  <Step title="Open the Deploy flow">
    From your project, click **Deploy** in the top bar.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/smart-contract-manual-deploy-step-1.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=74fcf25ad898d05e144e4960d54a742e" alt="Top-bar Deploy button for smart contracts" width="3024" height="1722" data-path="images/smart-contract-manual-deploy-step-1.png" />
  </Step>

  <Step title="Download the deployment keypair and IDL">
    Before deployment, Noah will show you the contract **keypair** and the generated **IDL** file.

    1. Download and securely store the `keypair.json` file. Noah does not retain this data.
    2. Download the **IDL** file (`*.idl.json`) so you can use it later to integrate the program.
    3. Check the confirmation box to confirm you have stored the keypair, then click **Next**.

           <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/smart-contract-manual-deploy-step-2.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=85071d5ab6494d1174561efeb069efcd" alt="Download keypair and IDL before deploying" width="3024" height="1722" data-path="images/smart-contract-manual-deploy-step-2.png" />
  </Step>

  <Step title="Provide initialization parameters (if prompted)">
    Some contracts require initial configuration values before deployment can proceed. If Noah prompts you with an **Initialize Configuration** step:

    1. Fill in the required fields (these vary by contract).
    2. Click **Next**.

           <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/smart-contract-manual-deploy-step-3.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=16e44b3c4c4e5bac082e929d0f37bc05" alt="Initialize configuration fields in Deploy Contract modal" width="3024" height="1722" data-path="images/smart-contract-manual-deploy-step-3.png" />
  </Step>

  <Step title="Choose a network and review the deployment wallet">
    In the **Deploy Contract** modal:

    1. Select the network:
       * **Solana Devnet** for testing
       * **Solana Mainnet** for production
    2. Review the **Deployment Wallet (Auto-Generated)** details:
       * The wallet address Noah will use for the deployment
       * The wallet balance, which must be sufficient for deployment fees
    3. Click **Deploy**.

           <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/smart-contract-manual-deploy-step-4.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=9e95aa51936f0a30d985e4e14d87db5d" alt="Choose Devnet/Mainnet and review auto-generated deployment wallet" width="3024" height="1722" data-path="images/smart-contract-manual-deploy-step-4.png" />
  </Step>

  <Step title="Wait for deployment to complete">
    Noah deploys your contract via a remote server. Keep the modal open while the deployment runs.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/smart-contract-manual-deploy-step-5.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=076cdcd0aa56c46bbacaafdc75b590f5" alt="Deploying via remote server progress state" width="3024" height="1722" data-path="images/smart-contract-manual-deploy-step-5.png" />
  </Step>

  <Step title="Confirm the deployed addresses">
    When deployment succeeds, Noah shows:

    * **Contract Address** (Program ID)
    * **Transaction Hash**

    Copy and save both values. Confirm the backup checkbox, then click **Done**.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/smart-contract-manual-deploy-step-6.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=80c16082787f7e5ca9b604ad6dab10ab" alt="Contract deployed modal showing contract address and transaction hash" width="3024" height="1722" data-path="images/smart-contract-manual-deploy-step-6.png" />
  </Step>
</Steps>

## Case 2: Publish the smart contract inside a DApp

If your smart contract is part of a DApp project, you have two ways to deploy it.

<Steps>
  <Step title="Option A — Deploy via chat">
    From the chat panel, use the deployment action (for example **Deploy to Devnet**) and wait for the deployment to finish. This is a convenient path when you are iterating quickly and want to deploy without opening additional modals.
  </Step>

  <Step title="Option B — Deploy via the Publish modal">
    1. Open **Publish** to launch the **Publish Your DApp** modal.
    2. Switch to the **Smart Contract** tab.
    3. Review the status for each network:
       * **Solana Devnet** will show as **Deployed** when available and display the program ID.
       * **Solana Mainnet** will show as **Not Deployed** until you publish there.
    4. Use **Redeploy Smart Contract** to deploy again after contract changes.

           <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/smart-contract-deploy-via-chat.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=793913cec74049962ef397c4e9b9cf83" alt="Deploy smart contract from chat or from Publish modal Smart Contract tab" width="3024" height="1722" data-path="images/smart-contract-deploy-via-chat.png" />
  </Step>
</Steps>

## Troubleshooting

<AccordionGroup>
  <Accordion title="Deployment wallet has insufficient balance">
    If the **Deployment Wallet (Auto-Generated)** balance is too low, fund it for Devnet or ensure you have sufficient funds for Mainnet before deploying.
  </Accordion>

  <Accordion title="Devnet vs Mainnet mismatch">
    If your app is pointing at Devnet but you deployed to Mainnet (or vice versa),
    switch to the correct network and copy the correct Program ID.
  </Accordion>

  <Accordion title="Initialization required but missing">
    If your contract requires initialization parameters, provide them in the
    **Initialize Configuration** step before continuing.
  </Accordion>

  <Accordion title="Deployment appears stuck">
    Close the modal and try **Deploy** again, or use **Redeploy Smart Contract** from the DApp Publish modal if you are in a DApp project.
  </Accordion>
</AccordionGroup>

## Next steps

* If this contract is part of a DApp, publish the DApp UI after the contract is deployed. See [DApp Publish](./dapp-publish).
