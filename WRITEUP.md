# Write-up Template

### Analyze, choose, and justify the appropriate resource option for deploying the app.

*For **both** a VM or App Service solution for the CMS app:*
- *Analyze costs, scalability, availability, and workflow*
- *Choose the appropriate solution (VM or App Service) for deploying the app*
- *Justify your choice*

### Assess app changes that would change your decision.

*Detail how the app and any other needs would have to change for you to change your decision in the last section.* 

Why I selected Azure Web App
I chose Azure Web App because it’s a PaaS platform that offloads server administration. I can publish and run the CMS without managing the OS, web server, or patching cycles. It also gives me straightforward scaling, strong uptime, platform security features, and seamless CI/CD hooks—all of which speed up delivery.

What a VM would imply
Using a Virtual Machine would give me full control over the operating system and stack configuration. However, I’d also be responsible for updates, security hardening, capacity/scaling, and monitoring myself. That increases setup time and ongoing operational effort.

Scalability & availability
Azure Web App can scale up and out with a few clicks and provides high availability at the platform level—useful if the CMS experiences traffic spikes.

CI/CD & developer workflow
It integrates natively with GitHub, Azure DevOps, and Bitbucket for continuous deployment, enabling quick, low-downtime releases from my repo.

Technology flexibility
App Service supports multiple languages and frameworks, so the approach works for different CMS stacks beyond this Flask app.

Security features
The platform includes HTTPS, easy authentication options, and integration with Microsoft Entra ID (Azure AD)—making it simpler to protect the application and avoid hard-coding secrets.

Cost considerations
For this scope, App Service is more cost-effective and simpler than running a VM because I pay for the selected plan and don’t carry the hidden cost of server maintenance.

When a VM might be the better fit
If the application required custom OS-level configuration, specific system drivers/services, or tighter control over the runtime environment, a VM could be more appropriate despite the added operational overhead.