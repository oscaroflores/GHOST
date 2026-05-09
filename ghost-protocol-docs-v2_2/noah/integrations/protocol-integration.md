Source: https://docs.trynoah.ai/integrations/protocol-integration.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Solana Protocols

> Learn how to integrate external Web3 protocols and DeFi services with your dApp using Noah's built-in integrations

# Protocol Integration

Enhance your dApp's functionality by integrating with popular Web3 protocols and DeFi services. Noah provides seamless, pre-configured integrations with leading blockchain protocols, making it easy to add advanced features to your project.

## Accessing Protocol Settings

To configure protocol integrations, open your project and:

<Frame caption="Integrations view with the Protocols list">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/protocols-modal.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=28daf41a8298c2e89263a627c1c44ffc" alt="Screenshot showing the Integrations screen with the Protocols tab selected and available protocol integrations listed" width="3024" height="1722" data-path="images/protocols-modal.png" />
</Frame>

From the toolbar, click **Integrations**, then switch to the **Protocols** tab to see all available protocol integrations for your dApp.

## Available Protocol Integrations

Noah supports integration with popular Web3 and DeFi protocols:

<Frame caption="Complete list of available protocol integrations">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/protocols-list.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=3d0913fd93a7133ae1c8642dc252f88e" alt="Screenshot showing all available protocol integrations in the protocols tab" width="1492" height="1456" data-path="images/protocols-list.png" />
</Frame>

<CardGroup cols={3}>
  <Card title="Metaplex" icon="cube">
    NFT creation and marketplace functionality for Solana
  </Card>

  <Card title="Pump.fun" icon="rocket">
    Meme coin launching platform integration
  </Card>

  <Card title="Raydium" icon="arrows-rotate">
    DEX trading and liquidity provision on Solana
  </Card>

  <Card title="deBridge" icon="bridge">
    Cross-chain bridging solutions for multi-chain dApps
  </Card>

  <Card title="CoinGecko" icon="chart-line">
    Real-time price data and market information API
  </Card>

  <Card title="Privy" icon="shield-check">
    Authentication and user management solutions
  </Card>

  <Card title="Token Balance" icon="wallet">
    Multi-chain token balance tracking and monitoring
  </Card>

  <Card title="Meteora" icon="layers">
    Advanced DeFi yield farming strategies
  </Card>

  <Card title="Raydium Swap" icon="repeat">
    Token swapping functionality through Raydium DEX
  </Card>
</CardGroup>

## Configuring a Protocol Integration

<Steps>
  <Step title="Select Protocol">
    In the **Protocols** tab, choose the service you want to integrate by clicking on it from the available options.

    <Frame caption="Selecting a protocol from the list">
      <img src="https://mintcdn.com/noah-76d3adbd/UW-1K8p51_FN1Rmx/images/protocol-3.png?fit=max&auto=format&n=UW-1K8p51_FN1Rmx&q=85&s=64b30f8a7b6c619061dfd27ae1ee6f0a" alt="Screenshot showing how to select a specific protocol from the integrations list" width="1174" height="166" data-path="images/protocol-3.png" />
    </Frame>
  </Step>

  <Step title="Save Configuration">
    Click **Configure**, enter any required values (such as API keys or IDs), and click **Save** to store them securely. The protocol
    will now be available for integration.

    <Check>
      Your protocol is now configured and ready to integrate into your dApp.
    </Check>
  </Step>

  <Step title="Integrate into Your dApp">
    Click **Integrate** to add the protocol functionality directly to your dApp code.

    <Frame caption="Integration success confirmation">
      <img src="https://mintcdn.com/noah-76d3adbd/UW-1K8p51_FN1Rmx/images/protocol-3.png?fit=max&auto=format&n=UW-1K8p51_FN1Rmx&q=85&s=64b30f8a7b6c619061dfd27ae1ee6f0a" alt="Screenshot showing successful protocol integration confirmation" width="1174" height="166" data-path="images/protocol-3.png" />
    </Frame>
  </Step>
</Steps>

## Protocol-Specific Features

<Tabs>
  <Tab title="DeFi Protocols">
    **Raydium, Meteora, deBridge**

    * Token swapping and liquidity provision
    * Cross-chain bridging capabilities
    * Advanced yield farming strategies
    * Real-time price feeds and market data
  </Tab>

  <Tab title="NFT & Gaming">
    **Metaplex** - NFT minting and marketplace integration - Collection management
    tools - Metadata handling and storage - Royalty and creator fee management
  </Tab>

  <Tab title="Infrastructure">
    **Privy, CoinGecko, Token Balance** - User authentication and wallet
    management - Real-time price and market data - Multi-chain token tracking -
    Portfolio and balance monitoring
  </Tab>

  <Tab title="Meme Coins">
    **Pump.fun**

    * Meme coin creation and launching
    * Community-driven token features
    * Viral marketing integration tools
    * Social engagement mechanics
  </Tab>
</Tabs>

## Integration Best Practices

<AccordionGroup>
  <Accordion title="Performance Optimization">
    * Configure only the protocols you actually use in your dApp
    * Monitor API rate limits for external services
    * Cache responses when possible to reduce API calls
    * Implement proper error handling for protocol failures
    * Test integrations thoroughly in development
  </Accordion>

  <Accordion title="Security Considerations">
    * Always use environment variables for API keys (see [Environment
      Variables](/integrations/environment-variables)) - Verify protocol permissions
      and access levels - Regularly update and rotate API credentials - Monitor
      protocol usage and costs - Implement proper access controls in your dApp
  </Accordion>

  <Accordion title="Development Workflow">
    * Start with testnet/devnet configurations when available
    * Test each protocol integration individually
    * Verify all required environment variables are set
    * Document your integration choices for your team
    * Plan for protocol updates and version changes
  </Accordion>
</AccordionGroup>

## Troubleshooting Protocol Integrations

<CardGroup cols={2}>
  <Card title="Configuration Issues" icon="triangle-exclamation">
    * Check API key validity and permissions
    * Verify network/environment settings
    * Ensure all required fields are filled
    * Review protocol-specific documentation
  </Card>

  <Card title="Runtime Errors" icon="bug">
    * Monitor rate limit usage
    * Check network connectivity
    * Verify protocol service status
    * Review error logs and messages
  </Card>
</CardGroup>

## Next Steps

<CardGroup cols={2}>
  <Card title="Environment Variables" icon="key" href="/integrations/environment-variables">
    Set up secure API key and configuration management
  </Card>

  <Card title="Deploy Your dApp" icon="rocket">
    Deploy your dApp with all protocol integrations configured
  </Card>
</CardGroup>
