Source: https://docs.trynoah.ai/openclaw/launch-token.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Launch a Token

OpenClaw lets you launch a token for your bot on Pump.fun. This creates a revenue source that can keep your bot self-funded.

## How to Launch

From your bot's dashboard, click the **Launch Token** button.

<img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/openclaw/6.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=65ee1f1ce8e76b29a2da359a954aca46" alt="OpenClaw dashboard with Launch Token button" style={{ maxWidth: '550px' }} width="1302" height="886" data-path="images/openclaw/6.png" />

A modal will open where you fill in your token details:

* **Token Name** — Name of your token
* **Ticker** — Short symbol for your token
* **Token Image** — Upload a logo (PNG, JPG, or GIF, max 5MB, 1:1 ratio)
* **Token Description** — Visible publicly and cannot be changed later
* **Creator fees** — Enter your OpenClaw agent address
* **Socials & more options** — Add your X (Twitter) and other links

<img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/openclaw/7.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=1cd479ca0f9bce10b921adc8deb1d641" alt="Create New Token modal" width="1902" height="1438" data-path="images/openclaw/7.png" />

Click **Create Token** to launch on Pump.fun.

## Revenue Model

When you launch a token via Noah on Pump.fun, the revenue is split:

<CardGroup cols={2}>
  <Card title="You (the Creator) Earn From" icon="user">
    * Creator fees (50%)
    * Token holdings
  </Card>

  <Card title="Your Bot Earns From" icon="robot">
    * Its share of creator fees (50%)
  </Card>
</CardGroup>

## Wallet Setup

You have two options for your bot's wallet:

1. **Connect your existing wallet** — You decide what the agent is allowed to do
2. **Let the agent create a fresh wallet** — A dedicated wallet just for this bot

Nothing happens silently. You control permissions and approvals. The agent executes only within the boundaries you set.

## The Self-Funding Loop

Once a token is launched, your bot can run a continuous funding loop:

<Steps>
  <Step title="Claim creator fees from Pump.fun">
    The bot monitors and claims its share of fees automatically
  </Step>

  <Step title="Convert revenue to API credits">
    Fees are converted into credits via the x402 payment skill
  </Step>

  <Step title="Keep executing">
    The bot uses credits to run skills, make calls, and operate
  </Step>

  <Step title="Repeat">
    Revenue → credits → execution → repeat
  </Step>
</Steps>

You don't need to keep topping up manually. Your bot participates economically and keeps operating on its own.

## What Your Bot Can Do Once Funded

A funded bot can continuously:

* Launch and scale tokenized products
* Manage and moderate community channels
* Run growth experiments
* Track performance and optimize strategies

This isn't just chatbot stuff — this is an agent that participates economically and keeps operating.
