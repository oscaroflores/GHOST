Source: https://docs.trynoah.ai/integrations/introduction.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Noah Integrations

> Connect your apps to external tools, services, and blockchain protocols

**Noah integrations** let you connect your apps to **databases, hosting platforms, payment providers, AI models, analytics tools, and blockchain protocols** — all without leaving Noah. Each integration is designed to work seamlessly with your project.

## Integrations Overview

| Category                 | Purpose                                                                      | Examples                                        |
| ------------------------ | ---------------------------------------------------------------------------- | ----------------------------------------------- |
| **Backend & Database**   | Add a managed cloud backend with database, auth, storage, and edge functions | Supabase                                        |
| **Hosting & Deployment** | Deploy and host your apps on the web                                         | Netlify                                         |
| **Version Control**      | Sync your code with GitHub for collaboration and backup                      | GitHub                                          |
| **Analytics**            | Track user behavior, traffic, and monetization                               | Google Analytics, AdSense                       |
| **Payments**             | Accept payments and handle subscriptions                                     | Stripe, x402                                    |
| **AI Models**            | Power your app with AI capabilities                                          | Anthropic, Gemini, Grok, Perplexity, ElevenLabs |
| **Blockchain Protocols** | Integrate on-chain protocols and smart contracts                             | Solana Protocols                                |

## Backend & Database

<CardGroup cols={2}>
  <Card title="Supabase" icon="bolt" href="/integrations/supabase/overview">
    Connect a managed PostgreSQL database, auth, file storage, and edge functions. No manual API keys — Noah connects through OAuth.
  </Card>
</CardGroup>

Supabase gives you a full cloud backend:

* **PostgreSQL Database** — Store and query your app data
* **Authentication** — Email/password, social logins, and SSO
* **Storage Buckets** — Upload and manage files, images, and documents
* **Edge Functions** — Run server-side logic securely
* **Row-Level Security** — Control data access at the database level

## Hosting & Deployment

<CardGroup cols={2}>
  <Card title="Netlify" icon="globe" href="/integrations/netlify">
    Deploy your web apps to Netlify for fast, global hosting with custom domains and automatic SSL.
  </Card>

  <Card title="GitHub" icon="github" href="/integrations/github">
    Sync your project code with GitHub for version control, collaboration, and CI/CD workflows.
  </Card>
</CardGroup>

## Analytics

<CardGroup cols={2}>
  <Card title="Google Analytics" icon="chart-line" href="/integrations/analytics/google-analytics">
    Track user behavior, page views, and engagement metrics across your app.
  </Card>

  <Card title="Google AdSense" icon="rectangle-ad" href="/integrations/analytics/adsense">
    Monetize your web app with Google's advertising platform.
  </Card>
</CardGroup>

## Payments

<CardGroup cols={2}>
  <Card title="Stripe" icon="credit-card" href="/integrations/stripe">
    Accept payments, manage subscriptions, and handle billing with Stripe's payment infrastructure.
  </Card>

  <Card title="x402 Payment" icon="coins" href="/integrations/x402-payment">
    Enable crypto-native payments using the x402 payment protocol.
  </Card>
</CardGroup>

## AI Models

Bring AI capabilities into your app with multiple model providers:

<CardGroup cols={3}>
  <Card title="Anthropic" icon="microchip-ai" href="/integrations/anthropic">
    Claude models for text generation and reasoning
  </Card>

  <Card title="Gemini" icon="microchip-ai" href="/integrations/gemini">
    Google's Gemini models for multimodal AI
  </Card>

  <Card title="Grok" icon="microchip-ai" href="/integrations/grok">
    xAI's Grok models for fast AI responses
  </Card>

  <Card title="Perplexity" icon="microchip-ai" href="/integrations/perplexity">
    AI-powered search and research
  </Card>

  <Card title="Nano Banana" icon="microchip-ai" href="/integrations/nano-banana">
    Lightweight AI model integration
  </Card>

  <Card title="ElevenLabs" icon="microchip-ai" href="/integrations/elevenlabs">
    Text-to-speech and AI audio generation
  </Card>
</CardGroup>

## Blockchain Protocols

<CardGroup cols={2}>
  <Card title="Solana Protocols" icon="link-horizontal" href="/integrations/protocol-integration">
    Integrate on-chain Solana protocols and smart contracts into your app for DeFi, NFTs, and more.
  </Card>
</CardGroup>

## How to Connect an Integration

Most integrations follow the same pattern:

<Steps>
  <Step title="Open Settings or Cloud Tab">
    Go to **Settings → Integration** or click the **Cloud** tab in your project toolbar
  </Step>

  <Step title="Find the Integration">
    Browse available integrations and click **Connect**
  </Step>

  <Step title="Authorize Access">
    Follow the authorization flow (OAuth for Supabase/GitHub, API key for others)
  </Step>

  <Step title="Start Using It">
    The integration is ready — describe what you want to build and Noah handles the wiring
  </Step>
</Steps>

## Integrate Any API

Noah can also integrate with **any external API** — public or private. Just describe what you need in the chat:

**No authentication needed:**

> "Fetch the current SOL price from CoinGecko and display it on the dashboard"

**With authentication:**

> "Integrate the OpenAI API to add a chat feature. Store the API key as a secret and call it through a Supabase Edge Function."

Noah automatically determines whether an API call should happen client-side or through an Edge Function based on whether credentials are involved.

## FAQ

<AccordionGroup>
  <Accordion title="Do I need API keys for every integration?">
    Not always. Supabase and GitHub use OAuth (no manual keys). Other integrations like AI models and Stripe require API keys, which should be stored as secrets.
  </Accordion>

  <Accordion title="Can I use multiple integrations in one project?">
    Yes. You can connect Supabase, GitHub, Stripe, AI models, and any other integrations in the same project.
  </Accordion>

  <Accordion title="What if my integration isn't listed?">
    Noah can integrate with any API. Just describe the API, its endpoints, and authentication method in the chat, and Noah will set it up.
  </Accordion>
</AccordionGroup>
