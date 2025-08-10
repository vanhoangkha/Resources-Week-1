# Tổng hợp Resources - Tuần 1: Giới thiệu về AWS

## Giới thiệu
Tài liệu tổng hợp từ buổi học "Giới thiệu về AWS - Tuần 1" thực hiện tại **NEO Training Centre**.

---

## 📋 Nội dung chính

### 1. **Điện toán đám mây là gì?**

**🔍 Định nghĩa:**
> Điện toán đám mây là việc phân phối các tài nguyên CNTT theo nhu cầu qua Internet với chính sách thanh toán theo mức sử dụng.

**📖 Giải thích chi tiết:**
- **"Phân phối tài nguyên CNTT":** Bao gồm Compute (CPU, RAM), Storage (HDD, SSD), Network (Bandwidth, CDN), và Software (OS, Applications)
- **"Theo nhu cầu":** On-demand, self-service, instant provisioning, scalable
- **"Qua Internet":** Remote access, web-based management, global availability, 24/7 accessibility
- **"Thanh toán theo sử dụng":** Pay-as-you-go, no upfront costs, granular billing, transparent pricing

**✨ Lợi ích của điện toán đám mây:**
- **💰 Pay-as-you-use:** Sử dụng bao nhiêu tính tiền bấy nhiêu, cung cấp khả năng tối ưu hóa chi phí
  - *Ví dụ:* E-commerce site tiết kiệm 60-80% chi phí bằng cách scale up cho Black Friday, scale down sau đó
- **⚡ Tăng tốc phát triển:** Nhờ tận dụng các tính năng tự động hóa và quản trị bởi nhà cung cấp dịch vụ
  - *So sánh:* Traditional setup: 6-10 tuần vs AWS setup: 47 phút
- **🔄 Linh hoạt:** Thêm bớt tài nguyên tùy ý
  - *Ví dụ:* Startup có thể scale từ 1 server (100 users) lên 20 servers (10,000 users) theo nhu cầu
- **🌍 Mở rộng toàn cầu:** Mở rộng quy mô ứng dụng lên toàn cầu
  - *So sánh:* Traditional expansion: 18-36 tháng, $500K-$2M vs AWS: 1-4 tuần, $1K-$10K

---

### 2. **Hạ tầng toàn cầu của AWS**

#### **🏢 Trung tâm dữ liệu (Data Centers)**
- Một trung tâm dữ liệu có thể chứa **hàng chục ngàn máy chủ** (50,000-80,000 servers)
- Tất cả trung tâm dữ liệu của AWS đều sử dụng các **thiết bị được tối ưu hóa** dành riêng cho hoạt động của AWS
- **AWS Nitro System:** Custom hardware với Nitro Cards, Security Chip, và Hypervisor
- **Quy mô:** 25,000-50,000 m² (tương đương 5-10 sân bóng đá)
- 🔗 [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure)

#### **🔧 Availability Zone (AZ)**
- Một **Availability Zone (AZ)** bao gồm một hoặc nhiều trung tâm dữ liệu
- Được thiết kế để **không xảy ra sự cố ảnh hưởng đồng thời 2 AZ** một lúc (fault isolation)
- **Physical separation:** AZs cách nhau ít nhất 1.6km, thường 10-100km
- Giữa 2 AZ là **đường kết nối riêng tốc độ cao** (< 2ms latency, 100+ Gbps bandwidth)
- **⚠️ AWS khuyến nghị:** Nên triển khai ứng dụng tối thiểu trên **2 AZ**
- **Fault tolerance:** Có thể handle power outages, network failures, natural disasters

#### **🌐 Region**
- Một **AWS Region** bao gồm **tối thiểu 3 Availability Zone**
- Hiện tại có **hơn 25 Region** trên toàn cầu (US: 6, Europe: 4, APAC: 8+)
- Các Region được kết nối với nhau bởi **mạng backbone của AWS**
- **Mặc định:** Dữ liệu và dịch vụ ở các Region độc lập với nhau (trừ một số dịch vụ ở quy mô Global)
- **Selection criteria:** Latency, compliance, service availability, cost

#### **📍 Edge Locations**
- Là **mạng lưới trung tâm dữ liệu AWS** được thiết kế để cung cấp dịch vụ với **độ trễ thấp nhất** có thể
- **400+ Edge Locations** và **13+ Regional Edge Caches** worldwide
- **Các dịch vụ AWS hoạt động tại Edge Locations (POP):**
  - **CloudFront** (CDN) - Content delivery với 50-90% faster performance
  - **Web Application Firewall** (WAF) - Security filtering at edge
  - **Route 53** (DNS Service) - Global DNS resolution

---

### 3. **Công cụ quản lý AWS Services**

#### **🖥️ AWS Management Console**
🔗 [AWS Console](https://aws.amazon.com/console/)

**Root Login:**
- Có thể login bằng **tài khoản root** hoặc bằng **tài khoản IAM User** (tài khoản con giúp quản lý truy cập các tài nguyên của AWS)

**IAM User Login:**
- Khi login bằng IAM User cần cung cấp thêm thông tin **Account ID** (chuỗi 12 chữ số) để xác định Account AWS

**Service Search:**
- Sau khi login vào giao diện AWS Management Console, có thể tìm kiếm các **dịch vụ (service)** của AWS
- Mỗi một dịch vụ sẽ có **trang management riêng** cho phép sử dụng các tính năng (feature) của dịch vụ đó

**Support Center:**
- Ở menu **Support**, có thể vào **Support Center** để tạo các support case yêu cầu hỗ trợ từ đội ngũ của AWS

#### **⌨️ AWS Command Line Interface (CLI)**
- **Giao diện dòng lệnh AWS (AWS CLI)** là một công cụ mã nguồn mở cho phép tương tác với các dịch vụ AWS bằng cách sử dụng các **lệnh (command)**
- AWS CLI cho phép chạy các lệnh triển khai chức năng **tương đương với chức năng được cung cấp bởi AWS Management Console** dựa trên trình duyệt
- **Xác thực:** Sử dụng Access Key / Secret Access Key

**Ví dụ CLI Commands:**
```bash
# Launch EC2 instance
aws ec2 run-instances --image-id ami-12345678 --instance-type t3.micro

# Create S3 bucket
aws s3 mb s3://my-bucket-name

# List running instances
aws ec2 describe-instances --query 'Reservations[*].Instances[*].[InstanceId,State.Name]'
```

#### **🛠️ AWS SDK**
- **AWS SDK** đơn giản hóa việc sử dụng AWS services cho ứng dụng bằng cách cung cấp một **bộ thư viện nhất quán và quen thuộc** cho đội ngũ phát triển ứng dụng
- **AWS SDK cung cấp hỗ trợ cho:**
  - Quản lý thông tin xác thực (manage credentials)
  - Thử lại (retry)
  - Sắp xếp dữ liệu (data marshalling)
  - Tuần tự hóa (serialization - chuyển object sang bytes stream)
  - Giải mã hóa (deserialization - chuyển bytes stream về lại object)

**Supported Languages:** Python (Boto3), JavaScript, Java, .NET, Ruby, Go, PHP, C++

---

### 4. **Tối ưu hóa chi phí trên AWS**

#### **💡 Các phương pháp tối ưu hóa:**

**Lựa chọn tài nguyên phù hợp:**
- Lựa chọn cấu hình **tài nguyên tính toán và nơi lưu trữ dữ liệu** phù hợp
- Tận dụng các **phương thức thanh toán giảm giá** như Reserved Instance, Saving Plan, Spot
- **Xóa các tài nguyên không sử dụng**, bật tắt tự động các tài nguyên không cần chạy 24/7
- Tận dụng các **dịch vụ serverless**

**Quản lý và theo dõi:**
- Thiết kế **kiến trúc tối ưu** giải quyết yêu cầu đề ra
- Cài đặt và sử dụng **AWS Budget**
- Quản lý chi phí theo **phòng ban/ứng dụng** với cost allocation tag
- **Liên tục theo dõi và tối ưu hóa** chi phí

#### **💰 So sánh chi phí thực tế:**
**Reserved Instances Savings:**
- 1-Year Term: 20-40% savings
- 3-Year Term: 40-60% savings
- *Ví dụ:* t3.medium On-Demand: $420.48/year vs Reserved: $252/year = 40% savings

**Spot Instances:**
- Discount: 50-90% off On-Demand price
- *Ví dụ:* m5.large On-Demand: $0.096/hour vs Spot: $0.029/hour (70% savings)

**Serverless Cost Benefits:**
- Traditional Web App: $103/month (24/7 running)
- Serverless Web App: $5.45/month (pay per use)
- Savings: 95% cost reduction

#### **🧮 Công cụ tính toán chi phí**
🔗 [AWS Pricing Calculator](https://calculator.aws/#/)
- Cho phép tạo các **estimate** các dịch vụ thông dụng
- Có thể **chia sẻ các estimate** cho người khác
- **Chi phí sẽ khác biệt theo từng Region**
- *Ví dụ:* us-east-1 (baseline) vs ap-northeast-1 (+31% more expensive)

---

### 5. **Làm việc với AWS Support**

#### **📞 Các gói hỗ trợ của AWS:**
- **Basic** (Explore)
- **Developer** (Test/Dev)
- **Business** (Production)
- **Enterprise** (Large Enterprise)

**💡 Lưu ý:** Có thể **nâng cấp gói hỗ trợ trong thời gian ngắn** để đẩy nhanh tốc độ hỗ trợ khi có sự cố quan trọng cần xử lý nhanh.

---

## 🧪 Thực hành (Labs)

### **Lab 000001: Tạo tài khoản AWS**
🔗 [Lab 000001](https://000001.awsstudygroup.com/vi/)

**Nội dung chi tiết:**
1. **Tạo tài khoản AWS**
   - Email address (becomes root account)
   - Payment information và $1 verification charge
   - Identity verification qua phone
   - Account activation timeline: 10-15 phút

2. **Thiết lập MFA cho tài khoản AWS (Root)**
   - Virtual MFA device (Google Authenticator, Authy)
   - Hardware MFA device (YubiKey, Gemalto)
   - 99.9% reduction in attack success rate

3. **Tài khoản và Nhóm Admin**
   - Tạo IAM User với AdministratorAccess policy
   - Tạo Administrators group
   - Root vs Admin user comparison

4. **Hỗ trợ Xác thực Tài khoản**
   - Email, phone, payment verification
   - Identity verification process
   - Manual review: 1-3 business days

### **Lab 000007: Bắt đầu với AWS Budgets**
🔗 [Lab 000007](https://000007.awsstudygroup.com/vi/)

**Nội dung chi tiết:**
1. **Tạo Cost Budget**
   - Monthly cost limits với alert thresholds
   - 50%, 80%, 100%, 120% notification levels
   - Email + SNS + Lambda trigger integration

2. **Tạo Usage Budget**
   - EC2 instance hours, data transfer, S3 storage
   - Usage type tracking và control

3. **Tạo Reservation Budget**
   - RI utilization và coverage tracking
   - 80% utilization threshold monitoring

4. **Tạo Saving Plans Budget**
   - Savings plans utilization (85% threshold)
   - Coverage monitoring (75% threshold)

### **Lab 000009: Yêu cầu hỗ trợ với AWS Support**
🔗 [Lab 000009](https://000009.awsstudygroup.com/vi/)

**Nội dung chi tiết:**
1. **Các gói hỗ trợ của AWS**
   - Basic (Free), Developer ($29), Business ($100), Enterprise ($15,000)
   - Response times: 24h → 12h → 1h → 15min
   - Support channels và features comparison

2. **Truy cập AWS Support**
   - Support Center navigation
   - Direct URL, AWS CLI, Support API access

3. **Quản lý yêu cầu hỗ trợ**
   - Case creation process với severity levels
   - Case tracking và communication history
   - Resolution và customer satisfaction survey

---

## 📚 Nghiên cứu bổ sung

### **AWS Well-Architected Framework**
🔗 [AWS Well-Architected Documentation](https://docs.aws.amazon.com/wellarchitected/)

**📝 Mô tả:**
- Các **khái niệm, nguyên tắc thiết kế và biện pháp thực hành tốt nhất** về kiến trúc để thiết kế và vận hành hệ thống trong môi trường điện toán đám mây

**🎯 Cách sử dụng:**
- Sử dụng Framework bằng cách **trả lời các câu hỏi**, qua đó sẽ biết được mức độ phù hợp giữa kiến trúc với các phương pháp tốt nhất được khuyến nghị
- Khi sử dụng công cụ **AWS Well-Architected Framework tích hợp trên AWS Management Console** sẽ nhận được hướng dẫn để **cải thiện kiến trúc hiện tại**

**🏛️ 5 Trụ cột chính:**
1. **Operational Excellence** - Vận hành hiệu quả
2. **Security** - Bảo mật
3. **Reliability** - Độ tin cậy
4. **Performance Efficiency** - Hiệu năng
5. **Cost Optimization** - Tối ưu chi phí

**🔍 Review Process:**
- 50+ câu hỏi across 5 pillars
- Risk assessment (High/Medium/Low/None)
- Improvement recommendations với AWS service suggestions
- Progress tracking và regular reviews

---

## 📖 Tài liệu Deep Dive

Để hiểu sâu hơn về các khái niệm, tham khảo các tài liệu chi tiết:

### **📚 Giải thích chi tiết (5 phần):**
- **[Phần 1](DETAILED_EXPLANATION_PART1.md):** Điện toán đám mây và Hạ tầng AWS
- **[Phần 2](DETAILED_EXPLANATION_PART2.md):** Region và Edge Locations
- **[Phần 3](DETAILED_EXPLANATION_PART3.md):** Công cụ quản lý AWS Services
- **[Phần 4](DETAILED_EXPLANATION_PART4.md):** Tối ưu hóa chi phí và AWS Support
- **[Phần 5](DETAILED_EXPLANATION_PART5.md):** Labs và Well-Architected Framework

---

## 🎯 Lộ trình học tập đề xuất

### **Bài 1: Nền tảng**
- [ ] Hiểu khái niệm điện toán đám mây
- [ ] Hoàn thành **Lab 000001** - Tạo tài khoản AWS
- [ ] Khám phá AWS Management Console
- [ ] Thiết lập MFA và bảo mật cơ bản

### **Bài 2: Quản lý chi phí**
- [ ] Hoàn thành **Lab 000007** - AWS Budgets
- [ ] Sử dụng AWS Pricing Calculator
- [ ] Hiểu các phương pháp tối ưu hóa chi phí
- [ ] Thiết lập cost allocation tags

### **Bài 3: Công cụ quản lý**
- [ ] Cài đặt và cấu hình AWS CLI
- [ ] Thực hành các lệnh CLI cơ bản
- [ ] Tìm hiểu về AWS SDK
- [ ] Thực hành với AWS Management Console

### **Bài 4: Hỗ trợ và Best Practices**
- [ ] Hoàn thành **Lab 000009** - AWS Support
- [ ] Nghiên cứu AWS Well-Architected Framework
- [ ] Tạo support case thử nghiệm
- [ ] Review và tối ưu hóa setup hiện tại

---

## 📞 Tài nguyên hỗ trợ

- **AWS Global Infrastructure:** [aws.amazon.com/about-aws/global-infrastructure](https://aws.amazon.com/about-aws/global-infrastructure)
- **AWS Management Console:** [aws.amazon.com/console](https://aws.amazon.com/console/)
- **AWS Pricing Calculator:** [calculator.aws](https://calculator.aws/#/)
- **AWS Well-Architected:** [docs.aws.amazon.com/wellarchitected](https://docs.aws.amazon.com/wellarchitected/)
- **AWS Study Group Labs:** [awsstudygroup.com](https://awsstudygroup.com)

---
