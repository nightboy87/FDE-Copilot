# Frequently asked questions

[简体中文](FAQ.md) · [Home](../README.en.md)

**Is it open source?** No. The public repository contains product information, documentation, and examples; the core software is proprietary.

**Is it free? How do I try it?** Free download, application-based 30-day trial; no commercial sales. Normally one trial per applicant and device. See the [trial guide](TRIAL-LICENSE.en.md).

**Do I need another model API key?** No FDE-specific model key is required. It uses your existing agent's model and tool permissions. Host model costs and network requirements still apply.

**Does it work on Linux or macOS?** The current distribution targets the listed Windows x64 project layouts. Other platform builds have not been released.

**Can I install into an existing project?** Fresh project installation only. It does not merge into or overwrite an existing workspace or change global host settings.

**Why does installation return NEEDS_LICENSE?** This is the expected authorization waiting state. Obtain a valid license for the device, release identity, and validity period through an agreed private email channel (see [trial guide](TRIAL-LICENSE.en.md)).

**What about renewal or a new machine?** Apply via the [extension guide](TRIAL-LICENSE.en.md) if further evaluation is needed; normally at most one extension of up to 30 days is considered. If approved, follow the installation protocol with a new valid license. Device changes and cross-version migration require separate arrangements. Remote revocation is not guaranteed.

**Is everything offline?** FDE local tools, licensing, and project files do not require an issuer cloud service. Your host may use a cloud model; follow your organization's data policies.

**Are reports guaranteed to be correct, or can the tool execute projects automatically?** No. Structural validation is not factual verification, and recommendations are not execution authorization. Business stakeholders must confirm evidence, judgment, goals, and approvals.

**How do I report a problem?** Use public issues for non-sensitive reproduction steps, version, host, OS, and sanitized errors. Never post device requests, licenses, business data, or keys. See [SECURITY.md](../SECURITY.md) for security reports.
