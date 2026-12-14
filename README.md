# Aibar Abil | DevOps & infrastructure portfolio

[Русская версия](README_RU.md)

I design and operate Kubernetes infrastructure and build repeatable software delivery processes. This university platform is a case study in bringing a varied set of applications onto a shared way of building, releasing, and operating software.

## What I can deliver

| Area | How I can help |
|---|---|
| Kubernetes platforms | Design highly available environments, define resource and scaling policies, and verify application readiness during rollouts. |
| GitOps and CI/CD | Connect source control, a container registry, and deployment automation. Create reusable workflows and deployment templates that teams can adopt across repositories. |
| Databases and persistent storage | Plan database and storage migrations, validate data before cutover, and document recovery procedures. |
| Platform operations | Diagnose delivery and infrastructure problems, improve build performance, and make routine changes easier to repeat and review. |

## Case study | Standardizing delivery for a university platform

The platform hosted dozens of websites and services with different release requirements. I built the Kubernetes foundation and standardized the common release process while preserving each application's dependencies and rollout settings.

```mermaid
flowchart LR
    A["Source and CI · Gitea"] --> B["Container registry · Harbor"]
    B --> C["Desired release state · Git"]
    C --> D["Continuous delivery · Argo CD"]
    D --> E["Application runtime · Kubernetes"]
```

- **Reusable delivery.** Created shared workflow modules for build validation, failure handling, cleanup, and image updates. Added automated checks that keep workflow and deployment templates aligned across repositories.
- **Controlled rollouts and scaling.** Defined resource limits, health checks, rolling updates, and horizontal scaling for selected services. Kept application-specific settings explicit so teams could review changes before deployment.
- **Database and storage continuity.** Worked with a high-availability database cluster and shared application storage. Planned migrations in stages and validated data, access, and application behavior around cutover.
- **Measured results.** The December 2026 validation covered **39 supported workflows across 36 repositories**. All **37 active build profiles** in the validation queue passed. For one workload, end-to-end CI dropped from **12:15 to 4:46** in the measured runs.

## Contact

[LinkedIn](https://www.linkedin.com/in/aibar-abil-7a81a9232) · [GitHub](https://github.com/aibar-ops)
