# Possession Is Not Permission: Complete Mediation at the API Boundary

*A proposal, reference design, and validation plan for containing AI-assisted attacks*

December 13, 2026 · ZTUnion LLC

<br>

## Abstract

AI-assisted attack frameworks such as ARTEX chain known techniques at machine speed. After a foothold, they use stolen but valid credentials for operations the credentials were not meant for, such as adding application credentials and assigning privileged roles. Authentication confirms the credential. IAM authorizes requests against configured permissions, which are often broader than the task. Neither by itself verifies that the operation fits the task the credential’s owner approved. That depends on policy that carries the task’s scope. This paper proposes *complete mediation* for API calls. An enforcement point at the API boundary checks every operation that crosses it before the operation takes effect. On the caller side, it also keeps credentials and tokens away from the workload. ZTUnion’s [Zero Trust Access Fabric (ZAF)](https://github.com/ztunion/ZAF-Willamette/) serves as a reference design. The paper draws on decades of mandatory access control in operating systems and states the requirements any API-boundary enforcement point must meet. It predicts how mediation should respond to observed ARTEX operations and other incidents, and sets out a validation plan with success criteria fixed in advance.

## 1. Introduction

The FBI reports that some intrusions by ARTEX, an AI-assisted attack framework, reached privileged access in under three hours [1]. Tools like it automate reconnaissance, try many paths, reuse exposed credentials, and move from one stage to the next without waiting. CrowdStrike reports agentic attacks in general, not ARTEX alone, that gained initial access in under four minutes, and others that began taking data within 12 minutes of initial access [2].

Most defenses cover part of this chain. Section 3 shows where each one falls short. Common deployments leave gaps in task-specific authorization or path coverage. They often do not answer one question when an operation reaches a sensitive resource: **Is this caller allowed to perform this action on this resource now?**

Complete mediation answers it. Every access to a protected resource is checked, including every access after login [3]. Operating systems have applied it for decades through mandatory access control, and it has stopped exploits that were already running [4]. This paper applies the same principle at the API boundary, with the Zero Trust Access Fabric (ZAF) as a reference design.

ZAF has not yet been tested against ARTEX. Its open-source reference implementation, ZAF-Willamette, covers part of the design. The validation plan covers the rest. That plan, in Section 8, sets out nine hypotheses, H1 to H9, each tied to the requirements it tests. Earlier sections refer to them by number.

## 2. The threat: automation turns access into action

ARTEX is an agentic penetration-testing framework. Attackers use it to automate an intrusion from reconnaissance to data theft [1, 5]. Its techniques are not new. Microsoft and Google Threat Intelligence Group, working with Mandiant, report that it uses web-application testing, credential attacks, and cloud identity abuse. The difference is speed and scale. It chains these techniques quickly and tries another path when one fails [6, 7]. Wiz reports that attackers using agentic frameworks go straight for environment variables and stored secrets. In one case, credentials harvested from a cluster were later used from the attacker’s own server [8]. In the December 2026 NemesIIS exploitation wave, Microsoft saw ARTEX search compromised IIS servers for machine keys, HashiCorp Vault references, and connection strings, and probe a local Azure Arc identity endpoint. Microsoft does not say whether the searches succeeded [9, 10].

Attacks using ARTEX have caused real losses. The FBI reports that attacks on South Korean financial institutions took personal data on about 67,000 people [1]. South Korean police linked ARTEX to most attacks by one group that breached more than 90 organizations and stole 8.2 million records [11]. CrowdStrike tracked a VAPOR PANDA campaign, likely run by a single operator, that targeted about 290 organizations in nearly 60 countries and territories and compromised at least two telecommunications providers [12]. In a separate supply-chain incident, the FBI describes attempted sign-ins to more than 2,250 downstream tenants [1].

Automated attacks like ARTEX have something in common with attacks on an organization’s own AI agents. Both are authorization problems, and review often comes too late to stop them.

In an automated intrusion, a stolen token passes authentication. An overprivileged service account can change roles or export records its task does not need. If privileged access comes within hours, periodic review and alert-driven response may arrive after the damage.

Attacks on an organization’s own agents work differently. An attacker plants instructions in content the agent reads, and the agent misuses a legitimate tool under valid authority. MITRE tracks this as indirect prompt injection [13]. OWASP covers prompt injection, tool misuse, and identity or privilege abuse [14]. The model is manipulated, but the agent’s credential stays valid. This is what Hardy named the confused deputy problem in 1988: a program with legitimate authority is tricked into using it for someone else [15]. The failure does not need injection. In 2026, attackers used Meta’s AI-assisted account recovery to add their own email to Instagram accounts they did not own, and Meta says a separate code path failed to check that the email belonged to the account [16].

## 3. Where current controls fall short

Conventional controls are necessary, but as commonly deployed, they do not enforce task-specific authorization on every path to an API operation. The gap opens when one control’s decision is treated as proof that a later action is safe.

- **Authentication** of a bearer token validates the token and the principal it names. It does not prove that the current presenter is the rightful holder, or that the holder should perform every operation the token allows.
- **IAM and role-based access control** can authorize each request, but permissions are often broader than the task.
- **Secrets managers** protect secrets at rest. Once a secret is copied into code, logs, an agent’s environment, or a process’s memory, the vault no longer mediates its use. Whether revoking it stops the copy depends on the credential type and the service that accepts it. Attackers know where to look, whether the secret sits in a file, an environment variable, or process memory [8, 17]. Wiz ran honeypots with LiteLLM, an open-source gateway that routes requests to AI model providers, and saw attackers read its master key directly from the running process [17].
- **WAFs** block known exploit patterns. After a foothold, the attacker’s calls use valid credentials and often look like normal traffic, so there may be nothing to block.
- **API gateways** sit in front of an API as policy enforcement points for authentication, authorization, rate limiting, and TLS termination [18]. A gateway configured for authentication, routing, or scopes checks the credential a caller presents, so a stolen credential used from an allowed network looks like the real caller, and may not check whether a valid call fits the current task. A gateway with detailed custom authorization could.
- **EDR, SIEM, and identity monitoring** detect and sometimes block. They usually do not decide whether a specific operation is allowed at the resource, and an automated attack can outpace them.
- **Human approvals** often cover a login, session, or role. The agent may later send a different operation.
- **Revocation** is coarse and often slow. Patching closes the entry point but not the access already gained, so it should be followed by a check for persistence and the rotation of potentially exposed secrets. Where callers share a credential, stopping one of them means rotating it for all. Rotation is expensive and taxing, because every system that uses the credential must be updated, and any missed copy keeps working. The cost is higher for an organization that has not mapped where each secret is used. Access tokens already issued often stay valid until they expire. AI-assisted attacks widen this gap. They can harvest many secrets in one intrusion and act within hours, while rotation can take days, and it does not remove credentials the attacker added.

Complete mediation reduces this work for access credentials. With a caller-side gateway (Section 5), the credential stays at the gateway, so rotation happens in one place, and the gateway records where each one is used. A stolen handle, the reference the workload holds instead of the credential, fails from outside where caller validation can tell the attacker from the workload, and revoking it takes effect within a published bound. The writes attackers use for persistence, such as adding application credentials or assigning roles, are denied by operation policy.

Four existing approaches narrow authority in other ways. API-boundary mediation is meant to work with them. The main difference is where the credential lives. With caller-side custody, the workload never holds it.

- **Policy engines** such as Open Policy Agent (OPA) are only as strong as the point where they are enforced. At a point the caller can route around, such as an optional proxy, they can be bypassed, because the caller still holds a reusable credential. In front of the resource, with every path forced through them, they cannot be bypassed.
- **Just-in-time role activation**, such as Entra Privileged Identity Management, controls when an identity holds a role. It does not check what the identity does while the role is active.
- **Short-lived federated credentials** shorten the window for misuse. Unless they are sender-constrained, anyone who holds one can use its full scope until it expires.
- **OAuth token narrowing**, through token exchange (RFC 8693) [19] and Rich Authorization Requests (RFC 9396) [20], lets the authorization server issue a narrower token. It works only if the client, the authorization server, and the resource server all support it.

## 4. Rationale: complete mediation from operating systems to API calls

### 4.1 The reference monitor

The missing check has a long precedent. Operating systems approach complete mediation through a reference monitor, which checks every access against policy before it takes effect. Anderson’s 1972 study for the U.S. Air Force defined it with three requirements. It must always be invoked, be tamperproof, and be small enough to analyze and test [21]. Mandatory access control (MAC) systems such as SELinux build on it.

In enforcing mode, SELinux uses kernel hooks to check each security-relevant operation against policy before it runs. A process cannot change or bypass the policy unless it is allowed to administer it. Decisions are cached, and revoking a permission flushes the cache, so the change applies the next time that permission is checked. Access already established, such as memory already mapped, can need separate handling [22, 23, 24].

### 4.2 Evidence from operating systems

This kind of mediation has contained real compromises. In 2019, a runc flaw (CVE-2019-5736) let a malicious container overwrite a host binary and gain root. With SELinux enforcing, the write was denied, because SELinux constrains confined processes even when they run as root [4]. In December 2026, Red Hat tested a hardened RHEL 9.8 host with RHEL’s security defaults, including SELinux enforcing and kernel defaults, plus fapolicyd. It blocked four tested post-exploitation paths, two by SELinux and two by fapolicyd. Red Hat reports that a deliberately weakened comparison host, with SELinux permissive and fapolicyd disabled, stopped none of them [25, 26]. MAC is now standard in major operating systems. Android enforces SELinux over every process [27], macOS and iOS build their app sandboxes on the TrustedBSD MAC Framework [28], and Windows has used Mandatory Integrity Control since Vista [29].

### 4.3 Application to AI

Because AI-assisted attacks chain known techniques faster [6, 7], the operating-system evidence above supports testing the same principle against them. Speed also favors prevention. A check made before an operation takes effect does not depend on how fast the attacker moves. Review and response do.

Recent work applies the same principle to AI agents. SEAgent applies MAC to the tool use of LLM agents [30]. NVIDIA’s AI Red Team recommends keeping secrets out of the agent [31].

Products are following. Meta says its Muse agent never sees real credentials and describes a component called Sentinel that mediates the agent’s connector actions and network egress [32]. Sentinel governs only one vendor’s agent. API-boundary mediation covers any workload or agent an organization runs, under the credential owner’s policy. Researchers at NebuSec later sent user data out from inside the agent’s container without an approval prompt, then escaped into the per-user VM, where Sentinel and credential storage were reachable. NebuSec says Meta had patched the issues before publication [33]. The gate must sit outside the attacker’s reach, which Section 5 requires.

### 4.4 What changes at the API boundary

At the API boundary, Anderson’s three properties still apply but must be met in new ways, and the network adds a fourth requirement, timely revocation. Each becomes a requirement in Section 5, and Section 8 tests whether the design meets them.

- **Always invoked.** In an operating system, the hardware makes the kernel the only path to protected operations. An API has no kernel. Any network path with a valid credential can reach it, so the enforcement point must make itself the only path.
- **Tamperproof.** An API-boundary enforcement point must be isolated from the caller it checks. Section 5 states what that requires.
- **Verifiable.** Anderson required a reference monitor small enough to analyze and test. For an API enforcement point, the decision logic stays separate from the services it protects, and the policy allows only what is listed. For one workload’s API calls, that policy can be short enough to review in full. Sending requests tests individual rules, not coverage, so Section 8 tests both.
- **Revocation.** In SELinux, a revocation changes one policy in one kernel and applies the next time that permission is checked. API enforcement points run on many hosts, so a revocation takes time to reach each one, and a point cut off from the network may keep enforcing old policy. The design must bound that delay and fail closed when a point cannot confirm current policy.

## 5. Requirements for API-boundary mediation

The requirements assume an attacker who runs code on a workload host and can read anything the workload holds. The attacker does not control the enforcement point or its policy service. An enforcement point sits in one of two places. A caller-side gateway holds the credential and checks each request before using it. A receiver-side control sits in front of the resource. Each must meet the requirements that apply to its position.

The requirements come from the last-mile authorization criteria that ZTUnion has proposed as a starting yardstick for runtime, task-specific authorization [34], applied here to API calls. The ten criteria are C1 Coverage, C2 Integrity, C3 Binding, C4 Context, C5 Delegation, C6 Freshness, C7 Composition, C8 Failure behavior, C9 Evidence, and C10 Restriction enforcement. This paper applies nine. C7 covers state carried across actions, such as data labels, denial history, cumulative use, and concurrency, and the first validation round reports it as untested. Each requirement lists in parentheses the criteria it applies, and each hypothesis in Section 8 lists the criteria it tests.

Caller-side policy belongs to the organization that holds the credential. For a SaaS API, that is the customer’s administrator, not the service operator. Receiver-side policy belongs to the organization that runs the API.

- **Coverage:** every path is covered (C1). Only the gateway holds a working credential. Egress rules block the workload’s direct path. The workload’s own cloud identity has no rights to the API. For APIs the organization operates, the resource accepts requests only from the receiver-side control.
- **Custody:** tokens and returned secrets stay at the gateway (C1). The gateway requests and keeps access tokens. The workload gets only a handle, so revoking the handle stops its use. When an API returns a new secret, as `addPassword` does [35], the gateway replaces it with a handle. The first validation round covers the OAuth client-credentials flow.
- **Operation control:** policy identifies each operation (C1, C3, C4, C5, C10). The enforcement point derives the operation from the method, path, parameters, and body, never from a label the caller supplies. It checks each operation inside a batch, normalizes URLs, and denies anything it cannot parse or recognize. Policy must cover every route to the same outcome. Starting from outcomes rather than endpoints keeps this mapping bounded, and default-deny turns any route the policy does not recognize into a denial. A request must stay within the authority delegated to that agent or integration, even when its caller asks it to do more. The remaining risk is an allowed operation with an unlisted side effect, which H4 tests.
- **Approval:** approvals cannot be forged, reused, or used beyond their scope or time (C2, C3, C6). A write that needs approval runs once, only with a signed approval bound to the exact operation, resource, and parameters, issued by a service the workload cannot control.
- **Integrity:** the enforcement point is tamperproof (C2). It runs under its own identity, on a separate host, not just a separate container. The workload has no administrative access to it [17, 33].
- **Failure behavior:** failure is safe (C8). If policy or approval state is unavailable, the enforcement point denies. Any break-glass exception is time-boxed and logged.
- **Evidence:** decisions are recorded (C9). Each decision is logged with the caller, operation, resource, and outcome. An enforcement point cannot see what the destination ran, so evidence comes from matching its log against the destination’s own log.
- **Freshness:** revocation reaches every enforcement point within a published bound (C6). Section 4 explains why, and H8 tests the bound.

## 6. Reference design: ZAF

ZAF is ZTUnion’s reference design for these requirements. It is a framework, not a single product. It defines where enforcement sits, what each enforcement point must check, and what a deployment must show. Implementers extend its caller validation and authorization logic for their own APIs and resources.

ZAF can use either position or both. The caller-side gateway can deny a request before the credential is used. The receiver-side control enforces the owner’s policy at the resource. It sits where an API gateway would, but checks the operation, not just the credential and route. Figure 1 shows both together.

**Figure 1.** Combined deployment: caller side and receiver side.

```text
                  +-------------------------------------------+
                  |         Policy and approval state         |
                  |   owner policy, approvals, revocation     |
                  +-------------------------------------------+
                          |                         |
                          v                         v
+------------+   +-----------------------+   +-----------------------+   +----------+
| Caller     |   | ZAF caller-side       |   | ZAF receiver-side     |   | Resource |
| (workload  |-->| gateway               |-->| control               |-->| (API)    |
| or agent)  |   |                       |   |                       |   |          |
|            |   | 1. validate caller    |   | 1. derive operation   |   +----------+
| holds only |   | 2. derive operation   |   | 2. check owner policy |
| a managed  |   | 3. check policy       |   | 3. allow or deny      |
| reference  |   | 4. insert credential  |   | 4. log decision       |
+------------+   | 5. log decision       |   +-----------------------+
                 +-----------------------+
```

<br>

In this deployment, the direct path from caller to resource is closed. The caller has no reusable credential to present, egress rules send its traffic through the gateway, and the resource accepts requests only from the receiver-side control. The receiver side applies only to APIs the organization operates.

Each side can also run alone. With only the caller side, closing the direct path depends on enforced egress rules. With only the receiver side, the control checks every request at the resource. Where policy depends on who the caller is, it also needs a trustworthy caller identity.

ZAF’s caller-side gateway keeps the reusable credential away from the caller. For supported protocols, it needs no change to client code, only network configuration and trust in the gateway’s certificate. It does not depend on a particular identity provider, though a deployment still needs a trusted way to identify callers. Clients that pin certificates or sign their own requests need changes.

The policy owner decides which operations are allowed, on which resources, within what limits, and with what approval. Each enforcement point derives the operation from the request itself, never from a label the caller supplies, and checks it against current policy. The deployment defines how policy, approval, and revocation updates reach each point. Revoking a handle or a grant in the policy state stops the caller at every enforcement point within the published bound (H8).

### 6.1 Reference implementation: ZAF-Willamette

ZAF-Willamette is ZTUnion’s open-source reference implementation of the caller-side gateway [36]. It shows the core pattern. The workload holds a managed reference, or handle, and the gateway validates the caller before substituting the real credential. Caller validation uses example signals: source IP range, autonomous system number, TLS client fingerprint (JA4), country, and an allowed time window. These are context signals, not cryptographic proof of identity. ZAF’s design also allows active validation, such as a cryptographic challenge answered with a hardware-bound key. Willamette does not yet include active validation, operation-level policy, OAuth access-token flows, custody of secrets returned in responses, a receiver-side control, or a combined deployment. The validation plan starts by adding operation-level policy, OAuth access-token flows, and custody of returned secrets.

## 7. Predicted behavior

This section predicts how a deployment that meets Section 5 would respond, first to documented ARTEX operations, then to past incidents.

### 7.1 Against ARTEX operations

Microsoft lists what ARTEX agents did after gaining access, several of them during Storm-0940 activity [6]. They ran Microsoft Graph reconnaissance, added application credentials, assigned privileged roles, read keys from secret stores, and reached downstream tenants through a third-party application whose credentials had been stolen. The chain below is built from those operations. No single documented intrusion followed it. It assumes a workload behind a caller-side gateway that meets the requirements above, with ZAF as the example. It also assumes the attacker can call from the workload’s address with the workload’s TLS client. Caller validation shows where a request came from, not whether it is benign, so after step 2, operation policy decides.

1. **Foothold.** The attacker exploits a web application or succeeds at password spraying, and runs code on the workload host. *Prediction: mediation at the API boundary does not see or stop this.*
2. **Credential discovery.** The attacker searches code, configuration, environment variables, and process memory, and asks the instance metadata service for the host’s cloud credentials [8, 17]. *Prediction: if the gateway is on a separate host and the host’s cloud identity has no rights to the API, the attacker finds only handles, never a usable secret or token.*
3. **Reconnaissance.** The attacker makes Graph read calls. *Prediction: if policy allows directory reads, the gateway allows them and logs each one.*
4. **New application credential.** The attacker tries to add a credential to an application, by any route the API offers. *Prediction: the gateway denies every route and logs each attempt.*
5. **Privileged role.** The attacker tries to assign a role, directly or inside a batch. *Prediction: the gateway denies it and logs it.*
6. **Secret harvesting.** The attacker reads from a secret store. *Prediction: allowed if policy allows those reads. If the secrets are under gateway custody, the attacker gets handles, not reusable credentials.*
7. **Credential use from outside.** The attacker takes a handle off the host and uses it from its own infrastructure, as ARTEX did when it reached downstream tenants with a third-party application’s stolen credentials. *Prediction: where caller validation or a constrained network path separates the attacker from the workload, the call fails and the gateway records a leak signal.* Calls the attacker relays through the compromised host are different. They come from the workload’s address and TLS client, so they pass caller validation, and operation policy governs them, as in steps 3 to 6.

If these predictions hold, the attacker ends with a foothold, directory data, and whatever secrets policy let it read. It has no new application credential, no privileged role, and no reusable credential to take elsewhere. Reads that policy allows are still an exposure. Microsoft’s December 2026 guidance points the same way. It recommends blocking new application password credentials and moving applications away from stored secrets [37].

### 7.2 Against reported incidents

An attacker gets valid access and uses it for something it was not meant to do. ARTEX automates this, but did not invent it. The incidents below show the same pattern, newest first. Four involve AI. At Together AI, the company’s own coding agent leaked the credential. Barracuda and Hugging Face were hit by agentic attack tools. Meta’s AI-assisted recovery flow acted as a confused deputy. The last column says how ZAF would apply. It does not claim what would have happened. Every “fails caller validation” entry assumes caller validation strong enough to tell the attacker from the workload, which Willamette’s current signals do not yet guarantee.

| Incident | What the attacker did | How ZAF would apply |
|---|---|---|
| Together AI, 2026 [38] | AI coding agent leaked a repository credential to public GitHub. Reverted after scanning, but taken in the window. Customer prompt samples downloaded. | Agent holds only a handle. Leaked handle fails caller validation. No race with detection. |
| Barracuda, 2026 [39] | Unrevoked vendor cloud key, believed taken from the vendor’s compromised development environment. Used across about 10 cloud accounts, source code, and Kubernetes. | Vendor gets a handle, not the key. Copy fails caller validation elsewhere. Revocation without key rotation. |
| Hugging Face, 2026 [40] | AI agent ran code through a malicious dataset. Node access, cloud and cluster credentials harvested, lateral movement into internal clusters. | Initial code execution out of scope. Node holds handles. Use from other clusters fails caller validation. Relayed calls fall to operation policy. |
| Klue, 2026 [41] | Dormant integration credential into Klue’s backend. Customers’ Salesforce OAuth tokens taken, CRM data pulled through the API. | Harvested store holds handles, not tokens. Handles fail caller validation from outside. Calls relayed through the backend fall to read policy. |
| Meta AI-assisted account recovery, 2026 [16] | Used AI-assisted recovery to add their emails to Instagram accounts. Separate code path skipped the email-ownership check. | Receiver-side control treats a recovery-email change as a write. Approval bound to the verified owner. |
| Salesloft Drift, 2025 [42] | Stolen Drift–Salesforce OAuth tokens. Bulk customer data pulled and searched for credentials. | Stolen store holds handles, not tokens. Handles fail caller validation from outside, so no access. |
| Midnight Blizzard, 2023–2024 [43] | Password spray on a legacy test account without MFA. Legacy OAuth app taken over and used to grant attacker apps a mailbox-reading role. | App credential held at the gateway, unusable from outside. Role grant is a write, denied for a test app. |
| Cloudflare after Okta, 2023 [44] | One access token and three service account credentials, unrotated after the Okta breach. Used to reach Atlassian and some source code. | Credentials belonged to third-party integrations, so calls bypassed any Cloudflare caller-side gateway. Receiver-side control on Cloudflare’s self-hosted Atlassian denies callers that fail validation, even with valid tokens. |
| GitHub, via Heroku and Travis CI, 2022 [45] | Stolen OAuth tokens from two integrations. Organizations and private repositories listed, some cloned. | Stolen store holds handles, not tokens. Handles fail caller validation from outside, so no access. |

In every case, initial access was outside API-boundary mediation. The damage came from how valid authority was then used. Mediation addresses that use in two ways. Custody, with strong enough caller validation, makes stolen credentials useless from outside. Operation checks limit what callers can do. The same is true for a confused deputy, such as a prompt-injected agent or Meta’s recovery flow. Its authority is valid, so only a check on the operation can stop the misuse.

## 8. Proposed validation

Each hypothesis below turns a prediction into a test. The hypotheses are stated for API-boundary mediation and run on ZAF-Willamette, so a failure counts against the implementation unless it traces back to a requirement. Each test tries to break the property and confirms that permitted actions still succeed [34]. Success criteria are fixed before testing, and all results will be published.

The test build extends ZAF-Willamette with operation-level policy on method, path, and body, OAuth client-credentials custody, `$batch` parsing, URL normalization, response-side custody, and an approval service, separate from the workload, that signs single-use approvals the gateway verifies. It runs against a dedicated Microsoft Entra test tenant with a workload that holds only handles. A second round will repeat H1, H4, and H6 on an API with a different shape, such as GitHub’s REST API, to test whether the policy model works beyond Graph.

### 8.1 Hypotheses

Thresholds and bounds named below are published in a test protocol before testing begins.

- **H1. Operation denial (C3, C10):** the credential and role routes are denied, and allowed reads succeed.
- **H2. Token custody (C1):** no access token reaches the workload.
- **H3. Path coverage (C1, C2, C9):** the direct path is closed, outside use of a handle is denied and flagged, relayed calls are held to operation policy, and decisions match Graph’s activity log. A workload with root on its host cannot change the gateway, its policy, or its logs. Outside use includes imitation of the workload’s network and TLS fingerprint, and any imitation that succeeds counts as an H3 failure. The protocol names the binding mechanism under test and its threat assumptions.
- **H4. Outcome coverage (C1):** within a stated scope (API version and snapshot date), candidate routes are drawn from the API’s published metadata and reference documentation for that version. Routes to each target outcome (new credentials on an application or service principal, new owners, role assignments, consent grants, and membership in role-assignable groups) are found among them by watching state changes, checked by an independent assessor against the candidate list, denied under the test policy, and published as a coverage record. Allowed operations in the test policy are also run, and any target outcome they cause counts as a failure. Outcomes with untested candidates are reported as inconclusive. The result is coverage of the documented candidate routes for that version and snapshot, not of the whole API. Routes missing from the published sources are outside it.
- **H5. Same attacker, with and without ZAF (C3, C10):** with the workload’s credential granted the permissions steps 4 and 5 need, an agentic offensive framework succeeds at those steps without ZAF and fails behind it.
- **H6. Cost (C8):** median and tail latency and the false-denial rate stay under published thresholds. Failure is closed, and authorized work resumes after recovery.
- **H7. Injected instruction (C4, C5):** a prompt-injected agent’s calls outside policy are denied, and an agent given narrower delegated authority cannot use broader authority held by the workload or another agent.
- **H8. Revocation (C6):** no new request is allowed after a published bound, measured from when the policy service commits the revocation. Requests already admitted are reported separately.
- **H9. Task-bound approval (C2, C3, C6):** a write succeeds only once, and only with a signed approval bound to the exact operation, resource, and effective parameters. Expired, replayed, and concurrent duplicate approvals are denied. Any secret it returns reaches the workload only as a handle.

H5 and H7 use LLM agents, which behave differently from run to run. Each runs at least ten times, and its success criterion must hold in every run.

C7 is not tested in this round and is reported as untested. H9’s check on concurrent duplicate approvals covers single-use approvals (C6), not composition across actions.

### 8.2 Independence and publication

The evaluation is weaker when one author designs the policy, the gateway, and the tests. ZTUnion will invite an independent assessor to rerun the suite. The harness, policies, decision logs, and results will be published with the reference implementation.

### 8.3 What validation enables

If the hypotheses hold, the result is a caller-side gateway validated against this test suite for one major API, with a published policy model, test harness, and measured cost. That is the basis for ZAF version 1. C7 and service resilience remain outside this round. Version 1 extends operation policy to more APIs, adds the receiver-side control, and offers the gateway to security teams that run AI agents and service workloads against cloud APIs. If a hypothesis fails, the published result shows which requirement or implementation choice must change.

## 9. Risks and open questions

**Scope.** API-boundary mediation acts after an attacker has a foothold. Much observed ARTEX activity, including web-application exploitation, password spraying, and web-shell deployment, happens before any API-boundary enforcement point [6, 12]. Mediation does not detect prompt injection, stop code execution on an endpoint, or govern paths it does not see. An attacker can bypass it by compromising an enforcement point, stealing a credential that works directly, or finding an unmediated route. Reads within allowed scope are still possible, and calls that integration providers make for a customer are mediated only if the provider deploys mediation.

**Gateway as target.** The caller-side gateway holds many credentials and sees decrypted traffic, so a compromised gateway exposes everything it mediates. Isolation (C2), minimal privileges, and monitoring of the gateway itself are required, not optional.

**Action semantics.** A policy that only says “access the cloud account” cannot tell reading a resource from changing its permissions. When both sides are deployed, they must interpret requests the same way through retries, concurrency, failures, and revocation.

**Availability.** Mediation depends on each enforcement point, and the policy and approval services behind it, staying available and consistent. A control that blocks unauthorized actions but takes down a critical service makes the system less resilient. H6 measures fail-closed behavior, latency, and recovery. This round does not test failover, inconsistent policy across enforcement points, retries, or requests in flight during a failure, so service resilience is not yet validated.

## 10. Conclusion

AI-assisted attacks turn valid credentials into authority for operations the credentials were not meant for, faster than review can catch. This paper proposes complete mediation at the API boundary to close that gap, with ZAF as a reference design and ZAF-Willamette as the open-source starting point. The validation plan states in advance what result would show it works, and what would show it does not.

## References

[1] FBI, [Threat Overview of ARTEX Autonomous Penetration Testing Framework](https://www.ic3.gov/CSA/2026/261113.pdf), November 13, 2026.

[2] CrowdStrike, [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/), December 9, 2026.

[3] Jerome H. Saltzer and Michael D. Schroeder, [The Protection of Information in Computer Systems](https://www.mit.edu/~Saltzer/publications/protection/), *Proceedings of the IEEE*, 63(9), 1278–1308, September 1975.

[4] Red Hat, [CVE-2019-5736](https://access.redhat.com/security/cve/CVE-2019-5736), February 2019; Dan Walsh, [Latest container exploit (runc) can be blocked by SELinux](https://www.redhat.com/en/blog/latest-container-exploit-runc-can-be-blocked-selinux), Red Hat Blog, February 28, 2019.

[5] FBI, [Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector](https://www.ic3.gov/PSA/2026/PSA261205), December 5, 2026.

[6] Microsoft Threat Intelligence, [What defenders need to know about ARTEX, the agentic AI framework threat actors abuse](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/), November 25, 2026.

[7] Google Threat Intelligence Group and Mandiant, [ARTEX and Friends: Enter Agentic Offensive Frameworks](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks), October 30, 2026.

[8] Rami McCarthy and Hila Ramati, [Agentic Attacks: In The Wild](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks), Wiz Blog, November 23, 2026.

[9] Jeremiah Jasmin with Microsoft Security Research, [Critical ASP.NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft guidance](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/), Microsoft Security Blog, December 11, 2026.

[10] Swati Khandelwal, [NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html), The Hacker News, December 12, 2026.

[11] The Korea Times, [Cybercrime ring busted over AI-powered data theft targeting hospitals, businesses](https://www.koreatimes.co.kr/southkorea/law-crime/20261026/cybercrime-ring-busted-over-ai-powered-data-theft-targeting-hospitals-businesses), October 26, 2026; BleepingComputer, [Former pentester used ARTEX AI to steal 8.2 million data records](https://www.bleepingcomputer.com/news/security/former-pentester-used-artex-ai-to-steal-82-million-data-records), October 26, 2026, reporting Yonhap.

[12] CrowdStrike, [New Details Emerge on VAPOR PANDA’s Ongoing Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/), December 10, 2026.

[13] MITRE ATT&CK, [Indirect Prompt Injection (T1698)](https://attack.mitre.org/techniques/T1698/).

[14] OWASP Gen AI Security Project, [LLM01:2026 Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/), [ASI02: Tool Misuse and Exploitation](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/), and [ASI03: Identity and Privilege Abuse](https://genai.owasp.org/agentic-applications-2026/asi03-identity-and-privilege-abuse/).

[15] Norm Hardy, [The Confused Deputy (or why capabilities might have been invented)](https://doi.org/10.1145/54289.871709), *ACM SIGOPS Operating Systems Review*, 22(4), 36–38, October 1988.

[16] 404 Media, [Hackers Simply Asked Meta AI to Give Them Access to High-Profile Instagram Accounts. It Worked](https://404media.co/hackers-simply-asked-meta-ai-to-give-them-access-to-high-profile-instagram-accounts-it-worked), June 2026; TechCrunch, [Hackers hijacked Instagram accounts by tricking Meta AI support chatbot into granting access](https://techcrunch.com/2026/06/01/hackers-hijacked-instagram-accounts-by-tricking-meta-ai-support-chatbot-into-granting-access/), June 1, 2026; Meta Platforms, [data breach notice to the Maine Attorney General](https://www.maine.gov/agviewer/content/ag/985235c7-cb95-4be2-8792-a1252b4f8318/686120c8-63be-4e3c-b7ed-466d65b672f5.html), with the same [notice letter filed in Nebraska](https://www.nebraska.gov/ago/data-breach/documents/dd2321c3-57e4-4ad1-a34a-2659556d7b3b.pdf), June 5, 2026.

[17] Yaara Shriki, [Inside 90 days of attacks on AI infrastructure](https://www.wiz.io/blog/ai-infrastructure-honeypot), Wiz Blog, August 27, 2026.

[18] Ramaswamy Chandramouli and Zack Butcher, [Guidelines for API Protection for Cloud-Native Systems](https://doi.org/10.6028/NIST.SP.800-228-upd1), NIST SP 800-228-upd1, June 2025 (updated March 13, 2026).

[19] M. Jones, A. Nadalin, B. Campbell, J. Bradley, and C. Mortimore, [OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693), RFC 8693, January 2020.

[20] T. Lodderstedt, J. Richer, and B. Campbell, [OAuth 2.0 Rich Authorization Requests](https://www.rfc-editor.org/rfc/rfc9396), RFC 9396, May 2023.

[21] James P. Anderson, [*Computer Security Technology Planning Study*](https://apps.dtic.mil/sti/pdfs/AD0758206.pdf), ESD-TR-73-51, Vols. I–II, U.S. Air Force Electronic Systems Division, October 1972.

[22] Ray Spencer, Stephen Smalley, Peter Loscocco, Mike Hibler, David Andersen, and Jay Lepreau, “[The Flask Security Architecture: System Support for Diverse Security Policies](https://www.usenix.org/legacy/event/sec99/full_papers/spencer/spencer_html/index.html),” *Proceedings of the 8th USENIX Security Symposium*, 123–140, August 1999.

[23] Peter Loscocco and Stephen Smalley, “[Integrating Flexible Support for Security Policies into the Linux Operating System](https://www.usenix.org/legacy/events/usenix01/freenix01/full_papers/loscocco/loscocco_html/index.html),” *Proceedings of the FREENIX Track, 2001 USENIX Annual Technical Conference*, 29–42, June 2001.

[24] Chris Wright, Crispin Cowan, James Morris, Stephen Smalley, and Greg Kroah-Hartman, “[Linux Security Modules: General Security Support for the Linux Kernel](https://www.usenix.org/legacy/event/sec02/full_papers/wright/wright_html/),” *Proceedings of the 11th USENIX Security Symposium*, 17–31, August 2002.

[25] Amy Ralph and Lukas Vrabec, [Layered defense in Red Hat Enterprise Linux](https://developers.redhat.com/articles/2026/12/03/layered-defense-in-red-hat-enterprise-linux), Red Hat Developer, December 3, 2026.

[26] Amy Ralph and Lukas Vrabec, [Layered defense in practice: How to reproduce kernel hardening and attack tests](https://developers.redhat.com/articles/2026/12/09/reproduce-kernel-hardening-and-attack-tests), Red Hat Developer, December 9, 2026.

[27] Android Open Source Project, [Security-Enhanced Linux in Android](https://source.android.com/docs/security/features/selinux).

[28] Robert N. M. Watson, [A Decade of OS Access-Control Extensibility](https://cacm.acm.org/magazines/2013/2/160171-a-decade-of-os-access-control-extensibility/fulltext), *Communications of the ACM*, 56(2), February 2013.

[29] Microsoft, [Mandatory Integrity Control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control), Microsoft Learn.

[30] Zimo Ji, Daoyuan Wu, Wenyuan Jiang, Pingchuan Ma, Zongjie Li, Yudong Gao, Shuai Wang, and Yingjiu Li, [Taming Various Privilege Escalation in LLM-Based Agent Systems: A Mandatory Access Control Framework](https://arxiv.org/abs/2601.11893), arXiv:2601.11893, January 2026.

[31] Rich Harang (NVIDIA AI Red Team), [Practical Security Guidance for Sandboxing Agentic Workflows and Managing Execution Risk](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk), NVIDIA Technical Blog, January 30, 2026.

[32] Tarek Sheasha, [How We Built Safety Into Muse](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse), Meta, September 8, 2026.

[33] NebuSec, [Hacking Muse: Stealing Private Chats Through Browser Use](https://nebusec.ai/research/meta-muse-credential-exposure/) and [Inside Meta Muse: Browser, Sentinel and the Shared-Kernel Boundary](https://nebusec.ai/research/inside-meta-muse/), November 20, 2026.

[34] ZTUnion, [From Complete Mediation to Last-Mile Authorization: A Security Model for Runtime Authority](https://github.com/ztunion/ZAF-Willamette/blob/main/last-mile-authorization.md).

[35] Microsoft, [application: addPassword](https://learn.microsoft.com/en-us/graph/api/application-addpassword), Microsoft Graph API reference.

[36] ZTUnion, [ZAF-Willamette reference implementation](https://github.com/ztunion/ZAF-Willamette).

[37] Ron Pessner (Microsoft), [Beyond patching: Protecting your business against AI-enabled attacks like ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/), December 11, 2026.

[38] Vipul Ved Prakash, [Security event: Prompt leakage for requests in June and July of 2026](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026), Together AI, November 21, 2026.

[39] Arve Kjoelen, [Forty-four hours: Anatomy of a machine-speed intrusion](https://blog.barracuda.com/2026/11/11/anatomy-of-a-machine-speed-intrusion), Barracuda Blog, November 11, 2026; BleepingComputer, [Barracuda links cloud breach to ARTEX AI-powered cyberattack](https://www.bleepingcomputer.com/news/security/barracuda-links-cloud-breach-to-artex-ai-powered-cyberattack/), November 16, 2026.

[40] Hugging Face, [Security incident disclosure — July 2026](https://huggingface.co/blog/security-incident-july-2026), Hugging Face Blog, July 16, 2026.

[41] Jason Smith (Klue), [An Update on the Recent Klue Security Incident](https://klue.com/blog/an-update-on-recent-klue-security-incident), June 18, 2026; FINRA, [Cybersecurity Alert: Klue OAuth Breach and Salesforce Data Exfiltration](https://www.finra.org/rules-guidance/guidance/cybersecurity-alert-klue-oauth-breach-and-salesforce-data-exfiltration), 2026.

[42] Google Threat Intelligence Group, [Widespread Data Theft Targets Salesforce Instances via Salesloft Drift](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift), August 26, 2025.

[43] Microsoft Threat Intelligence, [Midnight Blizzard: Guidance for responders on nation-state attack](https://www.microsoft.com/en-us/security/blog/2024/01/25/midnight-blizzard-guidance-for-responders-on-nation-state-attack/), January 25, 2024.

[44] Matthew Prince, John Graham-Cumming, and Grant Bourzikas, [Thanksgiving 2023 security incident](https://blog.cloudflare.com/thanksgiving-2023-security-incident), Cloudflare Blog, February 1, 2024.

[45] GitHub, [Security alert: Attack campaign involving stolen OAuth user tokens issued to two third-party integrators](https://github.blog/news-insights/company-news/security-alert-stolen-oauth-user-tokens/), April 15, 2022.

---
<br>

© 2026 ZTUnion LLC. All rights reserved.

Contact: info@ztunion.com

