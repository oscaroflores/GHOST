Source: https://docs.trynoah.ai/integrations/supabase/existing-project.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Connect an Existing Project

If you already have a Supabase project with tables, auth, and storage set up, you can connect it directly to Noah. This is useful when you want to build a new frontend on top of an existing backend — without duplicating your database.

## When to Use This

Sharing a single Supabase project across Noah apps is useful when you want to:

* Power multiple frontends (e.g., customer site and admin panel) with the same data
* Keep authentication, storage, and APIs consistent across builds
* Test new UI designs without duplicating your backend
* Bring an existing Supabase database into Noah and focus entirely on the UI

## Connect an Existing Supabase Project

<Steps>
  <Step title="Open the Cloud Tab or Settings">
    In your Noah project, click the **Cloud** tab in the toolbar, or go to **Settings → Integration** and click **Connect** next to Supabase.
  </Step>

  <Step title="Authorize Noah AI">
    A Supabase authorization page opens. Review the permissions, select your organization, and click **Authorize Noah AI**.
  </Step>

  <Step title="Select Your Existing Project">
    From the project list, choose the Supabase project you want to connect and click **Connect**.

    <Frame caption="Select your existing Supabase project">
      <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/supabse/5.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=f5b254e665489379288470228f83c052" alt="Screenshot showing the Supabase project selection dialog with existing projects listed" width="1144" height="1040" data-path="images/supabse/5.png" />
    </Frame>
  </Step>
</Steps>

## Best Practices

<AccordionGroup>
  <Accordion title="Start with your schema">
    In your first prompt, mention the tables and fields you need so Noah knows what to work with.

    **Example:**

    * Table: **Users** → Fields: Name, Email, Date joined
    * Table: **Orders** → Fields: Order ID, Status, Amount
  </Accordion>

  <Accordion title="Describe your setup">
    If your database is already live, say so. Noah will not auto-detect the schema unless you explain it in the chat.
  </Accordion>

  <Accordion title="List the pages you want">
    Tell Noah exactly what you need.

    **Example:** "Create a Users page showing Name and Email, and an Orders page showing Status and Amount."
  </Accordion>

  <Accordion title="One project, one purpose">
    Keep Noah projects focused. For example:

    * One for your user-facing app
    * One for your internal dashboard
  </Accordion>

  <Accordion title="When Noah generates migration scripts">
    Only push the script if you want to update the actual database.

    * **Push when:** You are adding new fields or tables
    * **Do not push when:** Your schema already includes everything you need
  </Accordion>

  <Accordion title="If multiple apps share the database">
    Database changes affect every connected Noah project. If one app adds a field, others can access it, but you will need to update those UIs separately.

    **Example scenario:**

    1. In App A, you prompt: "Add a Phone number field to user profiles."
    2. Supabase now has a new field: **Phone number**.
    3. App B also connects to this database, but does not yet show the field.
    4. In App B, prompt Noah: "Update Users page to show Phone number."
  </Accordion>

  <Accordion title="Try it in a test project first">
    Exploring ideas? Connect to a test Supabase project before making changes to production.
  </Accordion>
</AccordionGroup>

## Troubleshooting

<AccordionGroup>
  <Accordion title="I don't see my Supabase project in Noah">
    After signing in to Supabase, the project list is empty.

    * Make sure you are signed in to the correct Supabase account
    * Check that you selected the right organization during authorization
  </Accordion>

  <Accordion title="Changes in one Noah project affect another">
    Updating the database in one Noah project instantly affects another.

    * This is expected behavior when projects share a database
    * To isolate changes, connect each Noah project to a separate Supabase project
  </Accordion>
</AccordionGroup>
