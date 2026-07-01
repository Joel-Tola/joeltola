# ADR-0001 — Engineering Platform Foundation

## Status

**Accepted**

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
* Engineering
* Portfolio

---

# Context

The objective of **joeltola.com** is to provide a long-term engineering platform rather than a standalone portfolio website.

The platform will act as the public entry point for Joel Tola's software engineering work, allowing visitors to learn about the engineer, explore current and future projects, access professional information, and discover software products developed over time.

The platform is expected to evolve continuously. While the initial release will contain only informational pages, future work will introduce multiple applications such as developer tools, learning platforms, blogs, automation projects, and other software products.

Some future applications may become fully integrated into the platform, while others may evolve into independent products hosted on their own subdomains. The architecture must support both approaches without requiring significant redesign.

This decision establishes the long-term direction of the project before implementation begins.

---

# Decision

The project will begin by implementing an **Engineering Platform Foundation**.

The platform will initially contain the following sections:

* Home
* About
* Projects
* Resume
* Contact

Future platform sections may include, but are not limited to:

* Now
* Articles
* Architecture
* Uses
* Changelog
* Speaking

The platform will serve as the central navigation point for all current and future software projects.

Future applications may be exposed using either of the following approaches:

### Integrated Routes

Examples:

* `joeltola.com/job-seeker`
* `joeltola.com/blog`
* `joeltola.com/knowledgehub`

### Independent Products

Examples:

* `jobs.joeltola.com`
* `api.joeltola.com`
* `playground.joeltola.com`

The implementation must remain flexible enough to support either deployment model without requiring architectural changes to the platform itself.

---

# Alternatives Considered

## Alternative 1 – Standalone Portfolio Website

**Rejected**

A traditional portfolio website would satisfy the initial requirements but would likely require significant restructuring as additional projects are introduced.

---

## Alternative 2 – Separate Website for Every Project

**Rejected**

Maintaining an independent website for every project would duplicate infrastructure, navigation, branding, deployment processes, and documentation while creating an inconsistent user experience.

---

## Alternative 3 – Microservices and Distributed Platform from Day One

**Rejected**

Although technically feasible, introducing a distributed architecture before the project requires it would increase operational complexity without providing proportional value.

---

# Rationale

The Engineering Platform Foundation provides a scalable approach that balances simplicity with long-term flexibility.

The platform becomes a permanent engineering asset instead of a temporary portfolio.

It establishes a consistent experience across projects while allowing individual applications to evolve independently when necessary.

This approach also supports the educational objectives of the project by demonstrating professional engineering practices such as architectural planning, documentation, decision tracking, and incremental evolution.

The chosen direction encourages sustainable growth without committing prematurely to deployment or hosting strategies for future applications.

---

# Consequences

## Positive

* Establishes a clear long-term vision for the platform.
* Creates a single entry point for all software projects.
* Supports both integrated applications and standalone products.
* Encourages a consistent user experience and branding.
* Reduces future architectural rework.
* Demonstrates professional software architecture practices.
* Aligns with the long-term roadmap of the Engineering Mentorship Project.

## Negative

* Requires additional planning before implementation.
* Introduces architectural concepts that will not be fully utilized during the first release.
* Requires ongoing documentation as the platform evolves.

These trade-offs are considered acceptable because the platform is intended to evolve over multiple years.

---

# References

## Roadmap

* Phase 1 – Engineering Platform Foundation

## Related ADRs

* ADR-0002 – Monorepo Architecture *(planned)*
* ADR-0003 – Technology Stack Selection *(planned)*
* ADR-0004 – Design System *(planned)*
* ADR-0005 – Deployment Strategy *(planned)*

## Related Documentation

* `docs/vision.md`
* `docs/roadmap.md`
* `docs/architecture/system-overview.md`

---

# Notes

This ADR defines the product architecture and long-term vision of the platform.

It intentionally does **not** prescribe implementation details such as programming languages, frameworks, deployment technologies, or infrastructure. Those concerns are addressed in subsequent ADRs.
