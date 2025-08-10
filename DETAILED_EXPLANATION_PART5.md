# 📖 Giải thích chi tiết - Phần 5: Labs và AWS Well-Architected Framework

*Tiếp tục từ Phần 4 - Dựa trên slide "Giới thiệu về AWS - Tuần 1"*

---

## 15. 🧪 Thực hành (Labs) - Chi tiết từ slide

### **Lab 000001: Tạo tài khoản AWS - Chi tiết**

#### **Từ slide: "1. Tạo tài khoản AWS"**
```
AWS Account Creation Process:
├── Step 1: Basic Information
│   ├── Email address (becomes root account)
│   ├── Account name (company/personal name)
│   ├── Password (strong password required)
│   └── Password confirmation
├── Step 2: Contact Information
│   ├── Account type (Personal/Business)
│   ├── Full name
│   ├── Phone number
│   ├── Address (country, state, city, postal code)
│   └── AWS Customer Agreement acceptance
├── Step 3: Payment Information
│   ├── Credit/debit card details
│   ├── Billing address
│   ├── $1 verification charge (refunded)
│   └── Payment method verification
├── Step 4: Identity Verification
│   ├── Phone verification
│   ├── Automated call or SMS
│   ├── PIN code entry
│   └── Verification completion
└── Step 5: Support Plan Selection
    ├── Basic (Free) - Default selection
    ├── Developer ($29/month)
    ├── Business ($100/month)
    └── Enterprise ($15,000/month)
```

**Account Activation Timeline:**
```
Account Creation Timeline:
├── Immediate: Account created, basic access
├── 10-15 minutes: Full service activation
├── 24 hours: All regions available
├── 2-24 hours: Support plan activation
└── Up to 24 hours: Some services (like SES) may need approval
```

#### **Từ slide: "2. Thiết lập MFA cho tài khoản AWS (Root)"**

**MFA Setup Process:**
```
Root Account MFA Setup:
├── Step 1: Access Security Credentials
│   ├── Sign in as root user
│   ├── Click account name (top right)
│   ├── Select "Security Credentials"
│   └── Navigate to MFA section
├── Step 2: Choose MFA Device Type
│   ├── Virtual MFA device (Recommended)
│   │   ├── Google Authenticator
│   │   ├── Authy
│   │   ├── Microsoft Authenticator
│   │   └── AWS Virtual MFA
│   ├── Hardware MFA device
│   │   ├── YubiKey
│   │   ├── Gemalto SafeNet
│   │   └── RSA SecurID
│   └── SMS MFA (Not recommended for root)
├── Step 3: Configure Virtual MFA
│   ├── Install authenticator app on phone
│   ├── Scan QR code with app
│   ├── Enter two consecutive MFA codes
│   └── Save recovery codes securely
└── Step 4: Test MFA
    ├── Sign out of AWS console
    ├── Sign back in as root
    ├── Enter MFA code when prompted
    └── Verify successful login
```

**MFA Security Benefits:**
```
MFA Protection Against:
├── Password breaches
├── Phishing attacks
├── Credential stuffing
├── Social engineering
├── Insider threats
└── Account takeover

Security Improvement:
├── Without MFA: Password only (1 factor)
├── With MFA: Password + Device (2 factors)
├── Attack success rate: 99.9% reduction
└── Compliance: Required for many standards
```

#### **Từ slide: "3. Tài khoản và Nhóm Admin"**

**IAM Admin Setup:**
```
Admin User Creation:
├── Step 1: Create IAM User
│   ├── Username: admin-user
│   ├── Access type: Console + Programmatic
│   ├── Console password: Auto-generated or custom
│   └── Require password reset: Yes
├── Step 2: Attach Admin Policy
│   ├── Policy: AdministratorAccess
│   ├── Permissions: Full access to all AWS services
│   ├── Scope: All resources in account
│   └── Managed by: AWS (cannot be modified)
├── Step 3: Create Admin Group
│   ├── Group name: Administrators
│   ├── Attach policy: AdministratorAccess
│   ├── Add users: admin-user
│   └── Benefits: Easier permission management
└── Step 4: Setup MFA for Admin User
    ├── Same process as root account
    ├── Separate MFA device recommended
    ├── Test login with MFA
    └── Store credentials securely
```

**Admin vs Root Comparison:**
```
Root Account:
├── Cannot be restricted by IAM policies
├── Can close AWS account
├── Can change support plan
├── Can modify account settings
├── Should only be used for account management
└── Cannot be deleted

Admin IAM User:
├── Restricted by IAM policies (but has full access)
├── Cannot close AWS account
├── Cannot change support plan (unless granted)
├── Cannot modify root account settings
├── Should be used for daily operations
└── Can be deleted/disabled if needed
```

#### **Từ slide: "4. Hỗ trợ Xác thực Tài khoản"**

**Account Verification Process:**
```
Account Verification Steps:
├── Email Verification
│   ├── Check email for verification link
│   ├── Click verification link
│   ├── Confirm email address
│   └── Email verified status
├── Phone Verification
│   ├── Automated call or SMS
│   ├── Enter PIN code displayed
│   ├── Verification completion
│   └── Phone verified status
├── Payment Verification
│   ├── $1 authorization charge
│   ├── Charge appears on statement
│   ├── Automatic refund within 3-5 days
│   └── Payment method verified
└── Identity Verification (if required)
    ├── Additional documentation may be requested
    ├── Government ID verification
    ├── Business registration documents
    └── Manual review process (1-3 business days)
```

---

### **Lab 000007: Bắt đầu với AWS Budgets - Chi tiết**

#### **Từ slide: "1. Tạo cost budget"**

**Cost Budget Configuration:**
```json
{
    "BudgetName": "Monthly-Cost-Budget",
    "BudgetType": "COST",
    "TimeUnit": "MONTHLY",
    "TimePeriod": {
        "Start": "2024-01-01",
        "End": "2024-12-31"
    },
    "BudgetLimit": {
        "Amount": "100.00",
        "Unit": "USD"
    },
    "CostFilters": {
        "Service": ["Amazon Elastic Compute Cloud - Compute"],
        "TagKey": ["Environment"],
        "TagValue": ["Production"]
    },
    "CalculatedSpend": {
        "ActualSpend": {
            "Amount": "45.67",
            "Unit": "USD"
        },
        "ForecastedSpend": {
            "Amount": "89.23",
            "Unit": "USD"
        }
    }
}
```

**Cost Budget Alerts:**
```
Alert Thresholds:
├── 50% of budget ($50)
│   ├── Type: ACTUAL spend
│   ├── Action: Email notification
│   ├── Recipients: finance@company.com
│   └── Frequency: Once per budget period
├── 80% of budget ($80)
│   ├── Type: ACTUAL spend
│   ├── Action: Email + SNS notification
│   ├── Recipients: admin@company.com, finance@company.com
│   └── Frequency: Once per budget period
├── 100% of budget ($100)
│   ├── Type: FORECASTED spend
│   ├── Action: Email + SNS + Lambda trigger
│   ├── Recipients: All stakeholders
│   └── Frequency: Once per budget period
└── 120% of budget ($120)
    ├── Type: ACTUAL spend
    ├── Action: Emergency notifications
    ├── Recipients: C-level executives
    └── Frequency: Immediate
```

#### **Từ slide: "2. Tạo Usage Budget"**

**Usage Budget Examples:**
```
EC2 Instance Hours Budget:
├── Budget Type: USAGE
├── Usage Type: EC2-Instance
├── Unit: Hrs
├── Amount: 1000 hours/month
├── Service: Amazon Elastic Compute Cloud
└── Purpose: Control compute usage

Data Transfer Budget:
├── Budget Type: USAGE
├── Usage Type: DataTransfer-Out-Bytes
├── Unit: GB
├── Amount: 100 GB/month
├── Service: Amazon CloudFront
└── Purpose: Control bandwidth costs

S3 Storage Budget:
├── Budget Type: USAGE
├── Usage Type: TimedStorage-ByteHrs
├── Unit: GB-Mo
├── Amount: 1000 GB-Mo/month
├── Service: Amazon Simple Storage Service
└── Purpose: Control storage growth
```

#### **Từ slide: "3. Tạo Reservation Budget"**

**Reserved Instance Budget:**
```
RI Utilization Budget:
├── Budget Type: RI_UTILIZATION
├── Service: Amazon Elastic Compute Cloud
├── Utilization Threshold: 80%
├── Alert when utilization < 80%
├── Purpose: Ensure RI value realization
└── Action: Review RI portfolio

RI Coverage Budget:
├── Budget Type: RI_COVERAGE
├── Service: Amazon Elastic Compute Cloud
├── Coverage Threshold: 70%
├── Alert when coverage < 70%
├── Purpose: Identify RI opportunities
└── Action: Purchase additional RIs
```

#### **Từ slide: "4. Tạo Saving plans Budget"**

**Savings Plans Budget:**
```
Savings Plans Utilization:
├── Budget Type: SAVINGS_PLANS_UTILIZATION
├── Service: All compute services
├── Utilization Threshold: 85%
├── Alert when utilization < 85%
├── Purpose: Maximize savings plans value
└── Action: Adjust compute usage patterns

Savings Plans Coverage:
├── Budget Type: SAVINGS_PLANS_COVERAGE
├── Service: All compute services
├── Coverage Threshold: 75%
├── Alert when coverage < 75%
├── Purpose: Identify additional savings opportunities
└── Action: Purchase additional savings plans
```

---

### **Lab 000049: Bắt đầu với AWS Cloud9**

#### **Từ slide: "1. Tạo Cloud9 instance"**

**Cloud9 Environment Setup:**
```
Cloud9 Configuration:
├── Environment Name: my-development-environment
├── Description: Development environment for AWS projects
├── Environment Type: 
│   ├── EC2 (Recommended)
│   │   ├── Instance type: t3.small ($16.79/month)
│   │   ├── Platform: Amazon Linux 2
│   │   ├── Cost-saving: Hibernates after 30 minutes
│   │   └── Network: Default VPC
│   └── SSH (Connect to existing server)
│       ├── Host: your-server.com
│       ├── Port: 22
│       ├── Username: ec2-user
│       └── SSH key: ~/.ssh/my-key.pem
├── Network Settings:
│   ├── VPC: Default VPC
│   ├── Subnet: Public subnet (for internet access)
│   └── Security Group: Cloud9 managed
└── Advanced Settings:
    ├── IAM role: AWSCloud9ServiceRole
    ├── Tags: Environment=Development, Project=WebApp
    └── Encryption: EBS volumes encrypted
```

#### **Từ slide: "2. Tính năng cơ bản"**

**Cloud9 IDE Features:**
```
Code Editor Features:
├── Syntax Highlighting
│   ├── 40+ programming languages
│   ├── Python, JavaScript, Java, C++, etc.
│   ├── AWS CloudFormation templates
│   └── Dockerfile and Kubernetes YAML
├── Code Completion
│   ├── Intelligent suggestions
│   ├── Function signatures
│   ├── Variable names
│   └── AWS SDK methods
├── Debugging
│   ├── Breakpoints
│   ├── Variable inspection
│   ├── Call stack
│   └── Step-through debugging
└── Version Control
    ├── Git integration
    ├── GitHub/GitLab support
    ├── Commit and push
    └── Branch management

Terminal Features:
├── Full Linux terminal
├── Multiple terminal tabs
├── Customizable shell (bash, zsh)
├── Pre-installed tools:
│   ├── AWS CLI
│   ├── Docker
│   ├── Node.js, Python, Java
│   ├── Git
│   └── Package managers (npm, pip, maven)

Collaboration Features:
├── Real-time collaboration
├── Shared cursors
├── Chat functionality
├── Permission levels:
│   ├── Read-only
│   ├── Read-write
│   └── Owner
```

#### **Từ slide: "3. Sử dụng AWS CLI"**

**Cloud9 AWS CLI Integration:**
```bash
# AWS CLI is pre-configured in Cloud9
# Uses temporary credentials from the EC2 instance role

# Check current identity
aws sts get-caller-identity
{
    "UserId": "AROABC123DEFGHIJKLMN:i-1234567890abcdef0",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/AWSCloud9ServiceRole-us-east-1/i-1234567890abcdef0"
}

# List S3 buckets
aws s3 ls

# Create a new S3 bucket
aws s3 mb s3://my-cloud9-test-bucket-$(date +%s)

# Upload a file
echo "Hello from Cloud9!" > test.txt
aws s3 cp test.txt s3://my-cloud9-test-bucket-$(date +%s)/

# List EC2 instances
aws ec2 describe-instances --query 'Reservations[*].Instances[*].[InstanceId,State.Name,InstanceType]' --output table

# Create a Lambda function
aws lambda create-function \
    --function-name my-test-function \
    --runtime python3.9 \
    --role arn:aws:iam::123456789012:role/lambda-execution-role \
    --handler lambda_function.lambda_handler \
    --zip-file fileb://function.zip
```

---

### **Lab 000009: Yêu cầu hỗ trợ với AWS Support**

#### **Từ slide: "1. Các gói hỗ trợ của AWS"**

**Support Plan Comparison in Practice:**
```
Support Plan Selection Guide:
├── Basic (Free)
│   ├── Use case: Learning, personal projects
│   ├── Support: Community forums only
│   ├── Documentation: Full access
│   └── Trusted Advisor: 7 core checks
├── Developer ($29/month)
│   ├── Use case: Development, testing
│   ├── Support: Email during business hours
│   ├── Response time: 12-24 hours
│   └── Contacts: 1 primary contact
├── Business ($100/month)
│   ├── Use case: Production workloads
│   ├── Support: 24/7 phone and email
│   ├── Response time: 1-4 hours (depending on severity)
│   └── Contacts: Unlimited
└── Enterprise ($15,000/month)
    ├── Use case: Mission-critical systems
    ├── Support: 24/7 phone and email + TAM
    ├── Response time: 15 minutes - 4 hours
    └── Contacts: Unlimited + dedicated TAM
```

#### **Từ slide: "2. Truy cập AWS Support"**

**Support Center Navigation:**
```
AWS Support Center Access:
├── Method 1: AWS Console
│   ├── Sign in to AWS Console
│   ├── Click "Support" in top navigation
│   ├── Select "Support Center"
│   └── Access all support features
├── Method 2: Direct URL
│   ├── https://console.aws.amazon.com/support/
│   ├── Requires AWS account login
│   └── Bookmarkable for quick access
├── Method 3: AWS CLI
│   ├── aws support describe-cases
│   ├── aws support create-case
│   └── Programmatic access (Business+ plans)
└── Method 4: Support API
    ├── REST API endpoints
    ├── SDK integration
    └── Automated case management
```

#### **Từ slide: "3. Quản lý yêu cầu hỗ trợ"**

**Support Case Management:**
```
Case Creation Process:
├── Step 1: Case Details
│   ├── Subject: Clear, descriptive title
│   ├── Service: Affected AWS service
│   ├── Category: Issue type
│   │   ├── Technical support
│   │   ├── Billing support
│   │   ├── Account support
│   │   └── Service limit increase
│   └── Severity Level:
│       ├── Low: General guidance
│       ├── Normal: System impaired
│       ├── High: Production system impaired
│       └── Urgent: Production system down
├── Step 2: Case Description
│   ├── Detailed problem description
│   ├── Steps to reproduce
│   ├── Expected vs actual behavior
│   ├── Error messages/screenshots
│   └── Business impact
├── Step 3: Contact Information
│   ├── Primary contact
│   ├── Additional contacts (Business+ plans)
│   ├── Preferred contact method
│   └── Time zone/availability
└── Step 4: Attachments
    ├── Log files
    ├── Screenshots
    ├── Configuration files
    └── CloudFormation templates
```

**Case Tracking and Updates:**
```
Case Management Features:
├── Case Status Tracking
│   ├── Open: Awaiting AWS response
│   ├── Pending Customer Action: Awaiting your response
│   ├── Work in Progress: AWS investigating
│   ├── Pending AWS Action: AWS working on solution
│   └── Resolved: Case closed
├── Communication History
│   ├── All correspondence logged
│   ├── Timestamps for all interactions
│   ├── Multiple AWS engineers may respond
│   └── Internal AWS notes (not visible)
├── Case Updates
│   ├── Email notifications for updates
│   ├── SMS notifications (if configured)
│   ├── Console notifications
│   └── API webhooks (Enterprise)
└── Case Resolution
    ├── Solution provided
    ├── Workaround suggested
    ├── Feature request logged
    └── Customer satisfaction survey
```

---

## 16. 📚 AWS Well-Architected Framework - Chi tiết từ slide

### **Từ slide: "Các khái niệm, nguyên tắc thiết kế và biện pháp thực hành tốt nhất về kiến trúc để thiết kế và vận hành hệ thống của bạn trong môi trường điện toán đám mây"**

#### **Well-Architected Framework Structure:**
```
AWS Well-Architected Framework:
├── 5 Pillars
│   ├── Operational Excellence
│   ├── Security  
│   ├── Reliability
│   ├── Performance Efficiency
│   └── Cost Optimization
├── Design Principles (Cross-pillar)
│   ├── Stop guessing your capacity needs
│   ├── Test systems at production scale
│   ├── Automate to make architectural experimentation easier
│   ├── Allow for evolutionary architectures
│   ├── Drive architectures using data
│   └── Improve through game days
└── Well-Architected Lenses
    ├── Serverless Applications Lens
    ├── SaaS Lens
    ├── Machine Learning Lens
    ├── Data Analytics Lens
    └── IoT Lens
```

#### **The 5 Pillars Detailed:**

**1. Operational Excellence:**
```
Operational Excellence Pillar:
├── Design Principles
│   ├── Perform operations as code
│   ├── Make frequent, small, reversible changes
│   ├── Refine operations procedures frequently
│   ├── Anticipate failure
│   └── Learn from all operational failures
├── Best Practices
│   ├── Organization
│   │   ├── Evaluate external customer needs
│   │   ├── Evaluate internal customer needs
│   │   ├── Evaluate governance requirements
│   │   └── Evaluate compliance requirements
│   ├── Prepare
│   │   ├── Design workload observability
│   │   ├── Design for operations
│   │   ├── Use deployment practices that reduce defects
│   │   └── Mitigate deployment risks
│   ├── Operate
│   │   ├── Utilize workload observability
│   │   ├── Understand operational health
│   │   └── Respond to unplanned operational events
│   └── Evolve
│       ├── Learn from experience
│       ├── Share learnings
│       └── Perform operations metrics reviews
└── AWS Services
    ├── AWS CloudFormation (Infrastructure as Code)
    ├── AWS Config (Configuration management)
    ├── AWS CloudTrail (API logging)
    ├── Amazon CloudWatch (Monitoring)
    └── AWS Systems Manager (Operations management)
```

**2. Security:**
```
Security Pillar:
├── Design Principles
│   ├── Implement a strong identity foundation
│   ├── Apply security at all layers
│   ├── Enable traceability
│   ├── Automate security best practices
│   ├── Protect data in transit and at rest
│   ├── Keep people away from data
│   └── Prepare for security events
├── Best Practices
│   ├── Identity and Access Management
│   │   ├── Use strong identity foundation
│   │   ├── Apply principle of least privilege
│   │   ├── Reduce reliance on long-term credentials
│   │   └── Audit and rotate credentials regularly
│   ├── Detective Controls
│   │   ├── Configure service and application logging
│   │   ├── Analyze logs, findings, and metrics centrally
│   │   ├── Automate response to events
│   │   └── Implement actionable security events
│   ├── Infrastructure Protection
│   │   ├── Create network layers
│   │   ├── Control traffic at all layers
│   │   ├── Automate network protection
│   │   └── Implement inspection and protection
│   ├── Data Protection
│   │   ├── Classify data into sensitivity levels
│   │   ├── Encrypt data at rest and in transit
│   │   ├── Automate data protection
│   │   └── Prepare for incident response
│   └── Incident Response
│       ├── Prepare for incidents
│       ├── Simulate incident response
│       ├── Automate containment capability
│       └── Learn and improve from incidents
└── AWS Services
    ├── AWS IAM (Identity management)
    ├── Amazon GuardDuty (Threat detection)
    ├── AWS KMS (Key management)
    ├── AWS WAF (Web application firewall)
    └── AWS Security Hub (Security posture management)
```

### **Từ slide: "Chúng ta sử dụng Framework bằng cách trả lời các câu hỏi, qua đó bạn sẽ biết được mức độ phù hợp giữa kiến trúc của mình với các phương pháp tốt nhất được khuyến nghị"**

#### **Well-Architected Review Process:**
```
Review Process:
├── Step 1: Define Workload
│   ├── Workload name and description
│   ├── Business context and objectives
│   ├── Architecture overview
│   └── Key stakeholders
├── Step 2: Answer Questions
│   ├── 50+ questions across 5 pillars
│   ├── Multiple choice answers
│   ├── Evidence and notes for each answer
│   └── Risk level assessment (High/Medium/Low/None)
├── Step 3: Review Results
│   ├── Risk summary by pillar
│   ├── High-risk items prioritized
│   ├── Improvement recommendations
│   └── AWS service suggestions
└── Step 4: Create Improvement Plan
    ├── Prioritize high-risk items
    ├── Assign owners and timelines
    ├── Track progress over time
    └── Schedule regular reviews
```

**Example Questions by Pillar:**
```
Operational Excellence Questions:
├── "How do you determine what your priorities are?"
├── "How do you structure your organization to support your business outcomes?"
├── "How does your organizational culture support your business outcomes?"
└── "How do you design your workload so that you can understand its state?"

Security Questions:
├── "How do you securely operate your workload?"
├── "How do you manage identities for people and machines?"
├── "How do you manage permissions for people and machines?"
└── "How do you detect and investigate security events?"

Reliability Questions:
├── "How do you manage service quotas and constraints?"
├── "How do you plan your network topology?"
├── "How do you design your workload to adapt to changes in demand?"
└── "How do you back up data?"
```

### **Từ slide: "Ngoài ra khi sử dụng công cụ AWS Well Architected Framework tích hợp trên AWS Management Console bạn sẽ nhận được hướng dẫn để cải thiện kiến trúc hiện tại của mình"**

#### **AWS Well-Architected Tool:**
```
Well-Architected Tool Features:
├── Workload Management
│   ├── Create multiple workloads
│   ├── Share workloads with team members
│   ├── Track workload evolution over time
│   └── Compare workloads against each other
├── Review Process
│   ├── Guided question flow
│   ├── Context-sensitive help
│   ├── Progress tracking
│   └── Save and resume capability
├── Results and Insights
│   ├── Risk dashboard by pillar
│   ├── Detailed improvement recommendations
│   ├── AWS service suggestions
│   ├── Best practice links
│   └── Custom improvement plans
├── Reporting
│   ├── Executive summary reports
│   ├── Detailed technical reports
│   ├── Progress tracking reports
│   └── Export capabilities (PDF, CSV)
└── Integration
    ├── AWS Trusted Advisor integration
    ├── AWS Config integration
    ├── Third-party tool APIs
    └── Custom lens support
```

**Improvement Plan Example:**
```
High-Risk Item: Data Backup Strategy
├── Current State: No automated backups
├── Risk Level: High
├── Business Impact: Data loss could shut down business
├── Recommendation: Implement automated backup strategy
├── AWS Services Suggested:
│   ├── AWS Backup (Centralized backup)
│   ├── Amazon S3 (Backup storage)
│   ├── AWS Lambda (Backup automation)
│   └── Amazon SNS (Backup notifications)
├── Implementation Steps:
│   ├── Week 1: Design backup strategy
│   ├── Week 2: Implement AWS Backup
│   ├── Week 3: Test backup and restore
│   └── Week 4: Monitor and optimize
├── Success Metrics:
│   ├── RTO (Recovery Time Objective): < 4 hours
│   ├── RPO (Recovery Point Objective): < 1 hour
│   ├── Backup success rate: > 99%
│   └── Cost impact: < $100/month
└── Owner: DevOps Team Lead
```

---

*Kết thúc tài liệu giải thích chi tiết dựa trên slide PDF*

**📝 Tóm tắt 5 phần:**
- **Phần 1:** Điện toán đám mây và Hạ tầng AWS cơ bản
- **Phần 2:** Region và Edge Locations chi tiết  
- **Phần 3:** Công cụ quản lý AWS (Console, CLI, SDK)
- **Phần 4:** Tối ưu hóa chi phí và AWS Support
- **Phần 5:** Labs thực hành và Well-Architected Framework

Tất cả nội dung đều dựa trên slide PDF gốc với giải thích mở rộng và ví dụ thực tế.
