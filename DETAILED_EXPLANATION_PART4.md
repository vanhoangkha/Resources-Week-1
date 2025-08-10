# 📖 Giải thích chi tiết - Phần 4: Tối ưu hóa chi phí và AWS Support

*Tiếp tục từ Phần 3 - Dựa trên slide "Giới thiệu về AWS - Tuần 1"*

---

## 12. 💰 Tối ưu hóa chi phí trên AWS - Chi tiết từ slide

### **Từ slide: "Lựa chọn cấu hình tài nguyên tính toán và nơi lưu trữ dữ liệu phù hợp"**

#### **Right-sizing Resources:**

**EC2 Instance Types - Choosing the Right Size:**
```
EC2 Instance Families:
├── General Purpose (T3, M5, M6i)
│   ├── T3.micro: 1 vCPU, 1GB RAM - $8.76/month
│   ├── T3.small: 1 vCPU, 2GB RAM - $17.52/month
│   ├── T3.medium: 2 vCPU, 4GB RAM - $35.04/month
│   └── T3.large: 2 vCPU, 8GB RAM - $70.08/month
├── Compute Optimized (C5, C6i)
│   ├── High CPU performance
│   ├── Web servers, scientific computing
│   └── 10-20% more expensive than general purpose
├── Memory Optimized (R5, X1e)
│   ├── High memory-to-CPU ratio
│   ├── In-memory databases, big data
│   └── 30-50% more expensive than general purpose
└── Storage Optimized (I3, D2)
    ├── High sequential read/write
    ├── Distributed file systems
    └── 20-40% more expensive than general purpose
```

**Storage Classes - Cost Optimization:**
```
S3 Storage Classes by Cost:
├── S3 Standard: $0.023/GB/month
│   ├── Frequent access
│   ├── 99.999999999% durability
│   └── Immediate retrieval
├── S3 Standard-IA: $0.0125/GB/month
│   ├── Infrequent access (monthly)
│   ├── Retrieval fee: $0.01/GB
│   └── 30-day minimum storage
├── S3 One Zone-IA: $0.01/GB/month
│   ├── Single AZ storage
│   ├── 20% cheaper than Standard-IA
│   └── Lower availability (99.5%)
├── S3 Glacier: $0.004/GB/month
│   ├── Archive storage
│   ├── Retrieval time: 1-5 minutes
│   └── Retrieval fee: $0.03/GB
└── S3 Glacier Deep Archive: $0.00099/GB/month
    ├── Long-term archive
    ├── Retrieval time: 12 hours
    └── Lowest cost option (95% cheaper than Standard)
```

### **Từ slide: "Tận dụng các phương thức thanh toán giảm giá như reserved instance, saving plan, spot"**

#### **Reserved Instances - Chi tiết:**
```
Reserved Instance Savings:
├── 1-Year Term
│   ├── No Upfront: 20-30% savings
│   ├── Partial Upfront: 25-35% savings
│   └── All Upfront: 30-40% savings
└── 3-Year Term
    ├── No Upfront: 40-50% savings
    ├── Partial Upfront: 45-55% savings
    └── All Upfront: 50-60% savings

Example Calculation:
On-Demand t3.medium: $35.04/month × 12 = $420.48/year
Reserved Instance (1-year, All Upfront): $252 upfront
Savings: $168.48/year (40% discount)
```

**Spot Instances - Extreme Savings:**
```
Spot Instance Pricing:
├── Discount: 50-90% off On-Demand price
├── Availability: Based on spare capacity
├── Interruption: 2-minute warning
└── Best for: Fault-tolerant workloads

Example:
On-Demand m5.large: $0.096/hour
Spot Price m5.large: $0.029/hour (70% savings)
Monthly savings: $48.38 vs $69.12 = $20.74 saved
```

**Savings Plans - Flexible Commitment:**
```
Savings Plans Types:
├── Compute Savings Plans
│   ├── Discount: Up to 66%
│   ├── Flexibility: Any instance family, size, AZ, region
│   ├── Applies to: EC2, Lambda, Fargate
│   └── Commitment: $/hour for 1 or 3 years
└── EC2 Instance Savings Plans
    ├── Discount: Up to 72%
    ├── Flexibility: Same instance family and region
    ├── Applies to: EC2 only
    └── Higher discount but less flexible
```

### **Từ slide: "Xóa các tài nguyên không sử dụng, bật tắt tự động các tài nguyên không cần chạy 24/7"**

#### **Resource Cleanup Strategies:**
```bash
# Find unused EBS volumes
aws ec2 describe-volumes --filters Name=status,Values=available

# Find unattached Elastic IPs
aws ec2 describe-addresses --query 'Addresses[?AssociationId==null]'

# Find old snapshots (older than 30 days)
aws ec2 describe-snapshots --owner-ids self --query 'Snapshots[?StartTime<=`2024-01-01`]'

# Find unused security groups
aws ec2 describe-security-groups --query 'SecurityGroups[?GroupName!=`default`]'
```

**Auto Start/Stop Scheduling:**
```python
# Lambda function to stop EC2 instances at night
import boto3
import json

def lambda_handler(event, context):
    ec2 = boto3.client('ec2')
    
    # Stop instances with tag Environment=Development at 6 PM
    response = ec2.describe_instances(
        Filters=[
            {'Name': 'tag:Environment', 'Values': ['Development']},
            {'Name': 'instance-state-name', 'Values': ['running']}
        ]
    )
    
    instance_ids = []
    for reservation in response['Reservations']:
        for instance in reservation['Instances']:
            instance_ids.append(instance['InstanceId'])
    
    if instance_ids:
        ec2.stop_instances(InstanceIds=instance_ids)
        print(f"Stopped instances: {instance_ids}")
    
    return {'statusCode': 200, 'body': json.dumps('Success')}

# Schedule this Lambda to run at 6 PM weekdays
# Potential savings: 14 hours/day × 5 days = 70 hours/week saved
# For t3.medium: 70 hours × $0.0416/hour = $2.91/week saved per instance
```

### **Từ slide: "Tận dụng các dịch vụ serverless"**

#### **Serverless Cost Benefits:**
```
Traditional vs Serverless Comparison:

Traditional Web Application:
├── EC2 instances: $70/month (t3.large × 1)
├── Load Balancer: $18/month
├── RDS database: $15/month (db.t3.micro)
├── Total: $103/month (running 24/7)
└── Utilization: Often <20%

Serverless Web Application:
├── Lambda functions: $0.20/month (1M requests)
├── API Gateway: $3.50/month (1M requests)
├── DynamoDB: $1.25/month (25GB storage)
├── S3 static hosting: $0.50/month
├── Total: $5.45/month (pay per use)
└── Utilization: 100% (only pay when used)

Savings: $97.55/month (95% cost reduction)
```

### **Từ slide: "Thiết kế kiến trúc tối ưu giải quyết yêu cầu đề ra"**

#### **Cost-Optimized Architecture Patterns:**
```
Pattern 1: Multi-Tier with Auto Scaling
┌─────────────────────────────────────────┐
│ CloudFront CDN ($1/month)               │
├─────────────────────────────────────────┤
│ Application Load Balancer ($18/month)   │
├─────────────────────────────────────────┤
│ Auto Scaling Group                      │
│ ├── Min: 1 instance ($35/month)         │
│ ├── Max: 10 instances (peak load)       │
│ └── Average: 2.5 instances ($87/month)  │
├─────────────────────────────────────────┤
│ RDS Multi-AZ ($30/month)                │
└─────────────────────────────────────────┘
Total: ~$136/month (scales with demand)

Pattern 2: Serverless Architecture
┌─────────────────────────────────────────┐
│ CloudFront CDN ($1/month)               │
├─────────────────────────────────────────┤
│ API Gateway ($3.50/month)               │
├─────────────────────────────────────────┤
│ Lambda Functions ($0.20/month)          │
├─────────────────────────────────────────┤
│ DynamoDB ($1.25/month)                  │
└─────────────────────────────────────────┘
Total: ~$6/month (true pay-per-use)
```

### **Từ slide: "Cài đặt và sử dụng AWS Budget"**

#### **AWS Budgets - Implementation:**
```json
{
    "BudgetName": "Monthly-Cost-Budget",
    "BudgetLimit": {
        "Amount": "100.00",
        "Unit": "USD"
    },
    "TimeUnit": "MONTHLY",
    "BudgetType": "COST",
    "CostFilters": {
        "Service": ["Amazon Elastic Compute Cloud - Compute"]
    },
    "Notifications": [
        {
            "NotificationType": "ACTUAL",
            "ComparisonOperator": "GREATER_THAN",
            "Threshold": 80,
            "ThresholdType": "PERCENTAGE",
            "NotificationState": "ALARM",
            "SubscriberEmailAddresses": ["admin@company.com"]
        },
        {
            "NotificationType": "FORECASTED",
            "ComparisonOperator": "GREATER_THAN", 
            "Threshold": 100,
            "ThresholdType": "PERCENTAGE",
            "NotificationState": "ALARM",
            "SubscriberEmailAddresses": ["admin@company.com"]
        }
    ]
}
```

### **Từ slide: "Quản lý chi phí theo phòng ban/ứng dụng với cost allocation tag"**

#### **Cost Allocation Tags Strategy:**
```bash
# Tag resources for cost tracking
aws ec2 create-tags --resources i-1234567890abcdef0 --tags \
    Key=Department,Value=Marketing \
    Key=Project,Value=WebsiteRedesign \
    Key=Environment,Value=Production \
    Key=Owner,Value=john.doe@company.com

# Tag S3 buckets
aws s3api put-bucket-tagging --bucket my-bucket --tagging \
    'TagSet=[
        {Key=Department,Value=Marketing},
        {Key=CostCenter,Value=CC-1001},
        {Key=Application,Value=WebApp}
    ]'

# Enable cost allocation tags in billing console
aws ce put-cost-categories --name "Department" \
    --rules '[{
        "Value": "Marketing",
        "Rule": {
            "Tags": {
                "Key": "Department",
                "Values": ["Marketing"]
            }
        }
    }]'
```

---

## 13. 🧮 Công cụ tính toán chi phí - Chi tiết từ slide

### **Từ slide: "Cho phép tạo các estimate các dịch vụ thông dụng"**

#### **AWS Pricing Calculator - Detailed Usage:**
```
Calculator Features:
├── Service Selection
│   ├── 200+ AWS services available
│   ├── Search by service name
│   ├── Browse by category
│   └── Popular services highlighted
├── Configuration Options
│   ├── Instance types and sizes
│   ├── Storage amounts and types
│   ├── Data transfer estimates
│   └── Usage patterns (hours/month)
├── Pricing Models
│   ├── On-Demand pricing
│   ├── Reserved Instance pricing
│   ├── Savings Plans pricing
│   └── Spot pricing estimates
└── Output Formats
    ├── Monthly estimates
    ├── Annual estimates
    ├── 3-year TCO projections
    └── Detailed breakdowns
```

**Example Calculation Process:**
```
Web Application Estimate:
1. Select EC2 service
   ├── Instance type: t3.medium
   ├── Operating system: Linux
   ├── Usage: 730 hours/month (24/7)
   └── Cost: $35.04/month

2. Add EBS storage
   ├── Volume type: gp3
   ├── Size: 100 GB
   ├── IOPS: 3,000 (baseline)
   └── Cost: $8.00/month

3. Add Load Balancer
   ├── Type: Application Load Balancer
   ├── Usage: 730 hours/month
   ├── Data processed: 1 GB/hour
   └── Cost: $18.49/month

4. Add RDS database
   ├── Engine: MySQL
   ├── Instance: db.t3.micro
   ├── Storage: 20 GB gp2
   └── Cost: $15.84/month

Total Monthly Cost: $77.37
Total Annual Cost: $928.44
```

### **Từ slide: "Có thể chia sẻ các estimate cho người khác"**

#### **Sharing and Collaboration:**
```
Estimate Sharing Features:
├── Public Links
│   ├── Generate shareable URL
│   ├── No AWS account required to view
│   ├── Read-only access
│   └── Permanent link (doesn't expire)
├── Export Options
│   ├── PDF reports
│   ├── CSV data export
│   ├── JSON format
│   └── Email sharing
├── Team Collaboration
│   ├── Save estimates to account
│   ├── Organize by projects
│   ├── Version control
│   └── Team access management
└── Integration
    ├── Embed in presentations
    ├── Link in documentation
    ├── Include in proposals
    └── Reference in budgets
```

### **Từ slide: "Chi phí sẽ khác biệt theo từng Region"**

#### **Regional Pricing Differences:**
```
Regional Price Comparison (EC2 t3.medium):
├── us-east-1 (N. Virginia): $0.0416/hour (baseline)
├── us-west-2 (Oregon): $0.0416/hour (same as baseline)
├── eu-west-1 (Ireland): $0.0464/hour (+11.5%)
├── ap-southeast-1 (Singapore): $0.0504/hour (+21.2%)
├── ap-northeast-1 (Tokyo): $0.0544/hour (+30.8%)
├── sa-east-1 (São Paulo): $0.0608/hour (+46.2%)
└── me-south-1 (Bahrain): $0.0499/hour (+20.0%)

Annual Cost Difference:
us-east-1: $365.62/year
ap-northeast-1: $478.34/year
Difference: $112.72/year (31% more expensive)
```

**Factors Affecting Regional Pricing:**
```
Pricing Factors by Region:
├── Infrastructure Costs
│   ├── Real estate prices
│   ├── Electricity costs
│   ├── Labor costs
│   └── Local regulations
├── Market Demand
│   ├── Competition level
│   ├── Customer density
│   ├── Service adoption
│   └── Economic conditions
├── Operational Complexity
│   ├── Distance from major hubs
│   ├── Import/export costs
│   ├── Currency fluctuations
│   └── Tax implications
└── Service Availability
    ├── Newer regions cost more
    ├── Limited service availability
    ├── Smaller scale operations
    └── Higher operational overhead
```

---

## 14. 📞 Làm việc với AWS Support - Chi tiết từ slide

### **Từ slide: "AWS có 4 gói hỗ trợ chính"**

#### **Support Plans Detailed Comparison:**

**Basic (Explore) - FREE:**
```
Basic Support Features:
├── Cost: $0/month
├── Support Channels
│   ├── AWS documentation
│   ├── AWS forums
│   ├── AWS Trusted Advisor (7 core checks)
│   └── AWS Personal Health Dashboard
├── Response Times
│   ├── No technical support cases
│   ├── Account and billing support only
│   └── Community forum support
├── Best For
│   ├── Learning AWS
│   ├── Personal projects
│   ├── Non-production workloads
│   └── Cost-conscious users
└── Limitations
    ├── No technical support
    ├── Limited Trusted Advisor checks
    ├── No phone support
    └── No architectural guidance
```

**Developer (Test/Dev) - $29/month:**
```
Developer Support Features:
├── Cost: $29/month or 3% of monthly usage (whichever is higher)
├── Support Channels
│   ├── Email support (business hours)
│   ├── 1 primary contact
│   ├── AWS Trusted Advisor (7 core checks)
│   └── Case severity: General guidance only
├── Response Times
│   ├── General guidance: < 24 hours
│   ├── System impaired: < 12 hours
│   └── Business hours: 8 AM - 6 PM local time
├── Best For
│   ├── Development environments
│   ├── Testing workloads
│   ├── Learning production AWS
│   └── Small teams
└── Limitations
    ├── No phone support
    ├── Limited Trusted Advisor
    ├── No architectural reviews
    └── Single contact person
```

**Business (Production) - $100/month:**
```
Business Support Features:
├── Cost: $100/month or 10% of monthly usage for first $0-$10K,
│         7% for $10K-$80K, 5% for $80K-$250K, 3% for $250K+
├── Support Channels
│   ├── 24/7 phone and email support
│   ├── Unlimited contacts
│   ├── AWS Trusted Advisor (Full checks)
│   ├── Case severity: Production system down
│   └── Infrastructure Event Management (additional fee)
├── Response Times
│   ├── General guidance: < 24 hours
│   ├── System impaired: < 12 hours
│   ├── Production system impaired: < 4 hours
│   └── Production system down: < 1 hour
├── Best For
│   ├── Production workloads
│   ├── Business-critical applications
│   ├── Multiple environments
│   └── Growing companies
└── Additional Benefits
    ├── Full Trusted Advisor checks
    ├── API access to support
    ├── Third-party software support
    └── Architectural guidance
```

**Enterprise (Large Enterprise) - $15,000/month:**
```
Enterprise Support Features:
├── Cost: $15,000/month or 10% of monthly usage for first $0-$150K,
│         7% for $150K-$500K, 5% for $500K-$1M, 3% for $1M+
├── Support Channels
│   ├── 24/7 phone and email support
│   ├── Unlimited contacts
│   ├── Dedicated Technical Account Manager (TAM)
│   ├── AWS Trusted Advisor (Full checks + API)
│   └── Infrastructure Event Management (included)
├── Response Times
│   ├── General guidance: < 24 hours
│   ├── System impaired: < 12 hours
│   ├── Production system impaired: < 4 hours
│   ├── Production system down: < 1 hour
│   └── Business-critical system down: < 15 minutes
├── Best For
│   ├── Mission-critical workloads
│   ├── Large enterprises
│   ├── Complex architectures
│   └── Compliance requirements
└── Premium Benefits
    ├── Dedicated TAM
    ├── Well-Architected reviews
    ├── Operations reviews
    ├── Proactive guidance
    ├── Training and workshops
    └── White-glove onboarding
```

### **Từ slide: "Có thể nâng cấp gói hỗ trợ trong thời gian ngắn để đẩy nhanh tốc độ hỗ trợ khi có sự cố quan trọng cần xử lý nhanh"**

#### **Support Plan Upgrade Strategy:**
```
Emergency Upgrade Scenario:
├── Current Plan: Developer ($29/month)
├── Issue: Production system down
├── Current Response Time: 12 hours
├── Needed Response Time: 1 hour
├── Solution: Upgrade to Business plan
├── Upgrade Time: Immediate (within minutes)
├── New Response Time: 1 hour
└── Cost Impact: $100/month (can downgrade later)

Upgrade Process:
1. Go to AWS Support Center
2. Click "Change Support Plan"
3. Select higher tier plan
4. Confirm upgrade
5. New SLA takes effect immediately
6. Create support case with higher priority
7. Downgrade after issue resolved (if desired)
```

**Cost-Benefit Analysis:**
```
Emergency Upgrade ROI:
├── Downtime Cost
│   ├── E-commerce: $5,000-$50,000/hour
│   ├── SaaS application: $1,000-$10,000/hour
│   ├── Internal systems: $500-$5,000/hour
│   └── Development: $100-$1,000/hour
├── Support Upgrade Cost
│   ├── Developer to Business: +$71/month
│   ├── Business to Enterprise: +$14,900/month
│   └── Prorated for partial month usage
├── Time Savings
│   ├── Developer: 12 hours → Business: 1 hour = 11 hours saved
│   ├── Business: 1 hour → Enterprise: 15 minutes = 45 minutes saved
│   └── ROI: Often 100x-1000x the upgrade cost
└── Decision Matrix
    ├── Low-impact issues: Stay on current plan
    ├── Medium-impact: Upgrade to Business
    ├── High-impact: Upgrade to Enterprise
    └── Mission-critical: Enterprise + escalation
```

---

*Tiếp tục với Phần 5: Labs và Well-Architected Framework...*
