<div align="center">

# Intra-handshake.fail (CVE-2026-33697): </br> High-severity CVE in Attested TLS

[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

![screenshot](images/logo.png)

</div>


## Detailed vulnerability disclosure timeline

- our initial disclosure to vendor: 07 Oct, 2025
- acknowledgement by vendor: 14 Dec, 2025
- [public announcement](https://web.archive.org/web/20260227160554/https://www.ultraviolet.rs/blog/tee-tls-privacy/) by vendor: 27 Feb, 2026
- [security advisory issued](https://github.com/ultravioletrs/cocos/security/advisories/GHSA-vfgg-mvxx-mgg7): 23 March, 2026 [**Severity = HIGH (CVSS 7.8)**]
- CVE ([CVE-2026-33697](https://www.cve.org/CVERecord?id=CVE-2026-33697)) published: 26 March, 2026 [**Severity = HIGH (CVSS 7.5)**]

### Comparison with other vulnerabilities in confidential computing literature
- [TDXdown](https://dl.acm.org/doi/10.1145/3658644.3690230): CVSS 2.5 by [Intel](https://www.intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2024-10-08-001.html)
- [Staleus](https://xca-attacks.github.io/staleus/staleus_usenix26.pdf): [CVE-2025-54509](https://nvd.nist.gov/vuln/detail/CVE-2025-54509): CVSS 4.0
- [BreakFAST](https://xca-attacks.github.io/breakfast/breakfast_oakland26.pdf): [CVE-2025-61972](https://nvd.nist.gov/vuln/detail/CVE-2025-6197): CVSS 4.2 and [CVE-2025-61971](https://nvd.nist.gov/vuln/detail/CVE-2025-61971): CVSS 5.9
- [Fabricked](https://xca-attacks.github.io/fabricked/fabricked_usenix26.pdf): [CVE-2025-54510](https://nvd.nist.gov/vuln/detail/cve-2025-54510): CVSS 5.9

## Overview

This repo contains the artifacts for formal specification and analysis of the candidate binding mechanisms for binding in intra-handshake attestation for standardization for attested TLS protocols:
1. Client’s TLS nonce: used in [Meta's AI](https://ai.meta.com/static-resource/private-processing-technical-whitepaper)
2. Client’s attestation nonce
3. Early exporter
4. Server’s public key
5. Combination of #2 and #3
6. Combination of #2 and #4: used in [Edgeless Systems Contrast](https://github.com/CCC-Attestation/meetings/blob/main/materials/MarkusRudy.contrast-atls-ccc-attestation.pdf), [Cocos AI](https://www.ultraviolet.rs/products/cocos-ai/), and CCC Attestation SIG's adopted project [attested TLS proof of concept](https://github.com/ccc-attestation/attested-tls-poc)
7. Combination of #2, #3, and #4: proposed in [draft-fossati-tls-attestation-06](https://www.ietf.org/archive/id/draft-fossati-tls-attestation-06.html)

> [!NOTE]
> We provide a formal proof of insecurity of all the above candidate binding mechanisms of intra-handshake attestation using the state-of-the-art tool [ProVerif](https://ieeexplore.ieee.org/document/9833653) and propose a mitigation for the discovered security vulnerabilities. Our study reveals that it may not be possible to achieve strong application-traffic (level 3) binding using intra-handshake attestation alone.

## Binding Levels
1. DH shared secret
2. Handshake traffic key
3. Application traffic key

## Correlation Goals
We consider TLS Server as RATS Attester.

1. Correlation of Evidence to a DH Shared Secret (G1)
2. Correlation of Evidence to Client’s Handshake Traffic Key (G2)
3. Correlation of Evidence to Client’s Application Traffic Key (G3)

## Main results

- All analyzed binding mechanisms and the corresponding implementations of intra-handshake attestation are vulnerable to relay attacks.
- Early exporter helps achieve level 1 binding.
- Our proposed mechanism helps achieve level 2 binding.
- It may not be possible to achieve level 3 in intra-handshake attestation alone.
- This suggests that more recent proposals [draft-fossati-seat-early-attestation](https://datatracker.ietf.org/doc/draft-fossati-seat-early-attestation/) and [draft-ritz-seat-facts](https://datatracker.ietf.org/doc/draft-ritz-seat-facts/) add unnecessary complexity of intra-handshake attestation without adding any security benefit.

| Property                   	        | Mechanism #1,2,4,6 | Mechanism #3,5,7 | Proposed mechanism |
| :--                		              | :--    | :--   | :--   |
| G1 : Correlation of Evidence to gxy | ❌     | ✅    | ✅    |
| G2 : Correlation of Evidence to kch | ❌     | ❌    | ✅    |
| G3 : Correlation of Evidence to kc  | ❌     | ❌    | ❌    |


<!---
#❓
--->

## Artifacts author
Muhammad Usama Sardar (contact: muhammad_usama.sardar at tu-dresden.de)

## Paper authors
Muhammad Usama Sardar, Viacheslav Dubeyko, and Jean-Marie Jacquet

## Pre-print
Preprint is available here (TODO).

## Scientific Publication
The work is accepted for publication at ESORICS and should be cited as follows: 

> Muhammad Usama Sardar, Viacheslav Dubeyko, and Jean-Marie Jacquet. 2026.
Intra-handshake.fail (CVE-2026-33697): High-severity CVE in Attested TLS.
In 31st European Symposium on Research in Computer Security (ESORICS) 2026,
September 14-18, 2026, Rome, Italy. ACM, New York, NY, USA,
20 pages.

BibTeX:
```
@inproceedings{Sardar2026IntraFail,
author = {Sardar, Muhammad Usama and Dubeyko, Viacheslav and Jacquet, Jean-Marie},
booktitle = {Proceedings of the 31st European Symposium on Research in Computer Security (ESORICS) 2026},
publisher = {ACM},
title = {{Intra-handshake.fail (CVE-2026-33697): High-severity CVE in Attested TLS}},
year = {2026}
}
```

For Internet-Drafts:
```
  Intra-Fail:
    title: "Intra-handshake.fail (CVE-2026-33697): High-severity CVE in Attested TLS"
    date: September 2026,
    target: TODO
    author:
      - ins: M. U. Sardar
      - ins: V. Dubeyko
      - ins: J-M. Jacquet
```

and then use as ``{{Intra-Fail}}``

## Acknowledgments
We gratefully acknowledge the following for insightful discussions on this work:

- Eric Rescorla
- Juho Forsén
- Markus Rudy
- Mariam Moustafa
- Tjaden Hess
- Yuning Jiang
- Pavel Nikonorov
- Casey Wilson

We also gratefully acknowledge the following who gave feedback on [initial model](https://github.com/CCC-Attestation/formal-spec-id-crisis) that we utilize as the basis:

- Tuomas Aura
- Ionut Mihalcea
- Thomas Fossati
- Hannes Tschofenig
- Yaron Sheffer
- Laurence Lundblade
- Giridhar Mandyam
- Christopher Patton
- Jonathan Hoyland
- Richard Barnes

Several others at the IETF, IRTF and CCC have contributed by providing feedback.

## Tool 
We use state-of-the-art symbolic security analysis tool [ProVerif](https://ieeexplore.ieee.org/document/9833653) for the specification of the protocols. 
### Installing ProVerif
Install the latest version (2.05 at the moment) of ProVerif: see https://bblanche.gitlabpages.inria.fr/proverif/ for details.
See Section 1.4 of [manual](https://bblanche.gitlabpages.inria.fr/proverif/manual.pdf) for installation options:
- via OPAM: Section 1.4.1
- from sources: Section 1.4.2 or simply try the [script](https://github.com/CCC-Attestation/formal-spec-TEE/blob/main/installProVerif.sh) by replacing 2.04 by 2.05
- from binaries: Section 1.4.3 

## Modeling

The formal model uses the [fixed version of intra-handshake attestation](https://github.com/CCC-Attestation/formal-spec-id-crisis/tree/main/TLS-a/fix) from our previous work as the starting point to focus on relay attacks in this work.

## Artifacts organization
<details>
<summary>Click to expand folder details</summary>

- Folder `binder1` till `binder7` contains code for binding mechanism #1 till #7, respectively.
- Folder `proposal` contains code for our proposed binding mechanism.
- Folder `aggregate` contains code for all proposed binding mechanism to select via uncomment.

</details>

The name of files within each folder are the same. So the following [commands](https://github.com/CCC-Attestation/formal-spec-KBS/edit/main/README.md#running-automatic-proofs) can be used to run any of those.

```text
formal-spec-KBS/
│
├── README.md                        # README file
│
├── agrregate/                       # Uncomment the desired binding mechanism
│     ├── tls-lib-simple.pvl         # ProVerif library file for correlation properties
│     ├── other-props.pvl            # (Optional) ProVerif library file for other properties
│     └── tls13-multiagent.pv        # ProVerif main file
│
├── binder1/                         # Analysis for binding mechanism #1
│     ├── tls-lib-simple.pvl         # ProVerif library file for correlation properties
│     ├── other-props.pvl            # (Optional) ProVerif library file for other properties
│     ├── tls13-multiagent.pv        # ProVerif main file
│     └── log.txt                    # log of ProVerif execution
│
├── binder2/                         # Analysis for binding mechanism #2
│     ├── tls-lib-simple.pvl         # ProVerif library file for correlation properties
│     ├── other-props.pvl            # (Optional) ProVerif library file for other properties
│     ├── tls13-multiagent.pv        # ProVerif main file
│     └── log.txt                    # log of ProVerif execution
│
├── binder3/                         # Analysis for binding mechanism #3
│     ├── tls-lib-simple.pvl         # ProVerif library file for correlation properties
│     ├── other-props.pvl            # (Optional) ProVerif library file for other properties
│     ├── tls13-multiagent.pv        # ProVerif main file
│     └── log.txt                    # log of ProVerif execution
│
├── binder4/                         # Analysis for binding mechanism #4
│     ├── tls-lib-simple.pvl         # ProVerif library file for correlation properties
│     ├── other-props.pvl            # (Optional) ProVerif library file for other properties
│     ├── tls13-multiagent.pv        # ProVerif main file
│     └── log.txt                    # log of ProVerif execution
│
├── binder5/                         # Analysis for binding mechanism #5
│     ├── tls-lib-simple.pvl         # ProVerif library file for correlation properties
│     ├── other-props.pvl            # (Optional) ProVerif library file for other properties
│     ├── tls13-multiagent.pv        # ProVerif main file
│     └── log.txt                    # log of ProVerif execution
│
├── binder6/                         # Analysis for binding mechanism #6
│     ├── tls-lib-simple.pvl         # ProVerif library file for correlation properties
│     ├── other-props.pvl            # (Optional) ProVerif library file for other properties
│     ├── tls13-multiagent.pv        # ProVerif main file
│     └── log.txt                    # log of ProVerif execution
│
├── binder7/                         # Analysis for binding mechanism #7
│     ├── tls-lib-simple.pvl         # ProVerif library file for correlation properties
│     ├── other-props.pvl            # (Optional) ProVerif library file for other properties
│     ├── tls13-multiagent.pv        # ProVerif main file
│     └── log.txt                    # log of ProVerif execution
│
└── proposal/                        # Analysis for our proposed binding mechanism
      ├── tls-lib-simple.pvl         # ProVerif library file for correlation properties
      ├── other-props.pvl            # (Optional) ProVerif library file for other properties
      ├── tls13-multiagent.pv        # ProVerif main file
      └── log.txt                    # log of ProVerif execution
```


## Running automatic proofs 

For completeness, optional commands for running other properties are also provided for each.

### Basic Execution
Run as follows: 

```bash 
proverif -lib tls-lib-simple.pvl tls13-multiagent.pv
```

#### With other properties
```bash 
proverif -lib tls-lib-simple.pvl -lib other-props.pvl tls13-multiagent.pv
```


### Generation of traces for failing properties
In order to additionally generate a trace for each property which results in "false", create a subfolder (e.g., `traces` in the following command) for results before executing.

```bash 
mkdir traces
```

Then to execute: run as follows:
```bash 
proverif -lib tls-lib-simple.pvl -graph traces tls13-multiagent.pv
```

OR 
```bash 
proverif -lib tls-lib-simple.pvl -html traces tls13-multiagent.pv
```

Subfolder `traces` will contain the traces in .dot as well as .PDF.

#### With other properties
```bash 
proverif -lib tls-lib-simple.pvl -lib other-props.pvl -graph traces tls13-multiagent.pv
```

OR 
```bash 
proverif -lib tls-lib-simple.pvl -lib other-props.pvl -html traces tls13-multiagent.pv
```

### Saving log
To additionally save in log file together with display:
```bash
proverif -lib tls-lib-simple.pvl -html traces tls13-multiagent.pv 2>&1 | tee log.txt
```

#### With other properties
```bash
proverif -lib tls-lib-simple.pvl -lib other-props.pvl -html traces tls13-multiagent.pv 2>&1 | tee log.txt
```

### Horn clauses
To additionally see the Horn clauses generated in ProVerif: 

a. use command-line option `-test` as follows: 
```bash
proverif -lib tls-lib-simple.pvl tls13-multiagent.pv -test
```

OR 

b. add one of the following two settings inside the input (*.pv) file:

- `set verboseClauses = short.` to display the Horn clauses

- `set verboseClauses = explained.` to additionally display a sentence after each clause it generates to explain where this clause comes from.

#### With other properties
a. use command-line option `-test` as follows: 
```bash
proverif -lib tls-lib-simple.pvl -lib other-props.pvl tls13-multiagent.pv -test
```

OR 

b. as above

### Interactive mode
To run in interactive mode:
```bash
proverif_interact -lib tls-lib-simple.pvl tls13-multiagent.pv
```

#### With other properties
```bash
proverif_interact -lib tls-lib-simple.pvl -lib other-props.pvl tls13-multiagent.pv
```

## Community Service

We shared our results with the community to raise awareness on high-severity vulnerabilities and apply appropriate mitigations:

### IETF
  - [RATS WG](https://mailarchive.ietf.org/arch/msg/rats/6gbqx0XY8WYrH3Mx4vO8n2-uKgY/)
  - [SEAT WG](https://mailarchive.ietf.org/arch/msg/seat/x3eQxFjQFJLceae6l4_NgXnmsDY/)
  - [TLS WG](https://mailarchive.ietf.org/arch/msg/tls/8lyqHh9y7_Lv6b1iXhpUqYrp0M0/)
  - [LAKE WG](https://mailarchive.ietf.org/arch/msg/lake/Tovtl7wgvzwJWT2I2ZwnhoIOnYQ/)
  - [SAAG](https://mailarchive.ietf.org/arch/msg/saag/jBZVk7YySwpaFqydAfxW33kNZPY/)
  - [Practical Cybersecurity list](https://mailarchive.ietf.org/arch/msg/practical-cybersecurity/d65WPaC0WbZRwxTBclnTkf7SmRs/)
  - [Agent2agent list](https://mailarchive.ietf.org/arch/msg/agent2agent/ubz7uXCs--YzuSWyXNNsmWf_tSQ/)
  - [DSMC list](https://mailarchive.ietf.org/arch/msg/dmsc/QC2adIcYkxiTlniEcc7ggk86BAY/)

### IRTF
  - [UFMRG](https://mailarchive.ietf.org/arch/msg/ufmrg/ZWK0uMM92OdwlPbgXBvQApDpe5Q/)
  - [CFRG](https://mailarchive.ietf.org/arch/msg/cfrg/NbxHIw9H_xpSYbgfO_n7lVIFeWs/)

### CCC
  - [TAC](https://lists.confidentialcomputing.io/g/tac/message/1742)
  - [Attestation SIG](https://lists.confidentialcomputing.io/g/attestation/message/271)

### OCP 
  - [OCP Security](https://ocp-all.groups.io/g/OCP-Security/message/1168)

If you know any other relevant mailing list that we should inform, please let us know.

## Upcoming and Recent Talks and Research Visits

If you are around on any of the following venues of upcoming talks (in reverse chronological order) on topics related to the project, you are very welcome to join/meet. 

| Event/Host | Venue | Date(s) | Funding | Material |
| --- | --- | --- | --- | --- |
| [GA4GH 14th Plenary Meeting](https://www.ga4gh.org/event/14th-plenary/) | Singapore | 28 Sept-2 Oct, 2026 | Sponsors are invited | slides, video |
| [ESORICS 2026](https://sites.google.com/di.uniroma1.it/esorics2026/) | Rome, Italy | 14-18 Sept, 2026 | Sponsors are invited | slides |
| [IETF 126](https://www.ietf.org/meeting/126/) | Vienna, Austria | 18-24 July, 2026 | Sponsors are invited | slides, video |
| [Workshop](https://www.wissenschaftsnacht-dresden.de/programm/detailansicht/confidential-computing-15585) @ [Dresden Science Night 2026](https://www.wissenschaftsnacht-dresden.de/en/) | Dresden | 26 June, 2026 | - | [demo](https://www.wissenschaftsnacht-dresden.de/programm/detailansicht/confidential-computing-15585) |
| [Output 2026](https://output-dd.de/) | Dresden | 25 June, 2026 | - | [demo](https://output-dd.de/projekte/relay-attacks-in-intra-handshake-attestation-for-confidential-agentic-ai-systems/) |
| [Confidential Computing Summit 2026](https://events.linuxfoundation.org/confidential-computing-summit/) (presented by Jens Albers) | San Francisco, USA | 23-24 June, 2026 | - | poster, video |
| [Workshop for the 25 years of ProVerif](https://bblanche.gitlabpages.inria.fr/proverif//25years.html) | Paris, France | 3 June, 2026 | Sponsors are invited | - |
| Confidential Containers @ [Cloud Native Computing Foundation](https://www.cncf.io/) | Virtual | 30 April, 2026 | - | slides, video |
| GIF Project showcase @ [GA4GH April Connect 2026](https://www.ga4gh.org/event/april-connect-2026/) | Montreal, Canada (virtual) | 17 April, 2026 | - | slides, [video](https://youtu.be/Kr9oxp1fdn0?t=1083), [report](https://www.ga4gh.org/document/arpril-connect-2026-meeting-report/) |
| [NSA Symposium on Hot Topics in the Science of Security (HotSoS) 2026](https://sos-vo.org/group/hotsos/) | Virtual | 16 April, 2026 | - | [abstract](https://sos-vo.org/group/hotsos/2026/sardar), [slides](https://sos-vo.org/system/files/2026-04/20260416_HotSoS%20%281%29.pdf), video |
| [PET-CON 2026.1: 15th Privacy Enhancing Techniques Convention](https://fg-pet.gi.de/veranstaltung/15th-privacy-enhancing-techniques-convention) | Karlsruhe, Germany | 16-17 April, 2026 | Sponsors are invited | slides |
| [GTMFS 2026: Annual Meeting of the WG "Formal Methods in Security"](https://gtmfs2026.sciencesconf.org/program?lang=en) | Luz-Saint-Sauveur, France | 24-26 Mar, 2026 | Sponsors are invited | slides |
| TLS @ [IETF 125](https://www.ietf.org/meeting/125/) | Shenzhen, China (virtual) | 20 Mar, 2026 | - | [slides](https://datatracker.ietf.org/meeting/125/materials/slides-125-tls-tls-fatt-extensions-00), [video](https://youtu.be/2GkmQmRlkto?t=3988) |
| CFRG @ [IETF 125](https://www.ietf.org/meeting/125/) | Shenzhen, China (virtual) | 19 Mar, 2026 | - | [slides](https://datatracker.ietf.org/meeting/125/materials/slides-125-cfrg-relay-attacks-00), [video](https://youtu.be/IfKgbO74Lt4?t=6054) |
| SEAT @ [IETF 125](https://www.ietf.org/meeting/125/) (expat) | Shenzhen, China (virtual) | 17 Mar, 2026 | - | [slides](https://datatracker.ietf.org/meeting/125/materials/slides-125-seat-seat-expat-00), [video](https://youtu.be/hX7genEkN7w?t=3169) |
| SEAT @ [IETF 125](https://www.ietf.org/meeting/125/) (relay) | Shenzhen, China (virtual) | 17 Mar, 2026 | - | [slides](https://datatracker.ietf.org/meeting/125/materials/slides-125-seat-security-analysis-00), [video](https://youtu.be/hX7genEkN7w?t=676) |
| Side meeting @ [IETF 125](https://www.ietf.org/meeting/125/) | Shenzhen, China (virtual) | 16 Mar, 2026 | - | [slides](https://www.researchgate.net/publication/403474373_Proposed_RG_Confidential_AI) |
| LAKE @ [IETF 125](https://www.ietf.org/meeting/125/) | Shenzhen, China (virtual) | 16 Mar, 2026 | - | [slides](https://datatracker.ietf.org/meeting/125/materials/slides-125-lake-formal-analysis-of-attested-edhoc-00), [video](https://youtu.be/JzfLpbnhl0A?t=3117) |
| HotRFC @ [IETF 125](https://www.ietf.org/meeting/125/) | Shenzhen, China (virtual) | 15 Mar, 2026 | - | [slides](https://datatracker.ietf.org/meeting/125/materials/slides-125-hotrfc-sessa-formal-proof-of-insecurity-of-intra-handshake-attestation-00), [video](https://youtu.be/OtOo7Nogisw?t=3514) |
| [IETF 125 Hackathon](https://www.ietf.org/meeting/hackathons/125-hackathon/) | Shenzhen, China (virtual) | 14-15 Mar, 2026 | - | [Hackathon project](https://wiki.ietf.org/en/meeting/125/hackathon#relay-attacks-in-intra-handshake-attestation-for-confidential-agentic-ai-systems), [slides](https://datatracker.ietf.org/meeting/125/materials/slides-125-hackathon-sessd-relay-attacks-in-intra-handshake-attestation-00), [video](https://youtu.be/62A58qH19MI?t=2270) |
| [Open Confidential Computing Conference (OC3)](https://www.oc3.dev/) | Berlin  | 12 Mar, 2026 | - | - |
| CCC Attestation SIG | Virtual | 10 Feb, 2026 | - | slides; [video](https://www.youtube.com/watch?v=idqwb0hFlhs&list=PLmfkUJc39uMhZsNGmpx-qD-uCoQyMglIp&t=1061s) |
| [IETF RATS Interim meeting](https://datatracker.ietf.org/meeting/interim-2026-rats-01/session/rats) | Virtual | 9 Feb, 2026 | - | [slides](https://datatracker.ietf.org/meeting/interim-2026-rats-01/materials/slides-interim-2026-rats-01-sessa-relayattacks-00.pdf), [video](https://youtu.be/gURY61dViPw?t=1474)  |
| [Confidential Computing](https://fosdem.org/2026/schedule/track/confidential-computing/) devroom at [FOSDEM 2026](https://fosdem.org/2026/) | Brussels, Belgium | 31 Jan-1 Feb, 2026 | [CCC](https://confidentialcomputing.io/) | [abstract](https://fosdem.org/2026/schedule/event/GHGFBM-attestedtls/), [slides](https://fosdem.org/2026/events/attachments/GHGFBM-attestedtls/slides/267432/20260201_60u9e0n.pdf), [video](https://video.fosdem.org/2026/ud6215/GHGFBM-attestedtls.av1.webm) |
| CCC Attestation SIG | Virtual | 27 Jan, 2026 | - | slides; [video](https://youtu.be/P04tLJcSxfM?list=PLmfkUJc39uMhZsNGmpx-qD-uCoQyMglIp&t=434) |
| CCC Attestation SIG | Virtual | 13 Jan, 2026 | - | slides; [video](https://youtu.be/cSrCZNyo7_g?list=PLmfkUJc39uMhZsNGmpx-qD-uCoQyMglIp&t=1083) |
| CCC Attestation SIG | Virtual | 2 Dec, 2025 | - | slides; [video](https://youtu.be/16aGZ-oZidg?list=PLmfkUJc39uMhZsNGmpx-qD-uCoQyMglIp&t=2920) |

## Feedback/Comments/Critique/Contributions
We would love to have your contributions and feedback (especially critique! yes, this is how the science progresses, but please be genuine!). Contact Muhammad Usama Sardar on CCC Slack Workspace, or by [email](https://tu-dresden.de/ing/informatik/sya/se/die-professur/beschaeftigte/muhammad-usama-sardar), submit a PR, or open an issue. 
