# ADR-0001 — Engineering Platform Foundation

## Status

**Accepted**

---

## Document Version

**1.1**

---

## Date

**2026-07-01**

---

## Authors

* Joel Tola
* ChatGPT (Engineering Mentor)

---

## Related Phase

**Phase 1 – Engineering Platform Foundation**

---

## Related Milestone

**M1 – Project Foundation**

---

## Supersedes

None

---

## Superseded By

None

---

## Tags

* Architecture
* Platform
* Foundation
* Product
* Strategy

---

# Context

The objective of **joeltola.com** is to establish a long-lived Engineering Platform rather than a traditional portfolio website.

The platform will act as the public entry point for Joel Tola's software engineering work, providing visitors with a central location to discover projects, learn about the engineer behind them, access professional information, and navigate future applications.

Over time, the platform is expected to evolve into an ecosystem containing multiple software products with different responsibilities, technologies, and deployment models.

Some applications may become integrated into the platform, while others may evolve into independent products hosted on dedicated subdomains.

The architecture should support this evolution without requiring significant redesign of the platform.

This ADR establishes the strategic product direction before implementation begins.

---

# Decision Drivers

The decision to establish an Engineering Platform is based on the following drivers:

* Long-term platform vision.
* Extensibility.
* Maintainability.
* Incremental delivery.
* Professional engineering practices.
* Consistent user experience.
* Centralized project discovery.
* Future application integration.

---

# Decision

The first product delivered by this repository will be the **Engineering Platform**.

The platform will serve as the public entry point for the joeltola.com ecosystem.

Its initial capabilities include:

* Home
* About
* Projects
* Resume
* Contact

Future capabilities may include:

* Now
* Articles
* Architecture
* Uses
* Changelog
* Speaking

The platform is responsible for presenting Joel Tola's professional profile, showcasing software projects, and providing navigation across the engineering ecosystem.

Future applications may be exposed using either of the following integration models:

### Integrated Applications

Examples include:

* `joeltola.com/job-seeker`
* `joeltola.com/knowledgehub`
* `joeltola.com/blog`

### Independent Products

Examples include:

* `jobs.joeltola.com`
* `api.joeltola.com`
* `playground.joeltola.com`

The platform architecture must support both models without requiring fundamental architectural changes.

---

# Rationale

Establishing an Engineering Platform instead of a standalone portfolio creates a sustainable foundation for long-term growth.

The platform becomes a permanent engineering asset rather than a temporary showcase website.

It provides a consistent user experience while allowing applications to evolve independently when justified by their requirements.

This approach also supports the educational objectives of the project by demonstrating professional engineering practices, including architectural planning, documentation, decision tracking, and incremental evolution.

---

# Alternatives Considered

## Alternative 1 – Standalone Portfolio Website

**Rejected**

A traditional portfolio website satisfies the initial requirements but would likely require significant restructuring as additional applications are introduced.

---

## Alternative 2 – Separate Website for Every Project

**Rejected**

Independent websites would duplicate infrastructure, navigation, branding, and documentation while creating an inconsistent experience across the ecosystem.

---

## Alternative 3 – Fully Distributed Platform from Day One

**Rejected**

Introducing a distributed platform architecture before it is required would increase operational complexity without delivering proportional value.

---

# Consequences

## Positive

* Establishes a clear long-term product vision.
* Creates a central entry point for all software projects.
* Supports incremental platform evolution.
* Enables both integrated applications and independent products.
* Encourages consistent branding and user experience.
* Demonstrates professional software architecture practices.
* Aligns with the long-term engineering roadmap.

## Negative

* Requires additional planning before implementation.
* Introduces architectural concepts that will not be fully utilized during the first release.
* Requires continuous documentation as the platform evolves.

These trade-offs are considered acceptable because the platform is intended to evolve over many years.

---

# References

## Roadmap

* Phase 1 – Engineering Platform Foundation

## Related ADRs

* ADR-0002 – Monorepo Architecture
* ADR-0003 – Engineering Platform Technology Strategy

## Related Documentation

* `vision.md`
* `roadmap.md`
* `architecture/system-overview.md`

---

# Notes

This ADR establishes the long-term product strategy for the Engineering Platform.

It intentionally avoids implementation concerns such as repository organization, technology selection, infrastructure, deployment, and coding standards. Those concerns are addressed in subsequent ADRs and supporting documentation.

---

# Revision History

Version	    Date	        Description
1.0	        2026-07-01	    Initial version.
1.1	        2026-07-01	    Updated to align with the standardized ADR template, added Decision Drivers, refined architectural terminology, and improved references.