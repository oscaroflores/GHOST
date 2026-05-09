Source: https://docs.trynoah.ai/integrations/supabase/supabase-auth.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Supabase Auth

When you connect Supabase to your Noah project and ask Noah to add authentication, it sets up **Web3 wallet authentication** by default. Users sign in by connecting their Solana wallet and signing a message — no passwords or email verification needed.

This is powered by Supabase's built-in **Web3 Wallet** auth provider.

## Get Started

All you need is one prompt. Make sure Supabase is connected to your project, then ask Noah to add authentication.

Noah will automatically:

* Enable the **Web3 Wallet** provider in your Supabase project
* Generate a wallet service for creating and managing Solana keypairs
* Add a **Connect** button to your app's UI
* Set up the full sign-in flow with message signing and session management
* Handle auth state changes so the UI updates when users connect or disconnect

That's it — your app now has wallet-based authentication.

## How It Works

1. The user clicks **Connect** in your app
2. Noah generates or retrieves a Solana wallet for the user
3. A sign-in message is created and signed with the wallet's private key
4. The signature is verified by Supabase using `signInWithWeb3`
5. The user is authenticated and a session is created

<Note>
  Noah uses Supabase's `signInWithWeb3` method with the `solana` chain. This is different from traditional email/password or social login — it is a cryptographic, wallet-based authentication flow.
</Note>

## Web3 Wallet Provider

When you ask Noah to add Supabase auth, the **Web3 Wallet** provider is automatically enabled in your Supabase project — no manual configuration needed.

<Frame caption="Web3 Wallet provider enabled in Supabase">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/supabse/web3_auth.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=a167b2126dbe5684f54aef30ceee43a7" alt="Supabase Authentication Sign In / Providers page showing Web3 Wallet enabled" width="2952" height="1516" data-path="images/supabse/web3_auth.png" />
</Frame>

## What Noah Generates

When you prompt Noah to add Supabase auth, it creates the following:

<CardGroup cols={2}>
  <Card title="Wallet Service" icon="wallet">
    Generates or retrieves a Solana keypair for the user. Handles wallet creation, storage, and message signing.
  </Card>

  <Card title="Connect Button" icon="plug">
    A UI component that lets users connect their wallet, view their address, copy it, and disconnect.
  </Card>

  <Card title="Auth State Listener" icon="rotate">
    Listens for authentication state changes using `supabase.auth.onAuthStateChange` and updates the UI accordingly.
  </Card>

  <Card title="Sign-In Flow" icon="signature">
    Constructs a structured sign-in message, signs it with the wallet, and calls `supabase.auth.signInWithWeb3` to authenticate.
  </Card>
</CardGroup>

## Example Prompts

Once authentication is set up, use these prompts to customize the experience:

<AccordionGroup>
  <Accordion title="Customize the connect button">
    ```
    Make the connect wallet button match my app's theme with rounded corners and a gradient background.
    ```
  </Accordion>

  <Accordion title="Add a user profile page">
    ```
    Create a profile page that shows the connected wallet address, account creation date, and a sign-out button.
    ```
  </Accordion>

  <Accordion title="Restrict access to a page">
    ```
    Only allow authenticated users to access the dashboard. 
    If not connected, redirect them to the home page.
    ```
  </Accordion>
</AccordionGroup>

## Troubleshooting

<AccordionGroup>
  <Accordion title="Connect button does nothing">
    Clicking the Connect button shows no response or an error.

    * Make sure your Noah project is connected to Supabase
    * Try disconnecting and reconnecting Supabase from the Cloud tab
    * Ask Noah: "Fix the connect wallet button, it's not working"
  </Accordion>

  <Accordion title="User is signed out after refreshing">
    The session is lost when the page reloads.

    * Ask Noah: "The auth session is not persisting after refresh, fix it"
    * Make sure your app is connected to the correct Supabase project
  </Accordion>

  <Accordion title="Auth is not working after publishing">
    Authentication works in preview but breaks on the published app.

    * Check that your [redirect URLs](/integrations/supabase/redirect-urls) are configured correctly in Supabase
    * If using a custom domain, add it to Supabase's URL Configuration
  </Accordion>
</AccordionGroup>
