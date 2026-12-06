<div align="center">

<a href="https://policycortex.com">
  <img src="https://raw.githubusercontent.com/PolicyCortex/.github/main/assets/banner.svg" alt="PolicyCortex: Sovereign Cloud Governance, Continuous ATO, and AI Governance" width="100%">
</a>

<br><br>

<a href="https://policycortex.com"><b>Website</b></a>
&nbsp;&middot;&nbsp;
<a href="https://policycortex.com/walkthrough"><b>6-Min Walkthrough</b></a>
&nbsp;&middot;&nbsp;
<a href="https://policycortex.com/sample-package"><b>Sample ATO Package</b></a>
&nbsp;&middot;&nbsp;
<a href="https://www.linkedin.com/company/policy-cortex/"><b>LinkedIn</b></a>
&nbsp;&middot;&nbsp;
<a href="https://www.youtube.com/@PolicyCortex"><b>YouTube</b></a>
&nbsp;&middot;&nbsp;
<a href="https://marketplace.microsoft.com/en-us/product/saas/pcg.policycortex-saas?tab=overview"><b>Microsoft Marketplace</b></a>
&nbsp;&middot;&nbsp;
<a href="https://aws.amazon.com/marketplace/seller-profile?id=seller-zyth5mdpghve4"><b>AWS Marketplace</b></a>

</div>

<br>

## Sovereign Cloud Governance, Continuous RMF Authorization & Verifiable AI Governance

**PolicyCortex** unifies continuous Risk Management Framework authorization (**NIST SP 800-53 Rev. 5**, **NIST SP 800-171 Rev. 2**, **CMMC Level 2**, **FedRAMP 20x**, and **SOC 2**) with live multi-cloud governance, FinOps, and AI governance across **Azure Government**, **AWS GovCloud (US)**, **Azure Commercial**, **AWS**, and **GCP** (early access).

| Capability | What PolicyCortex Delivers |
| :--- | :--- |
| **Proof of State** | 39+ read-only cloud evidence collectors mapped across 1,196 NIST SP 800-53 controls/enhancements, 110 NIST SP 800-171 requirements, CMMC, and MITRE ATLAS. Missing observations are logged explicitly as declared gaps rather than silently omitted. |
| **Proof of Change** | Continuous posture evaluation that compiles unified **SSP**, **SAR**, and **POA&M** artifacts, **OSCAL 1.1.2** bundles, and **five bidirectional eMASS workbooks** (plus live eMASS REST API v3.12 integration) from one implementation record. |
| **Proof of Agency** | Operator-bounded remediation gated by approval policies, blast-radius limits, rollback, and emergency-stop controls. |
| **Detached Enclave & Offline Proof** | Installs inside the customer's own Azure Government, AWS GovCloud (US), Azure Commercial, or Kubernetes boundary with **zero control-plane telemetry and zero evidence egress back to PolicyCortex** (also available U.S.-hosted). Every exported ATO package carries a **SHA3-256 hash-chained evidence stream** with an offline Python verifier. |

<br>

### Video Walkthroughs

- **54-Second Product Tour (Light Mode):** [Watch on YouTube](https://youtu.be/6spGjEzESSc) · [policycortex.com](https://policycortex.com/#product-tour)
- **Full 6-Minute Technical Walkthrough (NIST 800-53, eMASS, FinOps & Audit Chain):** [Watch on YouTube](https://youtu.be/h6pC7cH_yDc) · [policycortex.com/walkthrough](https://policycortex.com/walkthrough)
- **Founder Introduction (4K):** [Watch on YouTube](https://youtu.be/x2MuMtHN3XY) · [policycortex.com/about-leo](https://policycortex.com/about-leo)

<br>

### Live Product Views (Synthetic Demo Workspace)

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Multi-Cloud Governance &amp; Approval Gate</b><br>
      <sub>Live Azure, AWS, and GCP posture findings linked directly to SPRS readiness and gated remediation approvals.</sub><br><br>
      <img src="https://raw.githubusercontent.com/PolicyCortex/.github/main/assets/command-center.webp" alt="PolicyCortex Multi-Cloud Governance Command Center" width="100%">
    </td>
    <td width="50%" valign="top">
      <b>eMASS &amp; RMF Control Matrix</b><br>
      <sub>Live NIST SP 800-53 control matrix, 5-stage readiness rail, and unified SSP/SAR/POA&amp;M package export.</sub><br><br>
      <img src="https://raw.githubusercontent.com/PolicyCortex/.github/main/assets/emass-rmf-matrix.webp" alt="PolicyCortex eMASS and RMF control matrix" width="100%">
    </td>
  </tr>
</table>

### Independent Offline Evidence Verification

Any assessor or authorizing official can unzip an exported package offline and independently recompute its SHA3-256 evidence chain with no PolicyCortex account:

```text
$ python3 Evidence_History/verify_ledger.py Evidence_History/ledger.jsonl
PolicyCortex evidence stream verification (SHA3-256)
status: INTACT
ledger.json: sha3Chain head digest and counts match
Exit code: 0
```

### Marketplaces, AI Connectors, Security & Official Profiles

- **Public Sample ATO & SHA3-256 Package:** [policycortex.com/sample-package](https://policycortex.com/sample-package)
- **CSA STAR Level 1 CAIQ v4.1 (283 Cloud Controls Matrix v4.0 Controls):** [Download CAIQ Workbook (.xlsx)](https://policycortex.com/downloads/policycortex-csa-caiq-v4.1.xlsx) · [Security Register](https://policycortex.com/security)
- **Official MCP Server (Claude, ChatGPT, Copilot, Cursor, Bedrock):** [PolicyCortex/policycortex-mcp](https://github.com/PolicyCortex/policycortex-mcp) (`https://api.policycortex.com/mcp`, verified in `registry.modelcontextprotocol.io` as `com.policycortex/evidence-review`)
- **Glama & mcptry Verified MCP Listings:** [Glama](https://glama.ai/mcp/servers/PolicyCortex/policycortex-mcp) · [mcptry](https://mcptry.com/servers/com.policycortex/evidence-review)
- **Microsoft Commercial Marketplace (Transactable SaaS):** [PolicyCortex on Microsoft Marketplace](https://marketplace.microsoft.com/en-us/product/saas/pcg.policycortex-saas?tab=overview)
- **AWS Marketplace Seller Profile:** [PolicyCortex on AWS Marketplace](https://aws.amazon.com/marketplace/seller-profile?id=seller-zyth5mdpghve4)
- **LinkedIn:** [PolicyCortex on LinkedIn](https://www.linkedin.com/company/policy-cortex/) · [Leonard Esere on LinkedIn](https://www.linkedin.com/in/leonardesere/)
- **YouTube:** [@PolicyCortex](https://www.youtube.com/@PolicyCortex)
- **Crunchbase & Product Hunt:** [Crunchbase](https://www.crunchbase.com/organization/policycortex) · [Product Hunt](https://www.producthunt.com/products/policycortex)
- **AWS Builder Center & G2:** [AWS Builder Center](https://builder.aws.com/content/3AedBqq7DChSK8JyDmuOwS0OnWJ/aideas-policycortex) · [G2 Product Profile](https://www.g2.com/products/policycortex/reviews)

<div align="center">

<br>

**PolicyCortex, Inc.** · Mesquite, Texas, USA · Live in production and in use with customers · Patent pending.

<a href="https://policycortex.com"><b>policycortex.com</b></a>
&nbsp;&middot;&nbsp;
<a href="https://www.linkedin.com/company/policy-cortex/"><b>LinkedIn</b></a>
&nbsp;&middot;&nbsp;
<a href="https://www.youtube.com/@PolicyCortex"><b>YouTube</b></a>
&nbsp;&middot;&nbsp;
<a href="mailto:esere@policycortex.com"><b>esere@policycortex.com</b></a>
&nbsp;&middot;&nbsp;
<a href="https://github.com/NijTeck"><b>Founder (@NijTeck)</b></a>

</div>
