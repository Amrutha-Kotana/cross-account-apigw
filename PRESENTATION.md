# Presentation Script: Cross-Account Private API Gateway

## Duration: ~8 minutes

---

## Slide 1: Understanding the Current State (1 min)

"Let me confirm your current setup:
- Private API Gateway in your prod account
- All resources (ECS, ALB, databases) in the same VPC
- API is not internet-facing — consumers access it via VPC endpoint

Now you want to split resources across accounts — maybe a Users service in Account A, Orders in Account B, Analytics in Account C — for team autonomy, blast radius reduction, and billing separation.

The question is: how do you keep API Gateway as the single entry point while backends live in different accounts, with minimal latency?"

---

## Slide 2: The Three Options (2 min)

"There are three ways to do this:

**Option 1: PrivateLink (VPC Endpoint Service)**
- Each service account exposes its NLB via PrivateLink
- API account creates VPC Endpoints to connect
- API Gateway uses VPC Links to route to each service
- Latency: ~1-2ms added for the cross-account hop
- Best for: production, latency-sensitive, 2-10 accounts

**Option 2: VPC Peering**
- Peer the API account VPC with each service account VPC
- API Gateway VPC Link targets NLB, which routes to peered VPC
- Latency: ~1-3ms
- Best for: simple setups, few accounts, no CIDR overlap
- Limitation: VPC CIDRs cannot overlap, doesn't scale well

**Option 3: Transit Gateway**
- Hub-and-spoke: all VPCs connect through Transit Gateway
- API Gateway VPC Link → NLB → Transit Gateway → ALB → ECS
- Latency: ~2-5ms (extra hop)
- Best for: 10+ accounts, centralized routing, overlapping CIDRs
- Downside: higher cost (per GB + per attachment)

**My recommendation for your scenario: PrivateLink.** Lowest latency, no CIDR constraints, each service account is fully independent."

---

## Slide 3: How PrivateLink Works (3 min)

"Here's the architecture:

```
API Account                          Service Account
───────────                          ───────────────
API Gateway                          ECS Service
    │                                    │
VPC Link                                ALB
    │                                    │
   NLB ──── PrivateLink ──── NLB ───────┘
```

**In the Service Account (where ECS lives):**
1. Your ECS service is behind an internal ALB (you already have this)
2. Add an NLB that targets the ALB (NLB can target ALB directly since 2021)
3. Create a VPC Endpoint Service attached to the NLB
4. Whitelist the API account's AWS account ID

**In the API Account (where API Gateway lives):**
1. Create a VPC Endpoint pointing to the service account's Endpoint Service
2. Create an NLB targeting the VPC Endpoint's ENI IPs
3. Create a VPC Link connected to that NLB
4. Configure API Gateway routes to use the VPC Link

**Traffic flow:**
Client → VPC Endpoint (execute-api) → Private API Gateway → VPC Link → NLB → PrivateLink → NLB → ALB → ECS

All traffic stays on AWS backbone. Never touches the internet. The cross-account hop via PrivateLink adds about 0.5-1ms."

---

## Slide 4: Multiple Services (1 min)

"For multiple backend services in different accounts, you create one VPC Link per service:

```
API Gateway
├── /users/*     → VPC Link A → Service Account A (Users ECS)
├── /orders/*    → VPC Link B → Service Account B (Orders ECS)
└── /analytics/* → VPC Link C → Service Account C (Analytics ECS)
```

Each team owns their account, deploys independently, and just exposes an Endpoint Service. The API account team manages the routing."

---

## Slide 5: Security (1 min)

"Security at every layer:

1. **Private API** — only accessible from within the VPC (resource policy restricts to VPC endpoint)
2. **PrivateLink** — traffic never leaves AWS network, Endpoint Service whitelists specific accounts
3. **Security groups** — restrict at each NLB and ALB
4. **IAM auth** — API Gateway can require IAM signatures
5. **No internet exposure** — no public IPs anywhere in the chain

This is the most secure cross-account pattern available."

---

## Anticipated Questions

**Q: Why do I need an NLB in both accounts?**
A: API Gateway VPC Links only connect to NLBs (not ALBs). And PrivateLink Endpoint Services only attach to NLBs. So you need NLB on both sides. The good news: NLB can target ALB directly, so you don't need to change your ECS/ALB setup.

**Q: What about latency compared to everything in one account?**
A: You're adding ~1-2ms for the PrivateLink hop. For most APIs with 50-200ms total response times, this is negligible. If you're doing sub-10ms responses, consider keeping those in the same account.

**Q: Can I use HTTP API (API Gateway v2) instead of REST API?**
A: Yes! HTTP APIs support VPC Links natively and are cheaper. They connect directly to ALBs and NLBs without needing the extra NLB layer in the API account. This simplifies the architecture further.

**Q: What about cost?**
A: PrivateLink charges: ~$0.01/hour per AZ for the endpoint + $0.01/GB processed. For a typical API doing 1TB/month, that's about $10/month for the cross-account connectivity. Much cheaper than Transit Gateway.

**Q: How do I handle failover?**
A: Deploy NLBs and endpoints across multiple AZs. PrivateLink is AZ-aware — if one AZ goes down, traffic routes to healthy AZs automatically.
