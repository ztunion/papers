# The Energy Cost of Breaking AES, RSA, ECC, ML-KEM and ML-DSA

December 10, 2026 · ZTUnion LLC

<br>

## Disclaimer

This paper was written with AI assistance. Its figures are order-of-magnitude estimates and scenarios built on stated assumptions and published sources. They are not measurements. The quantum figures depend on hardware that does not yet exist.

The figures reflect attacks known publicly as of December 2026. They do not cover undisclosed attacks, including findings AI companies reported to the U.S. government in December 2026 (Anthropic and OpenAI joint statement, December 5, 2026). The companies have not named the affected algorithms and say the findings do not affect NIST's post-quantum standards. Schneier (The Guardian, December 2026) writes that one may be an elliptic-curve attack. Separately, citing the NSA's December 2 advisory, Chrome and Edge announced they will stop trusting P-256 certificate-authority keys by March 15, 2027, and Mozilla is evaluating interim mitigations for P-256 in the Web PKI. Whether these moves respond to the undisclosed findings is not confirmed, and no practical attack on P-256 has been disclosed. If one emerges, the ECC rows will change.

Check the primary sources before using these figures in security, procurement, compliance or policy decisions. This is not legal, regulatory or investment advice.

## Summary

Two physical resources limit an attack: energy and memory. This paper estimates energy. Memory is covered under Limitations.

Where a usable energy model exists, the cost of breaking each algorithm is estimated in one unit: how long the whole world would take to use the same amount of electricity. That puts classical and quantum attacks on one scale, as one input to migration planning.

Classical attacks on AES-128 take about $2\times10^{7}$ years of global electricity; on P-256, about $3\times10^{8}$ years. A cryptographically relevant quantum computer cuts RSA-2048 to a few seconds of global electricity, over a run of under a week, and 256-bit elliptic curves to 3–10 milliseconds' worth, over a run of under half an hour, or about 5 minutes after the target public key is known on a machine primed in advance. Bigger RSA and ECC keys barely help: under this paper's model, Shor's cost grows only with about the cube of key size. AES, ML-KEM and ML-DSA are not exposed to Shor's algorithm. Known quantum attacks lower their cost but leave it out of reach.

## What "broken" means

"Broken" means two things. Cryptographers use what Bruce Schneier calls "a rather peculiar definition of the word": any attack that beats an algorithm's expected security is a break, even one that needs a planet-sized computer running for a tenth of the age of the universe. Such a break exposes no one's email or bank account. It moves the mathematics forward. Anthropic's November 2026 lattice result is an asymptotic theoretical break in this sense, not a break of deployed ML-KEM or ML-DSA.

Operators mean something else: recovering keys from deployed systems at a cost an attacker can pay. By this paper's energy model, RSA-1024 and ECC-160 fall within data-center-scale energy budgets; Weis, who factored RSA-896, reports that RSA-1024 is vulnerable to such attackers. RSA-2048 and P-256 will be within reach once a quantum computer meeting the published resource estimates exists. This paper estimates one component of an attacker's cost: energy.

## Key length and security strength

Key length is the size of the key in bits: AES-128 uses a 128-bit key, RSA-3072 a 3072-bit modulus, and P-256 a 256-bit curve. Security strength is a rough equivalence to the work of a reference attack: n-bit security means work comparable to about $2^{n}$ operations, not that every algorithm takes exactly $2^{n}$ operations. The two differ because each algorithm falls to a different attack. AES-128, RSA-3072 and P-256 have very different key lengths but the same 128-bit security. In this paper, "n-bit security" always means security strength; key lengths appear only in algorithm names.

## Attacks

- Brute force (AES): try every possible key until one works. A k-bit key has $2^{k}$ possibilities; on average the right one turns up halfway through, after $2^{k-1}$ tries. No known shortcut does much better against AES.
- General number field sieve, GNFS (RSA): the fastest known classical way to factor an RSA modulus into its two secret primes. Its cost grows much more slowly than brute force, which is why RSA keys must be far longer than AES keys for the same security.
- Pollard rho (ECC): the best known classical attack on an elliptic-curve private key. It takes a pseudo-random walk through points on the curve until two paths collide, which takes about the square root of the number of possible keys. That is why a 256-bit curve gives 128-bit security.
- Lattice reduction (ML-KEM, ML-DSA): a lattice is every point you can reach by adding and subtracting whole-number multiples of a few basis vectors: a repeating, usually skewed grid in hundreds of dimensions. Breaking these schemes comes down to finding a very short vector in the lattice when you are given only long, skewed basis vectors. The main tool is sieving: start with a huge pool of lattice vectors, combine pairs that point in nearly the same direction to get shorter ones, keep the short ones, and repeat. The work grows exponentially with the lattice dimension.
- Shor's algorithm (quantum; RSA, ECC): solves factoring and elliptic-curve discrete logarithms in polynomial time, rather than exponential or near-exponential time. A large enough quantum computer would break both RSA and ECC.
- Grover's algorithm (quantum; AES): speeds up brute force to about the square root of the number of tries, $2^{k/2}$ instead of $2^{k}$, in theory. It gains little from parallel hardware, so under realistic time limits the real gain is much smaller.
- Quantum sieving (ML-KEM, ML-DSA): a quantum approach to lattice sieving. It uses quantum search to speed up the sieving step. For ML-KEM-512, that cuts the work by a factor of roughly 1,000 to 16,000 ($2^{10}$ to $2^{14}$, assuming the hardest step works in about 400 dimensions), which is small next to the total. It also needs a large, fast quantum memory that may never be practical.

## Unit and method

The unit is time of global electricity use: 1 year ≈ 30,000 TWh ≈ $1.1\times10^{20}$ J, and 1 second ≈ 0.95 GWh. That is within 6% of Ember's 2025 figure of 31,779 TWh. It measures energy, not attack duration.

AES: $2^{k-1}$ expected trials at an assumed $10^{-11}$ J each. The rate is borrowed from Bitcoin SHA-256 mining chips (about 10–20 J/TH); no measured figure exists for AES key-search hardware.

RSA: the GNFS cost is scaled up from the RSA-896 record (September 2026) using the standard GNFS growth formula, L[1/3, 1.923]. That run took about 30 GPU-years, or about 180 MWh at an assumed 700 W per GPU. Scaling from the older RSA-250 record (2020; about 2,700 CPU core-years, or about 240 MWh at 10 W per core) gives figures about 9× higher. The gap reflects different hardware and software, not just the formula, so the two are not a controlled comparison.

ECC: Pollard rho, the standard attack on elliptic curves. It takes about $0.886\cdot2^{n/2}$ steps on an n-bit curve, using the usual shortcut that every point and its negative give the same information. Each step is one elliptic-curve point addition, at an assumed $10^{-10}$ J.

A gate is one elementary logic operation, such as an AND or XOR on bits. NIST measures attack cost as the number of gates a circuit would need, which does not depend on any particular hardware. "Logical" qubits and gates are error-corrected; each logical qubit is built from many physical qubits.

ML-KEM: the Kyber designers' published gate counts for the best known lattice attacks, converted to energy at the same rate as AES. NIST's AES-128 benchmark of $2^{143}$ gates corresponds to the AES-128 row, so each extra bit doubles the energy. ML-DSA: the NIST category floor, because the Dilithium designers report security as Core-SVP, a simplified lattice-cost measure, not as gate counts.

The per-operation energies for AES, ECC and GPUs are illustrative. In this model, a 100× change in energy per operation shifts a row by about 6.6 bits ($\log_2 100$).

Quantum: published qubit counts and runtimes (Gidney 2025 for RSA-2048; Babbush et al. 2026 for 256-bit ECDLP (the elliptic-curve discrete logarithm problem, the math behind ECC keys) on secp256k1), an assumed machine draw of 10–25 MW including cryogenics and control electronics, and cubic scaling to other key sizes. Building the machine is excluded.

## Results

| Algorithm | Security strength (bits) | NIST status | Classical attack | Classical (world electricity time) | Quantum attack | Quantum attack estimate |
|---|---|---|---|---|---|---|
| AES-128 | 128 | Approved | Brute force ($2^{127}$) | $2\times10^{7}$ years | Grover | Impractical: about $2^{83}$ to $2^{86}$ logical gates with no depth limit, up to about $2^{117}$ under NIST depth limits (Jaques et al. 2020; excludes error-correction overhead) |
| AES-192 | 192 | Approved | Brute force | $3\times10^{26}$ years | Grover | Impractical |
| AES-256 | 256 | Approved | Brute force | $5\times10^{45}$ years | Grover | Impractical |
| RSA-1024 | 80 | Disallowed (below 112-bit strength); verifying existing signatures allowed as legacy use | GNFS | About 6 s (about 6 GWh) | Shor | About 0.2–0.5 s |
| RSA-2048 | 112 | Approved; deprecated after 2030, disallowed after 2035 | GNFS | About 200 years | Shor (under 1M qubits, under 1 week) | 2–4 s (2–4 GWh) |
| RSA-3072 | 128 | Approved; deprecated after 2030, disallowed after 2035 | GNFS | $8\times10^{8}$ years§ | Shor | About 7–15 s |
| RSA-4096 | About 140* | Approved; deprecated after 2030, disallowed after 2035 | GNFS | $2\times10^{14}$ years§ | Shor | About 15–35 s |
| ECC-160 | 80 | Disallowed (below 112-bit strength) | Pollard rho | About 30 s (about 30 GWh) | Shor | About 1–2 ms |
| P-224 | 112 | Approved; deprecated after 2030, disallowed after 2035 | Pollard rho | About 4,000 years | Shor | About 2–7 ms |
| P-256 | 128 | Approved; deprecated after 2030, disallowed after 2035 | Pollard rho | $3\times10^{8}$ years | Shor | About 3–10 ms (inferred from secp256k1) |
| secp256k1 | 128 | Not among NIST's recommended curves; allowed for blockchain-related applications (SP 800-186) | Pollard rho | $2\times10^{8}$ years | Shor (under 500k qubits, 18–23 minutes total) | About 3–10 ms (3–10 MWh) |
| P-384 | 192 | Approved; deprecated after 2030, disallowed after 2035 | Pollard rho | $5\times10^{27}$ years | Shor | About 10–35 ms |
| P-521 | 256 | Approved; deprecated after 2030, disallowed after 2035 | Pollard rho | $2\times10^{48}$ years | Shor | About 25–85 ms |
| ML-KEM-512 | 128 (Cat 1) | Approved (FIPS 203) | Lattice reduction (gate-count conversion) | $1\times10^{5}$ to $1\times10^{14}$ years (central $6\times10^{9}$)† | Quantum sieving (Shor does not apply) | Impractical (lower exponent than classical sieving; concrete cost depends on parameters) |
| ML-KEM-768 | 192 (Cat 3) | Approved (FIPS 203) | Lattice reduction (gate-count conversion) | About $7\times10^{28}$ years† | Quantum sieving | Impractical |
| ML-KEM-1024 | 256 (Cat 5) | Approved (FIPS 203) | Lattice reduction (gate-count conversion) | About $4\times10^{50}$ years† | Quantum sieving | Impractical |
| ML-DSA-44 | 128 (Cat 2)¶ | Approved (FIPS 204) | NIST category floor | At least $1\times10^{8}$ years‡ | Quantum sieving | Impractical |
| ML-DSA-65 | 192 (Cat 3) | Approved (FIPS 204) | NIST category floor | At least $3\times10^{26}$ years‡ | Quantum sieving | Impractical |
| ML-DSA-87 | 256 (Cat 5) | Approved (FIPS 204) | NIST category floor | At least $1\times10^{46}$ years‡ | Quantum sieving | Impractical |

Strengths: NIST SP 800-57 Part 1 Rev. 5. Status: SP 800-131A Rev. 2, FIPS 203/204, SP 800-186 and NIST IR 8547 (final, October 27, 2026).

\*NIST does not list RSA-4096. It sits between RSA-3072 (128 bits) and RSA-7680 (192 bits); about 140 bits is the usual GNFS estimate.

†Round-3 Kyber analysis (specification and NIST presentation): a central ML-KEM-512 estimate of $2^{151.5}$ gates and a range of $2^{135.5}$ to $2^{165.5}$; ML-KEM-768 and ML-KEM-1024 cost about $2^{215}$ and $2^{287}$. MATZOV's 2022 dual attack lowers the ML-KEM-512 central estimate to $2^{137.5}$; Ducas and Pulles (2023) dispute its heuristics. These RAM-model gate counts, which treat memory access as free, are converted into energy equivalents using the AES-based assumption; they are not measured energy values.

§GNFS formula output. NIST rates RSA-3072 equal to AES-128. The formula drops lower-order terms and puts it about 40× higher.

‡NIST category floors (about $2^{146}$, $2^{207}$ and $2^{272}$ gates), not attack estimates.

Strength values are NIST's comparison benchmarks. The energy figures come from different operation and energy models per algorithm and are not a calibrated ranking across algorithms.

Cat n is NIST's post-quantum security category. Concrete attack costs on post-quantum schemes, especially quantum ones, are hard to pin down, so NIST rates them against well-understood reference attacks instead of giving exact bit strengths. A scheme meets a category when attacks on it require resources comparable to or greater than the category's reference attack, across the metrics NIST considers relevant. For ML-KEM and ML-DSA, the bit values are shorthand for these benchmarks, not separate strength estimates.

| Category | At least as hard as | Approximate classical cost |
|:---:|---|---|
| 1 | Key search on AES-128 | $2^{143}$ gates |
| 2 | Collision search on SHA-256 / SHA3-256 | $2^{146}$ gates (SHA3-256 estimate) |
| 3 | Key search on AES-192 | $2^{207}$ gates |
| 4 | Collision search on SHA-384 / SHA3-384 | $2^{210}$ gates (SHA3-384 estimate) |
| 5 | Key search on AES-256 | $2^{272}$ gates |

¶ML-DSA-44 drops to category 1 if it is used with an approved random number generator rated below 192-bit security (NIST IR 8547, Table 3). ML-DSA draws random values when it generates keys, so a weaker generator lowers its rating.

Quantum entries are global-electricity equivalents where a resource estimate and the power assumption allow; the AES and post-quantum rows give gate counts or "Impractical" instead. Quantum figures for RSA-1024, RSA-3072, RSA-4096, ECC-160, P-224, P-384 and P-521 are this paper's cubic-scaling projections from the RSA-2048 and secp256k1 estimates, not published estimates for those sizes.

The secp256k1 quantum figures come from Babbush et al.; P-256 is inferred to cost about the same. Classically, secp256k1 is a little cheaper to attack: its special structure (an efficiently computable endomorphism, a fast map that lets the attack treat each group of three related points as one) lets Pollard rho run about √3 ≈ 1.7× faster, which the table's rounding shows as $2\times10^{8}$ vs. $3\times10^{8}$ years.

## Findings

Under these assumptions, classical attacks are limited by energy. At 80-bit security (RSA-1024, ECC-160), the cost is about 6 to 30 GWh: 6 to 30 seconds of global electricity, within the energy budget of a large data center. 30 GWh is a year of electricity for about 2,800 US homes. At 112-bit security (RSA-2048, P-224), it is hundreds to thousands of years. At 128-bit security (AES-128, RSA-3072, P-256), it is millions to hundreds of millions of years; estimates for ML-KEM-512 span $1\times10^{5}$ to $1\times10^{14}$ years. At the assumed rate, AES-128 alone equals about four seconds of the Sun's total output. At 256-bit security, the cost exceeds the mass-energy of the Milky Way.

Quantum attacks on RSA and ECC are limited by engineering. Gidney (2025) estimates factoring RSA-2048 in under a week on under a million noisy qubits: about 2–4 GWh. Babbush et al. (2026) estimate solving 256-bit ECDLP on secp256k1 with 1,200–1,450 logical qubits and 70–90 million Toffoli gates (three-qubit gates, the main cost on error-corrected machines), in 18–23 minutes on under half a million physical qubits: about 3–10 MWh at the assumed draw, less than a classical attack on RSA-1024. A machine primed in advance needs about 9 minutes once the key is known. Khattar et al. (2026) split the attack into a phase that runs before the target public key is known and one that runs after it. On one machine, the post-key phase drops to about 5 minutes; spread across up to 13 quantum-networked machines, or 37 classically networked ones, it takes about 21 seconds. This cuts latency, not total energy: every machine must still be primed, and under this paper's power assumption each would draw its full 10–25 MW while holding the primed state until a target key appears, a scenario Khattar et al. do not model. Moving from RSA-2048 to RSA-4096, or from P-256 to P-521, raises the quantum cost about 8×. Classically, the same steps raise it $10^{12}$ to $10^{40}$. Larger keys are no quantum defense.

AES, ML-KEM and ML-DSA are not exposed to Shor's algorithm. Grover's algorithm halves the effective AES key length in theory but parallelizes poorly; under NIST's depth limits, AES-128 key search costs about $2^{83}$ to $2^{117}$ logical gates, depending on the limit. Quantum sieving lowers the lattice-attack cost exponent only from about 0.292 to 0.257–0.265. Anthropic's November 2026 quasi-polynomial quantum algorithm for some module-lattice problems gains as the ring degree n grows. ML-KEM and ML-DSA fix n = 256 and raise security through the module rank k. The Cryptography Incident Review Group says even $2^{1000}$ quantum operations would fall far short against ML-KEM-512 and ML-DSA-44. Anthropic says the work lowers its long-term confidence in structured lattices compared with unstructured ones. That bears on algorithm agility, not on these figures. Yilei Chen's 2024 claim of a polynomial-time quantum LWE algorithm was withdrawn about a week later, after a bug was found. These statements describe current public results, not a guarantee against future advances.

NIST IR 8547 (final) deprecates RSA and ECDSA signatures, EdDSA, and Diffie-Hellman, MQV and RSA key establishment at every approved strength (112 bits and above; 128 for EdDSA) after 2030 and disallows them under NIST standards and guidelines after 2035. High-value federal systems other than national security systems face earlier deadlines under Executive Order 14412 and OMB Memorandum M-26-15: 2030 for key establishment and 2031 for signatures. The November 2024 draft deprecated only the 112-bit sets after 2030.

## Limitations

The quantum energy figures depend on the assumed 10–25 MW draw. No such machine exists and no power budget has been published; as a sensitivity assumption, the true figure could differ by 10× or more. The ECDLP runtime assumes fast-clock superconducting hardware ($10^{-3}$ physical error rate, planar connectivity). Babbush et al. distinguish fast-clock hardware (superconducting, photonic) from slow-clock hardware (neutral atoms, trapped ions), which would run much longer; this paper does not estimate energy for slow-clock machines.

GNFS figures above 1024 bits extrapolate an asymptotic formula and may be off 10–100× either way. They count processor energy only; memory and the matrix step would add more.

Memory is not in the energy model. Lattice sieving stores about $2^{0.2075d}$ vectors in lattice dimension d (Becker et al. 2016), about $2^{83}$ for ML-KEM-512 if the hardest step works in about 400 dimensions. The published gate counts treat access to that memory as free. Moving that much data may cost more energy than the arithmetic, so the ML-KEM rows understate the energy, other things equal. Pollard rho's memory is adjustable and small next to the work: parallel versions (van Oorschot and Wiener 1999) store only distinguished points, points with an easy-to-spot property such as a set number of leading zeros, and detect a collision when two walks reach the same one. Storing fewer points cuts memory at a small cost in time. The ECC rows are the least affected. Quantum sieving needs a fast quantum random-access memory (QRAM) of similar size, which is one reason those entries read "Impractical."

The AES, ECC and quantum rows multiply well-established operation counts by assumed energies per operation. No public benchmark gives AES or ECC operations per joule on attack hardware, and no published power budget exists for a fault-tolerant quantum computer. Until one appears, those rows are illustrative scenario estimates, not measured energy values. RSA is the exception: its baseline is a reported computation (about 30 GPU-years), converted to energy at an assumed 700 W per GPU. A 10–100× change in any per-operation energy changes no conclusion at 112 bits or above.

## Sources

- NIST SP 800-57 Part 1 Rev. 5, Recommendation for Key Management (2020): https://doi.org/10.6028/NIST.SP.800-57pt1r5
- NIST SP 800-131A Rev. 2, Transitioning the Use of Cryptographic Algorithms and Key Lengths (2019): https://doi.org/10.6028/NIST.SP.800-131Ar2
- NIST IR 8547 (final), Transition to Post-Quantum Cryptography Standards (October 27, 2026): https://doi.org/10.6028/NIST.IR.8547
- Executive Order 14412, Securing the Nation Against Advanced Cryptographic Attacks (June 22, 2026): https://www.whitehouse.gov/wp-content/uploads/2026/06/eo-14412.pdf
- OMB Memorandum M-26-15, Execution of the Migration to Post-Quantum Cryptography (June 24, 2026): https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf
- NIST FIPS 197 (AES), FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), SP 800-186 (elliptic curves).
- NIST, Submission Requirements and Evaluation Criteria for the Post-Quantum Cryptography Standardization Process (2016), Section 4.A.5 (security categories): https://csrc.nist.gov/CSRC/media/Projects/Post-Quantum-Cryptography/documents/call-for-proposals-final-dec-2016.pdf
- C. Gidney, How to factor 2048 bit RSA integers with less than a million noisy qubits (2025): https://arxiv.org/abs/2505.15917
- R. Babbush et al., Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations, PRX Quantum 7, 031001 (2026): https://doi.org/10.1103/j3xf-bw18
- T. Khattar, A. Zalcman, M. Ekerå, R. Babbush and C. Gidney, Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies, arXiv:2612.13694 (December 8, 2026): https://arxiv.org/abs/2612.13694
- P. C. van Oorschot and M. J. Wiener, Parallel Collision Search with Cryptanalytic Applications, J. Cryptology 12, 1–28 (1999): https://doi.org/10.1007/PL00003816
- MATZOV, Report on the Security of LWE: Improved Dual Lattice Attack (2022): https://doi.org/10.5281/zenodo.6412487
- R. Avanzi et al., CRYSTALS-Kyber Algorithm Specifications and Supporting Documentation, version 3.01 (January 31, 2021): https://www.pq-crystals.org/kyber/data/kyber-specification-round3-20210131.pdf
- P. Schwabe, CRYSTALS-Kyber round 3 presentation, NIST Third PQC Standardization Conference (2021): https://csrc.nist.gov/CSRC/media/Presentations/crystals-kyber-round-3-presentation/images-media/session-7-crystals-kyber-schwabe.pdf
- S. Bai et al., CRYSTALS-Dilithium Algorithm Specifications and Supporting Documentation, version 3.1 (2021).
- L. Ducas and L. Pulles, Does the Dual-Sieve Attack on Learning with Errors Even Work? (CRYPTO 2023).
- S. Jaques, M. Naehrig, M. Roetteler and F. Virdia, Implementing Grover Oracles for Quantum Key Search on AES and LowMC (EUROCRYPT 2020).
- T. Laarhoven, Sieving for Shortest Vectors in Lattices Using Angular Locality-Sensitive Hashing (CRYPTO 2015).
- A. Becker, L. Ducas, N. Gama and T. Laarhoven, New directions in nearest neighbor searching with applications to lattice sieving (SODA 2016).
- A. Chailloux and J. Loyer, Lattice Sieving via Quantum Random Walks (ASIACRYPT 2021).
- Y. Chen, Quantum Algorithms for Lattice Problems, IACR ePrint 2024/555 (withdrawn claim): https://eprint.iacr.org/2024/555
- S. A. Weis, RSA-896 (September 19, 2026): https://saweis.net/posts/rsa-896.html
- F. Boudot et al., Comparing the Difficulty of Factorization and Discrete Logarithm: a 240-digit Experiment (CRYPTO 2020), and the RSA-250 announcement (February 2020).
- Anthropic, lattice cryptography papers and Lean 4 formalization, formal-math repository on GitHub (November 30, 2026): https://github.com/anthropics/formal-math/tree/main/lattices
- Cryptography Incident Review Group, Initial Assessment of Anthropic's Findings on Lattice Cryptography (November 30, 2026): https://cirg.org/statements/1/
- Anthropic and OpenAI, Joint statement on recent advances in cryptography (December 5, 2026): https://www.anthropic.com/news/joint-statement-cryptography
- BleepingComputer, Google Chrome to block ECDSA P-256 CA certs amid cryptography warnings (December 4, 2026): https://bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings
- Reuters, Google, Mozilla move to ditch widely used cryptographic standard (December 6, 2026): https://www.chinadailyhk.com/hk/article/643805
- Microsoft Edge team, Post-quantum certificate changes coming to Microsoft Edge (December 4, 2026): https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/
- B. Schneier, AI's cryptography breakthroughs present a danger – and an opportunity, The Guardian (December 8, 2026): https://www.theguardian.com/commentisfree/2026/dec/08/ai-cryptography-digital-security
- Ember, Global Electricity Review 2026 (global demand 31,779 TWh in 2025): https://ember-energy.org/latest-insights/global-electricity-review-2026/
- U.S. Energy Information Administration, Electricity use in homes (about 10,500 kWh per household per year, 2020 RECS): https://www.eia.gov/energyexplained/use-of-energy/electricity-use-in-homes.php

<br>

## Revision history

| Date | Changes |
|---|---|
| December 10, 2026 | Added memory as a limiting factor (Summary, Limitations). Added Khattar et al. (2026) primed-attack latency; clarified Babbush et al. total versus post-key times. Corrected AES-256, ML-KEM-768, ML-KEM-1024 and ML-DSA-87 figures and the EdDSA strength threshold. Narrowed the RSA-1024/ECC-160 feasibility and CIRG claims. Fixed math rendering. |
| December 8, 2026 | Initial release. |


<br>

##
© 2026 ZTUnion LLC. Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/

Contact: info@ztunion.com
