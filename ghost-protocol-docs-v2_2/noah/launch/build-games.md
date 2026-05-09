Source: https://docs.trynoah.ai/launch/build-games.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Build Games

> Generate 3D racing and arcade games with prompts using Ludex AI in Noah

Turn your game ideas into playable 3D experiences in minutes. Describe what you want, and Noah works with **Ludex AI** to build a complete game you can play, refine, and launch.

<Frame caption="Create game projects from prompts in Noah using Ludex AI">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/game-project-prompt.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=db80a67c5cf60b3d3b94cad064ab5cce" alt="Noah dashboard showing Launch a Dapp in Minutes with Games selected and a 3D racing game prompt" width="3024" height="1722" data-path="images/game-project-prompt.png" />
</Frame>

Noah integrates with [Ludex AI](https://www.ludexai.io/) to generate 3D games from natural-language prompts. You describe the world, mechanics, and vibe — Ludex builds a playable prototype, and you iterate until it feels just right.

## Start from a Game Prompt

You can launch a new game project directly from the **Launch** screen.

<Steps>
  <Step title="Choose Games in the launcher">
    On the home screen, select the <strong>Games</strong> option in the project selector (next to Full Stack Dapp, Solana Program, and Mobile).
  </Step>

  <Step title="Describe your game idea">
    Type a prompt like <em>"A web-based 3D racing game where players drive around a track, competing against the clock to achieve the fastest lap time."</em> Include details about the environment, camera, and difficulty if you already know what you want.
  </Step>

  <Step title="Generate the first build">
    Click <strong>Generate</strong>. Noah sends your prompt to Ludex AI, which creates a playable 3D prototype with track, vehicle, gameplay rules, and basic UI.
  </Step>
</Steps>

## Refine Gameplay and World

Once the first version of your game is ready, Noah shows a summary of what Ludex AI built — including track layout, vehicle behavior, gameplay rules, controls, and visual polish. You can then ask for targeted improvements using prompts.

<Frame caption="Review the Ludex-generated game summary and start screen before you play">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/game-ss-1.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=13a1790e515a41919fafc9f0302a7534" alt="Noah project view showing Circuit Rush game summary on the left and the 3D start screen on the right" width="3024" height="1722" data-path="images/game-ss-1.png" />
</Frame>

The summary makes it easy to see exactly what is included in your game, such as:

* **Track** — layout, checkpoints, and obstacles.
* **Vehicle** — handling, acceleration, and visual style.
* **Gameplay** — lap count, timers, boosts, and win conditions.
* **Controls & polish** — key bindings, effects, and UI overlays.

<Frame caption="Drive and test your track directly in Noah's preview">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/game-ss-2.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=7d6383a390023b56a6ca872631141ccd" alt="In-game screenshot of the Circuit Rush racing track from the driver's perspective" width="3024" height="1722" data-path="images/game-ss-2.png" />
</Frame>

You can iterate quickly by playtesting and giving follow-up prompts:

<Steps>
  <Step title="Playtest your game">
    Use the in-editor preview to drive, jump, or explore your level and feel the gameplay moment to moment.
  </Step>

  <Step title="Ask for specific changes">
    Request updates like <em>"Add AI opponents"</em>, <em>"Increase car speed and shorten lap time"</em>, or <em>"Add ghost replay and minimap"</em>. Noah and Ludex apply changes and update the summary.
  </Step>

  <Step title="Regenerate and test again">
    Rerun the game and repeat the loop until the track, physics, and visuals match your vision.
  </Step>
</Steps>

## Preview, Debug, and Web3 Integrations

Your game runs inside Noah’s live preview so you can see every change as you iterate.

* Learn how to inspect errors and use **Fix with AI** in [Preview & Debug](/features/preview-debug).
* If your game uses onchain logic (for example, rewards, NFTs, or leaderboards), create or extend contracts with [Build Smart Contracts](/features/build-smart-contracts).
* When integrating external protocols, follow [Protocol Integration](/integrations/protocol-integration) and check [Supported Chains](/supported-chains/overview) to see which networks Noah currently supports.
* For smart contract–powered game logic, explore how automated tests work in [Testing Tools](/features/testing-tools).

## Game Types You Can Build

<CardGroup cols={3}>
  <Card title="Racing Games" icon="car">
    Circuit-style racers, checkpoint challenges, and time trials with lap timers and boosts.
  </Card>

  <Card title="Arcade & Casual" icon="play">
    Lightweight games like runners, fruit slicers, and obstacle dodgers you can share in a browser.
  </Card>

  <Card title="Puzzle & Strategy" icon="puzzle-piece">
    Grid-based puzzles, Sokoban-style experiences, and turn-based strategy prototypes.
  </Card>

  <Card title="Web3-Enabled Games" icon="link">
    Games that use wallets, NFTs, or tokens for items, leaderboards, and creator economies.
  </Card>

  <Card title="Branded Experiences" icon="sparkles">
    Mini-games for campaigns, communities, or launches that match your brand’s look and feel.
  </Card>

  <Card title="Experiments & Prototypes" icon="wand-magic">
    Fast prototypes to validate mechanics, art direction, or new Web3 game ideas before full production.
  </Card>
</CardGroup>

## Launch and Share Your Game

When you are happy with your game, you can publish it so others can play.

* Use Noah’s deploy flows to put your game online as a dapp. See [Dapp Publish](/deploy-and-host/dapp-publish) for end-to-end deployment steps.
* If your game depends on a separate onchain program or contract, follow [Program Publish](/deploy-and-host/program-publish) to deploy it to Devnet or Mainnet.
* Share the live URL with your community, or embed it in your site, docs, or marketing.

<Card title="Start Building Games" icon="rocket" href="https://noah.plena.finance">
  Describe your game idea, generate a 3D prototype with Ludex AI, and start playtesting in minutes.
</Card>
