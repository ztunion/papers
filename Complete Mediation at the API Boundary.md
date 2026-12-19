# Possession Is Not Permission: Complete Mediation at the API Boundary

*A proposal, reference design, and validation plan for containing AI-assisted attacks*

ZTUnion LLC

<br>

## Abstract

A valid credential can establish authenticated access, but it does not show that a specific operation fits the task its owner approved. IAM authorizes requests against configured permissions, which are often broader than the task. This paper argues for applying *complete mediation* at the API boundary, checking every sensitive operation against the authority approved for its task before it takes effect. An enforcement point applies that check, and on the caller side it also keeps credentials and tokens away from the workload. AI-assisted attack frameworks such as ARTEX make the gap urgent. After a foothold, they use stolen but valid credentials to add application credentials and assign privileged roles at machine speed. Mediation limits what valid authority can do after a foothold. It does not stop the foothold itself or reads that policy allows. ZTUnion’s [Zero Trust Access Fabric (ZAF)](https://github.com/ztunion/ZAF-Willamette/) serves as a reference design. The paper draws on decades of mandatory access control in operating systems and states the requirements any API-boundary enforcement point must meet. It predicts how mediation should respond to observed ARTEX operations and other incidents, and sets out a validation plan with success criteria fixed in advance.

## 1. Introduction

The FBI reports that some intrusions by ARTEX, an AI-assisted attack framework, went from initial targeting to privileged access in under three hours [1]. Tools like it automate reconnaissance, try many paths, reuse exposed credentials, and move from one stage to the next without waiting. CrowdStrike reports that the AI-assisted intrusions it observed rose 91-fold from July to November 2026 [2]. Verizon’s 2026 Data Breach Investigations Report shows how often credentials matter after entry. Across more than 22,000 breaches, exploited vulnerabilities were the most common way in, at 31%. Credential abuse was involved in even more breaches, 39%, whether at entry or later in the attack [3].

Most defenses cover part of this chain. Section 3 shows where each one falls short. Common deployments leave gaps in task-specific authorization or path coverage. They often do not answer one question when an operation reaches a sensitive resource: **Does this operation fit the task this caller is authorized for, now?**

Complete mediation makes that check unavoidable. Every access to a protected resource is checked, including every access after login [4]. Operating systems have applied it for decades through mandatory access control, and it has blocked post-exploitation actions [5]. This paper applies it at the API boundary, where each requested operation is checked against the authority approved for its task. That addresses a gap that authentication and broad standing permissions leave once a workload or agent is compromised or manipulated. The Zero Trust Access Fabric (ZAF) serves as a reference design.

ZAF has not yet been tested against ARTEX. Its open-source reference implementation, ZAF-Willamette, covers part of the design. The validation plan covers the remaining caller-side requirements. That plan, in Section 8, tests each requirement.

## 2. The threat: automation turns access into action

ARTEX is an agentic penetration-testing framework. Attackers use it to automate an intrusion from reconnaissance to data theft [1, 6]. ARTEX is one of a class. CISA calls these agentic offensive frameworks and has observed attackers using ARTEX, Cairn, PentAGI, HexStrike, and Cyber Strike AI [7]. Its techniques are not new. Microsoft and Google Threat Intelligence Group, working with Mandiant, report that it uses web-application testing, credential attacks, and cloud identity abuse. The difference is speed and scale. It chains these techniques quickly and tries another path when one fails [8, 9]. Wiz reports that attackers using agentic frameworks go straight for environment variables and stored secrets. In one intrusion, attackers stole cloud credentials from Kubernetes nodes and a Terraform runner, then used them from their own server. The credentials worked outside the victim’s environment [10].

Two recent incidents show the same pattern. Attackers took a developer’s valid credentials and used them to change code, deployments, or signing. At Binance, a fake job interview infected an engineer’s machine, and attackers used a stolen deployment token and the internal wallet signing service to initiate transfers affecting about $6.34 billion in assets [11]. At 1Password, another fake interview led to a stolen GitHub token that tagged malicious code as a release and deployed it to production [12]. Each credential was valid. The damage came from what it was used to do.

Automated attacks like ARTEX and attacks on an organization’s own AI agents converge on the same authorization problem whenever valid authority is used for operations beyond its approved task. In an automated intrusion, a stolen token passes authentication, and an overprivileged service account can change roles or export records its task does not need. If privileged access comes within hours, review and alert-driven response may arrive after the damage.

Attacks on an organization’s own agents work differently. An attacker plants instructions in content the agent reads, and the agent misuses a legitimate tool under valid authority. MITRE tracks this as indirect prompt injection [13]. OWASP covers prompt injection, tool misuse, and identity or privilege abuse [14]. The model is manipulated, but the agent’s credential stays valid. This is what Hardy named the confused deputy problem in 1988: a program with legitimate authority is tricked into using it for someone else [15]. The failure does not need injection. In 2026, attackers used Meta’s AI-assisted account recovery to add their own email to Instagram accounts they did not own, and Meta says a separate code path failed to check that the email belonged to the account [16].

## 3. Where current controls fall short

Conventional controls are necessary, but as commonly deployed, they do not enforce task-specific authorization on every path to an API operation. The gap opens when one control’s decision is treated as proof that a later action is safe.

- **Authentication** of a bearer token validates the token and the principal it names. It does not prove that the current presenter is the rightful holder, or that the holder should perform every operation the token allows.
- **IAM and role-based access control** can authorize each request, but permissions are often broader than the task.
- **Secrets managers** protect secrets at rest. Once a secret is copied into code, logs, an agent’s environment, or a process’s memory, the vault no longer mediates its use. Whether revoking it stops the copy depends on the credential type and the service that accepts it. Attackers know where to look, whether the secret sits in a file, an environment variable, or process memory [10, 17].
- **WAFs** block known exploit patterns. After a foothold, the attacker’s calls use valid credentials and often look like normal traffic, so there may be nothing to block.
- **API gateways** sit in front of an API, run by its operator, to handle authentication, authorization, rate limiting, and TLS termination [18]. Configured for authentication and scopes, a gateway checks the credential, not whether the call fits the current task. A stolen credential used from an allowed network looks like the real caller. A gateway with custom authorization can enforce task policy, but only if every path to the API goes through it. The policy is the operator’s, so a customer whose data sits behind the API gets only the controls the operator offers. If the caller holds a reusable credential, it can be used on paths that bypass the gateway.
- **EDR, SIEM, and identity monitoring** detect and sometimes block. They usually do not decide whether a specific operation is allowed at the resource, and an automated attack can outpace them.
- **Human approvals** often cover a login, session, or role, not a specific operation. What the agent does after that approval is not checked against it.
- **Revocation** can be coarse or delayed, depending on the credential and the service that accepts it. Patching closes the entry point but not the access already gained, so it should be followed by a check for persistence and the rotation of potentially exposed secrets. In the December 2026 NemesIIS exploitation wave, attackers used ARTEX to hunt for ASP[.]NET keys that could preserve access after patching [19, 20]. Where callers share a credential, stopping one of them means rotating it for all. Rotation costs money and staff time, because every system that uses the credential must be updated, or it stops working. The cost is higher for an organization that has not mapped where each secret is used. Access tokens already issued often stay valid until they expire. AI-assisted attacks widen this gap. They can harvest many secrets in one intrusion and act within hours, while rotation can take days, and it does not remove credentials the attacker added.

A caller-side gateway (Section 5) reduces this work for access credentials. The credential stays at the gateway, so rotation happens in one place, and the gateway records where each credential is used. The workload holds only a handle, a reference to the credential. A stolen handle fails outside the workload host when caller validation can tell the attacker from the workload, and revoking it stops new requests within a stated time limit. Operation policy can also stop the attacker from adding credentials in the first place. Writes such as creating application credentials or assigning roles are denied unless the task allows them.

Four existing approaches narrow authority in other ways. API-boundary mediation is meant to work with them. The main differences are where the credential lives and whether each operation is checked.

- **Policy engines** such as Open Policy Agent (OPA) are only as strong as the point where they are enforced. At a point the caller can route around, such as an optional proxy, they can be bypassed, because the caller still holds a reusable credential. In front of the resource, with every path forced through them, they cannot be bypassed.
- **Just-in-time role activation**, such as Entra Privileged Identity Management, controls when an identity holds a role. It does not check what the identity does while the role is active.
- **Short-lived federated credentials** shorten the window for misuse. Unless they are sender-constrained, anyone who holds one can use its full scope until it expires.
- **OAuth token narrowing**, through token exchange (RFC 8693) [21] and Rich Authorization Requests (RFC 9396) [22], lets the authorization server issue a narrower token. It depends on the authorization server issuing narrower tokens and the resource server enforcing them.

## 4. Rationale: complete mediation from operating systems to API calls

### 4.1 The reference monitor

The missing check has a long precedent. Operating systems approach complete mediation through a reference monitor, which checks every access against policy before it takes effect. Anderson’s 1972 study for the U.S. Air Force defined it with three requirements. It must always be invoked, be tamperproof, and be small enough to analyze and test [23]. Mandatory access control (MAC) systems such as SELinux build on it.

In enforcing mode, SELinux uses kernel hooks to check each security-relevant operation against policy before it runs. A process cannot change or bypass the policy unless it is allowed to administer it. Decisions are cached, and revoking a permission flushes the cache, so the change applies the next time that permission is checked. Access already established, such as memory already mapped, can need separate handling [24, 25, 26].

### 4.2 Evidence from operating systems

This kind of mediation has contained real compromises. In 2019, a runc flaw (CVE-2019-5736) let a malicious container overwrite a host binary and gain root. With SELinux enforcing, the write was denied, because SELinux constrains confined processes even when they run as root [5]. Red Hat reported in December 2026 on tests run in October on paired RHEL 9.8 hosts. The hardened host had RHEL’s security defaults, including SELinux enforcing and kernel defaults, plus fapolicyd. It blocked four tested post-exploitation paths, two by SELinux and two by fapolicyd. Red Hat reports that a deliberately weakened comparison host, with SELinux permissive and fapolicyd disabled, stopped none of them [27, 28]. MAC frameworks are now built into major operating systems, including Linux, Android, Apple’s platforms, and FreeBSD [26, 29, 30]. Windows uses a narrower form that stops lower-trust processes from changing higher-trust objects [31].

### 4.3 Application to AI

Because AI-assisted attacks chain known techniques faster [8, 9], the operating-system evidence above supports testing the same principle against them. Speed also favors prevention. A check made before an operation takes effect does not depend on how fast the attacker moves. Review and response do.

Products are applying the same principle. Meta says its Muse agent never sees real credentials and describes a component called Sentinel that mediates the agent’s connector actions and network egress [32]. Sentinel governs only one vendor’s agent. API-boundary mediation covers any workload or agent an organization runs, under the credential owner’s policy. NebuSec reports that its researchers later sent user data out from inside the agent’s container without an approval prompt, then escaped into the per-user VM, where Sentinel and credential storage were reachable [33]. The gate must sit outside the attacker’s reach, which Section 5 requires.

### 4.4 What changes at the API boundary

At the API boundary, Anderson’s three properties still apply but must be met in new ways, and the network adds a fourth requirement, timely revocation. Each becomes a requirement in Section 5, and Section 8 tests whether the design meets them.

- **Always invoked.** In an operating system, the hardware makes the kernel the only path to protected operations. An API has no kernel. Any network path with a valid credential can reach it, so the enforcement point must make itself the only path.
- **Tamperproof.** An API-boundary enforcement point must be isolated from the caller it checks. Section 5 states what that requires.
- **Verifiable.** Anderson required a reference monitor small enough to analyze and test. For an API enforcement point, the decision logic stays separate from the services it protects, and the policy allows only what is listed. For one workload’s API calls, that policy can be short enough to review in full. The policy is not the whole trusted part. The parser, URL normalization, batch handling, and credential substitution must also be kept small and tested. Sending requests tests individual rules, not coverage, so Section 8 tests both.
- **Revocation.** In SELinux, a revocation changes one policy in one kernel and applies the next time that permission is checked. API enforcement points run on many hosts, so a revocation takes time to reach each one, and a point cut off from the network may keep enforcing old policy. The design must bound that delay and fail closed when a point cannot confirm current policy.

## 5. Requirements for API-boundary mediation

The requirements assume an attacker who runs code on a workload host, meaning the VM or machine the workload runs on, and can read anything the workload holds. The attacker does not control the hypervisor, the enforcement point, or its policy service. An enforcement point sits in one of two places. A caller-side gateway holds the credential and checks each request before using it. A receiver-side control sits in front of the resource. Each must meet the requirements that apply to its position.

The requirements come from the last-mile authorization criteria that ZTUnion has proposed as a starting yardstick for runtime, task-specific authorization [34], applied here to API calls. The ten criteria are C1 Coverage, C2 Integrity, C3 Binding, C4 Context, C5 Delegation, C6 Freshness, C7 Composition, C8 Failure behavior, C9 Evidence, and C10 Restriction enforcement. This paper applies nine. It leaves out C7, which covers state carried across actions, such as data labels, denial history, cumulative use, and concurrency. Single-use approvals and grant expiry remain in scope under C3 and C6. Each requirement lists in parentheses the criteria it applies.

Caller-side policy belongs to the organization that holds the credential. For a SaaS API, that is the customer’s administrator, not the service operator. Receiver-side policy belongs to the organization that runs the API.

- **Coverage:** every path is covered (C1). Only the gateway holds a working credential. Egress rules, enforced outside the workload host, block the workload’s direct path. The workload’s own cloud identity has no rights to the API. For APIs the organization operates, the resource accepts requests only from the receiver-side control.
- **Custody:** tokens and returned secrets stay at the gateway (C1). The gateway requests and keeps access tokens. The workload gets only a handle, so revoking the handle stops new requests within the published bound. When an API returns a reusable credential covered by the custody policy, as `addPassword` does [35], the gateway keeps it and returns a handle.
- **Operation control:** policy identifies each operation (C1, C3, C4, C10). The enforcement point derives the operation from the method, path, parameters, and body, never from a label the caller supplies. It checks each operation inside a batch independently, normalizes URLs, and denies anything it cannot parse or recognize. Policy must cover every route to the same outcome. For identity APIs, the target outcomes include new credentials on an application or service principal, new owners, role assignments, consent grants, and membership in role-assignable groups. Starting from outcomes rather than endpoints is meant to keep this mapping bounded, and Section 8 tests whether it does. The remaining risk is an allowed operation with an unlisted side effect.
- **Delegation:** a grant is the authority policy gives one agent for one task (C4, C5, C6). Each agent or integration gets its own handle and policy, so the enforcement point knows whose delegated authority a request uses. Separate handles keep authority apart only across an isolation boundary, so agents with different authority run on separate hosts, not containers that share a kernel, each with its own hardware-bound key (Section 5.1). Each grant is bound to a task, with its scope, resources, and expiry. The policy service creates each grant from the policy owner’s rules or a signed approval. Nothing in a prompt or request can change a grant’s task, scope, resources, or expiry. When the task ends or the grant expires, its operations are denied. A request must stay within the authority delegated to that agent or integration, even when its caller asks it to do more.
- **Approval:** approvals cannot be forged, reused, or used beyond their scope or time (C2, C3, C6). A write that needs approval is admitted at most once per approval, only with a signed approval bound to the active task grant and to the exact operation, resource, and parameters, issued by a service the workload cannot control.
- **Integrity:** the enforcement point is tamperproof (C2). It runs under its own identity, on a separate host, not just a separate container. The workload has no administrative access to it [17, 33].
- **Failure behavior:** failure is safe (C8). If policy or approval state is unavailable, the enforcement point denies. Any break-glass exception is time-boxed and logged.
- **Evidence:** decisions are recorded (C9). Each decision is logged with the caller, operation, resource, and outcome. An enforcement point cannot see what the destination ran, so for requests that reach the destination, evidence comes from matching its log against the destination’s own log. Denials are evidenced by the enforcement point’s log.
- **Freshness:** revocation reaches every enforcement point within a published bound (C6). Requests admitted before the update arrives are not recalled. Section 4 explains why, and Section 8 tests it.

### 5.1 Imitation and evolving threats

An attacker can defeat some of the signals an enforcement point observes. Calls relayed through the workload’s host or network come from the workload’s address. Common tools can reproduce a chosen TLS fingerprint [36, 37]. AI adds speed and scale. An enforcement point does not rely only on how calls look to tell the real workload from an imitation. It defends in four ways:

1. **Proofs that cannot be forged.** At least one validator uses active validation, such as a cryptographic challenge answered with a hardware-bound key that cannot be exported, is provisioned for the workload, and can be used only on its host. A copied handle used elsewhere, without access to the workload’s key, fails the challenge. A write that policy marks for approval also needs a single-use approval signed by a service the workload cannot control.
2. **Several independent validations.** Some check context signals, such as network range. The key-based validation must be one of them.
3. **New checks as threats change.** The policy owner can add validators and require them for an operation. The workload cannot add or change them.
4. **A check on what each request does.** Operation control derives the operation from the request itself, and the facts that authorize it come from sources independent of the caller [34]. A call relayed through a compromised workload host can pass caller validation, so operation policy is what limits it.

A request can be made to look legitimate, but a copied handle alone cannot answer a challenge that requires the workload’s key, and no request can change a policy it cannot reach.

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

The figure shows one administrative domain. Across organizations, each side has its own policy authority. In this deployment, the direct path from caller to resource is closed. The caller has no reusable credential to present, egress rules send its traffic through the gateway, and the resource accepts requests only from the receiver-side control. The receiver side requires control of the API or cooperation from its operator.

Each side can also run alone. With only the caller side, closing the direct path depends on enforced egress rules. With only the receiver side, the control checks every request at the resource. Where policy depends on who the caller is, it also needs a trustworthy caller identity.

The policy owner decides which operations are allowed, on which resources, within what limits, with what approval, for which task, and for how long. The deployment defines how policy, approval, and revocation updates reach each enforcement point. Revoking a handle or a grant in the policy state stops new requests that depend on that authority at every applicable enforcement point within the published bound.

### 6.1 Reference implementation: ZAF-Willamette

ZAF-Willamette is ZTUnion’s open-source reference implementation of the caller-side gateway [38]. It shows the core pattern. The workload holds a managed reference, or handle, and the gateway validates the caller before substituting the real credential. Caller validation uses example signals: source IP range, autonomous system number, TLS client fingerprint (JA4), country, and an allowed time window. These are context signals, not cryptographic proof of identity. ZAF’s design also allows active validation, such as a cryptographic challenge answered with a hardware-bound key. Willamette does not yet include active validation, operation-level policy, OAuth access-token flows, custody of secrets returned in responses, a receiver-side control, or a combined deployment. The validation plan starts by adding active validation, operation-level policy, OAuth access-token flows, and custody of returned secrets.

## 7. Predicted behavior

This section predicts how a deployment that meets Section 5 would respond, first to documented ARTEX operations, then to past incidents.

### 7.1 Against ARTEX operations

Microsoft lists what ARTEX agents did after gaining access, several of them during Storm-0940 activity [8]. They ran Microsoft Graph reconnaissance, added application credentials, assigned privileged roles, read keys from secret stores, and reached downstream tenants through a third-party application whose credentials had been stolen. The chain below is built from those operations. No single documented intrusion followed it. It assumes a workload behind a caller-side gateway that meets the requirements above, with ZAF as the example. The workload’s approved task permits directory reconnaissance but not creating application credentials or assigning privileged roles. It also assumes the attacker can call from the workload’s address with the workload’s TLS client. Caller validation shows where a request came from, not whether it is benign, so after step 2, operation policy decides.

1. **Foothold.** The attacker exploits a web application or succeeds at password spraying, and runs code on the workload host. *Prediction: mediation at the API boundary does not see or stop this.*
2. **Credential discovery.** The attacker searches code, configuration, environment variables, and process memory, and asks the instance metadata service for the host’s cloud credentials [10, 17]. *Prediction: if the gateway is on a separate host and the host’s cloud identity has no rights to the API, the attacker finds only handles for credentials under custody, never a usable secret or token.*
3. **Reconnaissance.** The attacker makes Graph read calls. *Prediction: if policy allows directory reads, the gateway allows them and logs each one.*
4. **New application credential.** The attacker tries to add a credential to an application, by any route the API offers. *Prediction: the gateway denies every route and logs each attempt.*
5. **Privileged role.** The attacker tries to assign a role, directly or inside a batch. *Prediction: the gateway denies it and logs it.*
6. **Secret harvesting.** The attacker reads from a secret store. *Prediction: allowed if policy allows those reads. If the secrets are under gateway custody, the attacker gets handles, not reusable credentials.*
7. **Credential use from outside.** The attacker takes a handle off the host and uses it from its own infrastructure, as ARTEX did when it reached downstream tenants with a third-party application’s stolen credentials. *Prediction: where caller validation or a constrained network path separates the attacker from the workload, the call fails. Failed handle validation at the gateway provides a possible leak signal.* Calls the attacker relays through the compromised host are different. They come from the workload’s address and TLS client, so they pass caller validation, and operation policy governs them, as in steps 3 to 6.

If these predictions hold, the attacker ends with a foothold, directory data, and whatever secrets policy let it read. It gains no new application credential or privileged role through mediated operations, and it cannot take any credential held under gateway custody. Reads that policy allows are still an exposure. Microsoft’s December 2026 guidance points the same way. It recommends blocking new application password credentials and moving applications away from stored secrets [39].

### 7.2 Against reported incidents

An attacker gets valid access and uses it for something it was not meant to do. ARTEX automates this, but did not invent it. The incidents below show the same pattern, ordered by disclosure date. Five involve AI. The last column says how ZAF would apply. It does not claim what would have happened. Every “fails caller validation” entry assumes the active, hardware-bound validation in Section 5.1, which Willamette does not yet include. Calls relayed through a compromised workload host can still pass it, and operation policy governs them. Where caller-side mediation applies to a credential a third-party provider held, the entry assumes the provider deployed the gateway.

| Incident | What the attacker did | How ZAF would apply |
|---|---|---|
| 1Password, 2026 [12] | Fake job interview led a developer to run malicious code. Attacker pivoted over SSH to a corporate Linux device and stole a GitHub CLI token. Token used to download private repositories and tag malicious code as a release, which deployed to production. Customer account data taken, with no evidence vault data was accessed. | No token on the device to steal. Calls relayed through it pass caller validation, so operation policy governs them. Tagging a release is a write that needs an approval bound to the task. |
| Binance, 2026 [11] | Fake job interview planted malware on an engineer’s machine. Attackers used a compromised internal AI tool to reach other engineers’ devices, deployed a container with a stolen deployment token, and used the internal wallet signing service for transfers affecting about $6.34 billion, bypassing withdrawal procedures. | Deployment token held at the gateway. Container deployment is a write that needs an approval bound to the task. Receiver-side control in front of the signing service checks each signing request against withdrawal policy. |
| Together AI, 2026 [40] | AI coding agent committed a private Hugging Face repository credential to public GitHub. Scanning caught and reverted it, but the credential was already used to download stored prompt samples. | Agent holds only a handle. Leaked handle fails caller validation. Later use does not depend on detection. |
| Barracuda, 2026 [41] | Unrevoked vendor cloud key, believed taken from the vendor’s compromised development environment. Used across about 10 cloud accounts, source code, and Kubernetes. | Vendor gets a handle, not the key. Copy fails caller validation elsewhere. Revocation without key rotation. |
| Hugging Face, 2026 [42] | Attacker’s autonomous agent used a malicious dataset to get code execution in the processing pipeline. Node access, cloud and cluster credentials harvested, lateral movement into internal clusters. | Initial code execution out of scope. Node holds handles. Use from other clusters fails caller validation. Relayed calls fall to operation policy. |
| Klue, 2026 [43] | Compromised GitHub PAT used to insert code into Klue’s integration service. The code collected OAuth tokens for Salesforce and other integrations, then used to access connected customer environments. | Harvested store holds handles, not tokens. Handles fail caller validation from outside. Calls relayed through the backend fall to read policy. |
| Meta AI-assisted account recovery, 2026 [16] | Used AI-assisted recovery to add their emails to Instagram accounts. Separate code path skipped the email-ownership check. | Receiver-side control treats a recovery-email change as a write. Approval bound to the verified owner. |
| Salesloft Drift, 2025 [44] | Stolen Drift–Salesforce OAuth tokens. Bulk customer data pulled and searched for credentials. | Stolen store holds handles, not tokens. Handles fail caller validation from outside, so off-host requests are denied. |
| Midnight Blizzard, 2023–2024 [45] | Password spray on a legacy test account without MFA. Legacy OAuth app taken over and used to grant attacker apps a mailbox-reading role. | App credential held at the gateway, unusable from outside. Role grant is a write, denied unless policy authorizes that operation and target. |
| Cloudflare after Okta, 2023 [46] | One access token and three service account credentials, unrotated after the Okta breach. Used to reach Atlassian and some source code. | Credentials belonged to third-party integrations, so calls bypassed any Cloudflare caller-side gateway. Receiver-side control on Cloudflare’s self-hosted Atlassian denies callers that fail validation, even with valid tokens. |
| GitHub, via Heroku and Travis CI, 2022 [47] | Stolen OAuth tokens from two integrations. Organizations and private repositories listed, some cloned. | Stolen store holds handles, not tokens. Handles fail caller validation from outside, so off-host requests are denied. |

In every case, initial access was outside API-boundary mediation. The damage came from how valid authority was then used. Operation checks address that use, and so does custody where caller validation is strong enough. A confused deputy, such as a prompt-injected agent or Meta’s recovery flow, has valid authority, so custody and caller validation alone cannot stop the misuse. The operation must also be checked.

## 8. Proposed validation

The predictions above are claims to test, not results. ZTUnion plans to test them on ZAF-Willamette against Microsoft Graph, and later against an API with a different shape. The tests confirm that every in-scope operation is checked and logged, that no path goes around the enforcement point and a compromised workload cannot alter it, that an agentic offensive framework that performs prohibited API operations without mediation is prevented from performing them with mediation in place, that each agent’s authority stays within its task and ends at task completion, grant expiry, or revocation, and that the cost in latency, false denials, and recovery from failure is acceptable. Each test tries to break a property and confirms that permitted work still succeeds [34].

The requirements set what each test must show, and thresholds are published before testing. An independent assessor will be invited to rerun the tests, and all results will be published, including failures. Together the tests cover the nine criteria the requirements apply. If the tests pass, the result is the basis for ZAF version 1. If one fails, the result shows which requirement or implementation choice must change.

## 9. Risks and open questions

**Scope.** This paper focuses on how API-boundary mediation constrains an attacker after a foothold. Much observed ARTEX activity, including web-application exploitation, password spraying, and web-shell deployment, happens before any API-boundary enforcement point [8, 48]. Mediation does not detect prompt injection, stop code execution on an endpoint, or govern paths it does not see. An attacker can bypass it by compromising an enforcement point, stealing a credential that works directly, or finding an unmediated route. Reads within allowed scope are still possible. Caller-side mediation of requests made by integration providers requires deployment by those providers. Receiver-side mediation remains possible where the resource operator controls the API boundary.

**Gateway as target.** The caller-side gateway holds many credentials and sees decrypted traffic, so a compromised gateway exposes everything it mediates. Isolation (C2), minimal privileges, and monitoring of the gateway itself are required, not optional.

**Availability.** Mediation depends on each enforcement point, and the policy and approval services behind it, staying available and consistent. A control that blocks unauthorized actions but takes down a critical service makes the system less resilient. The validation measures fail-closed behavior, latency, and recovery. This round does not test failover, inconsistent policy across enforcement points, retries, or requests in flight during a failure, so service resilience is not yet validated.

## 10. Conclusion

AI-assisted attacks exploit the gap between the authority valid credentials carry and the operations their holders were meant to perform, faster than review can catch. This paper proposes complete mediation at the API boundary to address that gap, with ZAF as a reference design and ZAF-Willamette as the open-source starting point. Mediation limits what valid authority can do after a foothold. It does not stop the foothold itself or reads that policy allows. The validation plan tests each requirement against the criteria it applies, with thresholds published before testing.

## References

[1] FBI, [Threat Overview of ARTEX Autonomous Penetration Testing Framework](https://www.ic3.gov/CSA/2026/261113.pdf), November 13, 2026.

[2] Thuy Nguyen, [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/), CrowdStrike blog, December 9, 2026.

[3] Verizon, [2026 Data Breach Investigations Report](https://www.verizon.com/business/resources/T330/reports/2026-dbir-data-breach-investigations-report.pdf), 2026, pp. 15–16.

[4] Jerome H. Saltzer and Michael D. Schroeder, [The Protection of Information in Computer Systems](https://www.mit.edu/~Saltzer/publications/protection/), *Proceedings of the IEEE*, 63(9), 1278–1308, September 1975.

[5] Red Hat, [CVE-2019-5736](https://access.redhat.com/security/cve/CVE-2019-5736), February 2019; Dan Walsh, [Latest container exploit (runc) can be blocked by SELinux](https://www.redhat.com/en/blog/latest-container-exploit-runc-can-be-blocked-selinux), Red Hat Blog, February 28, 2019.

[6] FBI, [Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector](https://www.ic3.gov/PSA/2026/PSA261205), December 5, 2026.

[7] CISA, [Defending Against Malicious Use of Agentic Offensive Frameworks](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d), bulletin, December 1, 2026.

[8] Microsoft Threat Intelligence, [What defenders need to know about ARTEX, the agentic AI framework threat actors abuse](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/), November 25, 2026.

[9] Google Threat Intelligence Group and Mandiant, [ARTEX and Friends: Enter Agentic Offensive Frameworks](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks), October 30, 2026.

[10] Rami McCarthy and Hila Ramati, [Agentic Attacks: In The Wild](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks), Wiz Blog, November 23, 2026.

[11] Binance, [Security incident update](https://www.binance.com/square/post/384314395829022), Binance Square, November 3, 2026.

[12] 1Password, [Security incident: root cause and remediation](https://1password.com/blog/security-incident-root-cause-remediation-nov-2026), December 17, 2026; The Register, [1Password to ditch corporate Linux devices after bogus job interview led to breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662), December 18, 2026.

[13] MITRE ATT&CK, [Indirect Prompt Injection (T1698)](https://attack.mitre.org/techniques/T1698/).

[14] OWASP Gen AI Security Project, [LLM01:2026 Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/), [ASI02: Tool Misuse and Exploitation](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/), and [ASI03: Identity and Privilege Abuse](https://genai.owasp.org/agentic-applications-2026/asi03-identity-and-privilege-abuse/).

[15] Norm Hardy, [The Confused Deputy (or why capabilities might have been invented)](https://doi.org/10.1145/54289.871709), *ACM SIGOPS Operating Systems Review*, 22(4), 36–38, October 1988.

[16] 404 Media, [Hackers Simply Asked Meta AI to Give Them Access to High-Profile Instagram Accounts. It Worked](https://404media.co/hackers-simply-asked-meta-ai-to-give-them-access-to-high-profile-instagram-accounts-it-worked), June 2026; TechCrunch, [Hackers hijacked Instagram accounts by tricking Meta AI support chatbot into granting access](https://techcrunch.com/2026/06/01/hackers-hijacked-instagram-accounts-by-tricking-meta-ai-support-chatbot-into-granting-access/), June 1, 2026; Meta Platforms, [data breach notice to the Maine Attorney General](https://www.maine.gov/agviewer/content/ag/985235c7-cb95-4be2-8792-a1252b4f8318/686120c8-63be-4e3c-b7ed-466d65b672f5.html), with the same [notice letter filed in Nebraska](https://www.nebraska.gov/ago/data-breach/documents/dd2321c3-57e4-4ad1-a34a-2659556d7b3b.pdf), June 5, 2026.

[17] Yaara Shriki, [Inside 90 days of attacks on AI infrastructure](https://www.wiz.io/blog/ai-infrastructure-honeypot), Wiz Blog, August 27, 2026.

[18] Ramaswamy Chandramouli and Zack Butcher, [Guidelines for API Protection for Cloud-Native Systems](https://doi.org/10.6028/NIST.SP.800-228-upd1), NIST SP 800-228-upd1, June 2025 (updated March 13, 2026).

[19] Jeremiah Jasmin with Microsoft Security Research, [Critical ASP[.]NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft guidance](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/), Microsoft Security Blog, December 11, 2026.

[20] Swati Khandelwal, [NemesIIS Hackers Use ARTEX AI to Hunt for ASP[.]NET Keys That Could Preserve Post-Patch Access](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html), The Hacker News, December 12, 2026.

[21] M. Jones, A. Nadalin, B. Campbell, J. Bradley, and C. Mortimore, [OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693), RFC 8693, January 2020.

[22] T. Lodderstedt, J. Richer, and B. Campbell, [OAuth 2.0 Rich Authorization Requests](https://www.rfc-editor.org/rfc/rfc9396), RFC 9396, May 2023.

[23] James P. Anderson, [*Computer Security Technology Planning Study*](https://apps.dtic.mil/sti/pdfs/AD0758206.pdf), ESD-TR-73-51, Vols. I–II, U.S. Air Force Electronic Systems Division, October 1972.

[24] Ray Spencer, Stephen Smalley, Peter Loscocco, Mike Hibler, David Andersen, and Jay Lepreau, “[The Flask Security Architecture: System Support for Diverse Security Policies](https://www.usenix.org/legacy/event/sec99/full_papers/spencer/spencer_html/index.html),” *Proceedings of the 8th USENIX Security Symposium*, 123–140, August 1999.

[25] Peter Loscocco and Stephen Smalley, “[Integrating Flexible Support for Security Policies into the Linux Operating System](https://www.usenix.org/legacy/events/usenix01/freenix01/full_papers/loscocco/loscocco_html/index.html),” *Proceedings of the FREENIX Track, 2001 USENIX Annual Technical Conference*, 29–42, June 2001.

[26] Chris Wright, Crispin Cowan, James Morris, Stephen Smalley, and Greg Kroah-Hartman, “[Linux Security Modules: General Security Support for the Linux Kernel](https://www.usenix.org/legacy/event/sec02/full_papers/wright/wright_html/),” *Proceedings of the 11th USENIX Security Symposium*, 17–31, August 2002.

[27] Amy Ralph and Lukas Vrabec, [Layered defense in Red Hat Enterprise Linux](https://developers.redhat.com/articles/2026/12/03/layered-defense-in-red-hat-enterprise-linux), Red Hat Developer, December 3, 2026.

[28] Amy Ralph and Lukas Vrabec, [Layered defense in practice: How to reproduce kernel hardening and attack tests](https://developers.redhat.com/articles/2026/12/09/reproduce-kernel-hardening-and-attack-tests), Red Hat Developer, December 9, 2026.

[29] Android Open Source Project, [Security-Enhanced Linux in Android](https://source.android.com/docs/security/features/selinux).

[30] Robert N. M. Watson, [A Decade of OS Access-Control Extensibility](https://cacm.acm.org/magazines/2013/2/160171-a-decade-of-os-access-control-extensibility/fulltext), *Communications of the ACM*, 56(2), February 2013.

[31] Microsoft, [Mandatory Integrity Control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control), Microsoft Learn.

[32] Tarek Sheasha, [How We Built Safety Into Muse](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse), Meta, September 8, 2026.

[33] NebuSec, [Hacking Muse: Stealing Private Chats Through Browser Use](https://nebusec.ai/research/meta-muse-credential-exposure/) and [Inside Meta Muse: Browser, Sentinel and the Shared-Kernel Boundary](https://nebusec.ai/research/inside-meta-muse/), November 20, 2026.

[34] ZTUnion, [From Complete Mediation to Last-Mile Authorization: A Security Model for Runtime Authority](https://github.com/ztunion/ZAF-Willamette/blob/main/last-mile-authorization.md).

[35] Microsoft, [application: addPassword](https://learn.microsoft.com/en-us/graph/api/application-addpassword), Microsoft Graph API reference.

[36] Refraction Networking, [uTLS: Fork of the Go standard TLS library, providing low-level access to the ClientHello for mimicry purposes](https://github.com/refraction-networking/utls), GitHub.

[37] lexiforest, [curl_cffi: Python binding for curl-impersonate, able to impersonate browsers’ TLS/JA3 and HTTP/2 fingerprints](https://github.com/lexiforest/curl_cffi), GitHub.

[38] ZTUnion, [ZAF-Willamette reference implementation](https://github.com/ztunion/ZAF-Willamette).

[39] Ron Pessner (Microsoft), [Beyond patching: Protecting your business against AI-enabled attacks like ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/), December 11, 2026.

[40] Vipul Ved Prakash, [Security event: Prompt leakage for requests in June and July of 2026](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026), Together AI, November 21, 2026.

[41] Arve Kjoelen, [Forty-four hours: Anatomy of a machine-speed intrusion](https://blog.barracuda.com/2026/11/11/anatomy-of-a-machine-speed-intrusion), Barracuda Blog, November 11, 2026; BleepingComputer, [Barracuda links cloud breach to ARTEX AI-powered cyberattack](https://www.bleepingcomputer.com/news/security/barracuda-links-cloud-breach-to-artex-ai-powered-cyberattack/), November 16, 2026.

[42] Hugging Face, [Security incident disclosure — July 2026](https://huggingface.co/blog/security-incident-july-2026), Hugging Face Blog, July 16, 2026.

[43] Jason Smith (Klue), [An Update on the Recent Klue Security Incident](https://klue.com/blog/an-update-on-recent-klue-security-incident), June 18, 2026; Klue, [CrowdStrike Investigation Summary and Security Improvements](https://klue.com/blog/crowdstrike-investigation-summary-and-security-improvements), July 1, 2026; FINRA, [Cybersecurity Alert: Klue OAuth Breach and Salesforce Data Exfiltration](https://www.finra.org/rules-guidance/guidance/cybersecurity-alert-klue-oauth-breach-and-salesforce-data-exfiltration), 2026.

[44] Google Threat Intelligence Group, [Widespread Data Theft Targets Salesforce Instances via Salesloft Drift](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift), August 26, 2025.

[45] Microsoft Threat Intelligence, [Midnight Blizzard: Guidance for responders on nation-state attack](https://www.microsoft.com/en-us/security/blog/2024/01/25/midnight-blizzard-guidance-for-responders-on-nation-state-attack/), January 25, 2024.

[46] Matthew Prince, John Graham-Cumming, and Grant Bourzikas, [Thanksgiving 2023 security incident](https://blog.cloudflare.com/thanksgiving-2023-security-incident), Cloudflare Blog, February 1, 2024.

[47] GitHub, [Security alert: Attack campaign involving stolen OAuth user tokens issued to two third-party integrators](https://github.blog/news-insights/company-news/security-alert-stolen-oauth-user-tokens/), April 15, 2022.

[48] CrowdStrike, [New Details Emerge on VAPOR PANDA’s Ongoing Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/), December 10, 2026.

---
<br>

© 2026 ZTUnion LLC. All rights reserved.

Contact: info@ztunion.com
