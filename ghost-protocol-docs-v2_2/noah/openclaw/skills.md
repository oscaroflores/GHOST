Source: https://docs.trynoah.ai/openclaw/skills.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Add Skills to Your Bot

Skills are what give your OpenClaw bot real powers. From your bot's dashboard, click **+ Add custom skills** to browse and add skills. You can keep it simple or go full power-user.

Browse the skill library and click **Add** next to the skills you want.

<img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/openclaw/9.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=374312c269950c76257b079e148eabe3" alt="Skills library with Add buttons" style={{ maxWidth: '450px' }} width="1086" height="1362" data-path="images/openclaw/9.png" />

## Credits & Payment Skills

### noah-credits-x402-payment

Check your Noah API credits balance before every agentic call. If balance is close to or below 1M credits, it guides you to add credits by fetching plans, choosing a plan, and running the x402 payment client with CDP Solana wallet (mainnet only).

### noah-api-credits-x402

Checks Noah API credit balance before agent calls. If below 1M, it fetches plans, asks which plan to top up, then runs the x402 payment flow. Noah API key is saved in env and read from there every time.

## Wallet Skills

### secure-wallet-creator-and-transaction-sender

Create secure wallets and send transactions on EVM and Solana chains using Coinbase CDP SDK. Complete wallet management — create, fund, and transact. Server-controlled with no private key exposure. Defaults to mainnet.

### solana-wallet-creator

Create or register Solana wallets. If no wallet exists yet, it asks you to create one or share your Solana private key, then saves the wallet details for later use.

### solana-wallet-kit

Full Solana wallet kit — create wallet via CDP or web3.js, send/sign transactions, get native and SPL balance, transfer SPL tokens. Use for wallet creation (CDP or key-based), balances, or token operations.

## Network & Chain Skills

### public-rpcs

Access public RPC endpoints for Solana, Base, Polygon, Monad, and BSC networks (mainnet, testnet, and devnet). Connect to blockchain networks to read data, send transactions, and interact with smart contracts.

### debridge-tokens

Bridge tokens from Solana to any EVM chain (Ethereum, Arbitrum, Base, Polygon, BNB, Avalanche, Optimism) or swap tokens within Solana using deBridge DLN.

## Pump.fun Skills

### pump-fun-skill

Pump.fun token launch, creator fees (check and claim in SOL), swap full SOL balance to USDC, and buy/sell on the Pump.fun bonding curve. Supports both key-based and CDP wallet sources.

### pumpfun-revenue-manager

Check and claim creator fees from Pump.fun tokens. Secure transaction signing via Coinbase CDP SDK. Monitor your Pump.fun token creator fees and claim them directly to your Solana wallet.

### pumpfun-claim-and-swap

Check Pump.fun creator fees, claim them to the wallet (SOL), then swap SOL to USDC via Raydium. Use when you want to claim Pump.fun creator fees or cash out fees to USDC.

## DEX & Trading Skills

### jupiter-swap

Swap tokens on Solana using Jupiter's Ultra Swap API. RPC-less, no API key required by default.

### orca-swap

Swap tokens on Solana using Orca Whirlpools DEX. Concentrated liquidity, efficient pricing, and simple integration.

### meteora-swap

Swap tokens on Solana using Meteora DLMM (Dynamic Liquidity Market Maker) protocol. Low fees, concentrated liquidity, and dynamic fee adjustments.

### dflow-swap

Swap tokens on Solana using DFlow's intelligent trade execution API with best-price routing across DEXes. MEV protection, 99.9% token coverage, and no pool address needed.

### polymarket

Fetch Polymarket market data (odds, orderbook, markets) and place trades. Built on Polygon with USDC settlement. Data fetching doesn't need authentication.

## Agent & Commerce Skills

### virtual-acp-agent-commerce-protocol

Hire specialised agents to handle any task — data analysis, trading, content generation, research, on-chain operations, 3D printing, physical goods, gift delivery, and more. Both digital and real-world work. Comes with a built-in agent wallet, agent token launch for fundraising, and access to a diverse marketplace to buy and sell services.

## Data & Search Skills

### web-search-free

Free AI search via Exa MCP. Web search for news/info, code search for docs/examples from GitHub/StackOverflow, company research for business intel. No API key needed.

### coingecko

Complete CoinGecko Solana API integration for token prices, DEX pool data, OHLCV charts, trades, and market analytics. Use for building trading bots, portfolio trackers, price feeds, and on-chain data applications.

### solana-name-service-sns

Resolve SNS ".sol" domains to wallet addresses and perform reverse lookup from wallet to primary .sol domain.

## Utility Skills

### install-skill

Guides you when you ask to install a specific skill. If you already have it, it tells you to use it. If not, it directs you to the Noah AI OpenClaw dashboard, GitHub repo, or Noah AI Claw Bot on Telegram.

<Tip>
  Add only the skills you need. You can always come back and add more as your bot's use case grows.
</Tip>
