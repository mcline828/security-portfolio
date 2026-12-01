# The Friday Deploy

### Azure Compute Security and Pre-Production Deployment Review

## Context and Scope

An intern deployed a new notification service, `func-intern-notify`, on a Friday afternoon at 4:57 PM. The service remained unreviewed over the weekend and required a security and configuration review before being approved for production.

I was tasked with identifying configuration discrepancies, evaluating their security and operational impacts, and prioritizing remediation.

## Environment

- **Platform:** Microsoft Azure
- **Environment:** Live multi-user Azure training tenant (Mad Hat Labs)
- **Tools:** Azure Portal, web browser
- **Access Level:** Reader (read-only)
- **Resource Group:** `rg-madhat-lab-chap4`
- **Resource Under Review:** `func-intern-notify`
- **Production Baseline:** `func-madhat-shared`

## Executive Summary

During the deployment review, I identified four configuration issues involving resource placement, authentication, data exposure, and network access.

The most significant finding was a publicly accessible storage container containing internal deployment information. I independently verified that the information could be accessed without authentication.

I recommended immediately restricting public access to the storage container and blocking the deployment from being promoted to production until the remaining findings were addressed.

Although all four findings required remediation, the confirmed data exposure took priority over configuration weaknesses that could contribute to future security incidents.

## Methodology

Without a written configuration standard, I established a baseline by reviewing the existing production Function App, `func-madhat-shared`, and its associated infrastructure.

Comparing new deployments against a known-good environment provides an effective method of identifying security and configuration discrepancies, particularly when formal standards have not been documented.

The review focused on five questions applicable to compute resources across cloud platforms.

## Investigation

### Finding 1 — The Where

*Is it deployed in the correct location?*

**Observation and Verification**

I reviewed the Overview page of the newly deployed Function App and discovered that it was deployed in Australia East, while the production infrastructure was located in Central US.

![Function App overview](images/4.1%281%29.webp)

*Figure 4.1 — Overview of the newly deployed Function App.*

**Impact**

Azure generally does not charge for incoming data transfers (ingress), but transferring data out of a region (egress) can incur charges.

Deploying the application thousands of miles away from its dependencies introduces unnecessary latency and potentially recurring data transfer costs. This negatively affects both the organization and its users.

**Recommendation**

Redeploy the Function App in Central US to align with the production infrastructure.

### Finding 2 — The Who

*How does the application authenticate to its dependencies?*

**Observation and Verification**

Under the Identity blade of the newly deployed Function App, I discovered that the system-assigned managed identity was disabled and no user-assigned managed identities were attached.

In comparison, the production Function App utilized a user-assigned managed identity with scoped permissions on its storage account.

![Production managed identity](images/4.2%281%29.webp)

*Figure 4.2 — User-assigned managed identity attached to the production Function App.*

**Impact**

The absence of a managed identity indicated that the application was likely relying on a stored credential for authentication. Deployment notes discovered later in the investigation referenced a connection string shared through Microsoft Teams.

Stored credentials introduce unnecessary risks because they can be exposed through application configurations, source code, logs, or internal communications.

**Recommendation**

Implement a user-assigned managed identity with appropriately scoped RBAC permissions on the storage account. Remove unnecessary stored credentials and rotate any that may have been improperly shared.

### Finding 3 — The Leak

*Where is the application's data stored?*

**Observation and Verification**

While reviewing the storage account associated with the deployment, I discovered that the container holding the intern's deployment notes permitted anonymous access.

The Function App also had unrestricted inbound network access, as shown below. These were two independent security misconfigurations.

![Intern Function App Allow All configuration](images/4.3%282%29.webp)

*Figure 4.3 — Function App configured to allow inbound traffic from any source.*

Rather than assuming the storage configuration resulted in an exposure, I copied the blob's URL and opened it in a private browser window without an authenticated Azure session.

The file loaded successfully without requiring authentication.

![Unauthenticated access to deployment notes](images/4.3.1.webp)

*Figure 4.3.1 — Successful unauthenticated access to internal deployment notes.*

**Impact**

The exposed notes revealed internal deployment information, including details regarding authentication, credential handling, and network configuration.

By independently verifying access, I established that the storage container was not simply misconfigured. Its data was already publicly accessible to anyone who obtained the blob's URL.

**Recommendation**

Immediately disable anonymous access to the container and review available access logs to determine the extent of the exposure.

### Finding 4 — The Door

*Who can reach the application?*

**Observation and Verification**

I reviewed the inbound network configuration under **Settings > Networking > Access Restrictions**.

As shown in Figure 4.3, the newly deployed Function App had the following configuration:

- **Source:** Any
- **Action:** Allow
- **Unmatched Rule Action:** Allow

In comparison, the production Function App contained an explicit deny rule with unmatched traffic also configured to be denied.

![Production inbound access restrictions](images/4.4%282%29.webp)

*Figure 4.4 — Production Function App configured to deny inbound traffic.*

**Impact**

The notification service was designed to execute scheduled jobs and did not require publicly accessible inbound requests. Allowing unrestricted access unnecessarily increased the application's attack surface.

**Recommendation**

Implement an explicit deny rule consistent with the production baseline. Adding an access restriction rule defaults unmatched traffic to implicit deny unless explicitly configured otherwise.

### Finding 5 — The Call

*What needs to be fixed today?*

The most important part of this review was determining which finding required immediate remediation.

**Exposure beats hygiene. Active beats potential.**

The incorrect deployment region introduced unnecessary costs and latency. The missing managed identity represented an authentication design weakness, while unrestricted inbound access increased the application's attack surface.

Although all three findings required remediation, none had been confirmed to result in unauthorized access or exploitation.

The publicly accessible storage container was different. I had independently verified that internal information could already be accessed without authentication.

This was not a potential security incident, but an existing data exposure. For this reason, restricting access to the storage container was my highest remediation priority.

#### Remediation Prioritization

| Priority | Severity | Finding | Remediation Timeline |
|---|---|---|---|
| 1 | Critical | Publicly accessible storage container | Immediately |
| 2 | High | Unrestricted inbound network access | Before production approval |
| 3 | High | Missing managed identity | Current development sprint |
| 4 | Medium | Incorrect deployment region | Next deployment |

#### Communicating the Risk to Management

> Internal company information is currently accessible to anyone on the internet who obtains its location. Access must be restricted immediately, and the remaining security issues should be resolved before the application is approved for production.

## Recommendations

In addition to remediating the four findings, I recommend implementing a standardized deployment checklist to prevent similar configuration issues from reaching production.

| Review Area | Requirement |
|---|---|
| Resource Placement | Deploy resources in approved regions alongside their dependencies. |
| Authentication | Utilize managed identities wherever supported. |
| Permissions | Enforce the principle of least privilege. |
| Data Storage | Disable unnecessary anonymous access. |
| Network Access | Restrict inbound traffic to operational requirements. |
| Credential Management | Eliminate unnecessary stored credentials and improper credential sharing. |
| Production Approval | Require security and configuration reviews before production deployment. |

Where possible, these requirements should be enforced through Azure Policy, standardized deployment templates, and automated deployment validation.

## What I Learned

This investigation reinforced three important principles of cloud security:

- **Compare against a baseline.** Reviewing a known-good environment provides an effective method of identifying configuration discrepancies when written standards are unavailable.
- **Prove it, do not assume it.** Independently validating a security exposure provides stronger evidence than identifying a misconfiguration alone.
- **Prioritize based on risk.** Confirmed exposures require immediate attention, while potential vulnerabilities should be prioritized according to their security and business impacts.

Identifying security weaknesses is only part of the responsibility of a cybersecurity professional. Understanding their severity, prioritizing remediation, and effectively communicating risk to organizational leadership are equally important.

---

**Skills Demonstrated:** `Microsoft Azure` · `Azure Functions` · `Azure Blob Storage` · `Managed Identities` · `Azure RBAC` · `Cloud Security` · `Security Configuration Auditing` · `Baseline Analysis` · `Exposure Validation` · `Risk Assessment` · `Remediation Prioritization` · `Technical Documentation`

*Investigation performed in a live Azure training environment using read-only permissions.*
