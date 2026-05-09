Source: https://docs.trynoah.ai/integrations/supabase/redirect-urls.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Redirect URLs

When you connect Supabase through Noah, redirect URLs for Noah's default domains are **automatically configured** — no manual setup is needed.

However, if you use a **custom domain** for your published app, you will need to add it as a redirect URL in Supabase manually. Without this, authentication links (confirmation, password reset, magic links) will not work on your custom domain.

## When Do You Need This?

You only need to update redirect URLs if you are using a **custom domain** (e.g., `https://app.yourbrand.com`). If your app is published on a default Noah domain (`*.app.trynoah.ai`), everything is handled automatically.

## Add Your Custom Domain as a Redirect URL

<Steps>
  <Step title="Open the Authentication settings">
    In your [Supabase dashboard](https://supabase.com/dashboard), go to the **Authentication** section in the left sidebar.
  </Step>

  <Step title="Go to URL Configuration">
    Under **CONFIGURATION**, click **URL Configuration**.
  </Step>

  <Step title="Update the Site URL">
    Replace the default `http://localhost:3000` with your custom domain. This is the fallback redirect when no other URL matches.

    For example: `https://app.yourbrand.com`
  </Step>

  <Step title="Add your custom domain to Redirect URLs">
    Under **Redirect URLs**, click **Add URL** and enter your custom domain. Wildcards are supported.

    For example: `https://**.yourbrand.com**`
  </Step>

  <Step title="Save changes">
    Click **Save changes** to apply the new configuration.

    <Frame caption="Supabase URL Configuration page">
      <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/redirection_url.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=91de3839126026a5181a5f8ffbb334ce" alt="Supabase Authentication URL Configuration page showing Site URL and Redirect URLs" width="2980" height="1536" data-path="images/redirection_url.png" />
    </Frame>
  </Step>
</Steps>

## Troubleshooting

<AccordionGroup>
  <Accordion title="Link still goes to localhost">
    Clicking a confirmation or reset link opens `localhost:3000` instead of your custom domain.

    * Double-check that the **Site URL** field is set to your custom domain and begins with `https://`
    * Remove any trailing slashes — they can interfere with redirects
  </Accordion>

  <Accordion title="Link opens the app but user is not logged in">
    The link loads your app, but the user is not authenticated.

    * Make sure the redirect URL exactly matches your custom domain, including protocol (`https://`) and no trailing slash
    * Confirm your Noah app is connected to the same Supabase project where the URL is configured
  </Accordion>
</AccordionGroup>
