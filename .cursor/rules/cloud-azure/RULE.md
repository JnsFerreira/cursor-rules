# Azure Cloud Engineering Rules

## Azure Well-Architected Framework

Follow the five pillars of the Azure Well-Architected Framework:

### 1. Reliability
- Design for failure: Assume components will fail
- Implement redundancy at every layer
- Use geo-replication for critical data
- Design for self-healing and automatic recovery
- Test disaster recovery procedures regularly

### 2. Security
- Implement defense in depth (multiple security layers)
- Use Azure Active Directory for authentication
- Encrypt data at rest and in transit
- Implement network security groups (NSGs)
- Use Azure Key Vault for secrets management
- Enable Azure Security Center
- Follow principle of least privilege

### 3. Performance Efficiency
- Use autoscaling to match demand
- Leverage Azure CDN for content delivery
- Use appropriate service tiers
- Implement caching strategies
- Monitor and optimize resource usage
- Use Azure Monitor for performance insights

### 4. Cost Optimization
- Right-size resources (don't over-provision)
- Use reserved instances for predictable workloads
- Implement auto-shutdown for non-production environments
- Monitor costs with Azure Cost Management
- Use Azure Advisor for cost recommendations
- Tag resources for cost tracking
- Delete unused resources

### 5. Operational Excellence
- Use Infrastructure as Code (Terraform, ARM, Bicep)
- Implement CI/CD pipelines
- Automate routine tasks
- Use Azure Monitor and Application Insights
- Implement comprehensive logging
- Establish runbooks and procedures
- Regular backup and disaster recovery testing

## Resource Management

### Resource Groups
- Organize resources logically by application or environment
- Use consistent naming conventions
- Tag resources appropriately
- Separate production and non-production resources
- Use resource locks for critical resources

### Naming Conventions
```
Format: {environment}-{application}-{resource-type}-{instance}
Examples:
- prod-webapp-appservice-01
- dev-database-sql-01
- staging-storage-storageaccount-01
```

### Tagging Strategy
```json
{
  "Environment": "production|staging|development",
  "Application": "webapp|api|database",
  "Owner": "team-name",
  "CostCenter": "department-code",
  "Project": "project-name"
}
```

## Networking

### Virtual Network (VNet) Design
- Use hub-and-spoke architecture for multi-region deployments
- Implement network segmentation
- Use private endpoints for PaaS services
- Configure proper DNS resolution
- Use Azure Firewall or Network Security Groups

### Security Best Practices
- Use private endpoints for Azure services
- Implement network security groups (NSGs)
- Use Azure DDoS Protection
- Enable Azure Bastion for secure VM access
- Use VPN or ExpressRoute for hybrid connectivity

## Compute Services

### App Service
- Use deployment slots for zero-downtime deployments
- Configure auto-scaling rules
- Enable application insights
- Use managed identities for authentication
- Configure custom domains with SSL certificates
- Enable backup and restore

### Virtual Machines
- Use managed disks
- Implement availability sets or availability zones
- Use Azure Backup for VM backups
- Enable boot diagnostics
- Use Azure Monitor for VM insights
- Implement patch management

### Container Services (AKS)
- Use managed node pools
- Implement pod security policies
- Use Azure Container Registry
- Enable Azure Policy for AKS
- Implement network policies
- Use Helm for package management

## Data Services

### Azure SQL Database
- Use elastic pools for cost optimization
- Enable geo-replication for disaster recovery
- Implement automated backups
- Use Azure AD authentication
- Enable Advanced Threat Protection
- Monitor performance with Query Store

### Azure Storage
- Use appropriate storage tiers (Hot, Cool, Archive)
- Enable soft delete for blob storage
- Implement lifecycle management policies
- Use managed identities for access
- Enable versioning and change feed
- Configure CORS when needed

### Cosmos DB
- Choose appropriate consistency level
- Use partition keys effectively
- Implement request units (RU) planning
- Enable geo-replication for global distribution
- Use change feed for event-driven architectures
- Monitor throughput and latency

## Security Best Practices

### Identity and Access Management
- Use Azure AD for authentication
- Implement multi-factor authentication (MFA)
- Use managed identities instead of service principals
- Follow principle of least privilege
- Regular access reviews
- Use Azure AD Conditional Access

### Secrets Management
- Use Azure Key Vault for secrets
- Never hardcode credentials
- Rotate secrets regularly
- Use managed identities to access Key Vault
- Enable soft delete and purge protection

### Network Security
- Use private endpoints for PaaS services
- Implement network security groups
- Use Azure Firewall for centralized network security
- Enable DDoS protection
- Use Azure Private Link

### Data Protection
- Encrypt data at rest (Azure Storage, SQL Database)
- Use TLS 1.2+ for data in transit
- Enable Azure Disk Encryption for VMs
- Use Azure Information Protection
- Implement data classification

## Monitoring and Logging

### Azure Monitor
- Enable diagnostic settings for all resources
- Create log analytics workspaces
- Set up alerts for critical metrics
- Use Application Insights for applications
- Implement custom metrics
- Create dashboards for visibility

### Logging Best Practices
- Log all authentication attempts
- Log all data access operations
- Use structured logging
- Implement log retention policies
- Monitor for security events
- Use Azure Sentinel for security monitoring

## Cost Management

### Cost Optimization Strategies
- Use Azure Cost Management + Billing
- Set up budget alerts
- Use Azure Advisor recommendations
- Right-size underutilized resources
- Use reserved instances for predictable workloads
- Implement auto-shutdown for dev/test
- Delete unused resources

### Resource Tagging for Cost Tracking
- Tag all resources consistently
- Use cost allocation tags
- Create cost reports by tags
- Monitor spending by department/project

## Disaster Recovery

### Backup Strategy
- Implement 3-2-1 backup rule
- Use Azure Backup for VMs and databases
- Enable geo-redundant storage
- Test restore procedures regularly
- Document recovery procedures

### High Availability
- Use availability zones for regional redundancy
- Implement geo-replication
- Use Azure Site Recovery for VM replication
- Design for multi-region deployment
- Test failover procedures

## Infrastructure as Code

### Terraform Best Practices
- Use modules for reusable components
- Store state in Azure Storage with locking
- Use workspaces for environments
- Version control all infrastructure code
- Review infrastructure changes before applying

### ARM Templates / Bicep
- Use parameters for environment-specific values
- Use variables for reusable values
- Modularize templates
- Validate templates before deployment
- Use linked templates for complex deployments

## CI/CD

### Azure DevOps
- Use pipelines for all deployments
- Implement approval gates for production
- Use variable groups for secrets
- Enable branch policies
- Implement automated testing

### GitHub Actions
- Use Azure login action
- Store secrets in GitHub Secrets
- Use environment protection rules
- Implement deployment workflows
- Use reusable workflows

## Compliance and Governance

### Azure Policy
- Implement organizational policies
- Use built-in policy definitions
- Create custom policies when needed
- Assign policies at management group level
- Monitor policy compliance

### Resource Locks
- Use read-only locks for critical resources
- Use delete locks to prevent accidental deletion
- Document lock removal procedures

## Performance Optimization

### Application Performance
- Use Azure CDN for static content
- Implement caching strategies
- Use Azure Redis Cache
- Optimize database queries
- Use Application Insights for performance monitoring

### Resource Optimization
- Right-size VMs and databases
- Use autoscaling effectively
- Monitor and optimize storage
- Use appropriate service tiers
- Implement resource scheduling

## Final Thoughts

> "The cloud is not about where your data is, but how you manage it."

Remember:
- **Security** is foundational, not an afterthought
- **Cost optimization** requires continuous monitoring
- **Reliability** comes from proper design, not luck
- **Monitoring** enables proactive problem solving
- **Automation** reduces human error

Build cloud architectures that are secure, scalable, and cost-effective.
