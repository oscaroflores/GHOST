Source: https://docs.trynoah.ai/integrations/analytics/mixpanel.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Mixpanel

> Connect Mixpanel to Noah so you can track user actions, build funnels, and understand how people use your app.

<Info>
  **Track user behavior and product usage with Mixpanel.**

  Mixpanel is a product analytics platform for tracking user actions (events),
  identifying users, and understanding how people interact with your app over time.

  When you connect Mixpanel to Noah, you can measure what users do inside your app,
  build conversion funnels, analyze retention, and segment users by behavior.

  **Prerequisites:**

  * A Noah account with a project you can deploy.
  * A Mixpanel account (free up to 20M events/month).
  * A live URL for your app (tracking is most accurate on deployed projects).
</Info>

Mixpanel lets you understand what users do inside your Noah-generated app — which features they use, where they drop off in key flows, and how often they come back. Once connected, Noah can send custom events, identify users, and attach properties so you can analyze behavior in your Mixpanel reports.

<img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/general-integrations.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=9ebde0fc04aaf4d8f232a9edf57f47d6" alt="Noah Integrations overview" width="760" height="754" data-path="images/general-integrations.png" />

In your Noah project, open the **Integrations** tab shown above. From there, select **Mixpanel**, paste your `{{mixpanel_project_token}}`, and save. After it is connected in the Noah UI, continue with the steps below to configure tracking in your app.

## CRITICAL prerequisites

Before you integrate Mixpanel with a Noah-generated React application, you need your **Mixpanel Project Token**.

1. Configure your Mixpanel project settings.
2. Ask the user (or provide yourself) the Mixpanel Project Token.

<noah-input-request>
  <noah-input label="mixpanel_project_token" type="string" description="Your Mixpanel Project Token from Settings → Project Settings" placeholder="Enter your Mixpanel Project Token..." />
</noah-input-request>

## What you can use it for

<AccordionGroup>
  <Accordion title="Track specific user actions" icon="crosshairs">
    Measure exactly what users do inside your app: button clicks, feature usage,
    form submissions, purchases, or any custom action you define.

    **Prompt Noah with something like:**

    ```plaintext wrap theme={null}
    Track a Mixpanel event when users click the "Connect Wallet" button
    and another when they complete onboarding. Include the user's plan type as a property.
    ```
  </Accordion>

  <Accordion title="Build conversion funnels" icon="filter">
    See where users drop off in multi-step flows like signup, checkout, or onboarding.
    Mixpanel funnels show you exactly which step loses the most users.

    **Prompt Noah with something like:**

    ```plaintext wrap theme={null}
    Track Mixpanel events for each step of the signup flow: email entered,
    password set, profile completed, and first project created.
    I want to build a funnel from these steps.
    ```
  </Accordion>

  <Accordion title="Identify users and build profiles" icon="user">
    Link all events to a specific user so you can see their full journey.
    Attach profile properties like name, email, plan, and wallet address.

    **Prompt Noah with something like:**

    ```plaintext wrap theme={null}
    When users log in, identify them in Mixpanel with their user ID
    and set their name, email, and subscription plan as profile properties.
    ```
  </Accordion>

  <Accordion title="Analyze retention" icon="arrows-rotate">
    Understand how often users come back. Mixpanel's retention reports show you
    which cohorts return after their first visit and which features drive stickiness.

    **Prompt Noah with something like:**

    ```plaintext wrap theme={null}
    Track a Mixpanel event for daily active usage so I can build
    retention cohorts and see how many users return each week.
    ```
  </Accordion>

  <Accordion title="Set super properties for every event" icon="layer-group">
    Attach properties like user info or session context to every event automatically.
    Super properties are set once and included in all subsequent tracking calls.

    **Prompt Noah with something like:**

    ```plaintext wrap theme={null}
    After login, register Mixpanel super properties for the user's name,
    email, and wallet address so every future event includes this context.
    ```
  </Accordion>
</AccordionGroup>

## Before you start

You will need:

* A **Mixpanel account** (free tier available)
* A **Mixpanel project** for your Noah app
* The **Project Token** from your project settings

If you do not have these yet, you can create them during the steps below.

## Get your Project Token

Your **Project Token** is a unique identifier for your Mixpanel project. You can find it in your project settings.

<Card icon="link" horizontal href="https://docs.mixpanel.com/docs/orgs-and-projects/managing-projects#find-your-project-tokens" arrow="true">
  <b>Open the Mixpanel docs to find your Project Token.</b>
</Card>

<Warning>
  Never paste your Project Token into untrusted places. Use Noah's secure project
  settings or integration flow to store it.
</Warning>

## Connect Mixpanel to Noah

You connect Mixpanel by creating a project, copying the Project Token, and adding it to your Noah project settings. After that, you can describe what you want to track in chat and let Noah update your app code for you.

<Steps>
  <Step title="Create or open a Mixpanel project">
    Go to [Mixpanel](https://mixpanel.com) and either:

    * Create a **new project** for your Noah app, or
    * Open an existing project you want to use
  </Step>

  <Step title="Copy the Project Token">
    In your Mixpanel project:

    * Navigate to **Settings → Project Settings**
    * Find the **Project Token**
    * Copy this token
  </Step>

  <Step title="Add the Project Token in Noah">
    In Noah:

    * Open your project.
    * Go to the project **Settings → Integrations** section.
    * Find the **Mixpanel** integration card.
    * Paste your **Project Token** into the input field.
    * Click **Save** to complete setup.

    After saving, Noah stores your Project Token securely so it can configure tracking in your app.
  </Step>

  <Step title="Verify events in Mixpanel Live View">
    Once your updated app is live:

    * Open your app in a new browser tab.
    * Perform a few actions (click buttons, navigate pages).
    * In Mixpanel, go to **Activity → Live View**.
    * Confirm that your events are appearing in real time.

    If you do not see data, check the FAQ below.
  </Step>
</Steps>

## Track key events

Noah can emit custom Mixpanel events for you. Common events for a Noah app might include:

* `sign_up` – when a user creates an account
* `wallet_connected` – when a user connects a wallet
* `feature_used` – when a user interacts with a key feature
* `purchase_completed` – when a user completes a payment

You can configure which events are sent by asking Noah to wire up or adjust the Mixpanel tracking logic. Noah will update the relevant files instead of you editing them by hand.

## Prompt cookbook

Copy-paste these prompts in Noah after connecting Mixpanel to track common metrics:

| Use case            | Prompt                                                                                  |
| ------------------- | --------------------------------------------------------------------------------------- |
| Page views          | `Track page views automatically in Mixpanel for every route change.`                    |
| Button clicks       | `Track clicks on the "Sign Up" and "Connect Wallet" buttons as Mixpanel events.`        |
| User identification | `Identify users in Mixpanel after login with their ID, name, and email.`                |
| Super properties    | `Register Mixpanel super properties for user name, email, and wallet after login.`      |
| Funnel tracking     | `Track Mixpanel events for each onboarding step so I can build a conversion funnel.`    |
| Feature usage       | `Track a Mixpanel event when users use the search feature, including the query term.`   |
| Purchase tracking   | `Track completed purchases in Mixpanel with amount, plan type, and payment method.`     |
| Error tracking      | `Send a Mixpanel event when API errors occur, including the error code and endpoint.`   |
| Retention events    | `Track daily active usage events in Mixpanel so I can build retention reports.`         |
| User properties     | `Set Mixpanel user profile properties for plan type and signup date when users log in.` |

## Next steps

* Build **funnels** to understand where users drop off in key flows.
* Use **retention reports** to see how often users come back.
* Create **user segments** based on behavior to target specific groups.

## Tips and limitations

* **Tracking is most accurate on deployed projects.** Mixpanel may not behave the same on local previews.
* **Events appear in near real-time.** Live View updates within seconds.
* **Free tier covers 20M events/month.** Sufficient for most Noah apps.
* **Ad blockers may prevent tracking.** Some users run browser extensions that block analytics scripts.
* **One Project Token per project.** Each Noah project should use a single Mixpanel project for clean reporting.

## FAQ

<AccordionGroup>
  <Accordion title="Is Mixpanel free?">
    Yes. Mixpanel offers a free plan that includes up to **20 million events per month**, unlimited data history, and all core reports (funnels, retention, flows). This is sufficient for most Noah-generated apps.
  </Accordion>

  <Accordion title="I added my Project Token, but I do not see events. What should I check?">
    * Make sure you **deployed or published** the latest version of your app after configuring Mixpanel in Noah.
    * Confirm that the **Project Token** in Noah exactly matches the one shown in Mixpanel.
    * Open your app in an **incognito window** and check **Activity → Live View** in Mixpanel while you interact.
    * If your site uses ad blockers or tracking protection, try from a different browser or device.
  </Accordion>

  <Accordion title="Can I use Mixpanel together with Google Analytics?">
    Yes. Many teams use Google Analytics for **traffic and acquisition** insights (where users come from) and Mixpanel for **product analytics** (what users do inside the app). They complement each other and can coexist on the same Noah-generated app.
  </Accordion>

  <Accordion title="What is the difference between identify and super properties?">
    **Identify** links events to a specific user and sets profile properties visible in user profiles. **Super properties** are key-value pairs attached to every future event automatically — useful for context like user name or wallet address that you want on every event without repeating it.
  </Accordion>
</AccordionGroup>

## What's next?

<CardGroup cols={2}>
  <Card title="Google Analytics" icon="chart-line" href="/integrations/analytics/google-analytics">
    Track traffic sources, page views, and audience insights.
  </Card>

  <Card title="AdSense" icon="rectangle-ad" href="/integrations/analytics/adsense">
    Monetize your traffic with Google AdSense display ads.
  </Card>
</CardGroup>
