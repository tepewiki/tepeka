<!-- Role: Provides the private vulnerability reporting route and security response policy for Tepeka. -->

# Security Policy

## Supported versions

Security fixes are made against the latest code on the default branch. There are no
supported release branches before Tepeka publishes a release policy.

## Report a vulnerability

Please do not open a public issue for an unpatched security vulnerability. Use GitHub's
private vulnerability reporting for this repository:

<https://github.com/tepewiki/tepeka/security/advisories/new>

Include the affected component and version or commit, steps to reproduce, potential impact,
and any safe mitigation you know. Avoid sending real learner data or secrets.

If private vulnerability reporting is unavailable, contact the repository maintainers
through GitHub and ask for a private channel. Do not publish exploit details while a fix is
being prepared.

## Response and disclosure

Maintainers aim to acknowledge a report within seven calendar days and will share an
assessment and remediation plan when they can. Timing depends on severity, reproducibility,
and availability of a safe fix. Coordinate public disclosure with maintainers so learners can
update before exploit details are published.

## Scope

Reports about the website, build workflows, data-pack generation, browser checking, and
repository permissions are in scope. The project does not execute learner code or upload
learner deliverables. Dataset contents and third-party services may have separate reporting
routes; include enough context for maintainers to identify the responsible component.
