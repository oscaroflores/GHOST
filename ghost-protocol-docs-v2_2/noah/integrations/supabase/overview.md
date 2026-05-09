Source: https://docs.trynoah.ai/integrations/supabase/overview.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Overview

Connect Supabase to Noah to get a managed cloud backend for your app — including a PostgreSQL database, edge functions, and cloud file storage. No manual API keys needed; Noah connects through OAuth.

## What You Can Use It For

<CardGroup cols={3}>
  <Card title="PostgreSQL Database" icon="database">
    Store and manage your app data securely
  </Card>

  <Card title="Edge Functions" icon="server">
    Trigger backend logic from your frontend
  </Card>

  <Card title="Cloud File Storage" icon="cloud-arrow-up">
    Fast, securely store and deliver files globally
  </Card>
</CardGroup>

## Connect Supabase to Noah

You can connect Supabase from two different places:

<Tabs>
  <Tab title="From Cloud Tab">
    Open any project and click the **Cloud** tab in the toolbar.

    <Frame caption="Noah Cloud tab with Connect Supabase button">
      <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/supabse/1.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=cd5ae56f4b5aaebbbd6657963c8a8c6a" alt="Screenshot showing the Noah Cloud tab with PostgreSQL Database, Edge Functions, and Cloud File Storage options" width="2010" height="1508" data-path="images/supabse/1.png" />
    </Frame>

    Click **Connect Supabase** to start the authorization flow.
  </Tab>

  <Tab title="From Settings">
    <Steps>
      <Step title="Open Settings">
        Click your profile name at the top-left of your project, then select **Settings** from the dropdown menu.

        <Frame caption="Settings option in the dropdown menu">
          <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/supabse/2.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=20b8d5b0027721d7b4ebe137395939e9" alt="Screenshot showing the project dropdown menu with Settings highlighted" width="644" height="1032" data-path="images/supabse/2.png" />
        </Frame>
      </Step>

      <Step title="Go to Integration">
        In the Settings dialog, click the **Integration** tab on the left. Find **Supabase** in the integrations list and click **Connect**.

        <Frame caption="Integration settings with Supabase Connect option">
          <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/supabse/3.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=7562197ff03338e3cd51d76a4a33287d" alt="Screenshot showing the Settings Integration page with Supabase Connect button highlighted" width="2324" height="1264" data-path="images/supabse/3.png" />
        </Frame>
      </Step>
    </Steps>
  </Tab>
</Tabs>

## Authorize Your Supabase Account

After clicking Connect, a Supabase authorization page opens. Review the permissions and select the organization you want to grant access to.

<Frame caption="Supabase authorization page for Noah AI">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/supabse/4.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=dd0183e9309edf6e21eac90524508270" alt="Screenshot showing the Supabase authorization page with permissions list and Authorize Noah AI button" style={{ maxWidth: '450px' }} width="1174" height="1461" data-path="images/supabse/4.png" />
</Frame>

<Steps>
  <Step title="Review Permissions">
    Supabase shows the scopes Noah AI is requesting — including access to database configurations, edge functions, storage, auth settings, and more.
  </Step>

  <Step title="Select Organization">
    Choose the Supabase organization you want to connect from the **Organization** dropdown.
  </Step>

  <Step title="Authorize">
    Click **Authorize Noah AI** to complete the connection.
  </Step>
</Steps>

## Select or Create a Supabase Project

After authorization, you'll be prompted to select an existing Supabase project or create a new one.

### Select an Existing Project

<Frame caption="Select a Supabase project">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/supabse/5.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=f5b254e665489379288470228f83c052" alt="Screenshot showing the Supabase project selection dialog with existing projects listed" width="1144" height="1040" data-path="images/supabse/5.png" />
</Frame>

Choose a project from the list and click **Connect**.

### Create a New Project

If you don't have a project yet, click **Create New Project**.

<Frame caption="Create a new Supabase project">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/supabse/6.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=458dcab3ff5bd5a0aecbca49fc2d9593" alt="Screenshot showing the Create a new project form with Project Name, Database Password, and Region fields" width="1102" height="1226" data-path="images/supabse/6.png" />
</Frame>

Fill in the details:

* **Project Name** — give your project a name
* **Database Password** — set a strong password for your Postgres database
* **Region** — pick the region closest to your users for best performance

Click **Create New Project** to finish.

<Tip>
  Use the **Generate a password** link to create a strong, random database password.
</Tip>

## Prompt Cookbook

Copy-paste these prompts after connecting Supabase to build common features:

| Use Case                | Prompt                                                                                                          |
| ----------------------- | --------------------------------------------------------------------------------------------------------------- |
| User auth with email    | `Add email/password sign-up and login with a protected dashboard page.`                                         |
| Database tables         | `Create a products table with name, description, price, and image URL. Add a page to list and filter products.` |
| File storage            | `Let users upload profile avatars. Store images in Supabase Storage and display them on the profile page.`      |
| Edge functions          | `Create a Supabase Edge Function that sends a welcome email when a new user signs up.`                          |
| Row-level security      | `Add row-level security so users can only read and edit their own records in the posts table.`                  |
| Social login            | `Add Google and GitHub login options to the sign-up page using Supabase Auth.`                                  |
| Real-time subscriptions | `Show a live feed of new messages in the chat room using Supabase real-time subscriptions.`                     |
| Password reset          | `Add a forgot-password page that sends a reset link via Supabase Auth.`                                         |

## Tips and Limitations

* **OAuth connection, no manual API keys.** Noah connects to Supabase through OAuth, so you never need to copy or paste API keys.
* **One Supabase project per Noah project.** Each Noah project links to a single Supabase project. Use different Noah projects if you need separate databases.
* **Free tier limits.** The Supabase free plan includes two projects, 500 MB database storage, and 1 GB file storage. Check the [Supabase pricing page](https://supabase.com/pricing) for current limits.
* **Use edge functions for server-side logic.** When you need to run code that should not be exposed to the client (like sending emails or calling third-party APIs), ask Noah to create a Supabase Edge Function.
* **Supabase dashboard for advanced operations.** Row-level security debugging, database extensions, and connection pooling settings are managed directly in the Supabase dashboard.

## Want to Disconnect Your Supabase Account?

To disconnect Supabase from Noah:

1. Click your profile name and go to **Settings**
2. Open the **Integration** tab
3. Find **Supabase** and click **Disconnect**

Disconnecting removes Noah's access to your Supabase project. Your Supabase data is not deleted.

## FAQ

<AccordionGroup>
  <Accordion title="Do I need a Supabase account?">
    Yes. You need a Supabase account to connect. You can sign up for free at [supabase.com](https://supabase.com).
  </Accordion>

  <Accordion title="Do I need to copy API keys manually?">
    No. Noah connects through OAuth, so API keys are handled automatically.
  </Accordion>

  <Accordion title="Can I use an existing Supabase project?">
    Yes. During setup you can select any existing project from your Supabase organization, or create a new one.
  </Accordion>

  <Accordion title="What happens if I disconnect Supabase?">
    Noah loses access to your Supabase project, but your Supabase data remains untouched. You can reconnect at any time.
  </Accordion>

  <Accordion title="Is Supabase free?">
    Supabase has a free tier with two projects, 500 MB database storage, and 1 GB file storage. Paid plans are available for larger workloads. See [Supabase pricing](https://supabase.com/pricing).
  </Accordion>
</AccordionGroup>
