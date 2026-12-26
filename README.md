# AWS Production-Style VPC Project
## Secure Application Deployment Across Public and Private Subnets

> **AWS | VPC | EC2 | Application Load Balancer | Auto Scaling | Bastion Host**

---

## 1. Project overview

This project demonstrates how to design a secure, highly available AWS network and deploy a simple web application on EC2 instances in private subnets.

The application is reached by users through an internet-facing Application Load Balancer (ALB). The EC2 application servers do not need public IP addresses. A Bastion Host (jump server) can provide controlled administrative access, while a NAT Gateway allows private instances to initiate outbound internet connections when required.

### Business problem

A company wants to host a web application on AWS. The application must be reachable by customers, but its application servers should not be directly exposed to the public internet. The design should also support traffic distribution and recovery from an instance or Availability Zone failure.

### Project goals

- Build a custom Virtual Private Cloud (VPC).
- Create public and private subnets across two Availability Zones.
- Configure route tables and an Internet Gateway.
- Provide controlled outbound internet access for private resources.
- Deploy EC2 instances in private subnets using an Auto Scaling Group.
- Configure an Application Load Balancer and target group.
- Demonstrate controlled administrative access through a Bastion Host.
- Test application access, target health and load balancing.
- Document security decisions, troubleshooting and cleanup.

### Project status

**Status: Learning / implementation in progress.**

Update this section only after you have personally built and tested the relevant AWS resources. Do not describe the project as production-deployed until you have completed the implementation, validation and security review.

---

## 2. Architecture

```text
                         INTERNET USERS
                               |
                               v
                     Internet Gateway (IGW)
                               |
              +--------------------------------+
              |          AWS VPC               |
              |                                |
              |       PUBLIC SUBNETS           |
              |                                |
              |   +------------------------+   |
              |   | Application Load       |   |
              |   | Balancer (ALB)         |   |
              |   +-----------+------------+   |
              |               |                |
              |   +-----------+------------+   |
              |   | Bastion Host            |   |
              |   | (restricted admin)      |   |
              |   +------------------------+   |
              |                                |
              |   PRIVATE SUBNETS              |
              |                                |
              |   +------------------------+   |
              |   | EC2 App Instance       |   |
              |   | Availability Zone A    |   |
              |   +------------------------+   |
              |                                |
              |   +------------------------+   |
              |   | EC2 App Instance       |   |
              |   | Availability Zone B    |   |
              |   +------------------------+   |
              |                                |
              |   Auto Scaling Group           |
              |   Target Group + Health Checks |
              |                                |
              |   NAT Gateway in public subnet |
              +--------------------------------+
                               |
                               v
                            INTERNET
                    (outbound from private
                       subnet resources)
```

> This is a conceptual diagram. In an actual implementation, create a NAT Gateway in each Availability Zone if you require resilient, zone-independent outbound connectivity. NAT Gateways have ongoing charges.

### Traffic flow

**Incoming application traffic**

1. A user opens the application's ALB DNS endpoint.
2. The Internet Gateway provides internet connectivity to the public-facing ALB.
3. The ALB listener receives the HTTP or HTTPS request.
4. The listener forwards the request to a target group.
5. The target group sends the request to a healthy EC2 instance in a private subnet.
6. The EC2 instance returns the response through the load balancer to the user.

**Outbound traffic from a private EC2 instance**

1. The application instance initiates an outbound request.
2. Its private subnet route table sends internet-bound traffic to a NAT Gateway.
3. The NAT Gateway performs network address translation.
4. The request reaches the internet using the NAT Gateway's Elastic IP.
5. The response returns through the NAT Gateway to the private instance.

The NAT Gateway does not make a private EC2 instance directly reachable from the internet.

**Administrative access**

An administrator connects to a Bastion Host and then connects to a private EC2 instance over its private IP address. Restrict SSH access to known administrator IP addresses and allow SSH from the Bastion Host security group to the application-instance security group.

For stronger security, consider AWS Systems Manager Session Manager instead of exposing SSH on a Bastion Host.

---

## 3. AWS services used

| AWS service | Purpose in this project |
|---|---|
| Amazon VPC | Isolated virtual network for project resources |
| Public subnet | Hosts internet-facing resources such as the ALB and NAT Gateway |
| Private subnet | Hosts application EC2 instances without public IP addresses |
| Availability Zones | Improve availability by distributing resources |
| Internet Gateway | Enables internet connectivity for public subnet resources |
| Route tables | Control where network traffic is sent |
| NAT Gateway | Allows private subnet resources to initiate outbound internet connections |
| Elastic IP | Static public IPv4 address used by a NAT Gateway |
| Amazon EC2 | Virtual machines that run the web application |
| Launch Template | Defines the EC2 configuration used by Auto Scaling |
| Auto Scaling Group | Maintains and adjusts the number of EC2 instances |
| Application Load Balancer | Distributes HTTP/HTTPS traffic across targets |
| Target Group | Registers application targets and performs health checks |
| Security Groups | Control inbound and outbound traffic at the resource level |
| Amazon CloudWatch | Provides metrics, logs and alarms |

Official references:
- [Amazon VPC documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [VPC public and private subnet example](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html)
- [Application Load Balancer documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [EC2 Auto Scaling documentation](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)

---

## 4. Network plan

Use a private CIDR range that does not overlap with your other networks. The following is an example only; check your existing network ranges before using it.

| Resource | Example CIDR / placement | Purpose |
|---|---|---|
| VPC | `10.0.0.0/16` | Project network |
| Public subnet A | `10.0.1.0/24` | ALB and NAT Gateway in AZ A |
| Public subnet B | `10.0.2.0/24` | ALB and optional NAT Gateway in AZ B |
| Private subnet A | `10.0.11.0/24` | Application instances in AZ A |
| Private subnet B | `10.0.12.0/24` | Application instances in AZ B |

### Route table design

**Public route table**

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| `0.0.0.0/0` | Internet Gateway |

**Private route table**

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| `0.0.0.0/0` | NAT Gateway |

Associate each subnet with the correct route table. For resilient outbound access, use a NAT Gateway in each AZ and route each private subnet to the NAT Gateway in its own AZ. This is more expensive than a single-NAT learning setup.

---

## 5. Security design

Security is a core part of this project. Do not copy permissive demonstration rules into a real environment.

### Recommended security-group relationships

| Security group | Inbound rule | Source |
|---|---|---|
| ALB security group | HTTP 80; HTTPS 443 when TLS is configured | Internet (`0.0.0.0/0`) |
| Application EC2 security group | Application port, e.g. TCP 8000 | ALB security group only |
| Bastion security group | SSH TCP 22 | Your trusted public IP `/32` only |
| Application EC2 security group | SSH TCP 22, if required | Bastion security group only |

Additional guidance:

- Do not expose SSH (port 22) to `0.0.0.0/0`.
- Do not expose the application port directly to the internet.
- Do not put private SSH keys in GitHub or copy them into the Bastion Host.
- Use IAM roles for EC2 applications that need AWS API access.
- Use HTTPS and an appropriate TLS certificate for a public-facing application.
- Keep operating systems and application dependencies patched.
- Prefer Systems Manager Session Manager where practical.
- Use least-privilege IAM policies.
- Review security-group outbound rules as well as inbound rules.

---

## 6. Implementation plan

The following steps are a build checklist. Console labels can change over time; confirm the current AWS console and documentation before creating resources.

### Step 0 – Pre-flight checks

1. Confirm that your AWS account is active and that you can sign in.
2. Check **Billing and Cost Management** and your current account usage.
3. Select one AWS Region and note the two Availability Zones you will use.
4. Check whether your account has service quotas or restrictions.
5. Create a project folder locally and initialize a Git repository.
6. Decide on a strict spending limit and a teardown time.

**Important account note:** If your AWS account is suspended or restricted, resolve that with AWS Support before attempting deployment. You can still complete the documentation, architecture and local preparation without creating billable AWS resources.

### Step 1 – Create the VPC and subnets

1. Open the Amazon VPC console.
2. Choose **Create VPC**.
3. Create a VPC using the example CIDR `10.0.0.0/16`.
4. Create two public subnets in different Availability Zones.
5. Create two private subnets in those Availability Zones.
6. Enable appropriate DNS resolution and DNS hostnames for the VPC.
7. Confirm that each subnet has the intended CIDR and Availability Zone.

**Validation:** The VPC and four subnets should appear in the VPC console with no overlapping CIDR ranges.

### Step 2 – Configure internet routing

1. Create an Internet Gateway.
2. Attach it to the project VPC.
3. Create a public route table.
4. Add a default route (`0.0.0.0/0`) to the Internet Gateway.
5. Associate the public route table with both public subnets.
6. Create private route tables for the private subnets.
7. Keep the VPC-local route in each route table.

**Validation:** Public subnets should have a route to the Internet Gateway. Private subnets should not have a direct route to the Internet Gateway.

### Step 3 – Configure outbound access for private subnets

1. Allocate an Elastic IP address.
2. Create a NAT Gateway in a public subnet.
3. Wait until the NAT Gateway becomes available.
4. Add a default route from the relevant private route table to the NAT Gateway.
5. Repeat with a NAT Gateway in the second AZ if your availability design requires it.
6. Confirm that the private route tables point to the intended NAT Gateway.

**Cost warning:** NAT Gateways incur hourly and data-processing charges, and Elastic IP/public IPv4 charges may apply. A NAT Gateway can cost money even when your application receives little traffic. For a free-only learning budget, do not create one. Study the configuration or use a carefully costed alternative in a disposable lab.

### Step 4 – Create security groups

Create separate security groups for:

- Application Load Balancer
- Application EC2 instances
- Bastion Host, if using one

Apply the security-group relationships in the security design section above. For the application port, use the port your application actually listens on (the example application below uses TCP 8000).

**Validation:** The application EC2 security group should accept application traffic only from the ALB security group.

### Step 5 – Create a launch template

1. Open the EC2 console.
2. Navigate to **Launch Templates**.
3. Create a launch template with a supported Linux AMI.
4. Select a small instance type suitable for a learning lab, subject to current availability and pricing.
5. Configure an EC2 key pair only if you need SSH access.
6. Attach the application EC2 security group.
7. Do not assign a public IP address to application instances.
8. Add an IAM instance profile only if the application needs AWS permissions.
9. Use user data or configuration management to install and start the application in a repeatable way.

**Validation:** Review the launch template before using it in an Auto Scaling Group.

### Step 6 – Create the Auto Scaling Group

1. Open **EC2 → Auto Scaling Groups**.
2. Create an Auto Scaling Group using the launch template.
3. Select the project VPC.
4. Select both private subnets.
5. Set a small desired capacity for the learning exercise.
6. Configure minimum and maximum capacity according to your lab budget.
7. Attach the target group after it has been created, or complete this association in the appropriate next step.
8. Configure health-check settings thoughtfully.

For a small lab, a desired capacity of two instances demonstrates distribution across two AZs but creates charges for both instances. Reduce or avoid resources when not actively testing.

**Validation:** Confirm that instances launch in the intended private subnets and have no public IPv4 addresses.

### Step 7 – Configure administrative access

A Bastion Host is optional for the learning design.

1. Launch a small EC2 instance in a public subnet.
2. Assign the Bastion security group.
3. Restrict SSH inbound access to your own trusted public IP `/32`.
4. Connect to the Bastion using a secure method.
5. From the Bastion, connect to the private EC2 instance using its private IP.
6. Ensure that the private instance allows SSH only from the Bastion security group.
7. Never upload or commit your private key to GitHub.

**Safer alternative:** Use AWS Systems Manager Session Manager when the instance has the required IAM role, agent and network connectivity. This can remove the need for inbound SSH.

### Step 8 – Deploy a simple test application

For a first demonstration, a basic HTML page served by Python is sufficient. This is a learning-only web server, not a production application server.

On an Ubuntu EC2 instance where Python 3 is installed:

```bash
mkdir -p ~/aws-vpc-demo
cd ~/aws-vpc-demo

cat > index.html <<'EOF'
<!doctype html>
<html>
<head><title>AWS VPC Portfolio Demo</title></head>
<body>
  <h1>Hello from a private EC2 instance</h1>
  <p>Served behind an Application Load Balancer.</p>
  <p>Instance: APP-A</p>
</body>
</html>
EOF

python3 -m http.server 8000 --bind 0.0.0.0
```

For a second instance, change the instance label to `APP-B`.

The process runs in the foreground and stops when the session ends. For a repeatable deployment, create a systemd service or use a launch-template user-data script. Do not treat Python's simple HTTP server as a production web server.

**Validation:** From an allowed network path, confirm that the application responds on port 8000. The ALB must be able to reach that port through the application security group.

### Step 9 – Create the target group

1. Open **EC2 → Target Groups**.
2. Create an instance target group.
3. Select HTTP and port 8000 for this example.
4. Select the project VPC.
5. Configure a health-check path such as `/`.
6. Set health-check thresholds and intervals appropriate to the application.
7. Register the instances, or allow the Auto Scaling Group to manage target registration.

**Validation:** Wait for targets to become healthy. Investigate unhealthy targets before continuing.

### Step 10 – Create the Application Load Balancer

1. Open **EC2 → Load Balancers**.
2. Create an Application Load Balancer.
3. Choose **Internet-facing** for a public application endpoint.
4. Select the project VPC.
5. Select both public subnets in different Availability Zones.
6. Attach the ALB security group.
7. Create an HTTP listener on port 80 for a basic lab.
8. Forward listener traffic to the application target group.
9. For a real public deployment, configure HTTPS with a certificate and redirect HTTP to HTTPS.

**Validation:** Wait until the ALB is active and both targets are healthy. Open the ALB DNS name in a browser.

### Step 11 – Test load balancing and resilience

1. Open the ALB DNS endpoint several times.
2. Confirm that requests reach healthy application instances.
3. Use different page labels (for example, `APP-A` and `APP-B`) to identify which instance responded.
4. Stop the application on one test instance and observe target health.
5. Confirm that the ALB stops routing requests to the unhealthy target after health checks detect the failure.
6. Restore the application and wait for the target to become healthy again.
7. In a controlled test, terminate one instance and observe whether the Auto Scaling Group replaces it.

Do not deliberately disrupt a shared or production environment. Perform failure tests only in your own disposable lab.

---

## 7. Testing checklist

Record your actual results and evidence. Do not mark a test complete until you have performed it.

| Test | Expected result | Actual result |
|---|---|---|
| VPC created | Custom VPC exists | Not tested |
| Subnet placement | Two public and two private subnets across two AZs | Not tested |
| Public routing | Public route table points to IGW | Not tested |
| Private routing | Private route table points to NAT, if configured | Not tested |
| EC2 placement | App instances are in private subnets | Not tested |
| Public IP check | App instances have no public IP | Not tested |
| Security-group check | App port accepts traffic from ALB SG only | Not tested |
| Target health | Intended targets become healthy | Not tested |
| ALB access | Test page loads using ALB DNS | Not tested |
| Health-check test | Unhealthy target stops receiving traffic | Not tested |
| Auto Scaling test | Replaced instance is launched when configured | Not tested |
| Cleanup | Lab resources are deleted and checked | Not tested |

Replace `Not tested` with `Passed`, `Failed` or a short evidence note only after testing.

---

## 8. Troubleshooting guide

| Problem | Possible cause | What to check |
|---|---|---|
| ALB DNS does not open | ALB security group blocks listener traffic | Allow HTTP/HTTPS from intended clients |
| Target is unhealthy | App is stopped or health-check path/port is wrong | Check app process, target port, path and target health reason |
| ALB returns 502/503 | No healthy targets or backend connection issue | Target group health, listener rules and app logs |
| Private EC2 cannot access internet | NAT Gateway or private route is missing | NAT state, Elastic IP, route table and network ACLs |
| Cannot SSH to private EC2 | Bastion path or security-group rule is wrong | Bastion access, private IP, key permissions and SG source |
| EC2 instance does not launch | Launch template, subnet, quota or capacity issue | Auto Scaling activity history and EC2 launch errors |
| App works directly but not through ALB | ALB-to-instance traffic is blocked | App SG must allow the app port from ALB SG |
| Only one target receives traffic | Other target is unhealthy or not registered | Target group health and registration |
| Changes do not appear | Old process, wrong file or wrong instance | Verify the instance responding and restart the app |

### Useful Linux commands

```bash
# Check whether the application is listening on port 8000
sudo ss -lntp | grep 8000

# Check running processes
ps aux | grep '[p]ython3'

# Test the application locally
curl -I http://localhost:8000/

# Check systemd service status (if you created one)
sudo systemctl status your-app.service

# View recent service logs (if using systemd)
sudo journalctl -u your-app.service -n 50 --no-pager

# Check basic network configuration
ip addr
ip route
```

---

## 9. Cost management and cleanup

### Before starting

- Review current prices for your selected Region.
- Check your AWS billing dashboard and configure a budget alert.
- Use the smallest suitable resources and keep the lab short.
- Do not create NAT Gateways if your budget is strictly zero.
- Remember that stopping an EC2 instance does not remove every possible charge. EBS volumes, NAT Gateways, load balancers and public IPv4 addresses may continue to cost money.

### Cleanup order

After saving screenshots and test results:

1. Delete the Application Load Balancer.
2. Delete the Auto Scaling Group (choose the option to delete or terminate its instances as appropriate).
3. Verify that test EC2 instances are terminated.
4. Delete the launch template if it is no longer needed.
5. Delete the target group after it is no longer in use.
6. Delete the Bastion Host.
7. Delete NAT Gateways and wait until they are deleted.
8. Release unused Elastic IP addresses.
9. Delete custom route tables after removing subnet associations, where applicable.
10. Detach and delete the Internet Gateway.
11. Delete the subnets.
12. Delete the VPC.
13. Check EC2 volumes, snapshots, load balancers, public IPv4 addresses and billing for leftover resources.

Always verify the final state in the AWS console. Resource dependencies may require a slightly different deletion order.

---

