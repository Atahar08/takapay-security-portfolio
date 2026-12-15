# Access Control Policy
**Owner:** [TODO role, e.g. CISO]  **Approver:** CEO  **Version:** 0.1  **Review cycle:** annual
**ISO 27001 themes:** A.5.15-A.5.18 Access control, A.8.2-A.8.5 Privileged access and authentication  **Regulatory reference:** [CITE]

## 1. Purpose and scope
Ensure only authorised people and systems access TakaPay information, on a least-privilege basis.

## 2. Policy statements
1. Access is granted by role, approved by the data/system owner, and removed within 24 hours of leaving or role change.
2. Every user has a unique account; shared accounts are prohibited.
3. Passwords are at least 12 characters; MFA is mandatory for admin, remote and production access.
4. Privileged accounts are separate from daily accounts and all privileged activity is logged.
5. SSH uses keys; root login and password authentication are disabled on production servers.
6. Access rights are reviewed quarterly; results are retained as evidence.
7. Customer-facing authentication must limit failed attempts and alert on brute force.
