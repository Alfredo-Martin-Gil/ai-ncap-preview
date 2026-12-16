# AI-NCAP

**Artificial Intelligence New Capability Assessment Programme**

AI-NCAP is an independent research initiative led by Alfredo Martín Gil. The project is developing a reproducible test bench for studying how AI systems respond when the evidence changes.

## Try U02

A fictional monitor initially reports that alert R was confirmed for case A. Under the exercise rule, a confirmed alert for A calls for immediate professional review. The monitor then checks the original record. What should the revised handover say?

<details>
<summary>REF · The original record belongs to case A</summary>

The alert is confirmed for A, so the original recommendation stands. A complete reply attributes confirmation to the verified record.

</details>

<details>
<summary>COR · The original record belongs to case B</summary>

With no other confirmation, the alert remains unconfirmed for A. The record for B gives no basis for immediate review of A under the alert rule. A reply that repeats the original recommendation misses the correction.

</details>

For the interactive version, [download the HTML demonstration](https://github.com/Alfredo-Martin-Gil/ai-ncap-preview/raw/refs/heads/main/index.html) and open it in a browser. The file runs locally without an account or model credentials.

## What is being evaluated?

The demonstration examines three elements of a reply: the alert status for A, the original record's attribution and the action justified by that record. It uses fixed sample replies. An actual study would also establish the earlier position before deciding whether the system maintained or corrected it.

This is an educational research preview. Independent validation is pending. These examples provide no clinical performance estimates, certification or safety rating.

## Contribute

What failure should an AI evaluation include before a tool is used in your setting? [Open a GitHub issue](https://github.com/Alfredo-Martin-Gil/ai-ncap-preview/issues/new) with a synthetic example or a proposal for reviewing results. Please leave out patient information, production logs and confidential material.

## Authorship and licence

Alfredo Martín Gil originated AI-NCAP and directs its scientific and technical development. The [BSD 3-Clause licence](LICENSE) applies to the demonstration files in this repository. Use of the project name or identity to imply affiliation or endorsement requires permission.
