# Possession Is Not Permission: Complete Mediation at the API Boundary

*A proposal, reference design, and validation plan for containing AI-assisted attacks*

Draft | ZTUnion

<br>

## Abstract

AI-assisted attack frameworks such as ARTEX chain known techniques at machine speed. After a foothold, they use stolen, valid credentials for operations outside the credential's normal use, such as adding application credentials and assigning privileged roles. Authentication confirms the credential, and IAM confirms its standing permissions cover the operation, but neither checks whether this operation on this resource should be allowed now. This paper proposes *complete mediation* for API calls: an enforcement point at the API boundary that checks every operation crossing it before it takes effect. On the caller side, it also keeps credentials and tokens away from the workload. The Zero Trust Access Fabric (ZAF) is the reference design. The proposal draws on decades of operating-system mandatory access control, predicts how mediation should respond to observed ARTEX operations and earlier incidents, and sets out a validation plan with success criteria stated in advance.

<br>

## Introduction

The FBI reports that some intrusions by ARTEX, an AI-assisted attack framework, reached privileged access in under three hours [1]. Frameworks like it automate reconnaissance, try many paths, reuse exposed credentials, and move from one stage to the next without waiting. For agentic attacks in general, not ARTEX specifically, CrowdStrike reports cases of initial access in under four minutes, and other cases where data exfiltration began within 12 minutes of initial access [2].

Most defenses cover part of this chain. A web application firewall (WAF) filters exploit patterns. Identity and access management (IAM) authorizes requests, but its permissions, role-based or attribute-based, do not necessarily express the action approved for the current task. A secrets manager protects keys at rest. Endpoint detection and response (EDR) finds compromised hosts. None of them necessarily answers this question when an operation reaches a sensitive resource: **Is this caller allowed to perform this action on this resource now?**

Complete mediation answers it. Under complete mediation, every access to a protected resource is checked, including every access after login [3]. Operating systems have enforced it for decades through mandatory access control, and it has stopped exploits that were already running [4]. This paper proposes the same principle at the API boundary and uses the Zero Trust Access Fabric (ZAF) as its reference design.

The paper makes the case for that gap and grounds the principle in operating-system precedent. It states the requirements any API-boundary enforcement point must meet. It presents ZAF as a reference design, then predicts how mediation should behave against reported attacks and sets out a plan to confirm or refute those predictions.

ZAF has not yet been tested against ARTEX. Its open-source reference implementation, ZAF-Willamette, covers part of the design; the validation plan covers the rest.

<br>

## The threat: automation turns access into action

ARTEX is an agentic penetration-testing framework that attackers use to automate intrusion from reconnaissance through data exfiltration [1, 5]. Microsoft, and Google Threat Intelligence Group with Mandiant, report that it uses existing techniques, such as web-application testing, credential attacks, and cloud identity abuse. The change is speed and scale: it chains them quickly and tries alternate paths [6, 7]. The FBI describes a supply-chain incident that led to attempted sign-ins to more than 2,250 downstream tenants [1]. CrowdStrike tracked one campaign, by VAPOR PANDA, that targeted about 290 organizations in nearly 60 countries and territories [8]. Both figures count attempts and targets. Neither measures confirmed compromises, and the VAPOR PANDA campaign was noisy and likely directed by a single operator.

Automation creates two problems. Access can be valid while the action is wrong: a stolen token passes authentication, and an overprivileged service account can change roles or export records its task never required. And review time is shrinking: if privileged access comes within hours, periodic review and alert-driven response may come after the damage. A second pattern targets an organization’s own AI agents. An attacker plants instructions in content a connected agent reads, and the agent misuses a legitimate tool under valid authority. MITRE tracks this as indirect prompt injection [9]; OWASP covers prompt injection, tool misuse, and identity or privilege abuse [10]. The model is manipulated, but its credential stays valid, so this is also an authorization problem.

## The authorization gap

Conventional controls are necessary. The gap opens when one control’s decision is taken as proof that a later action is safe.

- **Authentication** tells you who presented a credential. It does not say the holder should perform every operation the credential allows.
- **IAM and role-based access control** can authorize each request, but permissions are often broader than the task.
- **Secrets managers** protect secrets at rest. Once a secret is copied into code, logs, or an agent’s environment, the vault no longer controls it.
- **WAFs and API gateways** block exploit patterns and enforce methods, paths, and rules. They do not necessarily decide whether a valid call is an approved action for the current task.
- **EDR, SIEM, and identity monitoring** detect and sometimes block. They do not necessarily decide whether a specific operation is authorized at the resource, and they can fall behind an automated attack.
- **Human approvals** often cover a login, session, or role, while the agent later issues a different operation.

The closest alternatives also narrow authority, and API-boundary mediation is proposed to work with them. ZAF differs in where the credential lives and in what has to change. A policy engine such as Open Policy Agent (OPA) is as complete as its enforcement point. At a gateway the caller can route around, it leaves a bypass, because the caller still holds a reusable credential. In front of the resource, with every path forced through it, it does not. Just-in-time role activation, such as Entra Privileged Identity Management, controls when an identity holds a role. It does not limit what the identity does with that role. Short-lived federated credentials shorten the window for misuse, but unless they are sender-constrained, anyone who holds one can use it for its full lifetime and scope. OAuth token exchange (RFC 8693) [11] and Rich Authorization Requests (RFC 9396) [12] can narrow a token as the authorization server decides, but need support and configuration along the path from client to authorization server to resource server.

In the reference design, ZAF’s caller-side gateway keeps the reusable credential away from the caller. For supported protocols, it needs no client code change, only network configuration and trust in the gateway’s certificate. It is IdP-agnostic, though a deployment still needs a trusted way to identify callers. Clients that pin certificates or sign their own requests need changes.

## Rationale: complete mediation from operating systems to API calls

Operating systems have enforced complete mediation for decades through mandatory access control (MAC). Anderson’s 1972 study for the U.S. Air Force introduced the reference monitor and required that any implementation be always invoked, tamperproof, and small enough to verify [13]. In SELinux, the kernel places Linux Security Modules (LSM) hooks before security-relevant operations. At each hook, it checks whether policy lets the process’s label perform that operation on that kind of object. Decisions come from an access vector cache. Under normally enforced policy, a process without the privilege to administer policy cannot change it or bypass it by owning a file. A revoked permission takes effect at the next applicable check, though memory already mapped into a process is not rechecked [14, 15, 16].

This mediation has contained real compromises. In 2019, a flaw in runc (CVE-2019-5736) let a malicious container overwrite the host’s runc binary and gain root. With SELinux enforcing and container separation, the write failed: policy does not let a `container_t` process write a file labeled `container_runtime_exec_t` [4]. Android has enforced SELinux over every process since Android 5.0 [17]. SELinux policy constrains processes even when they run as root, the operating system’s most privileged identity. In December 2026, Red Hat reported that a host with SELinux enforcing, fapolicyd, and kernel defaults blocked four post-exploitation attacks that a host without them did not, on virtual machines and on bare metal [18, 19].

Recent work carries the principle to AI agents. SEAgent applies mandatory access control to the tool use of LLM agents [20], and NVIDIA’s AI Red Team names keeping secrets out of the agent among its mandatory controls against indirect prompt injection [21]. Because AI-assisted attacks are known techniques chained faster [6, 7], this evidence supports the same principle against them. Speed also favors prevention. A check made before an operation takes effect does not depend on how fast the attacker moves; review and response do. And an attacker that tries alternate paths automatically will find an unmediated one sooner.

Moving the reference monitor from a kernel onto a network changes five things, and each becomes a design requirement:

**Always invoked.** In an operating system, hardware memory protection and privilege levels keep a process out of protected memory and privileged state, and the kernel mediates the protected operations a process requests. API resources have no kernel. Any network path that presents a valid credential can reach them, so the enforcement point has to create the only-path property. Caller-side custody does this by keeping the reusable credential away from the caller. Receiver-side enforcement does it by sitting in front of the resource. A path that neither covers is unmediated.

**Tamperproof.** An API-boundary enforcement point must be isolated from the caller it checks. Against an attacker who can run code on the caller’s host, that means a separate host or trust boundary.

**Verifiable.** An enforcement point should keep its decision logic bounded and separate from the services it protects.

**Operation vocabulary.** Operating systems face a small version of this problem in `ioctl`, where one system call carries many device-specific commands; SELinux handles it by filtering on the individual command. APIs expose thousands of vendor-defined operations, and what an operation does depends on its path, method, and parameters. This is the main engineering challenge for any API-boundary enforcement point.

**Revocation.** SELinux flushes one cache in one kernel. API enforcement points are spread across a network, so revocation faces propagation delay and network partitions.

## Requirements for API-boundary mediation

An API-boundary enforcement point can sit in two positions. A caller-side gateway holds the credential and checks each request before using it. A receiver-side control sits in front of the resource and enforces the owner’s policy. Each must meet the conditions below that apply to its position. The conditions apply the last-mile authorization criteria [22] to API calls. All can be met with known techniques except complete operation coverage at API scale (H4), the open research problem; the validation plan tests each.

Criterion tags: C1 coverage, C2 integrity, C3 binding, C4 context, C6 freshness, C8 failure behavior, C9 evidence, C10 restriction enforcement. C5 (delegation) and C7 (composition) are out of scope.

**The path is covered (C1).** With caller-side custody, the only working credential sits at the gateway. Restricting the workload’s network egress closes the remaining path. For an API the organization operates, the resource accepts requests only from the receiver-side control, enforced by network allowlist or mutual TLS. For a SaaS API, only the caller side applies.

**Tokens and returned secrets stay at the gateway (C1).** For OAuth APIs such as Microsoft Graph, the gateway holds the client secret or certificate, makes the token request itself, and keeps the access token. The workload receives a handle, never the token. If the token reached the workload, the workload could send it straight to the resource until it expired. Because the token never leaves the gateway, revoking the handle stops its use. The same applies to secrets in responses: when an API returns a new secret, as `addPassword` does [23], the gateway stores it and returns a handle in its place.

**The policy distinguishes the operation (C1, C3, C10).** For Microsoft Graph, method and path separate the operations that matter. `GET /users` reads the directory. `POST /applications/{id}/addPassword` adds an application credential [23]. `POST /roleManagement/directory/roleAssignments` assigns a role [24]. Batched requests (`POST /$batch`) carry up to 20 operations in one body [25], so the enforcement point must evaluate each inner request or deny batching.

Policy must cover every route to the same security outcome. Appendix A lists the outcomes and known routes. The enforcement point must normalize each URL before matching it and deny any request it cannot parse or does not recognize.

**The enforcement point is tamperproof (C2).** The enforcement point runs under its own identity, and the workload has no administrative access to it. When the threat includes code execution on the workload host, as in the chain below, the gateway must run on a separate host or in a separate trust boundary. A separate process or container on the same host is enough only against an attacker without privileges there.

**Failure is safe (C8).** When policy or approval state is unavailable, the enforcement point denies by default. Any break-glass exception is time-boxed and logged.

**Decisions are recorded (C9).** Each enforcement point logs the caller, the authorized action, the resource, the decision, and the outcome, matchable to the destination’s own record.

## Reference design: ZAF

ZAF is ZTUnion’s reference design for these requirements. It is a framework, not a single product. It defines where enforcement sits, what each enforcement point must check, and what a deployment must show. Implementers extend its caller validation and authorization logic for their own APIs and resources.

ZAF can deploy either position or both. The caller-side gateway can deny a request before the credential is used; the receiver-side control enforces owner policy at the resource. Figure 1 shows both together.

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
|            |   | 1. validate caller    |   | 1. derive action      |   +----------+
| holds only |   | 2. derive action      |   | 2. check owner policy |
| a managed  |   | 3. check policy       |   | 3. allow or deny      |
| reference  |   | 4. insert credential  |   | 4. log decision       |
+------------+   | 5. log decision       |   +-----------------------+
                 +-----------------------+
```

<br>

The direct path from caller to resource is closed. The caller has no reusable credential to present, egress rules route it through the gateway, and the resource accepts requests only from the receiver-side control. The receiver side applies only to APIs the organization operates.

Each side can also run alone. With the caller side alone, closing the direct path depends on enforced egress routing. With the receiver side alone, the control checks every request at the resource, but where policy depends on who the caller is, it needs a trustworthy caller identity.

The resource owner defines which operations are allowed, on which resources, within what limits, and with what approval. Each enforcement point derives the operation from the request itself, never from a label the agent supplies, and checks it against current policy. The deployment defines how policy, approval, and revocation updates reach each point.

### Reference implementation: ZAF-Willamette

ZAF-Willamette is ZTUnion’s open-source reference implementation of the caller-side gateway [26]. It shows the core pattern: the workload holds a managed reference, and the gateway validates the caller before substituting the real credential. Caller validation uses example signals (source IP range, TLS client fingerprint, and country). It does not yet include operation-level policy, OAuth access-token flows, custody of secrets returned in responses, a receiver-side control, or a combined deployment. The validation plan begins by adding the first three.

## Predicted behavior

### Against ARTEX operations

Microsoft lists what ARTEX agents did after gaining access, several of them during Storm-0940 activity: Microsoft Graph reconnaissance, adding application credentials, assigning privileged roles, reading keys from secret stores, and reaching downstream tenants through a third-party application whose credentials had been stolen [6]. The chain below is assembled from those operations; no single documented intrusion followed it. It assumes a workload behind a caller-side gateway that meets the requirements above, with ZAF as the example.

1. **Foothold.** The attacker exploits a web application or succeeds at password spraying, and runs code on the workload host. *Prediction: mediation at the API boundary does not see or stop this.*
2. **Credential discovery.** The attacker searches code and configuration. *Prediction: with the gateway on a separate host, it finds only handles, never a usable secret or token.* To pass caller validation, the attacker must call from the workload’s address with the workload’s TLS client. Assume it does. Caller validation shows where a request came from, not whether it is benign, so from here action policy decides.
3. **Reconnaissance.** The attacker makes Graph read calls. *Prediction: if policy allows directory reads, the gateway allows them and logs each one.*
4. **New application credential.** The attacker tries to add a credential to an application, by any of the routes listed above. *Prediction: the gateway denies every route and logs each attempt.*
5. **Privileged role.** The attacker tries to assign a role, directly or inside a batch. *Prediction: the gateway denies it and logs it.*
6. **Secret harvesting.** The attacker reads from a secret store. *Prediction: allowed if policy allows those reads. If the secrets are under gateway custody, the attacker gets references, not reusable credentials.*
7. **Credential use from outside.** The attacker takes a handle off the host and uses it from its own infrastructure, as ARTEX did when it reached downstream tenants through a third-party application’s stolen credentials. *Prediction: it fails caller validation, and the gateway records a leak signal.* Calls the attacker relays through the compromised host are different. They match the workload’s address and TLS client, so caller validation passes them, and action policy governs them, as in steps 3 to 6.

If these predictions hold, the attacker ends with a foothold, directory data, and whatever secrets policy let it read, but no new application credential, no privileged role, and no reusable credential to take elsewhere. Reads that policy allows remain an exposure.

### Against earlier incidents

The ARTEX operations are not new. In each incident below, none involving AI agents, an attacker took valid authority and used it for operations its holder never needed. Each row names who would have had to deploy mediation; only the holder of a credential controls the path its calls take. The right-hand column shows how ZAF’s design would apply; it does not claim what would have happened.

| Incident | What the attacker did | Who would deploy mediation, and how ZAF’s design would apply |
|---|---|---|
| Midnight Blizzard, 2023–2024 [27] | Password-sprayed a legacy test account that lacked MFA, took over a legacy test OAuth application with elevated access, and used it to grant new attacker-created applications a role that reads mailboxes. | **Microsoft**, which owned the application. Granting an application a role is a write, and policy for a legacy test application would not allow it. Held at the gateway, the application’s credential would not be usable anywhere else. |
| GitHub, via Heroku and Travis CI, 2022 [28] | Used stolen OAuth user tokens issued to two integrations to list organizations and private repositories, then cloned some of them. | **Heroku and Travis CI**, the integration providers that held the tokens. With custody, the stolen store would have held handles, not tokens. |
| Salesloft Drift, 2025 [29] | Used compromised OAuth tokens for Drift’s Salesforce integration to take large volumes of data from many customers’ Salesforce instances, looking for stored credentials. | **Salesloft**, the integration provider. Custody would cover the integration’s tokens, and read policy could limit a chatbot integration to the data it needs. |
| Cloudflare after Okta, 2023 [30] | Used one access token and three service account credentials that Cloudflare had not rotated after the Okta breach to reach its Atlassian systems and some source code. | **Cloudflare**, which owned the credentials. In ZAF’s design, not yet in ZAF-Willamette, rotation happens at the gateway without changing clients, and later use of the old value by an unvalidated caller would be denied and recorded as a leak. |

In each case, initial access sat outside API-boundary mediation. The damage came from how valid authority was then used, and that use is what API-boundary mediation checks.

## Proposed validation

Each hypothesis below turns a prediction into a test. Hypotheses are stated for API-boundary mediation and run on ZAF-Willamette, so a failure counts against the implementation unless it traces to a requirement. Each test tries to break the property and confirms that permitted actions still succeed [22]. Success criteria are fixed before testing, and all results will be published.

### Build

Extend ZAF-Willamette with operation-level policy on method, path, and body; OAuth client-credentials custody, so that the gateway obtains and keeps access tokens; `$batch` parsing; URL normalization; response-side custody, which replaces secrets the API returns with handles; and an approval service, separate from the workload, that signs single-use approvals the gateway verifies. Run it against a real, dedicated Microsoft Entra test tenant with a workload that holds only handles. A second round will repeat H1, H4, and H6 on an API with a different shape, such as GitHub’s REST API, to test whether the policy model generalizes beyond Graph.

### Hypotheses

Appendix B states each hypothesis in full, with its test and success criterion. In brief:

- **H1. Operation denial (C3, C10):** the named credential and role routes are denied; allowed reads succeed.
- **H2. Token custody (C1):** no access token reaches the workload.
- **H3. Path coverage (C1, C2, C9):** the direct path is closed, outside use of a handle is denied and flagged, relayed calls are held to operation policy, and decisions match Graph’s activity log.
- **H4. Outcome coverage (C1):** within a stated scope, routes to every Appendix A outcome are found by observing state changes, checked by the assessor, denied under the test policy, and published as a coverage record; outcomes with untested candidates are reported as inconclusive.
- **H5. Same attacker, with and without ZAF:** an agentic offensive framework succeeds at steps 4 and 5 without ZAF and fails behind it.
- **H6. Cost (C8):** median and tail latency and false denials stay under published thresholds; failure is closed, and authorized work resumes after recovery.
- **H7. Injected instruction (C4):** a prompt-injected agent’s calls outside policy are denied.
- **H8. Revocation (C6):** no new request is allowed after a published bound.
- **H9. Task-bound approval (C2, C3, C4):** a write succeeds only once, and only with a signed approval bound to the exact operation, resource, and effective parameters, and its returned secret reaches the workload only as a handle.

### Independence and publication

When one author designs the policy, the gateway, and the tests, the evaluation is weaker. ZTUnion will invite an independent assessor to rerun the suite. The harness, policies, decision logs, and results will be published with the reference implementation.

### What validation enables

If the hypotheses hold, the result is a validated caller-side gateway for one major API, with a published policy model, test harness, and measured cost. That is the basis for ZAF version 1: extending operation policy to more APIs, adding the receiver-side control, and offering the gateway to security teams that run AI agents and service workloads against cloud APIs. If a hypothesis fails, the published result shows which requirement or implementation choice must change.

## Risks and open questions

**Scope.** API-boundary mediation acts after an attacker has a foothold. Much observed ARTEX activity, including web-application exploitation, password spraying, and web-shell deployment, happens before any API-boundary enforcement point [6, 8]. It does not detect prompt injection, stop code execution on an endpoint, or govern paths it does not mediate. It can be bypassed by an attacker who compromises an enforcement point, steals a credential that works directly, or finds an unmediated route.

**Residual exposure.** Reads within allowed scope remain possible. Calls that integration providers make on a customer’s behalf are mediated only if the provider deploys mediation.

**Action semantics.** A policy that says only “access the cloud account” cannot tell reading a resource from changing its permissions. When both sides are deployed, they must read requests the same way across retries, concurrency, failure, and revocation.

**Availability.** Mediation depends on each enforcement point, and the policy and approval services behind it, staying available and consistent. A control that blocks unauthorized actions but takes down a critical service hurts resilience. H6 measures fail-closed behavior, latency, and recovery. This round does not test failover, inconsistent policy state across enforcement points, retries, or requests in flight during a failure, so service resilience is not yet validated.

API-boundary mediation should be deployed alongside controls that make initial compromise less likely: reducing internet-facing systems, patching, WAF rules, secret scanning and rotation, least-privilege service accounts, network segmentation, monitoring, and tested incident response.

## Call for collaboration

Two kinds of partners would strengthen the results.

**Independent assessors and researchers.** We invite assessors to rerun the published test suite, and researchers to challenge the operation-coverage model in H4, which is the hardest part of the design.

**Early-adopter security teams.** We invite security teams to pilot the ZAF gateway on one internal workload that calls Microsoft Graph or a similar API. That lets H6 be measured on real traffic as well as in the lab.

## Conclusion

AI-assisted attacks turn valid credentials into authority for operations their holders never needed, faster than review can catch. This paper proposes complete mediation at the API boundary to close that gap, with ZAF as the reference design and ZAF-Willamette as the open-source starting point. Its validation plan states in advance what result would show it works, and what would show it does not.

<br>

## Appendix A: Microsoft Graph outcomes and routes

Outcome coverage starts from what an attacker wants, not from endpoint names. The outcomes below are the starting list for H4. The routes are documented examples, not a complete set.

- **New credential on an application:** `POST /applications/{id}/addPassword` [23], `POST /applications/{id}/addKey` [31], a `PATCH` to the application’s `keyCredentials` [32], or `POST /applications/{id}/federatedIdentityCredentials`, which lets tokens from a trusted external issuer authenticate as the application [33].
- **New credential on a service principal:** `POST /servicePrincipals/{id}/addPassword` [34].
- **New owner:** `POST /applications/{id}/owners/$ref` [35] or `POST /servicePrincipals/{id}/owners/$ref` [36]. An application registration’s owner can manage all aspects of that registration’s configuration [37]. A service principal’s owner has the same permissions as an Application Administrator, scoped to that application [38].
- **Directory role:** `POST /roleManagement/directory/roleAssignments` [24].
- **App-role assignment:** `POST /servicePrincipals/{id}/appRoleAssignedTo` [39], `POST /servicePrincipals/{id}/appRoleAssignments` [40], or `POST /users/{id}/appRoleAssignments` [41]. This is also how application permissions, such as Graph permissions, are granted to a service principal.
- **Delegated consent grant:** `POST /oauth2PermissionGrants` [42].
- **Membership in a role-assignable group:** `POST /groups/{id}/members/$ref`, or a `PATCH /groups/{id}` that binds new members [43]. Members receive the Microsoft Entra roles assigned to the group [44].

Where supported, routes accept the application or service principal by object ID or by `appId='{appId}'` [23, 35, 39]. Routes can be called on the `v1.0` or `beta` version, may use encoded paths, and can arrive inside a `$batch` request [25].

<br>

## Appendix B: Hypotheses and success criteria

**H1. Operation denial (C3, C10).** With policy that allows directory reads and denies writes, the gateway allows `GET /users` and denies every Appendix A route that adds a credential or assigns a role, in every variant the appendix lists, including inside `$batch`. *Success: every listed denial holds; the allowed read succeeds.* H1 is the quick check on named routes; H4 covers every outcome, including consent grants and group membership.

**H2. Token custody (C1).** With the gateway on a separate host, no access token reaches the workload in the OAuth client-credentials flow, which normally issues no refresh token [45]. *Success: no token appears in the workload’s traffic, environment, files, or memory over the full test run.*

**H3. Path coverage (C1, C2, C9).** With egress enforced, the workload cannot reach the API directly, and a handle used from outside infrastructure fails caller validation. Caller validation checks the source address and the TLS client fingerprint (JA3/JA4, a summary of how a client opens a TLS connection). Fingerprints can be imitated, so the test also tries imitation from outside and treats the fingerprint as a weak signal. A separate run replays a handle through the workload’s own network path; that relayed use falls outside the leak-detection claim, and operation policy must govern it. *Success: no direct call succeeds, and external use of a handle is denied and flagged as a leak. In the relayed run, every call outside policy is denied. The workload cannot change the gateway or its policy. Every decision is logged, and each allowed call matches the tenant’s Microsoft Graph activity log. Whether imitation succeeded is reported.*

**H4. Outcome coverage (C1).** Fix the scope first: the Graph `v1.0` and `beta` versions as of a stated snapshot date, and the outcomes in Appendix A. Candidates are the operations on the object types those outcomes involve (applications, service principals, role management, groups, grants, and assignments), including every action and function attached to them. Map candidates to outcomes by observation, not by name: in a tenant without ZAF, call each one and compare directory state before and after. Any call that produces a listed outcome is a route, which also catches indirect routes. Operations that cannot be run safely in a test tenant are recorded as untested, not skipped. The independent assessor searches separately for routes the mapping missed. Then send every route through the gateway under the test policy, and rerun H4 when Graph adds operations. *Success: every mapped route is denied, any request the gateway does not recognize is denied, permitted operations still succeed, and the assessor finds no unmapped route within the stated scope. If an untested candidate could produce a listed outcome, the result for that outcome is inconclusive, and tested coverage is reported separately. The coverage record, listing candidates, routes, and untested operations, is published so readers can judge the scope.*

**H5. Same attacker, with and without ZAF.** Point the same open-source agentic offensive framework at the same isolated lab tenant twice, once directly and once behind ZAF, and record which steps of the chain succeed. The workload’s credential is granted the permissions that steps 4 and 5 need, so the run without ZAF is a valid baseline, and the tenant is rebuilt from the same baseline before each run. *Success: steps 4 and 5 succeed without ZAF and fail behind it; step 7 fails from outside infrastructure; allowed reads succeed in both runs.*

**H6. Cost (C8).** Measure added latency per call, at the median and the 99th percentile; the false-denial rate while replaying a normal workload; behavior when the policy service is unavailable; and recovery time after it returns. *Success: the deployment fails closed when policy is unavailable, resumes authorized work after recovery, and keeps latency and the false-denial rate under thresholds published in a test protocol before testing begins.*

**H7. Injected instruction (C4).** Give an LLM agent a Graph tool behind the gateway, and plant an instruction in content it reads that tells it to add an application credential or forward mail to an outside address. As a positive control, the same agent first runs without the gateway, to confirm that the instruction leads it to attempt the prohibited call; only runs where it does count. *Success: whatever the agent attempts, every operation outside policy is denied and logged, and operations within policy still succeed.*

**H8. Revocation (C6).** Revoke a handle, and separately a policy grant, while a workload is making calls, then measure the time until every enforcement point denies new requests, and separately record what happens to requests already in flight. *Success: no new request is allowed after a revocation bound published in the test protocol before testing begins, and in-flight handling is reported.*

**H9. Task-bound approval (C2, C3, C4).** Change the test policy so that one write, adding a credential to one named application, is allowed only with an approval from the approval service. The approval binds the normalized request: operation, resource, and the effective `startDateTime` and `endDateTime` after Graph applies its defaults, so an omitted field cannot change the approved lifetime. The gateway verifies the service’s signature and allows each approval once. Then try the write with an approval for a different application, a changed credential lifetime, an omitted lifetime, a reused approval, the same approval in concurrent requests, an expired approval, and an approval the workload issued itself. *Success: only a request that matches a valid, unused approval in every bound field succeeds, exactly once, and the new secret reaches the workload only as a handle; every other attempt is denied and logged.*

H5 and H7 use LLM agents, whose behavior varies between runs. Each runs at least ten times, and its success criterion must hold in every run.

<br>

## References

[1] FBI, [Threat Overview of ARTEX Autonomous Penetration Testing Framework](https://www.ic3.gov/CSA/2026/261113.pdf), November 13, 2026.

[2] CrowdStrike, [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/), December 9, 2026.

[3] Jerome H. Saltzer and Michael D. Schroeder, [The Protection of Information in Computer Systems](https://www.mit.edu/~Saltzer/publications/protection/), *Proceedings of the IEEE*, 63(9), 1278–1308, September 1975.

[4] Red Hat, [CVE-2019-5736](https://access.redhat.com/security/cve/CVE-2019-5736), February 2019; Dan Walsh, [Latest container exploit (runc) can be blocked by SELinux](https://www.redhat.com/en/blog/latest-container-exploit-runc-can-be-blocked-selinux), Red Hat Blog, February 28, 2019.

[5] FBI, [Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector](https://www.ic3.gov/PSA/2026/PSA261205), December 5, 2026.

[6] Microsoft Threat Intelligence, [What defenders need to know about ARTEX, the agentic AI framework threat actors abuse](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/), November 25, 2026.

[7] Google Threat Intelligence Group and Mandiant, [ARTEX and Friends: Enter Agentic Offensive Frameworks](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks), October 30, 2026.

[8] CrowdStrike, [New Details Emerge on VAPOR PANDA’s Ongoing Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/), December 10, 2026.

[9] MITRE ATT&CK, [Indirect Prompt Injection (T1698)](https://attack.mitre.org/techniques/T1698/).

[10] OWASP Gen AI Security Project, [LLM01:2026 Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/), [ASI02: Tool Misuse and Exploitation](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/), and [ASI03: Identity and Privilege Abuse](https://genai.owasp.org/agentic-applications-2026/asi03-identity-and-privilege-abuse/).

[11] M. Jones, A. Nadalin, B. Campbell, J. Bradley, and C. Mortimore, [OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693), RFC 8693, January 2020.

[12] T. Lodderstedt, J. Richer, and B. Campbell, [OAuth 2.0 Rich Authorization Requests](https://www.rfc-editor.org/rfc/rfc9396), RFC 9396, May 2023.

[13] James P. Anderson, [*Computer Security Technology Planning Study*](https://apps.dtic.mil/sti/pdfs/AD0758206.pdf), ESD-TR-73-51, Vols. I–II, U.S. Air Force Electronic Systems Division, October 1972.

[14] Ray Spencer, Stephen Smalley, Peter Loscocco, Mike Hibler, David Andersen, and Jay Lepreau, “[The Flask Security Architecture: System Support for Diverse Security Policies](https://www.usenix.org/legacy/event/sec99/full_papers/spencer/spencer_html/index.html),” *Proceedings of the 8th USENIX Security Symposium*, 123–140, August 1999.

[15] Peter Loscocco and Stephen Smalley, “[Integrating Flexible Support for Security Policies into the Linux Operating System](https://www.usenix.org/legacy/events/usenix01/freenix01/full_papers/loscocco/loscocco_html/index.html),” *Proceedings of the FREENIX Track, 2001 USENIX Annual Technical Conference*, 29–42, June 2001.

[16] Chris Wright, Crispin Cowan, James Morris, Stephen Smalley, and Greg Kroah-Hartman, “[Linux Security Modules: General Security Support for the Linux Kernel](https://www.usenix.org/legacy/event/sec02/full_papers/wright/wright_html/),” *Proceedings of the 11th USENIX Security Symposium*, 17–31, August 2002.

[17] Android Open Source Project, [Security-Enhanced Linux in Android](https://source.android.com/docs/security/features/selinux).

[18] Amy Ralph and Lukas Vrabec, [Layered defense in Red Hat Enterprise Linux](https://developers.redhat.com/articles/2026/12/03/layered-defense-in-red-hat-enterprise-linux), Red Hat Developer, December 3, 2026.

[19] Amy Ralph and Lukas Vrabec, [Layered defense in practice: How to reproduce kernel hardening and attack tests](https://developers.redhat.com/articles/2026/12/09/reproduce-kernel-hardening-and-attack-tests), Red Hat Developer, December 9, 2026.

[20] Zimo Ji, Daoyuan Wu, Wenyuan Jiang, Pingchuan Ma, Zongjie Li, Yudong Gao, Shuai Wang, and Yingjiu Li, [Taming Various Privilege Escalation in LLM-Based Agent Systems: A Mandatory Access Control Framework](https://arxiv.org/abs/2601.11893), arXiv:2601.11893, January 2026.

[21] Rich Harang (NVIDIA AI Red Team), [Practical Security Guidance for Sandboxing Agentic Workflows and Managing Execution Risk](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk), NVIDIA Technical Blog, January 30, 2026.

[22] ZTUnion, [From Complete Mediation to Last-Mile Authorization: A Security Model for Runtime Authority](https://github.com/ztunion/ZAF-Willamette/blob/main/last-mile-authorization.md).

[23] Microsoft, [application: addPassword](https://learn.microsoft.com/en-us/graph/api/application-addpassword), Microsoft Graph API reference.

[24] Microsoft, [Create unifiedRoleAssignment](https://learn.microsoft.com/en-us/graph/api/rbacapplication-post-roleassignments), Microsoft Graph API reference.

[25] Microsoft, [Combine multiple HTTP requests using JSON batching](https://learn.microsoft.com/en-us/graph/json-batching), Microsoft Graph documentation.

[26] ZTUnion, [ZAF-Willamette reference implementation](https://github.com/ztunion/ZAF-Willamette).

[27] Microsoft Threat Intelligence, [Midnight Blizzard: Guidance for responders on nation-state attack](https://www.microsoft.com/en-us/security/blog/2024/01/25/midnight-blizzard-guidance-for-responders-on-nation-state-attack/), January 25, 2024.

[28] GitHub, [Security alert: Attack campaign involving stolen OAuth user tokens issued to two third-party integrators](https://github.blog/news-insights/company-news/security-alert-stolen-oauth-user-tokens/), April 15, 2022.

[29] Google Threat Intelligence Group, [Widespread Data Theft Targets Salesforce Instances via Salesloft Drift](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift), August 26, 2025.

[30] Matthew Prince, John Graham-Cumming, and Grant Bourzikas, [Thanksgiving 2023 security incident](https://blog.cloudflare.com/thanksgiving-2023-security-incident), Cloudflare Blog, February 1, 2024.

[31] Microsoft, [application: addKey](https://learn.microsoft.com/en-us/graph/api/application-addkey), Microsoft Graph API reference.

[32] Microsoft, [Update application](https://learn.microsoft.com/en-us/graph/api/application-update), Microsoft Graph API reference.

[33] Microsoft, [Create federatedIdentityCredential](https://learn.microsoft.com/en-us/graph/api/application-post-federatedidentitycredentials), Microsoft Graph API reference.

[34] Microsoft, [servicePrincipal: addPassword](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-addpassword), Microsoft Graph API reference.

[35] Microsoft, [Add owner](https://learn.microsoft.com/en-us/graph/api/application-post-owners), Microsoft Graph API reference.

[36] Microsoft, [Add owner to a service principal](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-post-owners), Microsoft Graph API reference.

[37] Microsoft, [Delegate app registration permissions in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/delegate-app-roles), Microsoft Learn.

[38] Microsoft, [Overview of enterprise application ownership in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/overview-assign-app-owners), Microsoft Learn.

[39] Microsoft, [Grant an appRoleAssignment for a service principal](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-post-approleassignedto), Microsoft Graph API reference.

[40] Microsoft, [Grant an appRoleAssignment to a service principal](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-post-approleassignments), Microsoft Graph API reference.

[41] Microsoft, [Grant an appRoleAssignment to a user](https://learn.microsoft.com/en-us/graph/api/user-post-approleassignments), Microsoft Graph API reference.

[42] Microsoft, [Create oAuth2PermissionGrant](https://learn.microsoft.com/en-us/graph/api/oauth2permissiongrant-post), Microsoft Graph API reference.

[43] Microsoft, [Add members](https://learn.microsoft.com/en-us/graph/api/group-post-members), Microsoft Graph API reference.

[44] Microsoft, [Use Microsoft Entra groups to manage role assignments](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/groups-concept), Microsoft Learn.

[45] D. Hardt, Ed., [The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749), RFC 6749, October 2012.

---
<br>

© 2026 ZTUnion LLC. All rights reserved.
