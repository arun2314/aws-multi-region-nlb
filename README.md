# AWS Two-Tier Application Hosting Across Mumbai and Singapore Using Network Load Balancers

## Project Overview

This project demonstrates how to deploy the same application across two AWS Regions using four Amazon EC2 instances, two Network Load Balancers (NLBs) and Amazon Route 53.

Users access the application through a single domain name. Route 53 resolves the domain to a regional endpoint. The selected region's NLB distributes incoming connections across its two EC2 servers.

## Application Deployment

### 1. Mumbai Region (ap-south-1)

- Two EC2 instances run the application.
- One Network Load Balancer receives incoming connections.
- A target group contains Mumbai Server 1 and Mumbai Server 2.

### 2. Singapore Region (ap-southeast-1)

- Two EC2 instances run the same application.
- A separate Network Load Balancer receives incoming connections.
- A target group contains Singapore Server 1 and Singapore Server 2.

## AWS Services and Technologies

| Technology | Purpose |
| --- | --- |
| Amazon EC2 | Runs the application on four servers |
| Network Load Balancer | Distributes connections within each region |
| Target groups | Group the EC2 servers behind each NLB |
| Health checks | Check whether the registered servers can respond |
| Amazon Route 53 | Resolves the shared domain to a regional endpoint |
| Security groups | Control network access to the servers |

## Architecture

The two tiers in this project are the **load balancing tier** and the **application tier**. Route 53 handles DNS resolution before the client connects to an NLB.

```mermaid
flowchart TD
    C["User"] -.->|DNS lookup| R["Amazon Route 53"]
    R -.->|Regional endpoint| C
    C -->|Connection to selected endpoint| M
    C -->|Connection to selected endpoint| S
    subgraph IN["Mumbai · ap-south-1"]
        M["Mumbai NLB"] --> M1["EC2 · Server 1"]
        M --> M2["EC2 · Server 2"]
    end
    subgraph SG["Singapore · ap-southeast-1"]
        S["Singapore NLB"] --> S1["EC2 · Server 1"]
        S --> S2["EC2 · Server 2"]
    end
```

The dashed arrows show the DNS lookup and response. The solid arrows show the two possible connection paths. For example, when DNS returns the Mumbai endpoint, the client connects to the Mumbai NLB, which forwards the connection to one of the Mumbai servers.

## Deployment Configuration

### EC2 Instance Setup

1. Launch two EC2 instances in Mumbai and two in Singapore.
2. Deploy the application on all four instances.
3. Verify that the application responds on the configured port. To identify which server responds during testing, display its region and server number on the homepage.

### Target Group Configuration

1. Create a target group in each region and choose **Instances** as the target type.
2. Register the two local EC2 instances on the application's listening port.
3. Configure the health check protocol and port for the application.

### Network Load Balancer Configuration

1. Create an internet-facing Network Load Balancer in each region.
2. Enable the Availability Zones containing the registered servers.
3. Add a listener to each NLB and forward connections to its regional target group.
4. Check that both targets in each group show **Healthy**.

### Route 53 Configuration

1. Open the hosted zone for the application domain.
2. Configure DNS records for the shared hostname with the Mumbai and Singapore NLBs as regional alias targets.
3. Apply the desired routing policy and verify that the hostname resolves.

## Accessing the Application

For an HTTP deployment on port 80, replace the placeholders below with the DNS names shown in the EC2 load balancer console and your application domain.

| Endpoint | Example URL | What to verify |
| --- | --- | --- |
| Mumbai NLB | `http://MUMBAI_NLB_DNS/` | A Mumbai server responds |
| Singapore NLB | `http://SINGAPORE_NLB_DNS/` | A Singapore server responds |
| Route 53 domain | `http://YOUR_DOMAIN/` | The application opens through the shared hostname |

### Testing DNS and Load Balancing

Run the following commands in Git Bash or Linux. Replace `app.example.com` with your application domain.

```bash
HOST=app.example.com
nslookup "$HOST"
curl -i "http://$HOST/"
```

To test one region at a time, replace the example hostname below with the corresponding NLB DNS name.

```bash
HOST=your-regional-nlb.example.com
for attempt in 1 2 3 4 5; do
  curl -fsS --max-time 10 "http://$HOST/"
  echo
done
```

Each request opens a new connection. If the homepage includes a server label, compare the responses to see which EC2 instances served them. The same server can respond more than once in a row.

## AWS Security Group Configuration

The following example assumes HTTP on port 80 and SSH for server administration. Adjust the ports to match the listener, application and health checks.

| Destination | Protocol | Port | Recommended source |
| --- | --- | --- | --- |
| Public NLB with a security group | TCP | 80 | Intended clients |
| EC2 application | TCP | 80 | Regional NLB security group, when attached |
| EC2 health check | TCP | Configured health check port | Regional NLB security group, when attached |
| EC2 administration | TCP | 22 | Your own IP address |

## Key Learnings

- Deploying the same application in two AWS Regions.
- Configuring NLB listeners and registering EC2 targets.
- Checking the health of servers in each region.
- Using Route 53 to provide one domain name for regional endpoints.
- Testing DNS resolution and regional load balancing separately.

## Project Limitations

- The deployment uses a fixed number of EC2 instances in each region.
- DNS caching can cause repeated requests to reach the same region.
- Testing both regional endpoints individually does not establish automatic regional failover.

## Future Improvements

- Use EC2 Auto Scaling to adjust capacity as demand changes.
- Add CloudWatch alarms for unhealthy targets.
- Test regional failover and document the recovery time.

---

**Project Status:** Completed

**Deployment Regions:** Mumbai (`ap-south-1`) and Singapore (`ap-southeast-1`)

**Author:** Arun Kumar
