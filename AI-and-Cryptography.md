# AI and Cryptography

*Current research, applications, and the December 2026 disclosures*

December 30, 2026 · ZTUnion
<br>
<br>

## Executive summary

Prompted by recent cryptographic discoveries and government guidance, this paper reviews how AI is changing cryptography and how cryptography protects AI, and closes with immediate steps for security teams.

AI now helps find weaknesses in cryptographic algorithms and their implementations, check security proofs and code, and locate cryptography that has to be replaced. Cryptography in turn protects the hardware, software, network, and identity stack that AI shares with conventional systems. It secures boot chains; verifies evidence about the hardware and software in use; signs applications, models, and data provenance; encrypts data at rest and in transit; and authenticates users, devices, and agents. If the underlying algorithms are weakened, so is the security of both.

So far, no published AI result breaks a deployed standard's mathematics at its full parameters, and the labs' findings remain unpublished (see the table below). AI is also helping find implementation flaws and side-channel leaks.

The main defenses are visibility, crypto agility, and resilience. Visibility means knowing where each algorithm and key is used, for example through a cryptographic bill of materials (CBOM). Agility means being able to replace algorithms as evidence changes. Resilience means limiting the damage a cryptographic failure does: protecting the most valuable keys and credentials through independent controls, and being able to recover and rebuild trust.

## What the December disclosures tell us

**Much of the immediate tier reflects weaknesses that were already known.** Legacy DSA parameters and IKE group 22 have long offered strength below modern requirements, and RFC 8247 marked groups 23 and 24 SHOULD NOT in 2017.\[84\] Published classical cryptanalysis had already cut BN254's estimated strength, and the Ethereum Foundation called that curve insecure against classical attackers on December 6.\[68\] The December 30 guidance calls for immediate mitigation of these categories and accelerated migration away from P-256 and Ed25519.\[80\] Whether the new findings also bear on the immediate-tier categories has not been disclosed.

**Eight years disappeared without published attack details.** P-256's retirement under NIST's schedule moved from 2035 to 2027, and browsers set a March 2027 deadline for certificate-authority keys.\[79\]\[14\] NIST cites quantum progress, the frontier-lab findings, and Executive Order 14412 together, and the agencies published no attack method, cost, or revised strength estimate. Organizations are acting on guidance whose cryptanalytic basis they cannot check.

**One unconfirmed hypothesis fits the choice of P-384.** Published estimates for recovering a 256-bit elliptic-curve key range from $12 million to $860 billion, all resting on an unconfirmed attack of roughly 2^85 operations; the spread reflects which operation is being priced and on what hardware, not different attacks.\[85\] If such an attack scaled with the cube root of the group order, P-384 would retain about 128 bits, the conventional strength of P-256. That is consistent with the migration guidance. It does not establish that the attack exists, or that it is why P-384 was spared.

**Verification is becoming the bottleneck.** In August a claimed polynomial-time quantum algorithm for a mathematical problem related to lattice cryptography was refuted twelve days after it was submitted, with Lean code released for public checking.\[86\]\[87\] The December findings driving policy are not available for independent public verification. AI is accelerating discovery faster than it is accelerating confidence.

**ML-DSA deserves a closer look.** Its parameters satisfy the modulus requirement in Kim's December result when only the scheme's own small error is counted. Treating the discarded low bits of its public key as additional error raises the calculated requirement by roughly four orders of magnitude, past ML-DSA's modulus.\[82\]\[88\] Whether the attack can be adapted to that public-key structure and to a secret of several polynomials is an open question, and no practical attack on ML-DSA has been shown.

## What happened

These events, from November 29 to December 30, 2026, prompted this paper. The timeline will be updated as details of the disclosures are released.

Unofficial posts and press reports added rumors and conflicting readings. Several companies moved up their own post-quantum deadlines.\[16\]\[17\] U.S. government deadlines changed on December 30. UK deadlines have not.\[79\]\[10\]

* December 30:  
  * ODNI, ONCD, NSA, CISA, and NIST named the algorithms to prioritize for post-quantum migration. DSA, deprecated Diffie-Hellman groups, and pairing-based curves go in an immediate-mitigation tier. Prime-field curves other than P-384 and P-521 go in a transition-quickly tier. The statement says the government's assessment has not changed since December 2. It gives no attack cost and no loss of strength.\[80\]

  * NIST published revised transition timelines superseding SP 800-131A and IR 8547. Elliptic curves below 384 bits, including P-256 and Ed25519, are deprecated now and disallowed after December 31, 2027, except for verifying old signatures and recomputing keys. RSA and curves of P-384 and above are deprecated after 2028 and planned to be disallowed after 2032. A disallowed algorithm may remain one component of an approved hybrid. NIST restated confidence in its post-quantum standards.\[79\]

* December 16: Kim posted a second paper dropping the smoothness condition, covering every cyclotomic field, subject to the attack's other requirements. He revised it on December 19.\[82\]

* December 11: Google clarified that Chrome's change does not apply to locally trusted private PKIs.\[14\]

* December 10:  
  * Mozilla said Firefox will stop trusting P-256 intermediate and root certificates from March 15, 2027, and aims to support Merkle Tree Certificates in early 2027.\[72\]

  * Apple barred new P-256 subordinate CAs immediately, bars P-256 signing of subscriber certificates from January 15, and blocks P-256 CA certificates for every trust purpose from March 15, 2027.\[73\]

* December 8: Anthropic barred all customers from using Claude to develop new or improved attacks on widely used cryptography.\[71\]

* December 6:  
  * The Ethereum Foundation said BN254, a pairing-friendly elliptic curve used in zero-knowledge proofs, should be treated as insecure, including against classical attackers. It did not describe the attack or say who found it. Ethereum's base layer is not affected, but privacy applications such as Tornado Cash are.\[68\]

  * Reuters reported, citing unnamed sources, that Google, OpenAI, and Anthropic had paused AI-powered cryptography research at the NSA's request. It said the NSA was weighing restrictions, such as security clearances for that work.\[70\]

* December 5: Anthropic and OpenAI said their researchers had separately found the weaknesses while testing unreleased models; these are unrelated to Anthropic's lattice papers. Neither company has named the affected algorithms or published details. The companies say the weaknesses lie in the underlying mathematics and do not affect NIST's post-quantum standards.\[16\]

* December 4:  
  * Microsoft Edge announced plans to distrust certificate-authority keys on P-256 from March 15, 2027, and is working toward post-quantum Merkle Tree Certificates for early 2027.\[15\] Microsoft also said Windows will stop trusting P-256 root certificates from February 23, 2027.\[69\]

  * Jaehyung Kim extended Anthropic's lattice algorithm to cyclotomic subfields whose degree is smooth.\[81\]

* December 3:  
  * NIST said it remains confident in its post-quantum standards and will issue a revised, more aggressive deprecation timeline. Its existing schedule is IR 8547, published in October.\[12\]\[27\]

  * Mozilla, not told the details, said it understands the disclosures to be a substantial advance in classical cryptanalysis of at least one widely deployed public-key system. It said Firefox will prefer P-384 when hybrid key exchange is unavailable.\[13\]

  * Chrome announced plans to distrust certificate-authority keys on P-256 from March 15, 2027.\[14\]

* December 2:  
  * Citing discoveries privately disclosed by frontier AI labs, the NSA told national security systems to speed up the move to post-quantum cryptography. It called the discoveries, alongside quantum computing, "a significant threat to cryptographic systems protecting sensitive information." But it set no new deadline.\[6\]

  * Some cryptographers read the NSA guidance as pointing to 256-bit elliptic curves such as P-256;\[7\] others say it may simply restate existing policy.\[8\]

  * In a joint statement, U.S. agencies, including the NSA, assessed that the discoveries do not present an immediate and widespread threat to cryptography in current use.\[9\]

  * The NCSC said the NSA advisory reinforced its advice that organizations with high-value data or critical systems complete the highest-priority migration actions by January 1, 2031.\[10\]

  * Eight technology companies, including Amazon, Apple, Google, and Microsoft, issued a joint statement late that day backing the NSA's call.\[11\]

* December 1: The UK's National Cyber Security Centre (NCSC) said the lattice research does not threaten ML-KEM and ML-DSA as standardized and deployed. Its migration advice is unchanged.\[5\]

* November 30:  
  * Germany's Federal Office for Information Security (BSI) said its cryptography experts were reviewing the RSA-2048 claims.\[2\]

  * The Guardian reported that Anthropic was expected to announce a way to break ML-KEM.\[3\]

  * Later that day, Anthropic released a theoretical quantum attack on Module-LWE, a lattice problem behind ML-KEM and ML-DSA, and said it is impractical, even on a cryptographically relevant quantum computer.\[4\]

* By November 29: An unverified rumor that a frontier AI lab had broken RSA-2048 had spread on social media. No factored key or paper was published, and no lab confirmed it.\[1\]

## Recent AI-assisted attacks on cryptography

The table summarizes recent AI-assisted results; Sections 1–3 give the details.

| Category | Result | What it affects | Practical status | Source |
| ----- | ----- | ----- | ----- | ----- |
| Undisclosed | Weaknesses found separately by Anthropic and OpenAI researchers; details withheld; attack class not stated; Mozilla, not briefed, reads the disclosures as classical cryptanalysis | Some cryptography in current use; algorithms not named. Some cryptographers read the NSA guidance as pointing to 256-bit elliptic curves such as P-256 | U.S. agencies: "do not present an immediate and widespread threat"; NSA: "a significant threat" alongside quantum computing. The labs say the weaknesses lie in the mathematics, are unrelated to the lattice papers, and do not affect NIST's post-quantum standards | \[9\]\[6\] \[16\]\[13\] \[7\] |
| Classical cryptanalysis | HAWK key recovery | HAWK, a post-quantum signature candidate (withdrawn July 2026\) | Cuts the cost of full key recovery on HAWK-256, a challenge parameter set too weak for submission to NIST, from about 2^64 to 2^38 (Anthropic's summary); roughly halves the lattice-reduction block size needed for key recovery. Larger parameter sets remain out of practical reach | \[18\]\[78\]\[19\] |
|  | Seven-round AES attack | AES-128 cut to seven of its ten rounds; real AES-128 always runs all ten | Needs about 2^105 messages chosen by the attacker and encrypted with the same key; full AES unaffected | \[20\] |
| Quantum cryptanalysis | Structured-lattice algorithm | Lattice problems behind ML-KEM, ML-DSA, and some other structured-lattice schemes, such as CKKS; extended in December to every cyclotomic ring, subject to the attack's other requirements. FN-DSA, the Falcon-based signature standard NIST is still finalizing, uses the same rings but rests on NTRU, a different problem | Theoretical; impractical against the deployed standards even on a large quantum computer | \[21\]\[4\] \[22\]\[12\]\[81\]\[82\] |
| Implementation attacks (flaws in code or leaks from hardware; the math is unaffected) | Single-trace power side channel | ML-KEM on an embedded device | Profiled lab experiment with a conventional deep-learning model; recovers the 32-byte encapsulated message, from which the shared secret follows; no long-term key recovery | \[23\] |
|  | Bugs in cryptographic libraries | Software that implements the algorithms | Found by Claude in 2026; the errors are in the code, not the algorithms | \[18\] |

## AI as analyst and attacker

### 1\. Cryptanalysis

AI can read the literature, propose approaches, write attack code, and test whether an attack works. In 2026 Anthropic reported two such results.\[18\] By Anthropic's summary, the first cut the cost of full key recovery on HAWK-256 from about 2^64 to 2^38, a 26-bit reduction. HAWK-256 is a challenge parameter set, too weak for submission to NIST; HAWK-512 and HAWK-1024 were the sets submitted. Anthropic's technical paper measures something different: the cost per SVP-oracle call, under two cost models. An SVP oracle is a routine that solves the shortest vector problem, a core lattice problem, so these numbers do not compare directly with the blog's.\[78\] Anthropic says the attack roughly halves the block size lattice reduction needs to recover a key, so HAWK's parameters would have to grow for the same security. In the gate-count model the submission team uses, key recovery on HAWK-512 falls from 2^150 to 2^108 and on HAWK-1024 from 2^288 to 2^182. Both are still far out of reach.\[83\] The HAWK team withdrew HAWK from NIST's process on July 29, 2026, judging larger keys uncompetitive.\[19\]

The second result attacks a cut-down AES-128 with seven of its ten rounds, the repeated scrambling steps. Cryptanalysts break cut-down versions to measure a cipher's safety margin. This one would need about 2^105 messages chosen by the attacker, far more than any real system encrypts, and full AES is unaffected.\[20\]

Anthropic also reported a theoretical quantum algorithm for certain structured-lattice problems.\[4\] These problems underpin ML-KEM and ML-DSA, NIST's post-quantum standards for key establishment and digital signatures; ML-DSA also rests on Module-SIS-related assumptions. Structured-lattice schemes build keys from polynomials, which can be written as arrays of numbers. Those polynomials are added and multiplied under a wrap-around rule, and together they form what mathematicians call a ring. The length of each array is the ring degree, and the algorithm's asymptotic advantage applies as that degree grows. ML-KEM and ML-DSA keep the degree at 256 and raise security by varying other parameters, including the number of polynomials (the module rank). The Cryptography Incident Review Group, an informal panel of 21 cryptographers, concluded that the attack stays far out of reach against both standards.\[24\]\[21\] NIST said it remains confident in its standards, and the NCSC said the research does not threaten ML-KEM and ML-DSA as deployed.\[12\]\[5\] FN-DSA, the Falcon-based signature standard NIST is still finalizing, uses the same ring family at degree 512 or 1024.\[27\]\[25\] Trail of Bits says its strength should be reassessed, though it recommends no immediate action.\[22\]

Jaehyung Kim, a PhD student at Stanford, extended that algorithm twice in three weeks. His first paper widened it from power-of-two rings to cyclotomic subfields whose degree breaks into small prime factors.\[81\] The second dropped that condition. Instead of stepping down through nested rings, it starts with a rough answer and sharpens it inside one ring.\[82\] The trade is time for hardware. His running time grows faster than Anthropic's. The number of qubits needed at once grows much more slowly. Neither paper claims a practical attack on ML-KEM or ML-DSA. Both report their main theorems checked by Lean 4, building on Anthropic's proofs. Both disclose heavy AI assistance, and the second is labeled mostly AI-generated, with only parts checked by a person.

Every AI result still needs people to check the mathematics, reproduce the work, and test it against real parameters and threat models.

### 2\. The undisclosed findings

The weaknesses AI found in cryptography in current use have not been disclosed, and outside reviewers cannot yet check them (see What happened). Anthropic and OpenAI say the weaknesses lie in the underlying mathematics, have always existed, and are unrelated to Anthropic's lattice papers. The companies have restricted access to the findings and are not publishing their methods.\[16\] For roots of trust in national security systems, the NSA's advisory names RSA-3072 or P-384 as the base size while post-quantum capability is built.\[6\]

On December 30, five U.S. agencies named the algorithms to prioritize. The list is DSA, deprecated Diffie-Hellman groups such as IKE groups 22, 23 and 24, elliptic-curve pairing-based cryptography, and prime-field elliptic curves other than P-384 or P-521. ECDH P-256, ECDSA P-256 and Ed25519 are the examples given. The first three groups are to be mitigated immediately. The curves are to be transitioned quickly. The agencies did not describe the findings behind the decision, and no lab has published its own.\[79\]\[80\] Mozilla, which was not briefed, understands the disclosures to concern classical cryptanalysis. It assumes such a capability may be within reach of well-resourced actors and would be an "immediate but narrow threat."\[13\] Read together, the statements suggest a classical attack on today's quantum-vulnerable public-key algorithms, though none says so directly. Some cryptographers, including Filippo Valsorda, read the NSA advisory as pointing to 256-bit elliptic curves: P-256, X25519, and Ed25519.\[7\] The December 30 statement points the same way, though it still does not say which algorithms the findings affect. Others note that national security systems already had to use P-384, so the advisory may simply restate policy.\[8\] P-256 is conventionally rated at about 128 bits of security and P-384 about 192.\[26\] If an attack is specific to 256-bit curves, P-384 buys margin. It is only an interim step: P-384 is also quantum-vulnerable, and NIST now deprecates it after 2028 and plans to disallow it after 2032.\[79\] The Ethereum Foundation now treats BN254, a 254-bit pairing-friendly curve, as insecure against classical attackers, but has not described the attack or linked it to the labs' findings.\[68\]

If that reading is right, the exposure reaches beyond web servers. Some certificate authority (CA) keys use P-256. So does every Certificate Transparency log in Chrome's list in an October 2026 snapshot, though a forged log signature alone cannot forge a certificate.\[28\] Some intermediates, such as Google Trust Services' WE1, still use P-256.\[29\] AI systems depend on the curve too: Intel's TEE attestation signs with P-256, while AMD's uses P-384.\[30\]\[31\] C2PA provenance records can be signed with ES256, the standard elliptic-curve signature algorithm (ECDSA) on P-256. The reference signing tool uses it by default.\[32\] Agent credentials can use it too (Section 11).\[33\]

Browser and platform vendors are acting without confirmation of the targets.\[34\] For certificates, Chrome recommends P-384, RSA-3072, or stronger, and for key exchange the hybrid X25519MLKEM768.\[14\] CA keys matter most: a forged CA signature can produce a certificate that browsers trust, letting an attacker impersonate sites in real time. Chrome, Edge, and Firefox will distrust P-256 CA keys in the Web PKI, the certificate system browsers use to verify websites, from March 15, 2027.\[14\]\[15\]\[72\] Chrome's change covers only chains to roots in its own root store; private PKIs are not blocked.\[14\] Apple will block P-256 CA certificates in its root program for every trust purpose on its devices.\[73\] Public certificates have no post-quantum option yet; Chrome, Edge, and Firefox are working toward Merkle Tree Certificates, a post-quantum option, for early 2027.\[14\]\[15\]\[72\]

### 3\. Implementation flaws and side channels

Sound mathematics can still fail in code or hardware. The models that search for mathematical weaknesses also find bugs in cryptographic libraries; Anthropic reported that the flaws Claude found came from incorrect implementation, not from the algorithms.\[18\] Defenders can use the same tools to find and fix flaws before attackers reach them.

Hardware also leaks secrets through power draw, electromagnetic emissions, and timing, and machine learning is good at reading those signals. A 2026 study trained a conventional deep-learning model on a device the attacker controlled. The study reports recovering the 32-byte encapsulated message from a single power trace of an embedded device at 99.98 percent byte-level accuracy, from which the shared secret can be derived. In a hybrid protocol, that secret alone does not reveal the session key, which also depends on the classical part. The study did not recover long-term keys and does not affect ML-KEM's mathematics.\[23\] Masking and shuffling are the standard countermeasures; constant-time code alone is not enough.

Keys have a lifecycle of their own: generation, storage, use, rotation, revocation, and destruction. AI is shortening the time defenders have once a key may be exposed. Microsoft patched NemesIIS, an ASP.NET flaw found with OpenAI's models, on December 8, 2026; mass exploitation began the next day.\[77\]\[74\] Some attackers used suspected AI agents to search servers for ASP.NET machine keys, which protect page state and login cookies.\[74\] Some also read those keys from the running server's memory.\[76\] Stolen machine keys can let attackers regain code execution on servers that have since been patched.\[75\] Stolen cloud secrets were replayed as little as 15 minutes after the initial break-in.\[75\] No algorithm was broken; the damage outlasts the fix because stolen keys stay valid until replaced.

## AI as builder and verifier

### 4\. Formal verification and code understanding

AI can explain unfamiliar code, trace protocol behavior, and draft proofs. The results that hold up pair the AI with a proof checker that verifies each step independently.

Google DeepMind's AlphaProof Code used AI agents and the Lean proof checker to prove security properties of one build of libsignal v0.105.4, the open-source implementation of the Signal protocol. The protocol also underlies WhatsApp's encryption.\[35\] The build is an AArch64 Linux command-line program, and the proofs cover its one-to-one sessions at the machine-code level: the handshake and the key-update ratchet. The results apply to that build. Signal's apps use the same library, but the proof does not extend to other versions, builds, or platform code.\[36\] Anyone relying on the proofs must still trust, among other things, Lean's kernel, about 19,000 lines of repository code that must be inspected, and about 8,000 lines of processor semantics. The authors validate those semantics by testing. Lean checks the 6.3 million lines of proof.\[36\] The proofs use two models. In a symbolic model, handshake secrecy still holds even if the attacker later breaks Diffie-Hellman, for example with a quantum computer. That holds unless the attacker also breaks the post-quantum key exchange or compromises the session's identity keys or prekeys. A computational model rests on named assumptions about the primitives and covers only classical attackers. Signal's identity keys still rely on Curve25519, so an attacker who breaks it could impersonate users (Section 2).\[37\]

ShannonProver, a 2026 research system, uses AI agents to write cryptographic security proofs, with a cryptographer still defining the goal and the proof structure.\[38\]

### 5\. Algorithm design and parameter tuning

AI has started to help choose parameters and propose designs. Homomorphic encryption is complex to implement and slow to run, and its speed, security, and precision depend on parameter choices. A 2026 study used machine learning to pick the fastest configuration that met a security target set in advance for each type of task. Its abstract claims at least 128-bit security, yet one workload lists an 80-bit minimum, below NIST's 112-bit benchmark for protecting federal information. The model enforces the target, but people choose it.\[39\]\[26\] Further out, a December 2026 preprint describes an AI pipeline for generating candidate algorithms. It is a design only, with no implementation.\[40\]

This work is early. An AI-designed or AI-tuned algorithm needs stated assumptions and sustained independent cryptanalysis before anyone deploys it. Passing tests is not a security proof.

### 6\. Cryptographic inventory and migration

Post-quantum migration starts with an inventory of the algorithms, keys, certificates, and protocols a system uses, and where they sit. A cryptographic bill of materials (CBOM) records this in machine-readable form. Building one is hard because cryptography hides in custom code, configuration files, and third-party components. IBM Research is training an AI code model to generate a CBOM from source code and suggest fixes for misuse and quantum-safe replacements.\[41\]

## Cryptography protecting AI

### 7\. Privacy-enhancing cryptography

These techniques limit what a remote AI service, or a partner organization, learns about prompts, records, and training data:

* Fully homomorphic encryption (FHE) lets a service compute on encrypted inputs without seeing the plaintext.

* Secure multiparty computation (MPC) lets organizations compute a joint result without revealing their own inputs.

* Secure aggregation, a form of MPC, lets a server add up model updates from many devices in federated learning without seeing any single update.

* Private set intersection (PSI) lets parties find shared records without exposing the rest of their data.

These guarantees hold only under each protocol's assumptions, such as limits on how many parties collude, and the computed result can itself reveal information.

FHE now supports some encrypted inference, but speed, memory, and model compatibility still limit it. NIST names two AI uses for FHE: building models without exposing the training data, and letting users query a model without revealing their questions or its answers.\[42\]

A privacy tool is only as safe as the cryptography under it. Some tools, such as ECDH-based PSI, use elliptic-curve key exchange. If the December disclosures affect those curves, these tools are affected too (Section 2). Most widely used FHE schemes rest instead on Ring-LWE, a lattice problem that uses the same kind of rings Anthropic's algorithm targets.\[22\]\[43\] Anthropic's algorithm gains its advantage as ring size grows. FHE uses larger rings than ML-KEM, but the research has not demonstrated a practical attack on today's deployments.\[43\] FHE built on plain, unstructured LWE, such as GSW, falls outside the attack's stated scope.\[44\]

### 8\. Confidential computing

Confidential computing is a privacy approach now used by major providers for large-model inference. A trusted execution environment (TEE) runs the workload in hardware-isolated memory. Modern CPU TEEs such as Intel TDX and AMD SEV-SNP encrypt that memory; NVIDIA's H100 GPUs protect their own memory with access control rather than encryption, and transfers between CPU and GPU are encrypted.\[45\]\[46\] Before sending data, the client checks a signed report from the chip, called an attestation, showing what hardware and software are running. Apple's Private Cloud Compute on Google Cloud works this way.\[47\] Model owners can also release weight keys only to workloads that pass attestation.\[48\]

The goal is to protect code and data while the workload runs, against a compromised host and the cloud operator's own administrators.\[49\] Much must still be trusted. That includes the chip vendor and its supply chain, whoever supplies the runtime platform, whoever assembles the workload, the attestation system, and the service that releases secrets. Insiders and supply-chain compromises at those parties are not covered. Those parties can include the cloud provider itself.\[50\]

Limits remain. Attestation gives evidence of which hardware and software are running, not that they are free of bugs. The host can also still shut the workload down. Physical attacks remain possible. TEE.fail used a memory-bus interposer to extract Intel's Provisioning Certification Key and forge TDX quotes. In one integration, without breaking NVIDIA's keys, a forged quote plus a relayed GPU report passed as genuine.\[51\] Intel's attestation signs with P-256; if the December disclosures concern that curve, forgery may not need physical access.

Even with confidential computing, the security and integrity of AI inference and training depend on the whole IT stack: hardware, software, network, and identity and access management (IAM), including authorization. Cryptographic controls are at the core of every layer. They include secure boot chains, signed code and models, signed data provenance, encrypted data at rest and in transit, user, device, and agent authentication, and the keys behind them.

## Cryptography for trust in AI

### 9\. Proving which model produced an answer

When a company serves an AI model through an API, users cannot see which model actually answered. Provable inference uses cryptography to close that gap. The provider publishes a commitment, a cryptographic fingerprint of its weights, and a zero-knowledge proof shows that each answer came from the committed model without revealing the weights. The approach is still a research prototype: Anthropic's FlashProve needed 70 to 95 times the GPU time of ordinary inference. Its proofs rest only on hash functions, not on public-key cryptography. Unlike the attestation and provenance tools in Sections 8 and 10, the proofs themselves would survive a classical or quantum break in public-key algorithms, though not a broken hash function. The infrastructure that authenticates the provider may still be vulnerable.\[52\]

### 10\. Labeling AI-generated content

A separate question is whether a piece of content was made by AI at all. The main cryptographic tool is a signed provenance record, and it does not settle the question on its own.

C2PA, the Coalition for Content Provenance and Authenticity, publishes an industry standard for media provenance. Its Content Credentials attach a signed record to a photo, video, or document showing who made it, with what tools, and whether AI was involved. A valid signature shows the record has not changed since signing. It does not show that the record or the media is true.\[32\] These records can be signed with P-256, and the reference signing tool does so by default (Section 2). If P-256 is broken, an attacker could forge credentials that make AI-generated media look camera-captured.

Signed provenance has two important limitations. A signature can be stripped from a file, leaving no record, and a missing record proves nothing. A signature can also be valid on a fake: a flaw in the signing device, a stolen signing key, or a broken signature algorithm can each produce one.

### 11\. Identity and authorization for AI agents

AI agents call APIs and act for users and for other agents. Many early deployments hand agents long-lived API keys and bearer tokens, which work for whoever holds them. Key-bound tokens, such as OAuth DPoP tokens, reduce the risk: the holder must also prove it has the matching private key.\[53\] They do not help if the key is stolen along with a valid token.

When agents use signed access tokens bound to a key through DPoP, both the agent and the token issuer sign; with a plain signed bearer token, only the issuer does. If the signature algorithm is broken, an attacker can forge either one. A forged agent signature defeats that agent's proof of possession; a forged issuer signature lets an attacker create tokens that pass signature verification at services trusting that issuer. Either forgery is possible if P-256 is affected and those keys use ES256 (Section 2). The same holds for human and other machine identities: the vast majority of passkey authenticators support ES256,\[54\] and SPIFFE's reference implementation, SPIRE, defaults to P-256 for workload certificates.\[55\]

In October 2026 NIST proposed ten design tenets for agent identity, authentication, and authorization. Each agent should have its own cryptographically verifiable identity, separate from human users and service accounts. Delegated authority should not grow as it passes from agent to agent. Permissions should be revocable, and policy enforcement should sit outside the model's reasoning. The tenets are a proposal, not a standard.\[56\]

A further step, consistent with the tenet that policy enforcement sit outside the model's reasoning, keeps credentials out of the agent entirely. A policy enforcement point, such as a proxy, gateway, or broker, holds them and attaches them only to calls it has authorized. A compromised agent then has no long-lived credential to leak. That concentrates risk in the enforcement point, which must itself be protected.

A verifiable identity shows which agent or workload holds a key; it does not by itself authorize a particular action. For agent systems, this puts key management, credential custody, delegation, and per-action authorization at the center of the design.

## Effects on standards and timelines

### 12\. Shorter planning horizons

Cryptographic standards may not stay safe as long as planned. NIST called it prudent and urgent to re-evaluate how long quantum-vulnerable algorithms will stay adequate.\[12\] Two pressures drive this: "harvest now, decrypt later" quantum attacks on recorded traffic, and classical cryptanalysis, which needs no quantum computer and brings the same risk nearer. If an attack reaches P-256 or X25519 key exchange, traffic recorded today under them could be decrypted once that attack becomes cheap, unless it also used a post-quantum hybrid. Chrome, Edge, Firefox, and Apple have already set a deadline for P-256 CA keys (see What happened). NIST has since published its revised timeline, cutting eight years from the retirement date for P-256 and Ed25519.\[79\] Anthropic and OpenAI have moved their own migration to post-quantum cryptography forward from several years out to the first half of 2027.\[16\]

Attackers have the same tools. NIST warns they could use them to find unknown weaknesses, especially in algorithms that have had little scrutiny.\[57\] Anthropic and OpenAI are adding safeguards to stop their models from helping develop new attacks on widely used cryptography.\[16\] Anthropic now bars customers from using Claude to develop such attacks.\[71\] Review lowers the risk without removing it. The two labs say the weaknesses have always been in the mathematics. That suggests public review had missed them, though the labs do not say so. If the reading of the December disclosures is right, P-256, one of the most studied curves in use, is weaker than assumed.

### 13\. Crypto agility

Crypto agility is the ability to replace cryptographic algorithms in protocols, software, hardware, and firmware without disrupting operations.\[58\] If AI finds weaknesses faster, the time between a published attack and a needed replacement shrinks, so agility becomes a requirement rather than good practice.\[5\] Bruce Schneier argues that the defense is the same against quantum computers, AI, and very smart humans: crypto agility.\[59\]

Agility is decided mostly at design time, in code and in technology choices. Start with an inventory (Section 6). In code, call cryptography through interfaces rather than naming algorithms in the logic, and set algorithms and key sizes in configuration. Old and new algorithms should be able to run side by side during a transition. Data formats and protocols should carry algorithm identifiers, and buffers and storage should allow for much larger post-quantum keys and signatures.\[58\] Automate key and certificate rotation; it is the path new algorithms take into production. It is also the main response to exposure. With AI shortening the time from a published vulnerability to a working exploit, assume exposure and rotate promptly.\[74\]

In technology selection, prefer protocols that negotiate algorithms, libraries and hardware security modules that can add new algorithms, and devices that can be updated in the field. Hybrids such as X25519MLKEM768 help: they keep the session key confidential if either algorithm holds. Negotiation must still block attackers from forcing a weaker algorithm. Hardware roots of trust are the hardest choice to undo. Intel's attestation root, which today anchors both SGX and TDX quotes, uses a 256-bit elliptic-curve key and is valid until 2049.\[60\]\[30\]

Key governance covers each stage of the key lifecycle (Section 3): where keys are generated and held, who and what can read them, how fast they can be rotated or revoked, and who owns that decision. Keys in configuration files or application memory are at risk whenever the host is. Non-exportable keys held in hardware are designed to resist extraction, but an attacker on the host may still be able to use them through the key's authorized interface. An inventory should record each key's location, owner, and rotation path, not only its algorithm (Section 6).

### 14\. Information-theoretic security

Almost all cryptography in this paper is computationally secure: it holds only while certain problems stay hard to solve, and AI and quantum computers attack exactly that. Information-theoretic schemes need no such assumption. Their security comes from the attacker lacking enough information, not from a hard problem, so no increase in computing power defeats them while the scheme's own assumptions hold, though implementations can still fail. Bruce Schneier notes that if public-key cryptography fell, systems would have to fall back on keys shared in advance.\[59\]

The practical example is threshold secret sharing, such as Shamir's.\[61\] A key is split into shares. Any threshold of them can rebuild it; fewer reveal nothing. It suits secrets with no public counterpart: symmetric keys such as model-weight keys, and the credentials a policy enforcement point holds. Shares can also keep a private key confidential. But if its public-key algorithm breaks, an attacker may derive the key from the public key or forge without it. Shares must be distributed securely, preferably offline or over channels that do not rest solely on the public-key algorithms they are meant to outlast. A rebuilt key is only as safe as where it is used. Threshold cryptography can avoid rebuilding the key by running the operation across the share holders. That step usually relies on computational assumptions and cannot rescue a broken algorithm. Credentials presented to a service, such as API keys, are rebuilt when used, so shares protect them at rest.

NIST is evaluating submissions toward possible future standards for threshold schemes, with post-quantum ones in scope.\[62\] Research protocols apply the same idea to key establishment, deriving keys from pre-shared secrets with information-theoretic security; examples include ITSAKE and Distributed Symmetric Key Establishment.\[63\]\[64\] Information-theoretic schemes cannot generally replace public-key cryptography, because they need secrets shared in advance or other trust assumptions. They make the overall system more resilient. A symmetric key or credential held as shares stays confidential at rest even if public-key algorithms fall, provided an attacker cannot gather enough shares. It can then serve as a root for rebuilding trust after a break.

## Practical implications

Start with visibility: an inventory, such as a cryptographic bill of materials (CBOM), of where each algorithm and key is used, because every step below depends on it. Then find and mitigate any use of DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography, which the December 30 guidance puts in its immediate tier; prioritize high-value assets, internet-facing systems, and keys underpinning trust infrastructure.\[80\] Then take six steps; the first two are the most urgent.

First, certificates and signatures. Chrome, Edge, Firefox, and Apple have announced a March 2027 deadline, and a forged signature would be an active threat. Site operators should obtain certificates that chain to non-P-256 CA keys before the deadline; Windows drops P-256 roots earlier, on February 23.\[69\] For new keys, move to stronger options than P-256 as an interim step. Google recommends P-384 or RSA-3072,\[14\] both quantum-vulnerable and deprecated after 2028, with disallowance planned after 2032 (Section 2). This advice does not rest on public details of the attack. P-384 helps only if the attack is confined to 256-bit curves, or if its cost rises steeply with curve size. RSA-3072 helps only if the advances are not in factoring, or if their cost rises steeply with modulus size. Public certificates have no post-quantum option yet (Section 2), so automate certificate rotation.

Second, key exchange. Use hybrid key exchange such as X25519MLKEM768, and keep migrating to NIST's post-quantum standards. If an attack reaches X25519, the confidentiality of the hybrid's shared secret rests on ML-KEM. Keep HQC in view: NIST selected it as a backup key-encapsulation mechanism built on error-correcting codes rather than lattices.\[65\] It is not currently an approved CNSA 2.0 algorithm for U.S. national security systems.\[66\]

Third, agility and resilience. Design systems so you can replace algorithms as deadlines move (Section 13). For resilience, one option is to hold the most valuable symmetric keys and credentials as threshold shares, so they stay confidential at rest even if public-key algorithms fall (Section 14).

Fourth, implementations. Run AI-assisted bug finding on cryptographic libraries as routine work, and protect embedded implementations against side-channel leakage. Patching is not enough. Contain the compromise and revoke exposed credentials promptly, then patch the vulnerable system before issuing replacements, so the new credentials are not exposed through the same flaw.\[75\]

Fifth, AI systems. For sensitive workloads, use confidential computing, privacy-enhancing cryptography such as FHE or MPC, or both, depending on trust boundaries and performance needs. Check which curves the whole attestation chain signs with, including the CPU quote behind a GPU. State the assumptions and scope of any formal proof or inference proof. Do not rely on provenance signatures alone to decide whether content is AI-generated.

Sixth, agents. Give each agent a verifiable identity, but keep real credentials out of its hands (Section 11). One option is to hold them at the policy enforcement point as threshold shares (Section 14). That adds a control to operate: distributing shares and keeping a quorum of share custodians available. The overhead may be offset by lower remediation costs; the case for those savings is beyond the scope of this paper. On every call, the enforcement point should authorize the requested action against the applicable policy: who is asking, which resource, and the parameters that matter. This is complete mediation, a long-standing design principle, applied to agents.\[67\] Services that issue agent identities and tokens should choose the signing algorithm deliberately rather than default to ES256 (ECDSA on P-256). ES384, ECDSA on P-384, is an interim option. Ed25519 is named in the December 30 statement, and post-quantum signatures for tokens are still being standardized.

## Conclusion

AI is speeding up the cryptographic lifecycle — attack, review, and redesign — and now finds weaknesses in cryptographic mathematics as well as in implementations. Anthropic and OpenAI researchers have separately found weaknesses in cryptography in current use, but the details are undisclosed. The companies say NIST's post-quantum standards are unaffected. AI and conventional systems share a stack that rests on cryptographic controls. If widely used public-key algorithms are among the targets, attestation, content provenance, and identities that rely on them are exposed. Expect more such findings and shorter deadlines. Chrome, Edge, Firefox, and Apple have already set a deadline for P-256 CA keys. NIST has published its revised timeline, and after 2027 it no longer approves P-256 or Ed25519 for new use.

Preparation does not depend on knowing the targets: it rests on visibility, agility, and resilience. Visibility means knowing where each algorithm and key is used. Agility means being able to replace algorithms as evidence changes. Resilience means limiting the damage a cryptographic failure does: protecting the most valuable keys and credentials through independent controls, for example by holding them as threshold shares, and being able to recover and rebuild trust. Also test implementations, rotate exposed keys promptly, and keep credentials out of agents' hands.

## About ZTUnion

ZTUnion (Zero Trust Union) is a security company in Portland, Oregon. It builds runtime authorization and credential-custody controls for machine identities, APIs, and AI agents: credentials stay out of agents' hands, and each call is checked before it runs. More at [ztunion.com](https://www.ztunion.com/).

## Sources

1. SOCRadar, RSA-2048 Is Not Broken: What's Behind the AI Lab Rumor, Nov. 30, 2026 (updated Dec. 3).

2. Reuters, German cybersecurity agency examines claim RSA-2048 encryption was cracked, Nov. 30, 2026\.

3. Aisha Down and Dan Milmo, Anthropic to announce it has cracked advanced data protection encryption, The Guardian, Nov. 30, 2026 (later updated).

4. Anthropic, Galactic quasi-polynomial quantum algorithms for integral and module lattices, and three companion papers, github.com/anthropics/formal-math, Nov. 30, 2026\.

5. UK National Cyber Security Centre, NCSC statement on recent post-quantum cryptography research, Dec. 1, 2026\.

6. NSA, NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems, and Cybersecurity Advisory PP-26-4956, Immediate Actions to Push Toward Post-Quantum, Dec. 2, 2026\.

7. Filippo Valsorda, What to Make of the NSA Advisory, words.filippo.io, Dec. 2, 2026\.

8. Cloud Security Alliance, research note on the NSA's immediate post-quantum directive and private disclosures, Dec. 3, 2026\.

9. ONCD, NSA, and CISA, Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities, Dec. 2, 2026\.

10. UK National Cyber Security Centre, NCSC advises urgent action on migration to post-quantum cryptography, Dec. 2, 2026\.

11. Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle, Joint statement on transition to post-quantum cryptography, Dec. 2, 2026\.

12. NIST, Statement on Implications of Recent Research on Cryptographic Security, Dec. 3, 2026\.

13. Jackson and Schanck (Mozilla), Accelerating our post-quantum transition, Dec. 3, 2026\.

14. Google Chrome Security Team, Keeping HTTPS Connections Safe in Chrome, Dec. 3, 2026\.

15. Microsoft Edge Team, Post-quantum certificate changes coming to Microsoft Edge, Dec. 4, 2026\.

16. Anthropic and OpenAI, Joint statement from Anthropic and OpenAI on recent advances in cryptography, Dec. 5, 2026\.

17. Aumasson, Galicer, Goldberg, and Graham-Cumming (Cloudflare), Project Quantum Leap: Cloudflare will be fully post-quantum in 2027, Dec. 3, 2026\.

18. Anthropic, Discovering Cryptographic Weaknesses with Claude, July 28, 2026\.

19. HAWK team, Hawk project site, timeline entry "HAWK is withdrawn," July 29, 2026; NIST, Round 3 Additional Signatures, PQC Digital Signature Schemes project page.

20. Anthropic, AES Möbius Bridge, technical paper accompanying Discovering Cryptographic Weaknesses with Claude, July 2026\.

21. Cryptography Incident Review Group, Initial Assessment of Anthropic's Findings on Lattice Cryptography, Nov. 30, 2026\.

22. Trail of Bits, Answering your questions about Anthropic's lattice cryptography results, Dec. 1, 2026\.

23. Kuo, Hung, and Lin, Deep-learning side-channel analysis of embedded ML-KEM: Single-trace message recovery, cross-device generalization, and frequency-band leakage characterization, PLOS ONE 21(11), Nov. 4, 2026\.

24. The Block, Leading cryptography researchers launch group for disclosing cryptographic breaks, Nov. 29, 2026\.

25. DigiCert, Quantum-Ready FN-DSA (FIPS 206\) Nears Draft Approval from NIST, Sept. 5, 2025\.

26. NIST, SP 800-57 Part 1 Rev. 5, Recommendation for Key Management: Part 1 – General, May 2020 (Table 2, security strengths).

27. NIST, IR 8547, Transition to Post-Quantum Cryptography Standards, final, Oct. 2026 (transition dates superseded by \[79\]).

28. ECDSA.com, Certificate Transparency logs in Chrome's log list (from Chrome's CT log list v3, retrieved Oct. 20, 2026)\.

29. phishunt.io, certificate profile for Google Trust Services WE1 (ECDSA P-256 intermediate chaining to GTS Root R4), accessed Dec. 2026\.

30. Intel, Intel TDX DCAP Quote Generation Library and Quote Verification Library (Version 4 quote format, ECDSA P-256 signature), accessed Dec. 2026.

31. AMD, Versioned Chip Endorsement Key (VCEK) Certificate and KDS Interface Specification, Pub. 57230, Jan. 2025\.

32. C2PA, C2PA Technical Specification (Digital Signatures) and Content Credentials Explainer; Content Authenticity Initiative, c2patool documentation (default ES256), accessed Dec. 2026.

33. IETF, RFC 7518, JSON Web Algorithms (JWA), May 2015 (ES256 listed as Recommended+).

34. The Register, Google, Mozilla kicking out P-256 in wake of mystery cryptographic algo weakness, Dec. 4, 2026\.

35. WhatsApp, WhatsApp Encryption Overview: Technical White Paper, Sept. 27, 2023\.

36. Google DeepMind, AlphaProof Code: Verifying Signal's Security at the Machine-Code Level, Nov. 10, 2026\.

37. Kret and Schmidt (Signal), The PQXDH Key Agreement Protocol, Revision 3, May 24, 2023 (updated Jan. 23, 2024).

38. Ma et al., ShannonProver: Towards Automating Formal Cryptographic Proofs, arXiv:2607.02847, 2026\.

39. El Bouabidi et al., Machine learning-driven adaptive parameter selection for homomorphic encryption in edge computing, Scientific Reports 16, 21594, 2026\.

40. Kundu and Kompella, Generation of Cryptography Algorithms Using AI Agents, preprint, arXiv:2612.05468, Dec. 2026\.

41. IBM Research, Cryptography Code Discovery and Remediation, accessed Dec. 2026\.

42. NIST, Privacy-Enhancing Cryptography: Fully Homomorphic Encryption; WPEC 2026\.

43. Jeremy Kun, Anthropic publishes a (galactic) quasipolynomial time quantum attack on RLWE, Math ∩ Programming, Nov. 30, 2026\.

44. Vitalik Buterin, Some non-consensus optimistic predictions on the future of FHE (and obfuscation) given recent lattice news, Ethereum Research forum (ethresear.ch), Dec. 1, 2026\.

45. Linux kernel documentation, Intel Trust Domain Extensions (TDX), accessed Dec. 2026.

46. Dhanuskodi, Guha, Krishnan, Manjunatha, Nertney, O'Connor, and Rogers (NVIDIA), Creating the First Confidential GPUs, Communications of the ACM 67(1), Jan. 2024, pp. 60–67.

47. Google Cloud, Verifiable, private AI: Google Cloud expands Confidential Computing frontiers, June 23, 2026\.

48. NVIDIA, Confidential Computing documentation, accessed Dec. 2026.

49. Confidential Computing Consortium, A Technical Analysis of Confidential Computing, v1.3, Nov. 2022\.

50. Eisoldt et al., SoK: A Cloudy View on Trust Relationships of CVMs – How Confidential Virtual Machines Are Falling Short in Public Cloud, arXiv:2503.08256, Mar. 11, 2025\.

51. Chuang et al., TEE.fail: Breaking Trusted Execution Environments via Memory Bus Interposition, 2025\.

52. Anthropic, Progress on Provable Inference for Large Language Models, Nov. 2, 2026\.

53. IETF, RFC 9449, OAuth 2.0 Demonstrating Proof of Possession (DPoP), Sept. 2023\.

54. Yubico, WebAuthn Developer Guide: Algorithms (ES256 supported on the vast majority of FIDO2 authenticators), accessed Dec. 2026.

55. SPIFFE, SPIRE Server and SPIRE Agent Configuration Reference (default CA and workload X.509-SVID key type ec-p256), accessed Dec. 2026.

56. Booth, Fisher, and Galluzzo (NIST) and Clancy (MITRE), Design Tenets for Agent Identity Management Systems, NIST Cybersecurity Insights, Oct. 27, 2026\.

57. NIST, Super Intelligence: Post-Quantum Cryptography and Vulnerability Management, presentation, Oct. 2026\.

58. NIST, CSWP 39, Considerations for Achieving Crypto Agility: Strategies and Practices, Dec. 19, 2025\.

59. Bruce Schneier, Will AI Break Cryptography This Week?, Schneier on Security, Nov. 30, 2026\.

60. Intel SGX Root CA certificate (ecdsa-with-SHA256, 256-bit key, valid to Dec. 31, 2049), issued through Intel's Provisioning Certification Service; certificate details as reproduced on the Intel Community forum.

61. Shamir, How to Share a Secret, Communications of the ACM 22(11), 1979\.

62. Brandão and Peralta, NIST IR 8214C, NIST First Call for Multi-Party Threshold Schemes, Jan. 2026\.

63. Jacqmin and Liénardy, ITSAKE: An Unconditionally Secure Authenticated Key Establishment Protocol, IACR ePrint 2026/222, Feb. 2026\.

64. Lo, Montagna, and von Willich, Distributed Symmetric Key Establishment: A Scalable, Quantum-Proof Key Distribution System, preprint, arXiv:2205.00615, 2022 (revised July 2024).

65. NIST, NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption, Mar. 11, 2025\.

66. NSA, The Commercial National Security Algorithm Suite 2.0 and Quantum Computing FAQ, ver. 2.1, Dec. 2024\.

67. Saltzer and Schroeder, The Protection of Information in Computer Systems, Proceedings of the IEEE 63(9), 1975\.

68. Drake and Sanso (Ethereum Foundation), A security warning about the BN254 curve, Dec. 6, 2026\.

69. Microsoft Trusted Root Program, Program Announcements (ECDSA P-256 root certificates on Windows), Dec. 4, 2026\.

70. Reuters, US NSA weighing restrictions on AI-powered cryptography work, Dec. 6, 2026\.

71. Anthropic, Updates to our Usage Policy and cyber safeguards for cryptanalysis, Dec. 8, 2026\.

72. Ben Wilson (Mozilla), Mozilla's PQ Transition and Intent to Distrust P-256 CA Certificates for TLS in Firefox on March 15, 2027, dev-security-policy, Dec. 10, 2026\.

73. Apple, Apple Root Program Policy, version 2.1, Section 1.7.1, Dec. 10, 2026\.

74. Swati Khandelwal, NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access, The Hacker News, Dec. 12, 2026\.

75. Wiz, NemesIIS – Critical ASP.NET Remote Code Execution Vulnerability (CVE-2026-142748): Everything you need to know, Dec. 9, 2026 (updated Dec. 11)\.

76. Huntress, Exploitation of NemesIIS (CVE-2026-142748) Targets IIS Servers Running ASP.NET, Dec. 9, 2026 (updated Dec. 12)\.

77. OpenAI, Scaling a coordinated response to critical vulnerabilities, Dec. 8, 2026\.

78. Anthropic, HAWK-n Key Recovery Reduces to SVP in Dimension n/2 + 1, technical paper accompanying Discovering Cryptographic Weaknesses with Claude, 2026.

79. NIST, Cryptographic Algorithm Transitions and Transition Timelines, Dec. 30, 2026.

80. ODNI, ONCD, NSA, CISA, and NIST, USG Follow-Up Joint Statement on Post-Quantum Cryptography, Dec. 30, 2026.

81. Jaehyung Kim, Quasi-polynomial Quantum Attack on RLWE over Subfields of Smooth-Degree Cyclotomic Fields, IACR ePrint 2026/3208, Dec. 4, 2026.

82. Jaehyung Kim, A Subexponential Quantum Attack on RLWE over Arbitrary Cyclotomic Fields, hexagonmath.org/2612.03093, version 2, Dec. 19, 2026.

83. Steve Weis (Anthropic), announcement of HAWK-n key recovery, NIST pqc-forum mailing list, July 28, 2026.

84. Nir, Kivinen, Wouters and Migault, Algorithm Implementation Requirements and Usage Guidance for IKEv2, RFC 8247, Sept. 2017.

85. M. Ivezic, I've Concluded 256-Bit Elliptic Curves (ECC) Are Broken, postquantum.com, Dec. 2026 (collecting estimates by B. Bunz and C. Guillemet, Dec. 4-5, 2026).

86. D. R. Simon (AWS), A Polynomial-Time Quantum Algorithm for the Dihedral Coset Problem, IACR ePrint 2026/1591, received Aug. 3, 2026.

87. A. Gupte, S. Ragavan and M. Zhandry, The ePrint:2026/1591 Quantum Algorithm Does Not Solve DCP, IACR ePrint 2026/1693, received Aug. 15, 2026.

88. ZTUnion, Three Papers in Three Weeks, Dec. 30, 2026.

##
© 2026 ZTUnion LLC. All rights reserved.
Contact: info@ztunion.com

