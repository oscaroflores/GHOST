Source: https://docs.trynoah.ai/security/smart-contract-audit.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.trynoah.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Smart Contract Audit

> Generate a downloadable PDF security assessment for your smart contract

Noah can generate a **security audit report** for your smart contract, highlighting potential risks and best-practice checks. Use it before deploying, and any time you make significant changes to your program logic.

## When to Generate an Audit Report

Generate an audit report when you:

* **Finish implementing core logic** and want a security review before deployment
* **Make major changes** (permissions, token flows, account validation, PDA derivations, upgrades)
* **Prepare for Mainnet** and want a final pre-launch check

<Info>
  Noah's audit report is a strong automated baseline. For Mainnet deployments, consider a full manual review from a professional auditor as an additional layer of assurance.
</Info>

## Generate an Audit Report

<Steps>
  <Step title="Open Audit">
    In your project toolbar, click **Audit** (top-right).

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/generate-audit-report.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=fd8924cabb0ae7c01be10cd55a202b95" alt="Top toolbar with the Audit button highlighted" width="3024" height="1722" data-path="images/generate-audit-report.png" />
  </Step>

  <Step title="Generate the report">
    In the **Contract Audit** panel, click **Generate Report**.

    You'll see a **Generating Report** state while the analysis runs.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/audit-report-generating.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=24c73f87d5472901940ec9e1dacd98a6" alt="Contract Audit panel showing a Generating Report loading state" width="3024" height="1722" data-path="images/audit-report-generating.png" />
  </Step>

  <Step title="Download the PDF">
    When the report is ready, a modal opens with a **Security Assessment** preview. Click **Download PDF** to save the report.

    <img src="https://mintcdn.com/noah-76d3adbd/y_lAusEeCDlZB2x4/images/audit-report-generated.png?fit=max&auto=format&n=y_lAusEeCDlZB2x4&q=85&s=7890a3740567e19eeea5f69f549ae531" alt="Security Assessment modal with Download PDF button" width="3024" height="1722" data-path="images/audit-report-generated.png" />
  </Step>
</Steps>

## What the Report Covers

Noah's smart contract audit checks for common vulnerabilities including:

| Category               | What's Checked                                              |
| ---------------------- | ----------------------------------------------------------- |
| **Access Control**     | Missing owner/authority checks, unrestricted functions      |
| **Arithmetic**         | Integer overflow/underflow, unchecked math operations       |
| **Reentrancy**         | Potential reentrancy attack vectors                         |
| **PDA Validation**     | Improper Program Derived Address derivation or verification |
| **Account Validation** | Missing signer checks, unvalidated accounts                 |
| **Token Handling**     | Unsafe token transfers, missing approval checks             |
| **Error Handling**     | Unhandled errors, silent failures                           |

## What You Get

* **A downloadable PDF** security assessment for your smart contract
* **Severity ratings** for each finding (Critical, High, Medium, Low, Informational)
* **Actionable recommendations** you can use to improve safety and robustness before deploying

## Tips

* **Run tests first** — Generate the audit report after your contract tests pass so the analysis reflects a stable implementation
* **Iterate** — Apply fixes, then re-generate the report to confirm improvements
* **Treat it as a checklist** — Use the report to guide best-practice hardening before Mainnet
* **Combine with chat reviews** — Ask Noah "review my smart contract for security issues" for additional analysis beyond the PDF report

## FAQ

<AccordionGroup>
  <Accordion title="Does generating an audit report deploy anything?">
    No. Generating an audit report only analyzes your smart contract and produces a PDF. It does not deploy or publish your project.
  </Accordion>

  <Accordion title="Where do I find the finished report?">
    When the audit completes, a modal opens with a preview. Click **Download PDF** to save it locally.
  </Accordion>

  <Accordion title="How long does it take?">
    Most reports generate in under a minute, but timing depends on contract size and project complexity.
  </Accordion>

  <Accordion title="Which blockchains are supported?">
    Noah's audit reports support Solana smart contracts (Anchor/native). Support for EVM contracts depends on the chain and framework used.
  </Accordion>

  <Accordion title="Should I rely solely on this for Mainnet?">
    Noah's audit provides a strong automated baseline. For high-value Mainnet deployments, combine it with a professional manual audit for comprehensive coverage.
  </Accordion>
</AccordionGroup>
