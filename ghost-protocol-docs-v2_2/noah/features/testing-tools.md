Source: https://docs.trynoah.ai/features/testing-tools.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Solana Program Testing

Noah gives you built-in tools to verify that your smart contracts behave as expected. When you build a smart contract, Noah automatically generates and runs test cases so you can catch bugs before deploying.

<Frame caption="Smart contract test results in Noah">
  <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/test.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=4925d690d0a1c8a58118311eee54fb38" alt="Screenshot showing Noah's test interface with 9 passed test cases for a smart contract" width="3010" height="1516" data-path="images/test.png" />
</Frame>

## How Testing Works in Noah

When you create a smart contract, Noah automatically:

1. Generates comprehensive test cases based on your contract logic
2. Compiles your contract to check for errors
3. Runs all test cases and displays results
4. Shows pass/fail status, total count, and duration

You can view test results in the **Test** tab of your project toolbar. Each test case shows a clear pass or fail indicator so you can quickly identify issues.

## What Noah Tests

Noah generates test cases that cover common smart contract scenarios:

* **Initialization** — verifies the contract sets up correctly
* **Core functionality** — tests the main instructions and logic
* **Input validation** — checks that invalid inputs are rejected
* **Edge cases** — tests boundary conditions like max lengths and empty values
* **Account handling** — verifies correct account derivation and ownership
* **Error handling** — ensures the contract fails gracefully on bad input

## Running Tests

<Steps>
  <Step title="Build Your Smart Contract">
    Describe your smart contract to Noah using a prompt. Noah generates the contract code automatically.
  </Step>

  <Step title="View Test Results">
    Switch to the **Test** tab in the toolbar to see auto-generated test results. You'll see total tests, passed, failed, and duration.
  </Step>

  <Step title="Fix Issues">
    If any tests fail, ask Noah to fix the issue. Describe the failing test or the expected behavior, and Noah will update the contract.
  </Step>

  <Step title="Re-run Tests">
    Click the **Test** button to re-run all test cases after making changes. Verify all tests pass before deploying.
  </Step>
</Steps>

## Test Results Overview

The test interface shows you:

* **Total Tests** — number of test cases generated
* **Passed** — tests that completed successfully
* **Failed** — tests that did not produce expected results
* **Duration** — how long the test suite took to run

Each individual test case is listed with a clear description of what it verifies, making it easy to understand what's being tested.

## Generate IDL

After your tests pass, you can generate the **IDL (Interface Definition Language)** file for your Solana program by clicking **Generate IDL.json**. The IDL is required for integrating your smart contract with your web app.

## Best Practices

<AccordionGroup>
  <Accordion title="Always test before deploying">
    Run all test cases and make sure they pass before deploying to Devnet or Mainnet. This catches bugs early and saves time and gas fees.
  </Accordion>

  <Accordion title="Test on Devnet first">
    Deploy to Devnet and test your contract in a real environment before going to Mainnet. This is standard practice in blockchain development.
  </Accordion>

  <Accordion title="Ask Noah for more tests">
    If you want to test specific scenarios, ask Noah to generate additional test cases. For example: "Add a test that verifies the token transfer fails when the balance is zero."
  </Accordion>

  <Accordion title="Review the audit report">
    After testing, generate an [audit report](/launch/build-smart-contracts#generate-audit-report) to check for security vulnerabilities and best practices.
  </Accordion>
</AccordionGroup>

## FAQ

<AccordionGroup>
  <Accordion title="Are tests generated automatically?">
    Yes. When you build a smart contract, Noah automatically generates and runs test cases for your contract's logic.
  </Accordion>

  <Accordion title="Can I add custom test cases?">
    Yes. Ask Noah in the chat to add specific test cases, and it will generate them for your contract.
  </Accordion>

  <Accordion title="Do tests cost credits?">
    Running tests is part of the smart contract development flow and uses credits as part of your build process.
  </Accordion>

  <Accordion title="Are tests only for smart contracts?">
    Currently, the Test tab and automated test generation are available for smart contracts (Solana programs and Solidity contracts).
  </Accordion>
</AccordionGroup>
