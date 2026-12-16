# Using Open Source

<!--
########################################################################################
For OSPO Staff: How to Use This Template

1. Replace placeholders in the body text like [Company Name] with your company information.
2. Verify completeness using the customization checklist.
3. Refer to the customization guide at the end to expand content based on your company's context.

Simply replacing placeholders allows immediate use as internal documentation.
Expanding text according to the guide yields an even more practical document.
########################################################################################
-->

In modern software engineering, leveraging open source software (OSS) is indispensable.
Proper adoption significantly accelerates development velocity and boosts product quality.
However, teams must navigate critical considerations around license compliance and security.

This section provides a practical guide for effective open source adoption—systematically organizing information engineers need daily across discovery, evaluation, integration, and continuous management.

## Baseline Open Source Adoption Lifecycle

Adopting open source effectively requires a structured, phased approach:

1. Discovery and Selection

    When planning new open source adoption, check the [Internal OSS Inventory](../using/oss-inventory.md) first.
    This catalog lists software already assessed for license compatibility, security posture, technical quality, community health, and long-term viability.
    Selecting pre-assessed components significantly reduces lead time and operational risk. Note that if your proposed usage differs from previous approvals, re-verifying license compatibility is required.

    If suitable software is not listed, follow [Finding Open Source Software](../using/finding-oss.md) to discover candidates matching project requirements, leveraging GitHub search techniques, trusted indexes, and screening protocols.

2. Evaluation and Verification

    Upon identifying candidates, evaluate them holistically following [Evaluating Open Source Software](../using/evaluation.md)—assessing technical fit, license compatibility, security posture, community vitality, and maintainability.

    Conduct evaluations in phases to maintain efficiency without overlooking critical risks across three stages: Initial Screening, Technical Evaluation, and Security & Risk Assessment.

3. License Verification

    License evaluation is critical yet frequently overlooked.
    Build foundational understanding via [What Is a License?](../compliance/what-is-a-license.md), paying special attention to [Licenses with Source Code Disclosure Obligations](../compliance/source-disclosure-licenses.md) and [OSS with Commercial License Options](../compliance/oss-with-commercial-license-options.md).

    Because license impact varies dramatically by deployment model, evaluate compatibility against clear project requirements.

    Primary deployment models include:
    - **Internal Operations Only**: Usage restricted strictly to internal development and runtime systems.
    - **External Distribution**: Commercial software products, embedded hardware devices, or deliverables for client projects.
    - **SaaS Delivery**: Offering capabilities as cloud services over network APIs.

    Because distribution models trigger distinct compliance obligations, evaluate licenses against specific delivery channels.

4. Integration and Management

    Following license clearance, proceed with technical integration using security best practices—downloading from official registries, verifying hashes, and scanning for vulnerabilities.

    Register adopted open source components in the internal component catalog ([Internal OSS Inventory](../using/oss-inventory.md)) to streamline license tracking, security monitoring, and dependency management.

## Importance of License Compliance

Open source licenses represent legal copyright permissions granting software usage under specific terms. "Open source" does not mean unrestricted usage; every license carries distinct conditions and obligations.

Licensing non-compliance creates legal risks while threatening project schedules through mandatory refactoring, re-architecting, or emergency component replacement. Proactive evaluation and management mitigate these risks.

## Primary License Categories

Open source licenses fall into tiers based on obligation scopes:

**Licenses with Relatively Few Obligations (MIT, BSD, Apache-2.0)**
These licenses generally require preserving copyright and license notices and may impose additional conditions such as notice or patent-related terms. They do not generally require providing the source code of applications that use the licensed software.

**Licenses That May Require Source Code Provision (GPL, AGPL)**
Depending on how covered software is modified, combined, and distributed, these licenses may require providing Corresponding Source and licensing a covered work under the applicable license terms. AGPLv3 may also require offering Corresponding Source to users interacting with a modified covered program over a network. Review the applicable license and usage scenario before deciding on the architecture.

**Component-Level Source Disclosure Licenses (LGPL, MPL)**
Occupy a middle ground, relaxing copyleft disclosure obligations across dynamic linking or module boundaries.

For details, refer to [What Is a License?](../compliance/what-is-a-license.md) and [Licenses with Source Code Disclosure Obligations](../compliance/source-disclosure-licenses.md).

## Security Considerations

Managing open source security represents a critical modern engineering requirement, demanding continuous vulnerability monitoring, dependency management, and supply chain security.

### Pre-Integration Security Screening

When adopting new open source, perform the following security checks:

- **Source Trust**: Download exclusively from official registries or verified package managers.
- **Checksum Verification**: Confirm file integrity against published hashes.
- **Vulnerability Scanning**: Screen dependencies against CVE databases.
- **Dependency Analysis**: Evaluate transitive dependency trees for security risks.

For details, see the security evaluation section in [Evaluating Open Source Software](../using/evaluation.md).

## When to Consult the OSPO

If a decision is difficult to make within your project in the following scenarios, consult the OSPO before proceeding:

- **Licenses with terms that require verification based on your usage model** (e.g., source code disclosure obligations, distribution under the same license, attaching copyright notices and license texts).
- **Components potentially requiring commercial licensing**.
- **Security vulnerabilities requiring specialized risk review** (consult Security).
**Adopting software not listed on the Approved Internal OSS Inventory**.

If your project team possesses strong open source expertise, you may execute evaluations autonomously. (*The OSPO exists to support project decision-making, not to make decisions on projects' behalf.*)

### Consultation Checklist

When consulting the OSPO, provide the following details:

- Component name, repository URL, and version.
- Intended deployment model (Internal tool, distributed binary, embedded device, SaaS offering).
- Details of any source code modifications.
- Project timelines and background constraints.
- Technical alternatives evaluated.
- Relevant customer contracts or EULA drafts (even early drafts are helpful).

---
<!--
########################################################################################
About the Customization Checklist

This checklist comprehensively organizes items to consider when designing or refining OSS operations.
Implementation items and priorities vary depending on organizational scale, business model, OSS usage, and maturity.
You do not need to check every item.
Adopt and implement items incrementally based on organizational goals and priorities.
########################################################################################
-->

## Customization Checklist

- [ ] Specified location and governance policy for the Internal OSS Inventory.
- [ ] Documented integration procedures with existing approval workflows and CI/CD chains.
- [ ] Created and linked OSPO consultation intake templates/forms.
- [ ] Clarified emergency escalation pathways and security contacts.
- [ ] Published target SLA turnaround times for OSPO consultations.

<!--
########################################################################################
Customization Guide

Guidance for expanding and refining content to match your company context following placeholder replacement.
########################################################################################

■ Managing the Internal OSS Inventory

Publishing an internal OSS inventory means the OSPO commits to continuously updating records, collecting and responding to user feedback, and keeping listing criteria and processes transparent.
Providing the inventory helps promote OSS usage and manage risk, but it also increases the OSPO's workload and risks creating a misconception that "unlisted OSS cannot be used." In many companies, the common approach is to encourage teams to select OSS on their own judgment and consult the OSPO as needed. Consider the right balance for your organization.

■ Aligning with Existing Engineering Workflows

Integrate open source governance into established approval workflows and toolchains, establish escalation paths for emergencies and exceptions, and consider providing concrete tool instructions and templates.

■ Streamlining Consultations

Foster a culture where consultation feels easy: share the understanding across the organization that "early consultation avoids risk" rather than "consultation delays development."
Note that the OSPO's goal is not to make every decision, but to help development teams build the capability to decide autonomously — so invest in education and guidelines alongside the consultation process.

Practical measures:
 * Provide consultation templates and intake forms.
 * Build out FAQs for common questions (directly reduces consultation volume).
 * Publish standard turnaround times from consultation to response.
 * Consider a tiered approach: delegate licenses with few obligations to development teams, and recommend OSPO consultation only for licenses with extensive verification requirements.

########################################################################################
########################################################################################
-->
