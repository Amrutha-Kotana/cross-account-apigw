# Cross-Account Private API Gateway with ECS/ALB

## Scenario

You have a private API Gateway in your production account with all resources in the same VPC. Now you want to distribute resources across different AWS accounts for easier management, while keeping API Gateway as the front door. Your ECS applications are fronted by ALBs in separate accounts.

**Requirements:**
- Private API (not internet-facing)
- Cross-account connectivity
- Minimal latency
- ECS services behind ALBs in different accounts

## Solutions Overview

There are three approaches, each with different trade-offs:

| Solution | Latency | Complexity | Best For |
|----------|---------|-----------|----------|
| **VPC Link + NLB + ALB (PrivateLink)** | Lowest (~1-2ms added) | Medium | Production — lowest latency |
| **VPC Peering + VPC Link** | Low (~1-3ms added) | Low | Simple setups, few accounts |
| **Transit Gateway + VPC Link** | Low (~2-5ms added) | High | Many accounts, hub-and-spoke |

---

## Recommended Solution: VPC Link + PrivateLink (NLB → ALB)

This is the best approach for minimal latency with cross-account ECS/ALB.

### Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        API ACCOUNT                                    │
│                                                                      │
│  Client (VPC Endpoint) → Private API Gateway → VPC Link             │
│                                                    │                 │
│                                              ┌─────▼──────┐         │
│                                              │ NLB (in API │         │
│                                              │ account VPC)│         │
│                                              └─────┬──────┘         │
│                                                    │                 │
│                                              PrivateLink             │
│                                              (ENI in VPC)            │
└────────────────────────────────────────────────────┼─────────────────┘
                                                     │
                    ┌────────────────────────────────┼────────────────┐
                    │              SERVICE ACCOUNT                     │
                    │                                                  │
                    │         ┌───────────────────┐                   │
                    │         │ Endpoint Service   │                   │
                    │         │ (NLB in service    │                   │
                    │         │  account)          │                   │
                    │         └────────┬──────────┘                   │
                    │                  │                               │
                    │         ┌────────▼──────────┐                   │
                    │         │ ALB               │                   │
                    │         │ (internal)        │                   │
                    │         └────────┬──────────┘                   │
                    │                  │                               │
                    │         ┌────────▼──────────┐                   │
                    │         │ ECS Service       │                   │
                    │         │ (Fargate/EC2)     │                   │
                    │         └───────────────────┘                   │
                    └─────────────────────────────────────────────────┘
```

### How It Works

1. **API Account:** Private API Gateway uses a VPC Link connected to an NLB
2. **Cross-account:** The NLB targets a VPC Endpoint that connects to the service account via PrivateLink
3. **Service Account:** An Endpoint Service (backed by NLB) exposes the ALB/ECS to the API account
4. **Traffic flow:** API GW → VPC Link → NLB → PrivateLink → NLB (service) → ALB → ECS

### Why This Has Minimal Latency

- PrivateLink traffic stays on the AWS backbone network (never hits the internet)
- NLB operates at Layer 4 — adds ~microseconds of latency
- No NAT, no internet gateway, no VPN tunnels
- Total added latency: ~1-2ms for the cross-account hop

---

## Solution Comparison

### Option 1: VPC Link + PrivateLink (Recommended)

```
API GW → VPC Link → NLB → PrivateLink → NLB → ALB → ECS
```

| Pros | Cons |
|------|------|
| Lowest latency | Requires NLB in both accounts |
| No VPC CIDR overlap issues | Slightly more resources to manage |
| Scales independently | Endpoint service needs acceptance |
| Security: no broad network access | |

### Option 2: VPC Peering + VPC Link

```
API GW → VPC Link → NLB → (peered VPC) → ALB → ECS
```

| Pros | Cons |
|------|------|
| Simple setup | VPC CIDRs cannot overlap |
| Low latency | Broad network access (less secure) |
| Direct connectivity | Doesn't scale well (mesh topology) |
| | NLB targets must be IP-based |

### Option 3: Transit Gateway + VPC Link

```
API GW → VPC Link → NLB → Transit Gateway → ALB → ECS
```

| Pros | Cons |
|------|------|
| Hub-and-spoke (scales to many accounts) | Higher latency (~2-5ms per hop) |
| Centralized routing | Transit Gateway costs (per GB + per attachment) |
| Works with overlapping CIDRs | More complex setup |
| | NLB targets must be IP-based |

---

## When to Use Each

| Scenario | Recommended Solution |
|----------|---------------------|
| 2-5 service accounts, latency-critical | VPC Link + PrivateLink |
| 2-3 accounts, simple setup, no CIDR overlap | VPC Peering + VPC Link |
| 10+ accounts, hub-and-spoke, centralized control | Transit Gateway + VPC Link |
| Need internet-facing API (not private) | Public API GW + VPC Link to private ALB |

---

## Implementation: VPC Link + PrivateLink

### Service Account (where ECS/ALB lives)

### Step 1: Create NLB targeting the ALB (Service Account)

```yaml
# service-account/template.yaml
Resources:
  # NLB that fronts the ALB (required for PrivateLink)
  ServiceNLB:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Name: ecs-service-nlb
      Scheme: internal
      Type: network
      Subnets:
        - !Ref PrivateSubnet1
        - !Ref PrivateSubnet2

  NLBTargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: alb-target-group
      TargetType: alb  # NLB can target ALB directly!
      Port: 80
      Protocol: TCP
      VpcId: !Ref VPC
      Targets:
        - Id: !Ref ApplicationLoadBalancer
          Port: 80

  NLBListener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      LoadBalancerArn: !Ref ServiceNLB
      Port: 80
      Protocol: TCP
      DefaultActions:
        - Type: forward
          TargetGroupArn: !Ref NLBTargetGroup

  # Endpoint Service (exposes NLB via PrivateLink)
  EndpointService:
    Type: AWS::EC2::VPCEndpointService
    Properties:
      NetworkLoadBalancerArns:
        - !Ref ServiceNLB
      AcceptanceRequired: true  # Manual acceptance for security
```

### Step 2: Create VPC Endpoint in API Account

```yaml
# api-account/template.yaml
Resources:
  # VPC Endpoint connecting to the service account
  ServiceEndpoint:
    Type: AWS::EC2::VPCEndpoint
    Properties:
      VpcId: !Ref VPC
      ServiceName: !Sub "com.amazonaws.vpce.${AWS::Region}.vpce-svc-XXXXXXXXX"
      VpcEndpointType: Interface
      SubnetIds:
        - !Ref PrivateSubnet1
        - !Ref PrivateSubnet2
      SecurityGroupIds:
        - !Ref EndpointSecurityGroup

  # NLB targeting the VPC Endpoint ENIs
  ApiNLB:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Name: api-gateway-nlb
      Scheme: internal
      Type: network
      Subnets:
        - !Ref PrivateSubnet1
        - !Ref PrivateSubnet2

  ApiNLBTargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: endpoint-targets
      TargetType: ip
      Port: 80
      Protocol: TCP
      VpcId: !Ref VPC
      # Targets are the ENI IPs of the VPC Endpoint

  # VPC Link for API Gateway
  VpcLink:
    Type: AWS::ApiGateway::VpcLink
    Properties:
      Name: cross-account-vpc-link
      TargetArns:
        - !Ref ApiNLB

  # Private API Gateway
  PrivateApi:
    Type: AWS::ApiGateway::RestApi
    Properties:
      Name: cross-account-private-api
      EndpointConfiguration:
        Types:
          - PRIVATE
      Policy:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal: "*"
            Action: execute-api:Invoke
            Resource: "execute-api:/*"
            Condition:
              StringEquals:
                aws:sourceVpce: !Ref ApiVpcEndpoint
```

---

## Simplified Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    API ACCOUNT                            │
│                                                          │
│  Consumers ──→ VPC Endpoint ──→ Private API Gateway      │
│                (execute-api)         │                    │
│                                      │ VPC Link          │
│                                      ▼                   │
│                                    NLB                   │
│                                      │                   │
│                              VPC Endpoint (Interface)    │
│                              (connects to service acct)  │
└──────────────────────────────────────┼───────────────────┘
                                       │ PrivateLink
┌──────────────────────────────────────┼───────────────────┐
│                  SERVICE ACCOUNT A                        │
│                                      │                   │
│                              Endpoint Service            │
│                                      │                   │
│                                    NLB                   │
│                                      │                   │
│                                    ALB                   │
│                                      │                   │
│                              ECS Service (Fargate)       │
└──────────────────────────────────────────────────────────┘
```

## Multiple Service Accounts

For multiple backend services in different accounts:

```
                    API ACCOUNT
                        │
            ┌───────────┼───────────┐
            │           │           │
     VPC Endpoint  VPC Endpoint  VPC Endpoint
            │           │           │
     ───PrivateLink─────────────────────
            │           │           │
    SERVICE ACCT A  SERVICE ACCT B  SERVICE ACCT C
    (Users svc)    (Orders svc)   (Analytics svc)
    NLB→ALB→ECS   NLB→ALB→ECS    NLB→ALB→ECS
```

API Gateway routes different paths to different VPC Links:
- `/users/*` → VPC Link A → Service Account A
- `/orders/*` → VPC Link B → Service Account B
- `/analytics/*` → VPC Link C → Service Account C

---

## Security Considerations

| Layer | Implementation |
|-------|---------------|
| Network isolation | Private API + PrivateLink (no internet exposure) |
| Cross-account access | Endpoint Service acceptance (whitelist accounts) |
| API authentication | IAM auth or Lambda authorizer on API Gateway |
| Encryption in transit | TLS everywhere (API GW → NLB → ALB → ECS) |
| Resource policies | API Gateway resource policy restricts to VPC endpoint |
| Security groups | Restrict traffic at each hop |

## Latency Breakdown

| Hop | Added Latency |
|-----|--------------|
| Client → VPC Endpoint (execute-api) | ~0.5ms |
| API Gateway processing | ~5-10ms |
| VPC Link → NLB | ~0.1ms |
| PrivateLink (cross-account) | ~0.5-1ms |
| NLB → ALB | ~0.1ms |
| ALB → ECS | ~0.5ms |
| **Total overhead** | **~7-12ms** |

The cross-account hop via PrivateLink adds only ~0.5-1ms. The majority of latency is API Gateway's own processing time.

## Key Takeaways

1. **PrivateLink is the answer for cross-account with minimal latency** — traffic stays on AWS backbone, no internet, no VPN
2. **NLB is required** — API Gateway VPC Links only connect to NLBs, and PrivateLink Endpoint Services only attach to NLBs
3. **NLB can target ALB directly** — since 2021, NLB supports ALB as a target type, simplifying the architecture
4. **Resource policies on API Gateway** — restrict access to specific VPC endpoints for security
5. **Endpoint Service acceptance** — whitelist specific AWS accounts that can connect, preventing unauthorized access
6. **Each service account is independent** — teams can deploy, scale, and manage their ECS services without touching the API account
