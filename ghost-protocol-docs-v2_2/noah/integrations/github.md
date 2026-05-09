Source: https://docs.trynoah.ai/integrations/github.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# GitHub

> Connect GitHub to Noah so you can sync your project code with a repository for version control and collaboration.

Connecting GitHub to Noah lets you keep your generated code in a GitHub repository, use standard Git workflows, and collaborate with your team outside of Noah.

## What you can use it for

* **Version control** for projects created in Noah
* **Collaboration** with teammates through pull requests and code reviews
* **Backup and history** for changes made over time

## Ways to connect GitHub

You can start the GitHub connection flow from either your project or from global settings.

<Steps>
  <Step title="From a project toolbar">
    Open any project in Noah. In the top-right toolbar, click the **GitHub** button.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/github-button-in-project-page.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=9b141098e8a7d52e2df627d705130bfd" alt="Project toolbar with the GitHub button highlighted" width="3024" height="1722" data-path="images/github-button-in-project-page.png" />
  </Step>

  <Step title="From Settings → Integration">
    Alternatively, click your profile name in the top-left, choose **Settings**, then select the **Integration** tab. In the integrations list, find **GitHub** and click **Connect**.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/setting-integration-modal.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=cabf4ee72acff02d78bb404f551b82be" alt="Settings Integration tab showing GitHub with a Connect button" width="3024" height="1722" data-path="images/setting-integration-modal.png" />
  </Step>
</Steps>

## Connect GitHub to Noah

Once you start the flow from either entry point, the connection steps are the same.

<Steps>
  <Step title="Open the Connect with GitHub dialog">
    Noah shows a **Connect with GitHub** dialog that explains what the integration does. Click **Connect** to continue.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/connect-github-modal.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=96d0149905050482ebfb0f1bdcbb2e13" alt="Connect with GitHub dialog with a Connect button" width="3024" height="1722" data-path="images/connect-github-modal.png" />
  </Step>

  <Step title="Authorize Noah AI in GitHub">
    A GitHub **Install & Authorize** page opens in your browser.

    * Choose whether to grant access to **All repositories** or **Only select repositories**
    * Review the permissions requested for the app
    * Click **Install & Authorize** to grant access

          <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/authorize-github.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=c6ae11fc15b74a2a318e0dc2258a5127" alt="GitHub Install & Authorize screen with repository and permission options" width="2786" height="1646" data-path="images/authorize-github.png" />
  </Step>

  <Step title="Confirm the connection in Noah">
    After authorization, you are redirected back to Noah. A confirmation dialog shows **GitHub Linked Successfully**.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/github-connected-modal.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=d665f0e7dbec3a4f286872376aadaba8" alt="GitHub Linked Successfully confirmation dialog inside Noah" width="3024" height="1722" data-path="images/github-connected-modal.png" />
  </Step>
</Steps>

## Create and connect a repository

After GitHub is linked, Noah guides you through creating or confirming the repository and branch it will sync to.

<Steps>
  <Step title="Create a repository from Noah">
    If your project is not yet connected to a repository, Noah shows a **Create Repository** prompt in the project toolbar.

    * Click **Create Repository** to create a new private repo for this project
    * Noah pushes your current project files to this new repository

          <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/github-create-repo.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=657a8a60ebce681c04d2a107d5ad80be" alt="Create Repository prompt in the project toolbar" width="3024" height="1722" data-path="images/github-create-repo.png" />
  </Step>

  <Step title="View connected repository and branch">
    Once a repo is connected, Noah shows a **Select Branch** dialog where you can see:

    * The connected **Repository** name
    * The current **Active Branch** Noah will sync to

    You can change the active branch later if needed.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/github-repo-connected.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=ce33146582a5f166901a4f08856f03b7" alt="Select Branch dialog showing connected repository and active branch" width="3024" height="1722" data-path="images/github-repo-connected.png" />
  </Step>
</Steps>

<Note>
  Once a repository and active branch are connected, **Noah AI automatically
  commits changes to that GitHub branch whenever it updates your project**. You
  can still use normal Git workflows (branches, pull requests, and reviews) on
  top of these commits.
</Note>

<Warning>
  Don’t rename, move, or delete your GitHub repository after connecting. Doing
  so will break the sync, and Lovable won’t be able to update your project.
</Warning>

## Next steps

* Choose or create a GitHub repository for your project
* Push your existing Noah project code to GitHub
* Use pull requests and code reviews to collaborate with your team

## FAQ

<AccordionGroup>
  <Accordion title="What if I clicked Cancel or did not authorize in GitHub?">
    If you cancel or close the GitHub authorization page, the connection is not created. Start the flow again from the project toolbar GitHub button or **Settings → Integration → GitHub → Connect**, then complete the authorization in GitHub.
  </Accordion>

  <Accordion title="The GitHub authorization window did not open. What should I do?">
    Check whether your browser blocked pop-ups or opened a new tab in the
    background. If you still do not see the page, try clicking **Connect** again
    or use a different browser.
  </Accordion>

  <Accordion title="Can I disconnect GitHub later?">
    Yes. From **Settings → Integration**, find **GitHub** and click **Disconnect**. This removes Noah's access but does not delete your existing GitHub repositories.
  </Accordion>
</AccordionGroup>
