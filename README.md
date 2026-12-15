# ☁️ 3-Tier Cloud Architecture in AWS

## 📌 Objective
This project demonstrates the end-to-end design and deployment of a scalable, secure, and highly available **3-Tier Architecture** on AWS in the **Asia Pacific (Mumbai) — `ap-south-1`** region. By decoupling the system into three independent layers across two Availability Zones (`ap-south-1a` and `ap-south-1b`), the infrastructure achieves strict network isolation, fault tolerance, and automated horizontal scaling:

* **Web Tier:** Handles incoming public user HTTP requests.
* **Application Tier:** Processes core application logic inside isolated private subnets.
* **Database Tier:** Stores and manages relational application data securely using Amazon RDS MySQL.

---

## 🏗️ Architecture Diagram
> 💡 **Tip:** Upload your architecture diagram image (`Figure 1` from your PDF) into your repository (e.g., inside an `images/` folder) and update the link below so it displays right here!

![AWS 3-Tier Reference Architecture](images/architecture-diagram.png)

---

## 🗂️ Architecture Layer & Resource Mapping

| Layer / Component | AWS Services & Exact Resource Identifiers |
| :--- | :--- |
| **Web Tier** | Public EC2 Instances (`web-01`, `web-02` — `t3.micro`), Internet-Facing ALB (`web-alb`), Target Group (`web-tg`), Auto Scaling Group (`web-asg` via Launch Template `mytemplate-01`) |
| **Application Tier** | Private EC2 Instances (`app-01`, `app-02` — `t3.micro`), Application ALB (`app-alb`), Target Group (`app-tg`), Auto Scaling Group (`app-sg` via Launch Template `mytemplate-02`) |
| **Database Tier** | Amazon RDS MySQL 8.4 Community (`project-db`, `db.m7g.large`) with DB Subnet Group (`database-subnet-group`) across `db-subnet-01` & `db-subnet-02` |
| **Networking** | VPC (`my-3tier-vpc` — `10.0.0.0/16`), 6 Subnets (`ap-south-1a`, `ap-south-1b`), Route Tables (`public-route-table`, `private-route-table-01`, `private-route-table-02`, `db-route-table`), Internet Gateway, and 2 NAT Gateways |
| **Security** | Layered Security Groups (`ALB-SG`, `WEB-SG`, `APP-SG`, `DB-SG`) enforcing least-privilege traffic flow |

---

## 🚀 Step-by-Step Implementation

### 1. Virtual Private Cloud (VPC)
* Provisioned a custom VPC named **`my-3tier-vpc`** (`10.0.0.0/16`) in `ap-south-1` with DNS resolution and DNS hostnames enabled.

### 2. Multi-AZ Subnets
Created six subnets across `ap-south-1a` and `ap-south-1b` to isolate each tier:
* **Web Tier (Public):** `public-web-tier-01` (`10.0.0.0/24`) & `public-web-tier-02` (`10.0.1.0/24`)
* **Application Tier (Private):** `private-app-tier-01` (`10.0.3.0/24`) & `private-app-tier-02` (`10.0.2.0/24`)
* **Database Tier (Private):** `db-subnet-01` (`10.0.4.0/24`) & `db-subnet-02` (`10.0.5.0/24`)

### 3. Internet Gateway, NAT Gateways & Route Tables
* **`public-route-table`:** Associated with public web subnets; routes `0.0.0.0/0` to the Internet Gateway.
* **`private-route-table-01` & `private-route-table-02`:** Associated with private app subnets; route outbound internet traffic (for OS/package updates) through NAT Gateways.
* **`db-route-table`:** Associated with DB subnets; strictly isolated to local VPC routing with no internet access.

### 4. Layered Security Groups
Configured four stateful Security Groups to enforce strict tier-to-tier firewall rules:
* **`ALB-SG`:** Allows inbound HTTP (`Port 80`) from `0.0.0.0/0`.
* **`WEB-SG`:** Allows inbound HTTP (`Port 80`) strictly from `ALB-SG` (plus SSH for administrative setup).
* **`APP-SG`:** Allows inbound application traffic (`Port 80`) strictly from the Web Tier / `app-alb`.
* **`DB-SG`:** Allows inbound MySQL traffic (`Port 3306`) strictly from `APP-SG`.

### 5. EC2 Instances, Load Balancers & Auto Scaling
* **EC2 Instances:** Launched four `t3.micro` instances across both Availability Zones (`web-01`, `web-02` running Nginx; `app-01`, `app-02` in private subnets).
* **Target Groups & ALBs:** Configured `web-tg` and `app-tg` on HTTP Port 80, linked to `web-alb` and `app-alb` across `ap-south-1a` and `ap-south-1b`.
* **AMIs, Launch Templates & ASGs:** Created custom AMIs and Launch Templates (`mytemplate-01` and `mytemplate-02`) attached to Auto Scaling Groups (`web-asg` and `app-sg`) for automated fault recovery and scaling.

### 6. Amazon RDS MySQL Database Setup
* Created `database-subnet-group` spanning `db-subnet-01` and `db-subnet-02`.
* Provisioned **Amazon RDS MySQL 8.4 Community** (`project-db`, `db.m7g.large`) with `DB-SG` attached and Public Access disabled.

---

## 💻 Database Installation & Schema Validation

### Install MySQL 8.4 Client & Server on Amazon Linux 2023
```bash
# 1. Add the official MySQL 8.4 Community YUM repository
sudo dnf install -y https://mysql.com

# 2. Install MySQL 8.4 Community Server and Client utilities
sudo dnf install -y mysql-community-server

# 3. Enable, start, and verify the mysqld service
sudo systemctl enable --now mysqld
sudo systemctl status mysqld
```

### Connect to RDS & Validate Database Schema
```sql
-- Connect to the Amazon RDS MySQL endpoint
mysql -h <project-db-endpoint>.ap-south-1.rds.amazonaws.com -u admin -p

-- Create and select the employees database
CREATE DATABASE employees;
USE employees;

-- Create the employees table schema
CREATE TABLE employees (
    ID INT AUTO_INCREMENT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Role VARCHAR(50) NOT NULL,
    salary DECIMAL(10, 2) NOT NULL
);

-- Insert sample employee records
INSERT INTO employees (ID, Name, Role, salary) VALUES
(101, 'Rambhir', 'Cloud Engineer', 70000.00),
(102, 'Kowshik', 'Devops Engineer', 40000.00),
(103, 'Rahul', 'Developer', 40000.00),
(104, 'Sudha', 'Data Engineer', 30000.00),
(105, 'Nancy', 'Cloud Engineer', 35000.00),
(106, 'Shruthi', 'Data Engineer', 35000.00),
(107, 'Ram', 'SRE', 80000.00);

-- Verify data persistence
SELECT * FROM employees;
```

**Query Output:**
```text
+-----+---------+-----------------+----------+

| ID  | Name    | Role            | salary   |
+-----+---------+-----------------+----------+

| 101 | Rambhir | Cloud Engineer  | 70000.00 |
| 102 | Kowshik | Devops Engineer | 40000.00 |
| 103 | Rahul   | Developer       | 40000.00 |
| 104 | Sudha   | Data Engineer   | 30000.00 |
| 105 | Nancy   | Cloud Engineer  | 35000.00 |
| 106 | Shruthi | Data Engineer   | 35000.00 |
| 107 | Ram     | SRE             | 80000.00 |
+-----+---------+-----------------+----------+
7 rows in set (0.00 sec)
```

---

## ✅ Conclusion
This infrastructure successfully decouples the presentation (`web-01`, `web-02`), application logic (`app-01`, `app-02`), and persistence (`project-db`) layers inside `my-3tier-vpc`. It ensures high availability across multiple Availability Zones, automated horizontal scaling via ALBs and ASGs, and strong defense-in-depth security.
