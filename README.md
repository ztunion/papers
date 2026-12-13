# ZTUnion Papers

Long-form papers on security architecture, applied cryptography, identity and authorization, and AI security.

Each paper is a Markdown file with its version history kept in the repository. Papers are sourced and dated, and some are updated as their subject develops; each update is tagged with its version and date.

<br>


- [AI and Cryptography](AI%20and%20Cryptography.md) — Written for security teams: a sourced account of the December 2026 disclosures of AI-found weaknesses in cryptography in current use. It separates confirmed facts from rumor and interpretation, and covers the March 2027 browser deadline that followed. It reviews how AI is changing cryptanalysis, verification, and migration, and how much AI systems depend on cryptography. It closes with practical steps built on visibility, crypto agility, and resilience.
  
<br>

- [The Energy Cost of Breaking AES, RSA, ECC, ML-KEM and ML-DSA](Energy%20Cost%20of%20Breaking%20Cryptography.md) - How much energy does it take to break today's cryptography? This paper expresses every attack in one unit, time of global electricity, so today's attacks and quantum attacks can be compared directly. With today's computers, breaking AES-128 would take about 20 million years of the world's electricity. A cryptographically relevant quantum computer (CRQC), one large enough to break RSA and elliptic-curve cryptography, would need only a few seconds' worth for RSA-2048 and a few milliseconds' worth for 256-bit elliptic curves. Larger RSA and ECC keys barely help. AES, ML-KEM and ML-DSA remain out of reach. The figures are scenario estimates based on public research and stated assumptions, and we update them as estimates change.
  
<br>

- [Possession Is Not Permission: Complete Mediation at the API Boundary](Complete%20Mediation%20at%20the%20API%20Boundary.md) - AI-assisted attack frameworks such as ARTEX use stolen but valid credentials for operations those credentials were never meant for. This paper applies complete mediation, a principle operating systems have enforced for decades, to API calls. It states the requirements any API-boundary enforcement point must meet, uses ZAF as a reference design, predicts how mediation would respond to ARTEX operations and nine reported incidents, and sets out a validation plan with success criteria fixed in advance.

<br>

## Contact

info@ztunion.com · [ztunion.com](https://www.ztunion.com/)
