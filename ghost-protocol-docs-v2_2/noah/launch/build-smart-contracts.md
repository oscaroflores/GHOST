Source: https://docs.trynoah.ai/launch/build-smart-contracts.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Build Smart Contracts

> Create and test Solana or Solidity contracts with prompts

Create production-ready Solana Programs / smart contracts in minutes. Just describe what you want in a prompt, and Noah generates the full code for you.

<iframe className="w-full aspect-video rounded-xl mb-8" src="https://www.youtube.com/embed/uOp4hmW8-fc" title="Build Smart Contracts with Noah" frameBorder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowFullScreen />

## Compile & Run Test Cases

Noah also compiles your contract and runs test cases to make sure everything works as expected — saving you from hidden errors.

<iframe className="w-full aspect-video rounded-xl mb-8" src="https://www.youtube.com/embed/jjkBf2Sc3jI" title="Compile and Test Smart Contracts" frameBorder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowFullScreen />

<Card title="Automated Testing" icon="check">
  Noah automatically generates comprehensive test cases to ensure your smart
  contract works perfectly before deployment.
</Card>

For a deeper look at how testing works, see [Testing Tools](/features/testing-tools).

## Generate Audit Report

Get an instant audit report for your smart contract. Noah highlights risks, security issues, and best-practice checks so you can launch with confidence.

<iframe className="w-full aspect-video rounded-xl mb-8" src="https://www.youtube.com/embed/5UuKckeJVjM" title="Smart Contract Security Audit" frameBorder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowFullScreen />

<CardGroup cols={2}>
  <Card title="Security Analysis" icon="shield">
    Comprehensive security vulnerability scanning and risk assessment
  </Card>

  <Card title="Best Practices" icon="star">
    Automated checks against industry standards and best practices
  </Card>
</CardGroup>

Learn more about Noah’s audit capabilities in [Generate Audit Report](/features/generate-audit-report).

## NFT Image Storage with Filebase

When building NFT contracts, image links are stored directly inside your Solana program or smart contract metadata. If those links change or disappear, the NFT effectively loses its identity.

Noah recommends using **[Filebase](https://filebase.com/)** with IPFS so each link points to the content itself rather than a single web server that might go offline.

<iframe className="w-full aspect-video rounded-xl mb-8" src="https://www.youtube.com/embed/fuAJMM4WR78" title="NFT Image Storage with Filebase" frameBorder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowFullScreen />

<Info>
  Example: Even if the hosting website goes offline, the IPFS link will still point to the same NFT image.
</Info>

### Steps to use Filebase with NFTs:

<Steps>
  <Step title="Sign up at Filebase">
    Visit [Filebase](https://filebase.com/) and sign up (Google login works)
  </Step>

  <Step title="Create a bucket">
    Set up a new storage bucket for your NFT images
  </Step>

  <Step title="Upload your NFT image">
    Upload your image to the bucket
  </Step>

  <Step title="Copy IPFS link">
    Copy the IPFS link and include it in your NFT contract via Noah
  </Step>
</Steps>

<Warning>
  Filebase provides up to 5GB free storage (subject to change). Check their Terms & Conditions to ensure your files remain available.
</Warning>

<Warning>
  **Disclaimer:** Noah and Plena Finance are not affiliated with Filebase. Please read their Terms & Conditions to understand how your data is stored and used on their platform.
</Warning>

## Deploy Smart Contracts

Once your program / contract is ready, deploy it to Devnet or Mainnet directly from Noah — no setup, no extra tools needed.

<iframe className="w-full aspect-video rounded-xl mb-8" src="https://www.youtube.com/embed/skEsTnH6ESc" title="Deploy Smart Contracts" frameBorder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowFullScreen />

<Steps>
  <Step title="Choose Network">
    Select Devnet for testing or Mainnet for production deployment
  </Step>

  <Step title="Review Configuration">
    Verify deployment parameters and contract settings
  </Step>

  <Step title="Deploy">
    One-click deployment directly from Noah's interface
  </Step>
</Steps>

For a full walkthrough of publishing programs and apps, see [Program Publish](/deploy-and-host/program-publish) and [Dapp Publish](/deploy-and-host/dapp-publish).

## Supported Platforms

<CardGroup cols={2}>
  <Card title="Solana Programs" icon="sun">
    Build high-performance programs for the Solana blockchain
  </Card>

  <Card title="Ethereum Smart Contracts" icon="ethereum">
    Create Solidity contracts for Ethereum and EVM-compatible chains
  </Card>
</CardGroup>

Before you start, you may also want to review [What are dApps?](/tutorial/what-are-dapps), [What can you build?](/tutorial/what-can-you-build), and the [Supported Chains](/supported-chains/overview) to see which networks Noah currently supports.

<Card title="Start Building" icon="rocket" href="https://noah.plena.finance">
  Describe your smart contract idea and let Noah create it for you instantly.
</Card>
