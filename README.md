# SQL Server Security & Compliance Auditor

A lightweight, T-SQL-driven auditing tool designed to inspect SQL Server instances, evaluate login security policies, and identify potential security vulnerabilities across databases, accounts, and server roles.

---

## 📌 Overview

Maintaining strong security controls and database hygiene is essential for protecting enterprise data. This project provides a consolidated T-SQL auditing script that queries SQL Server system catalog views, such as `sys.sql_logins`, `sys.database_principals`, and `sys.server_role_members`, to identify weak authentication policies, over-privileged accounts, and potential security risks.

### 🔍 Key Audit Capabilities

* **Login Policy Enforcement:** Identifies SQL Server logins with `CHECK_POLICY` or `CHECK_EXPIRATION` disabled.
* **Weak Credential Detection:** Flags accounts where passwords match the login name.
* **Role & Privilege Inspection:** Audits elevated server and database permissions, including `sysadmin` role memberships.
* **Consolidated Tabular Output:** Generates structured query results suitable for security reviews, automated logging, and export.

---

## 🛠️ Technical Stack

* **Language:** T-SQL (Transact-SQL)
* **Target Environment:** Microsoft SQL Server
* **Metadata Sources:**

  * `sys.sql_logins`
  * `sys.database_principals`
  * `sys.server_role_members`

---

## 📂 Project Structure

```text
Automated-SQL-Server-Security-Compliance-Auditor/
│
├── SQLServerSecurityAudit.sql    # Primary T-SQL security auditing script
├── LICENSE                       # MIT License
└── README.md                     # Project documentation
```

---

## 🚀 Quick Start

1. **Connect:** Open SQL Server Management Studio (SSMS) or Azure Data Studio and connect to your SQL Server instance.

2. **Execute:** Run `SQLServerSecurityAudit.sql` using an account with sufficient permissions, such as `VIEW SERVER STATE` or `sysadmin`, depending on the audit checks being performed.

3. **Review:** Inspect the generated query results for flagged security risks, policy violations, and privileged account configurations.

---

## 🗺️ Future Roadmap

* [ ] Add PowerShell wrappers for multi-instance remote auditing.
* [ ] Implement SQL Server Agent job configuration and history checks.
* [ ] Integrate Power BI dashboard templates for visual compliance reporting.
* [ ] Add Active Directory account policy verification against Microsoft security best practices.
* [ ] Generate automated audit reports for easier compliance tracking.

---

## 📄 References & Resources

* [Microsoft Docs: Securing SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/security/securing-sql-server)
* [Microsoft Docs: sys.sql_logins](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-sql-logins-transact-sql)
* [Microsoft Docs: Server-Level Roles](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/server-level-roles)

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
