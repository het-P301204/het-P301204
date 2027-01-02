<!--
  het-P301204 — profile README

  MOSTLY GENERATED. sync.mjs pulls repositories, topics, dates, language mix,
  test counts and commits from the GitHub API; build.mjs renders the SVGs;
  .github/workflows/refresh.yml runs both twice daily and commits on change.
  Regions between <!==REGION:START==> markers are overwritten — do not hand-edit
  SUMMARY, INDEX, ACTIVITY or TESTS.

  ADDING A REPOSITORY needs no edit here at all. Tag it on GitHub and
  record.json topicMap classifies it. Optionally add a record.json "notes"
  entry for the prose a generator cannot write: what to read first, why it
  exists. Anything unclassifiable opens a self-closing issue.

  HAND-WRITTEN: this header, the intro paragraph, the mermaid diagram, the
  bench section and the footer.

  INTERACTION NOTE: chip hrefs must target #user-content-* because GitHub
  prefixes id attributes but leaves hrefs alone. Fragment navigation into a
  closed <details> opens it — and every ancestor — so a repo link opens its
  domain too. Do not remove the bare <a id="..."> tags; they are the targets.
-->

<div align="center">

<picture>
  <source media="(max-width: 620px)" srcset="assets/record-mobile.svg">
  <img src="assets/record.svg" width="100%" alt="Record of work — repositories plotted by security domain over time">
</picture>

<a href="#user-content-d-assurance"><kbd> ASSURANCE </kbd></a>
<a href="#user-content-d-engineering"><kbd> ENGINEERING </kbd></a>
<a href="#user-content-d-detection"><kbd> DETECTION </kbd></a>
<a href="#user-content-d-appsec"><kbd> APPSEC </kbd></a>
<a href="#user-content-d-cloud"><kbd> CLOUD </kbd></a>
<a href="#user-content-d-offensive"><kbd> OFFENSIVE </kbd></a>
<a href="#user-content-d-aisec"><kbd> AI SECURITY </kbd></a>

<br>

<a href="#user-content-r-trustedge"><kbd> ↳ &nbsp;NEW HERE? START WITH TRUSTEDGE &nbsp;</kbd></a>
<a href="https://github.com/het-P301204/het-P301204/issues/new?template=teardown.md&title=teardown%7C%3CYOUR%20TOPIC%3E"><kbd> ⊕ &nbsp;REQUEST A TEARDOWN &nbsp;</kbd></a>

<img src="assets/divider.svg" width="100%" alt="">

</div>

I work on the load-bearing parts of security — how a control is evidenced, how
risk becomes a number someone can act on, and how a system tells you it is
being abused. I am mostly interested in why things fail and what makes them
hold.

<!--TESTS:START-->
**4,931 tests** across the lab — AegisLens 108, TrustEdge 601, Pedigree 198, NullFire 424, BlackOut 230, AfterLife 290, sunset 44, credscope 93, sleeper 230, tombstone 497, parallax 191, throughline 150, ripple 523, NEXUS 170, interlock 553, touchstone 629. Counted from each repository's own README, not asserted here.
<!--TESTS:END-->

## Index

<!--SUMMARY:START-->
29 repositories across 7 of 7 domains. Open a domain, then open a repository — the second level is where the evidence is. Repository names link straight to the code.
<!--SUMMARY:END-->

<!--INDEX:START-->
<details id="domain-assurance">
<summary><b>ASSURANCE</b> &nbsp;<sub>iso 27001 / isms / controls / evidence &nbsp;—&nbsp; 8 repositories</sub></summary>
<a id="d-assurance"></a>

<details id="repo-securebridge-assurance">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/SecureBridge-ISMS-360">SecureBridge</a></b> &nbsp;<sub>a whole ISMS, end to end</sub></summary>
<a id="r-securebridge"></a>

An interactive, evidence-driven ISO 27001 Integrated ISMS portfolio for SecureBridge Technologies Pvt. Ltd., connecting governance, risk, controls, policies, audits, evidence, management review, and certification readiness across 10 interconnected GRC projects.

| | |
| :-- | :-- |
| **Live demo** | [het-p301204.github.io/SecureBridge-ISMS-360](https://het-p301204.github.io/SecureBridge-ISMS-360/) |
| **Read first** | The risk register and the control-to-evidence mapping. |

</details>

<details id="repo-aegislens-assurance">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/AegisLens-security-workbench">AegisLens</a></b> &nbsp;<sub>evidence in, risk scored, report out</sub></summary>
<a id="r-aegislens"></a>

AegisLens is an educational and defensive security assessment workbench using synthetic data. It is not a replacement for a SIEM, GRC platform, vulnerability scanner, or professional security audit.

| | |
| :-- | :-- |
| **Live demo** | [het-p301204.github.io/AegisLens-security-workbench](https://het-p301204.github.io/AegisLens-security-workbench/) |
| **Stack** | `TypeScript` `Python` `CSS` |
| **Evidence** | 108 tests, CI |
| **Read first** | `backend/tests` — if you want to know whether I can actually build. |
| **Also in** | [ENGINEERING](#user-content-r-aegislens-engineering) |

</details>

<details id="repo-sunset-assurance">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/sunset">sunset</a></b> &nbsp;<sub>what breaks when the cryptography expires</sub></summary>
<a id="r-sunset"></a>

Cryptographic posture and post-quantum migration triage. Turns a CycloneDX CBOM into a deadline-anchored, risk-ranked migration plan — and says plainly what it could not assess. Offline, deterministic, no network.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `CSS` `Python` |
| **Evidence** | 44 tests, CI |
| **Runs** | Offline and deterministic. No network. |
| **Read first** | The triage output - especially the section listing what it could not assess. |

</details>

<details id="repo-tombstone-assurance">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/tombstone">tombstone</a></b> &nbsp;<sub>when retention and erasure collide</sub></summary>
<a id="r-tombstone"></a>

Retention x erasure reconciliation for security telemetry. Finds where security retention floors and privacy erasure obligations collide field by field, decides whether deletion is technically achievable, and emits machine-readable deletion metadata. Offline, deterministic, no dependencies beyond React.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `HTML` `JavaScript` |
| **Evidence** | 497 tests, CI |
| **Read first** | A field where the retention floor and the erasure obligation cannot both be met. |
| **Also in** | [DETECTION](#user-content-r-tombstone-detection) |

</details>

<details id="repo-parallax-assurance">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/parallax">parallax</a></b> &nbsp;<sub>numbers that cannot carry the decision</sub></summary>
<a id="r-parallax"></a>

Risk register measurement auditor. Finds where a qualitative risk register's numbers cannot support the decisions built on them, and triages the few risks worth quantifying.

| | |
| :-- | :-- |
| **Live demo** | [het-p301204.github.io/parallax](https://het-p301204.github.io/parallax/) |
| **Stack** | `TypeScript` `JavaScript` `CSS` |
| **Evidence** | 191 tests |
| **Read first** | The triage — which few risks are actually worth quantifying. |

</details>

<details id="repo-nexus-assurance">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/NEXUS">NEXUS</a></b></summary>
<a id="r-nexus"></a>

EU Cyber Resilience Act Article 14 reportability and Clock of Record: evidence-backed reporting decisions, five separate timestamps, and a hash-chained audit ledger. Decision support, not legal advice.

| | |
| :-- | :-- |
| **Live demo** | [het-p301204.github.io/NEXUS](https://het-p301204.github.io/NEXUS/) |
| **Stack** | `TypeScript` `JavaScript` `CSS` |
| **Evidence** | 170 tests |

</details>

<details id="repo-latticezero-assurance">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/LatticeZero">LatticeZero</a></b></summary>
<a id="r-latticezero"></a>

Post-quantum security, measured — not imagined. Open-source PQC lab: real ML-KEM, ML-DSA and SLH-DSA operations, hybrid TLS 1.3 handshakes, benchmarks and a quantum-readiness scanner.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `Python` `CSS` |
| **Evidence** | CI |
| **Also in** | [ENGINEERING](#user-content-r-latticezero-engineering) |

</details>

<details id="repo-protocolx-assurance">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/ProtocolX">ProtocolX</a></b></summary>
<a id="r-protocolx"></a>

ProtocolX — Engineering the Next Internet. Open-source lab for TLS 1.3, QUIC, HTTP/3, ECH, encrypted DNS and hybrid post-quantum key exchange: real connections, replayable handshakes, netem impairment and honest benchmarks.

| | |
| :-- | :-- |
| **Stack** | `Go` `TypeScript` `Dockerfile` |
| **Evidence** | CI |

</details>

<sub>What I am chasing here: the smallest honest evidence set that proves a control operates.</sub>

</details>

<details id="domain-engineering">
<summary><b>ENGINEERING</b> &nbsp;<sub>tooling / automation / pipelines &nbsp;—&nbsp; 5 repositories</sub></summary>
<a id="d-engineering"></a>

<details id="repo-aegislens-engineering">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/AegisLens-security-workbench">AegisLens</a></b> &nbsp;<sub>evidence in, risk scored, report out</sub></summary>
<a id="r-aegislens-engineering"></a>

AegisLens is an educational and defensive security assessment workbench using synthetic data. It is not a replacement for a SIEM, GRC platform, vulnerability scanner, or professional security audit.

| | |
| :-- | :-- |
| **Live demo** | [het-p301204.github.io/AegisLens-security-workbench](https://het-p301204.github.io/AegisLens-security-workbench/) |
| **Stack** | `TypeScript` `Python` `CSS` |
| **Evidence** | 108 tests, CI |
| **Read first** | `backend/tests` — if you want to know whether I can actually build. |
| **Also in** | [ASSURANCE](#user-content-r-aegislens) |

</details>

<details id="repo-trustedge-engineering">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/TrustEdge-AWS-IAM-analyzer">TrustEdge</a></b> &nbsp;<sub>who outside your AWS account can get inside it</sub></summary>
<a id="r-trustedge"></a>

Grades who outside an AWS account can become an identity inside it, ranked by exposure x blast radius. Offline IAM trust-policy analyzer - no credentials, no API calls, zero dependencies.

| | |
| :-- | :-- |
| **Stack** | `Python` `Dockerfile` |
| **Evidence** | 601 tests, CI |
| **Runs** | Offline. No credentials, no API calls, nothing leaves the machine. |
| **Read first** | The trust-policy grading logic — that is where the argument is. |
| **Also in** | [CLOUD](#user-content-r-trustedge-cloud) |

</details>

<details id="repo-pedigree-engineering">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/Pedigree-npm-provenance-gate">Pedigree</a></b> &nbsp;<sub>where did this dependency actually come from</sub></summary>
<a id="r-pedigree"></a>

Consumer-side npm provenance verification and policy enforcement. Verifies each dependency's origin against an expected source, then tells you what would break if you enforced it today. Verifies origin - not the absence of malicious code.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `JavaScript` |
| **Evidence** | 198 tests, CI |
| **Read first** | The dry-run report — what would break if you enforced the policy today. |
| **Also in** | [APPSEC](#user-content-r-pedigree-appsec) |

</details>

<details id="repo-coldstart-engineering">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/COLDSTART">COLDSTART</a></b></summary>
<a id="r-coldstart"></a>

Recovery-plan feasibility checker: models disaster recovery as a dependency graph and proves whether a valid recovery order exists from the state the disaster leaves behind.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `JavaScript` `CSS` |

</details>

<details id="repo-latticezero-engineering">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/LatticeZero">LatticeZero</a></b></summary>
<a id="r-latticezero-engineering"></a>

Post-quantum security, measured — not imagined. Open-source PQC lab: real ML-KEM, ML-DSA and SLH-DSA operations, hybrid TLS 1.3 handshakes, benchmarks and a quantum-readiness scanner.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `Python` `CSS` |
| **Evidence** | CI |
| **Also in** | [ASSURANCE](#user-content-r-latticezero) |

</details>

<sub>Security work only counts once it runs unattended. This row is the difference between an opinion and a tool.</sub>

</details>

<details id="domain-detection">
<summary><b>DETECTION</b> &nbsp;<sub>telemetry / signals / triage &nbsp;—&nbsp; 7 repositories</sub></summary>
<a id="d-detection"></a>

<details id="repo-pingmaster-detection">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/PingMaster">PingMaster</a></b> &nbsp;<sub>ping, with a graph</sub></summary>
<a id="r-pingmaster"></a>

Ping, but with a graph. A simple, cross-platform tool for visualizing network latency. 🚀  A lightweight, intuitive, and cross-platform graphical ping for developers and network administrators.

| | |
| :-- | :-- |
| **Stack** | `Rust` `Roff` `Dockerfile` |

</details>

<details id="repo-nullfire-detection">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/NullFire">NullFire</a></b> &nbsp;<sub>the Sigma rules that can never fire</sub></summary>
<a id="r-nullfire"></a>

Detection Matchability Analyzer - finds the Sigma rules that can never match your real post-pipeline data, explains why, and generates the minimal event that would prove each one can fire.

| | |
| :-- | :-- |
| **Stack** | `Python` |
| **Evidence** | 424 tests, CI |
| **Read first** | The matchability analysis — why a rule is dead against your real data. |

</details>

<details id="repo-blackout-detection">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/BlackOut">BlackOut</a></b> &nbsp;<sub>one control failure, followed all the way through</sub></summary>
<a id="r-blackout"></a>

Security control failure & detection lab: an authorization fail-open, its exploit, root cause, fix, detection rule and regression test. Local red/blue lab, synthetic data only.

| | |
| :-- | :-- |
| **Stack** | `Python` `CSS` `JavaScript` |
| **Evidence** | 230 tests, CI |
| **Read first** | The exploit, then the detection rule written against it. |
| **Also in** | [APPSEC](#user-content-r-blackout-appsec) · [OFFENSIVE](#user-content-r-blackout-offensive) |

</details>

<details id="repo-afterlife-detection">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/AfterLife">AfterLife</a></b> &nbsp;<sub>the password reset worked; the attacker stayed</sub></summary>
<a id="r-afterlife"></a>

Revocation persistence detection lab: when the password reset succeeds but the attacker never leaves. Reproduces the Strapi CVE-2026-22706 conditional-revocation bug, its fix, a three-rule detection pack, and the naive rule that misses it.

| | |
| :-- | :-- |
| **Stack** | `Python` `JavaScript` `CSS` |
| **Evidence** | 290 tests, CI |
| **Read first** | The naive detection rule that misses it - that contrast is the point. |
| **Also in** | [APPSEC](#user-content-r-afterlife-appsec) · [OFFENSIVE](#user-content-r-afterlife-offensive) |

</details>

<details id="repo-tombstone-detection">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/tombstone">tombstone</a></b> &nbsp;<sub>when retention and erasure collide</sub></summary>
<a id="r-tombstone-detection"></a>

Retention x erasure reconciliation for security telemetry. Finds where security retention floors and privacy erasure obligations collide field by field, decides whether deletion is technically achievable, and emits machine-readable deletion metadata. Offline, deterministic, no dependencies beyond React.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `HTML` `JavaScript` |
| **Evidence** | 497 tests, CI |
| **Read first** | A field where the retention floor and the erasure obligation cannot both be met. |
| **Also in** | [ASSURANCE](#user-content-r-tombstone) |

</details>

<details id="repo-throughline-detection">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/throughline">throughline</a></b></summary>
<a id="r-throughline"></a>

Can your telemetry actually connect the dots? An offline incident-response correlation-readiness analyzer: reads log-source schemas and reports which investigative pivots are possible, which break, exactly where, and which are genuinely undetermined.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `JavaScript` `CSS` |
| **Evidence** | 150 tests, CI |

</details>

<details id="repo-tourniquet-detection">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/TOURNIQUET">TOURNIQUET</a></b></summary>
<a id="r-tourniquet"></a>

Remediation sequencing planner that models forensic evidence loss before destructive security changes.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `CSS` `JavaScript` |

</details>

<sub>A control you cannot observe failing is a control you are trusting on faith.</sub>

</details>

<details id="domain-appsec">
<summary><b>APPSEC</b> &nbsp;<sub>secure sdlc / code review / supply chain &nbsp;—&nbsp; 8 repositories</sub></summary>
<a id="d-appsec"></a>

<details id="repo-pedigree-appsec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/Pedigree-npm-provenance-gate">Pedigree</a></b> &nbsp;<sub>where did this dependency actually come from</sub></summary>
<a id="r-pedigree-appsec"></a>

Consumer-side npm provenance verification and policy enforcement. Verifies each dependency's origin against an expected source, then tells you what would break if you enforced it today. Verifies origin - not the absence of malicious code.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `JavaScript` |
| **Evidence** | 198 tests, CI |
| **Read first** | The dry-run report — what would break if you enforced the policy today. |
| **Also in** | [ENGINEERING](#user-content-r-pedigree) |

</details>

<details id="repo-blackout-appsec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/BlackOut">BlackOut</a></b> &nbsp;<sub>one control failure, followed all the way through</sub></summary>
<a id="r-blackout-appsec"></a>

Security control failure & detection lab: an authorization fail-open, its exploit, root cause, fix, detection rule and regression test. Local red/blue lab, synthetic data only.

| | |
| :-- | :-- |
| **Stack** | `Python` `CSS` `JavaScript` |
| **Evidence** | 230 tests, CI |
| **Read first** | The exploit, then the detection rule written against it. |
| **Also in** | [DETECTION](#user-content-r-blackout) · [OFFENSIVE](#user-content-r-blackout-offensive) |

</details>

<details id="repo-afterlife-appsec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/AfterLife">AfterLife</a></b> &nbsp;<sub>the password reset worked; the attacker stayed</sub></summary>
<a id="r-afterlife-appsec"></a>

Revocation persistence detection lab: when the password reset succeeds but the attacker never leaves. Reproduces the Strapi CVE-2026-22706 conditional-revocation bug, its fix, a three-rule detection pack, and the naive rule that misses it.

| | |
| :-- | :-- |
| **Stack** | `Python` `JavaScript` `CSS` |
| **Evidence** | 290 tests, CI |
| **Read first** | The naive detection rule that misses it - that contrast is the point. |
| **Also in** | [DETECTION](#user-content-r-afterlife) · [OFFENSIVE](#user-content-r-afterlife-offensive) |

</details>

<details id="repo-spectre-appsec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/spectre-ssrf-lab">Spectre</a></b> &nbsp;<sub>seven services, thirteen ways in</sub></summary>
<a id="r-spectre"></a>

Self-contained SSRF research lab — 7 services, 13 scenarios, 6 bypass techniques, detection rules, and an animated dashboard. All on 127.0.0.1.

| | |
| :-- | :-- |
| **Stack** | `Python` `HTML` `PowerShell` |
| **Read first** | The bypass techniques, then the detection rules written against them. |
| **Also in** | [OFFENSIVE](#user-content-r-spectre-offensive) |

</details>

<details id="repo-handler-appsec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/handler">handler</a></b> &nbsp;<sub>what a toolset can do in combination</sub></summary>
<a id="r-handler-appsec"></a>

Capability composition analysis for AI agent tool configurations. Finds what a toolset can do in combination, attributes each finding to exact tools, and computes the minimal change that breaks the path. Static, offline, deterministic.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `CSS` `JavaScript` |
| **Evidence** | CI |
| **Read first** | The minimal change that breaks the capability path. |
| **Also in** | [AI SECURITY](#user-content-r-handler) |

</details>

<details id="repo-deadweight-appsec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/deadweight">deadweight</a></b> &nbsp;<sub>what happens when you load the model</sub></summary>
<a id="r-deadweight"></a>

AI model and skill supply-chain analyzer. Answers what happens when an AI artifact is loaded - without ever loading it.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `JavaScript` `CSS` |
| **Evidence** | CI |
| **Read first** | The pickle analysis — it answers the question without ever executing the artifact. |
| **Also in** | [AI SECURITY](#user-content-r-deadweight-aisec) |

</details>

<details id="repo-ripple-appsec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/ripple">ripple</a></b></summary>
<a id="r-ripple"></a>

Software supply-chain attack surface scanner: dependency confusion, typosquatting and package-risk signals. Read-only, offline by default.

| | |
| :-- | :-- |
| **Stack** | `Python` `TypeScript` `JavaScript` |
| **Evidence** | 523 tests |

</details>

<details id="repo-interlock-appsec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/interlock">interlock</a></b></summary>
<a id="r-interlock"></a>

INTERLOCK — PLC Safety Logic Integrity & Impact Analyzer. Turns PLC project changes (Rockwell L5X) into safety-impact evidence: symbolic scan, firing-condition analysis, AOI blast radius, alarm-path suppression, evidence-backed review set.

| | |
| :-- | :-- |
| **Live demo** | [het-p301204.github.io/interlock](https://het-p301204.github.io/interlock/) |
| **Stack** | `TypeScript` `CSS` `JavaScript` |
| **Evidence** | 553 tests |

</details>

<sub>Most of what breaks applications is authorisation and trust in things you did not write.</sub>

</details>

<details id="domain-cloud">
<summary><b>CLOUD</b> &nbsp;<sub>identity / posture / logging / iac &nbsp;—&nbsp; 3 repositories</sub></summary>
<a id="d-cloud"></a>

<details id="repo-trustedge-cloud">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/TrustEdge-AWS-IAM-analyzer">TrustEdge</a></b> &nbsp;<sub>who outside your AWS account can get inside it</sub></summary>
<a id="r-trustedge-cloud"></a>

Grades who outside an AWS account can become an identity inside it, ranked by exposure x blast radius. Offline IAM trust-policy analyzer - no credentials, no API calls, zero dependencies.

| | |
| :-- | :-- |
| **Stack** | `Python` `Dockerfile` |
| **Evidence** | 601 tests, CI |
| **Runs** | Offline. No credentials, no API calls, nothing leaves the machine. |
| **Read first** | The trust-policy grading logic — that is where the argument is. |
| **Also in** | [ENGINEERING](#user-content-r-trustedge) |

</details>

<details id="repo-credscope-cloud">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/credscope">credscope</a></b> &nbsp;<sub>what the credential can actually do</sub></summary>
<a id="r-credscope"></a>

Non-Human Identity attack surface assessment — know what the credential can actually do

| | |
| :-- | :-- |
| **Stack** | `Python` `HTML` |
| **Evidence** | 93 tests |
| **Read first** | The blast-radius scoring — a key is only as interesting as its reach. |
| **Also in** | [OFFENSIVE](#user-content-r-credscope-offensive) |

</details>

<details id="repo-sleeper-cloud">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/sleeper">sleeper</a></b> &nbsp;<sub>the grant nobody revoked</sub></summary>
<a id="r-sleeper"></a>

OAuth grant drift & detectability review. Offline, deterministic, evidence-bounded — reach scored independently of detectability.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `Python` `JavaScript` |
| **Evidence** | 230 tests, CI |
| **Runs** | Offline and deterministic. |
| **Read first** | Where reach and detectability disagree — that gap is the finding. |

</details>

<sub>The gap between what a cloud provider promises, what a framework asks for, and what the policy actually permits.</sub>

</details>

<details id="domain-offensive">
<summary><b>OFFENSIVE</b> &nbsp;<sub>attack paths / control validation &nbsp;—&nbsp; 6 repositories</sub></summary>
<a id="d-offensive"></a>

<details id="repo-blackout-offensive">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/BlackOut">BlackOut</a></b> &nbsp;<sub>one control failure, followed all the way through</sub></summary>
<a id="r-blackout-offensive"></a>

Security control failure & detection lab: an authorization fail-open, its exploit, root cause, fix, detection rule and regression test. Local red/blue lab, synthetic data only.

| | |
| :-- | :-- |
| **Stack** | `Python` `CSS` `JavaScript` |
| **Evidence** | 230 tests, CI |
| **Read first** | The exploit, then the detection rule written against it. |
| **Also in** | [DETECTION](#user-content-r-blackout) · [APPSEC](#user-content-r-blackout-appsec) |

</details>

<details id="repo-afterlife-offensive">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/AfterLife">AfterLife</a></b> &nbsp;<sub>the password reset worked; the attacker stayed</sub></summary>
<a id="r-afterlife-offensive"></a>

Revocation persistence detection lab: when the password reset succeeds but the attacker never leaves. Reproduces the Strapi CVE-2026-22706 conditional-revocation bug, its fix, a three-rule detection pack, and the naive rule that misses it.

| | |
| :-- | :-- |
| **Stack** | `Python` `JavaScript` `CSS` |
| **Evidence** | 290 tests, CI |
| **Read first** | The naive detection rule that misses it - that contrast is the point. |
| **Also in** | [DETECTION](#user-content-r-afterlife) · [APPSEC](#user-content-r-afterlife-appsec) |

</details>

<details id="repo-spectre-offensive">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/spectre-ssrf-lab">Spectre</a></b> &nbsp;<sub>seven services, thirteen ways in</sub></summary>
<a id="r-spectre-offensive"></a>

Self-contained SSRF research lab — 7 services, 13 scenarios, 6 bypass techniques, detection rules, and an animated dashboard. All on 127.0.0.1.

| | |
| :-- | :-- |
| **Stack** | `Python` `HTML` `PowerShell` |
| **Read first** | The bypass techniques, then the detection rules written against them. |
| **Also in** | [APPSEC](#user-content-r-spectre) |

</details>

<details id="repo-credscope-offensive">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/credscope">credscope</a></b> &nbsp;<sub>what the credential can actually do</sub></summary>
<a id="r-credscope-offensive"></a>

Non-Human Identity attack surface assessment — know what the credential can actually do

| | |
| :-- | :-- |
| **Stack** | `Python` `HTML` |
| **Evidence** | 93 tests |
| **Read first** | The blast-radius scoring — a key is only as interesting as its reach. |
| **Also in** | [CLOUD](#user-content-r-credscope) |

</details>

<details id="repo-sigil-offensive">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/sigil">sigil</a></b></summary>
<a id="r-sigil"></a>

Offline ADCS ESC1-ESC17 Vulnerability Intelligence Platform — BloodHound CE analysis, no data leaves your machine

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `Python` `JavaScript` |

</details>

<details id="repo-touchstone-offensive">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/touchstone">touchstone</a></b></summary>
<a id="r-touchstone"></a>

Independent evidence scorecard for CISA Secure by Design Pledge commitments: what public evidence can measure, what it cannot, and a reproducible run behind every number.

| | |
| :-- | :-- |
| **Live demo** | [het-p301204.github.io/touchstone](https://het-p301204.github.io/touchstone/) |
| **Stack** | `TypeScript` `HTML` `JavaScript` |
| **Evidence** | 629 tests |

</details>

<sub>Offence here exists to validate the defensive work above, not as a separate hobby.</sub>

</details>

<details id="domain-aisec">
<summary><b>AI SECURITY</b> &nbsp;<sub>model supply chain / agent capability &nbsp;—&nbsp; 5 repositories</sub></summary>
<a id="d-aisec"></a>

<details id="repo-handler-aisec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/handler">handler</a></b> &nbsp;<sub>what a toolset can do in combination</sub></summary>
<a id="r-handler"></a>

Capability composition analysis for AI agent tool configurations. Finds what a toolset can do in combination, attributes each finding to exact tools, and computes the minimal change that breaks the path. Static, offline, deterministic.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `CSS` `JavaScript` |
| **Evidence** | CI |
| **Read first** | The minimal change that breaks the capability path. |
| **Also in** | [APPSEC](#user-content-r-handler-appsec) |

</details>

<details id="repo-deadweight-aisec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/deadweight">deadweight</a></b> &nbsp;<sub>what happens when you load the model</sub></summary>
<a id="r-deadweight-aisec"></a>

AI model and skill supply-chain analyzer. Answers what happens when an AI artifact is loaded - without ever loading it.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `JavaScript` `CSS` |
| **Evidence** | CI |
| **Read first** | The pickle analysis — it answers the question without ever executing the artifact. |
| **Also in** | [APPSEC](#user-content-r-deadweight) |

</details>

<details id="repo-regent-aisec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/regent">regent</a></b></summary>
<a id="r-regent"></a>

Reconstructs the authority chain behind AI-agent actions and verifies that delegated authority never silently expands. Deterministic delegation-chain verifier: attribution, authority monotonicity, action-time authorization.

| | |
| :-- | :-- |
| **Stack** | `TypeScript` `CSS` `JavaScript` |
| **Evidence** | CI |

</details>

<details id="repo-heliumwidget-aisec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/HeliumWidget">HeliumWidget</a></b></summary>
<a id="r-heliumwidget"></a>

Know when your coding agent needs you, without watching it. A quiet glass pill for Claude Code, Codex, Antigravity, Gemini CLI, Cursor and Copilot. Windows and Linux, fully offline.

| | |
| :-- | :-- |
| **Stack** | `Rust` `JavaScript` `TypeScript` |
| **Evidence** | CI |

</details>

<details id="repo-arc-aisec">
<summary>&nbsp;<b><a href="https://github.com/het-P301204/arc">arc</a></b></summary>
<a id="r-arc"></a>

A technical lead for Claude Code: decides if agents are worth it, isolates their work in Git worktrees, checks it itself, and merges only what passes and you approve. With a local dashboard.

| | |
| :-- | :-- |
| **Stack** | `Python` `Mermaid` `JavaScript` |
| **Evidence** | CI |

</details>

<sub>The novel part is not the model. It is what loading an artifact, or composing a toolset, quietly grants.</sub>

</details>
<!--INDEX:END-->

<details id="how-they-fit">
<summary><b>HOW THE WORK FITS TOGETHER</b> &nbsp;<sub>one diagram — click it to zoom</sub></summary>
<a id="d-fit"></a>

```mermaid
flowchart LR
  G["GOVERN<br/><i>what must be true</i>"]
  O["OBSERVE<br/><i>what is actually true</i>"]
  B["BREAK<br/><i>how it fails</i>"]
  D["DETECT<br/><i>would you notice</i>"]
  V["VALUE<br/><i>what is it worth</i>"]

  G -. "controls, deadlines, obligations" .-> O
  O -. "findings" .-> V
  B -. "a failure, and a rule for it" .-> D
  D -. "coverage you can trust" .-> V
  V -. "what to fix first" .-> G
```

The diagram is domain-level now rather than naming every repository — at
sixteen that stopped being readable. The **Index** above is the navigation;
every repository sits under the domain it belongs to, and the chart shows
when each one landed.

**The arrows are dashed for a reason.** These are separate tools, not an
integrated platform. The loop describes how the *questions* relate, not how
the code does. Closing it for real is the interesting problem, and it is not
done.

</details>

<details id="the-bench">
<summary><b>ON THE BENCH</b> &nbsp;<sub>what the lab is doing right now — updated by Elis, not by me</sub></summary>
<a id="d-bench"></a>

**Latest commits across every repository**

<!--ACTIVITY:START-->
- `b46b7f4` **[arc](https://github.com/het-P301204/arc)** — Install also when PowerShell 7 starts Windows PowerShell <sub>15h ago</sub>
- `0a48119` **[arc](https://github.com/het-P301204/arc)** — Draw the flow in the README, show failed tests in full, run them in four <sub>15h ago</sub>
- `a9ac9f3` **[arc](https://github.com/het-P301204/arc)** — ARC 0.1.0: a technical lead for Claude Code <sub>15h ago</sub>
- `0b1b2d5` **[HeliumWidget](https://github.com/het-P301204/HeliumWidget)** — Keep the Linux test inside its own folder <sub>16h ago</sub>
- `3544fe4` **[HeliumWidget](https://github.com/het-P301204/HeliumWidget)** — HeliumWidget 1.0.0 <sub>16h ago</sub>
<!--ACTIVITY:END-->

**The queue.** Anyone can add to it — the
[`REQUEST A TEARDOWN`](https://github.com/het-P301204/het-P301204/issues/new?template=teardown.md&title=teardown%7C%3CYOUR%20TOPIC%3E)
link opens a prefilled issue, an Action sanitises the title, appends it here
and closes the issue. I work through it in roughly the order it arrives.

<!--QUEUE:START-->
| In the queue | Requested by | Issue |
| :-- | :-- | :-- |
| S3 bucket policy evaluation order | [@het-P301204](https://github.com/het-P301204) | [#1](../../issues/1) |
<!--QUEUE:END-->

<sub>Think a repository is filed under the wrong domain?
<a href="https://github.com/het-P301204/het-P301204/issues/new?template=classify.md&title=classify%7C%3CREPO%3E%7C%3CDOMAIN%3E">Say so</a> —
I would rather be corrected than flattering about my own work.</sub>

</details>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

<div align="center">

<sub>This is the workshop. The <b><a href="https://hetpatel-lemon.vercel.app">portfolio</a></b> is where the story is.</sub>

<br><br>

<a href="https://hetpatel-lemon.vercel.app"><kbd> hetpatel-lemon.vercel.app </kbd></a>
<a href="https://www.linkedin.com/in/het-patel-913017345/"><kbd> LINKEDIN </kbd></a>
<a href="mailto:phb_hetpatel@outlook.com"><kbd> EMAIL </kbd></a>

<br>

<sub>The chart above rebuilds itself from the GitHub API every day. Every project uses synthetic data.</sub>

</div>
