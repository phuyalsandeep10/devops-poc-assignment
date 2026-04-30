# REASONING.md - Architecture Decisions

## 1. Cost Reduction Strategy

To optimize AWS costs while maintaining functionality:

- **NAT Gateway Optimization:**
  In a production environment, NAT Gateway is expensive. For this PoC:
  - ECS tasks are placed in public subnets with controlled security groups.
  - In production, NAT Gateway would be shared across AZs or replaced with NAT instance for cost reduction.

- **Compute Optimization:**
  - Used AWS Fargate (serverless) instead of EC2 Auto Scaling Groups.
  - This ensures pay-per-use pricing with no idle infrastructure cost.
  - Task size is minimal (256 CPU, 512 MB memory).

- **Load Balancer Optimization:**
  - Single Application Load Balancer shared across services.
  - Reduces cost compared to multiple load balancers.

---

## 2. Disaster Recovery (DR) Strategy

To ensure system recovery in case of AWS region failure:

- **Infrastructure as Code (IaC):**
  - Entire infrastructure is defined using CloudFormation.
  - Enables recreation of the full stack in any AWS region.

- **Multi-Region Recovery Plan:**
  - Deploy same CloudFormation template in secondary region.
  - Use DNS failover (Route 53 health checks) to redirect traffic.

- **Container-Based Recovery:**
  - Application is containerized and stored in Amazon ECR.
  - In disaster scenario, ECS can pull the same image in another region.

- **Stateless Architecture:**
  - No persistent local storage used.
  - Enables quick recovery without data dependency issues.

---

## 3. Observability & Monitoring Strategy

To ensure system health and performance monitoring:

### CloudWatch Monitoring
- ECS container logs pushed to **CloudWatch Logs**
- Metrics monitored:
  - CPU Utilization
  - Memory Utilization
  - Task health status
  - ALB request count and latency

### Alarms
- CPU > 70% triggers alert
- Memory > 75% triggers alert
- Unhealthy ECS tasks trigger auto-replacement

### Application Load Balancer Health Checks
- ALB continuously checks `/` endpoint
- Automatically removes unhealthy tasks from rotation

### Logging Strategy
- Centralized logging via CloudWatch Logs
- Enables debugging and root cause analysis

---

## Summary

This architecture is designed to be:
- Cost-efficient using Fargate and minimal resources
- Highly available using multi-AZ deployment
- Recoverable using Infrastructure as Code and multi-region strategy
- Observable using CloudWatch monitoring and ALB health checks