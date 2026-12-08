# Sentinel

### Grafana for Security Teams.

**Unified security intelligence. Complete control over your infrastructure.**

Sentinel is a self-hosted security intelligence and orchestration platform that brings together data from multiple security tools and transforms fragmented findings into a unified, contextual view of an organization's security posture.

Our vision is simple: **build Grafana for security teams.**

Just as Grafana brings together metrics, logs, and data from different sources into a unified observability platform, Sentinel connects security scanners, vulnerability databases, threat intelligence sources, and monitoring systems into a single security operations environment.

Sentinel is not designed to replace existing security tools. It acts as an intelligence and orchestration layer on top of them, helping security teams:

- Aggregate security findings from multiple tools in one place.
- Discover relationships between vulnerabilities, assets, dependencies, and threats.
- Understand security risks in context and prioritize what matters.
- Use AI to analyze findings and propose remediation strategies.
- Manage remediation workflows and verify the results.

## Self-Hosted. Customer-Managed.

Sentinel is designed as deployable software that organizations install, operate, and manage within their own infrastructure — not as a centrally hosted SaaS platform.

**We deliver the software. Organizations own and manage their Sentinel deployment.**

This means:

- The Backend, Dashboard, Workers, and database run within the organization's infrastructure.
- Security findings and project data remain under the organization's control.
- Organizations manage their own access policies, configurations, and integrations.
- The Sentinel CLI runs on developer machines or within existing CI/CD environments.
- AI provider integrations are configurable and controlled by the organization.
- No dependency on a centralized Sentinel-operated server is required.

The initial deployment approach will use Docker Compose, with potential support for Kubernetes and other infrastructure environments as the platform evolves.

Sentinel is not a hosted service that organizations connect to. It is a security platform they deploy and operate themselves.

---

**Sentinel — Security intelligence, under your control.**