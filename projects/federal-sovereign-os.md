# Federal Sovereign OS | Digital Sovereignty Research

**Stage: Independent architecture proposal · December 2026**

An Agentic Idaho research initiative exploring a federally owned, operated and maintained computing ecosystem for the United States.

> The United States should be able to operate its essential digital infrastructure independently of any individual software vendor.

This is an independent, nonpartisan concept. It is not an official government program, an affiliated agency product, a government contract, or a functioning operating system. It is distinct from Agentic Idaho's [Project Sovereign](sovereign.md) local AI research.

## The problem

Public institutions rely on commercial operating systems, productivity applications, identity services, endpoint management and cloud infrastructure. Vendor concentration can make changes to pricing, licensing, interoperability, service availability and product roadmaps difficult to manage.

The objective is not to prohibit commercial software or private-sector participation. It is to give public institutions a viable alternative and the ability to continue operating without any single provider's permission.

## Proposed operating model

- Establish a publicly accountable federal engineering and maintenance capability, with stable lifecycle funding.
- Build on mature open-source technology rather than reinventing a kernel and every application.
- Retain sufficient rights to modify, build, distribute and maintain commissioned code. Respect upstream licenses and contribute broadly useful improvements upstream.
- Permit commercial firms to compete for engineering, support, integration, accessibility, testing and hardware services without exclusive platform control.
- Publish nonsensitive code and specifications when appropriate; keep sensitive operational configurations and data protected.
- Support voluntary state and local interoperability without assuming federal control over their systems.

## Reference architecture

```mermaid
flowchart TD
    G["Public governance and independent engineering"] --> S["Maintained OS distribution"]
    G --> R["Release, security and lifecycle management"]
    R --> S
    S --> A["Productivity and document workflows"]
    S --> B["Identity, devices and access"]
    S --> C["Communications and collaboration"]
    S --> D["Agency-controlled data and private AI"]
    A --> E["Agency workstations and services"]
    B --> E
    C --> E
    D --> E
```

| Layer | Proposed capability | Candidate foundation (not selected) |
| --- | --- | --- |
| Operating system | Hardened workstation image; documented builds, updates and rollback | Maintained Linux distribution |
| Productivity | Word processing, spreadsheets, presentations and accessible PDF workflows | LibreOffice, open document standards |
| Communications | Email, calendar, meetings and messaging | Standards-based mail/calendar and self-hostable collaboration tools |
| Identity and management | Smart-card-compatible identity, access policies, inventory and endpoint configuration | Standards-based identity and open management tooling |
| Infrastructure | Agency-controlled hosting, backups and portable services | Open virtualization, container and storage technologies |
| AI | Optional private inference, with explicit data boundaries and human review | Locally deployable models and interchangeable runtimes |

The platform must support existing file formats during transition. Different agencies may need different configurations or retain existing commercial tools where necessary.

## Design principles and safeguards

- No mandatory external cloud account, hidden surveillance, or unnecessary outbound telemetry.
- Data minimization, least privilege, separation of administrative roles, and accountable auditing.
- Signed releases, software bills of materials, dependency provenance, vulnerability response and validated recovery procedures.
- Open formats, documented interfaces, portable identities and data export.
- Accessibility, usability, multilingual support and compatibility with existing peripherals and line-of-business software.
- Evaluate applicable federal security, records and accessibility requirements; use validated cryptographic modules where required. No compliance or authorization is claimed.
- Avoid a single national point of failure through independently recoverable installations, segmented deployments and tested rollback.

## Development and validation roadmap

| Milestone | Evidence required | Status |
| --- | --- | --- |
| Scope baseline | Representative non-sensitive workflows and requirements | Proposed |
| Laboratory workstation | Bootable image, documented dependencies, reproducible setup | Proposed |
| Productivity interoperability | Document fidelity tests, accessibility checks, printing, and offline workflows | Proposed |
| Management and resilience | Tested updates, rollback, backup/restore, identity and network boundaries | Proposed |
| Economic evaluation | Compare full lifecycle cost against the current baseline, including migration, training, security, support and exceptions | Proposed |
| Controlled pilot | Authorized non-sensitive agency workload, measurable evaluation and exit plan | Proposed |
| Expansion | Evidence-based decision and independent security review | Not started |

The first deliverable would be a laboratory proof of concept using synthetic documents and no government credentials, data or operational systems. It would test ordinary office work end-to-end without contacting a proprietary cloud service for core functionality. Only after documented results would an authorized pilot be considered.

## Evaluation measures

- Successful completion of representative workflows, including accessibility and compatibility.
- Document round-trip fidelity and exceptions requiring incumbent applications.
- Offline operation, update recovery, restoration time and dependency inventory.
- Support burden, training time and total lifecycle cost per managed workstation.
- Independent audit findings and remediation outcomes.

No savings, security improvement or performance results are claimed until measured. The proposal is intentionally designed to accommodate existing systems through a phased migration rather than mandate a disruptive replacement.

## Relevant public precedents

- [SHARE IT Act, Public Law 118-187](https://www.govinfo.gov/app/details/PLAW-118publ187) (December 2024): federal custom-developed source-code sharing requirements; not a mandate to create a federal OS.
- [GAO-25-107114](https://www.gao.gov/products/gao-25-107114): federal management of restrictive software licensing practices.
- [Schleswig-Holstein digital sovereignty project](https://www.schleswig-holstein.de/DE/landesregierung/themen/digitalisierung/linux-plus1/Projekt/projekte): government-led migration to open-source desktop and office software.
- [Schleswig-Holstein state chancellery Linux milestone](https://www.schleswig-holstein.de/DE/landesregierung/ministerien-behoerden/I/Presse/PI/2026/cds/260919_cds_linux_stk) (September 2026): an example of phased public-sector adoption with remaining application dependencies.
- [NIST FIPS 140-3](https://csrc.nist.gov/pubs/fips/140-3/final): requirements for cryptographic modules, relevant to future security evaluation.

## About

Agentic Idaho LLC is an independent Idaho technology research and development company. This public summary documents a concept and a path to feasibility testing; it does not expose private technical work or claim government endorsement.

[Agentic Idaho](https://agenticidaho.com) · [Return to portfolio](../README.md)
