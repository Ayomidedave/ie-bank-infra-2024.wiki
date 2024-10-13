# Introduction 
The IE Bank Corp software is a cloud-based platform that allows to manage customer accounts. This helps in creating, updating, and deleting accounts and stores in the database. This allows to improve user experience, easy to use, and scalability of the system.

## Why the software is being developed
This allows us to handle a larger customer base as we add more fields to the account of users and also to improve data security and privacy.

## The Most Important features
A homepage displaying user banking info.
Addition of a 'country' field for international users.
Integration with Azure for cloud scalability and availability.

## Objectives
This cloud-based software aims to provide a secure reliable, and scalable platform for managing bank info of users.

# Assumptions and Constraints

## Assumptions:
Availability of a hardware/ software platform: All developers and software engineers have access to different and modern development environments like VSCode, Node.js, Vue and cloud services like Azure.

Technology developments: The platform uses latest versions of PostreSQL, Python 3.11.5, and Azure.

Availability of personnel: We assume to have enough skilled developers and system and data administrators to manage the software system.

Equipment: We assume to have servers and cloud infrastructures.

## Constraints
Standards: The system must adhere to ISO 27001 for information security and PCI-DSS for handling financial data.

Schedule: The system must be ready for deployment by the end of Q4 2024.

Budget: The project is constrained by a predefined budget, which includes cloud resources, development tools, and personnel costs.

Preferred Programming Languages: The backend must be developed in Python (Flask) and Node.js (Vue).

Development Tools: Azure DevOps will be used for CI/CD, GitHub for version control, and Azure App Service for hosting.

Security Requirements: The system must implement encryption for data at rest and in transit, with OAuth 2.0 for user authentication.

Risks: Changes in regulatory requirements, budget overruns, and delays in cloud service provisioning could impact the project.

Policy and Regulation: Compliance with GDPR and local banking regulations in supported countries is mandatory.

# General System Description

Each component:
Frontend: Deployed on Azure App Service, interfaces with the Flask backend.

Backend: Deployed on Azure App Service, responsible for processing user requests and interacting with the database.

Database: Azure Database for PostgreSQL, providing secure data storage.

# Environment Design
Local Development Environment: Used for feature development and debugging. We can run it locally before deployment.

Cloud Development Environment: A staging environment on Azure for integration testing and early validation.

User Acceptance Test (UAT) Environment: A pre-production environment for end-users to test new features and provide feedback before production deployment.

# Release Strategy
Local Development: The code  is tested and deployed locally.

Cloud Development: Code is automatically deployed to the staging environment through GitHub Actions.

UAT Environment: A manual approval process triggers deployment to the UAT environment.

Production: After UAT sign-off, the system is deployed to the production environment.

# Functional Requirements
1. User Registration
Description: The system must allow users to register by providing a username, password, and personal information.
Input: Manual data entry via registration form.
Validation: Ensure all mandatory fields are filled; email format validation.
Output: Confirmation of successful registration or error message for invalid inputs.

2. User Authentication
Description: The system must authenticate users by checking their credentials.
Input: Manual entry of login credentials.
Validation: Check if username exists and password matches.
Output: Access granted or error message for incorrect login details.

3. Password Recovery
Description: The system must allow users to recover their password by providing a registered email address.
Input: Manual data entry of email.
Validation: Ensure email matches registered user.
Output: Password recovery link sent or error message for unregistered email.

4. Bank Account Creation
Description: The system must allow users to create new bank accounts after authentication.
Input: Manual entry of account type and initial deposit amount.
Validation: Minimum deposit check.
Output: Confirmation of account creation or error message for invalid input.

5. Bank Account Management
Description: The system must allow users to view, edit, or close their bank accounts.
Input: Selection of an account to manage, manual data entry for updates.
Validation: Ensure updates are within business rules.
Output: Updated account details or error messages.

6. Fund Transfer Between Accounts
Description: The system must allow users to transfer funds between their own accounts.
Input: Manual entry of source account, destination account, and amount.
Validation: Sufficient funds check, valid account check.
Output: Confirmation of transfer or error message for insufficient funds or invalid account.

7. Third-Party Payments
Description: The system must allow users to make payments to third-party accounts.
Input: Manual entry of payee details and payment amount.
Validation: Payee account validation, sufficient funds check.
Output: Payment confirmation or error message.

8. Transaction History
Description: The system must provide users with a detailed view of transaction history for each account.
Input: User selects an account.
Output: Display of transaction history in a readable format (date, amount, type).

9. Statement Generation
Description: The system must allow users to generate and download account statements.
Input: Manual entry of statement date range.
Output: PDF or CSV statement of transactions.

10. Notifications for Low Balance
Description: The system must notify users when their account balance falls below a set threshold.
Input: Automated system check.
Output: Email or SMS notification to the user.

11. Security Alerts
Description: The system must notify users of any suspicious activity or unauthorized login attempts.
Input: Automated system triggers.
Output: Email or SMS alert.

12. Country Field Addition
Description: The system must allow users to add a 'country' field to their bank accounts.
Input: Manual data entry of country name.
Validation: Valid country name format.
Output: Updated account information.

13. Account Lock/Unlock
Description: The system must allow admins to lock or unlock user accounts based on suspicious activity or user request.
Input: Admin action.
Output: Account locked/unlocked notification to user.

14. Interest Calculation
Description: The system must calculate and apply interest on eligible savings accounts.
Input: Automated based on account type and balance.
Output: Updated account balance after interest application.

15. User Preferences Management
Description: The system must allow users to manage notification preferences (email, SMS).
Input: Manual selection of preferred notification methods.
Output: Confirmation of preference update.

16. Multi-Currency Support
Description: The system must support accounts and transactions in multiple currencies.
Input: User selects currency during transactions.
Validation: Currency format validation.
Output: Currency conversion applied during transactions.

17. Currency Exchange Rates
Description: The system must display real-time currency exchange rates for supported currencies.
Input: Automated API integration.
Output: Display of current exchange rates.

18. Session Timeout
Description: The system must automatically log out users after a period of inactivity for security purposes.
Input: Automated based on inactivity timer.
Output: Session expired message, redirect to login.

19. Audit Trail
Description: The system must keep a log of all user actions for auditing purposes.
Input: Automated logging of user actions.
Output: Accessible audit trail for admins.

20. Report Generation
Description: The system must allow admins to generate reports on user activity, transactions, and system performance.
Input: Manual selection of report type and date range.
Output: PDF or CSV report.

# Non-Functional Requirements: Security
1. Application Data Encryption

Description: All sensitive data stored in Azure App Service must be encrypted at rest using Azure Storage Service Encryption (SSE) and during transit using TLS (Transport Layer Security) to ensure data security.
Applied Environment: Azure App Service, Azure Database for PostgreSQL.

2. Access Control

Description: The application must enforce role-based access control (RBAC) to restrict access based on user roles, ensuring only authorized users can access sensitive data and administrative functions.
Applied Environment: Azure App Service, Azure Database for PostgreSQL.

3. Database Firewall

Description: The PostgreSQL database must be secured with firewall rules that only allow access from specific trusted IP addresses and block unauthorized connections.
Applied Environment: Azure Database for PostgreSQL.

4. Multi-Factor Authentication (MFA)

Description: Users accessing administrative or critical functions of the application must authenticate using multi-factor authentication (MFA) to mitigate unauthorized access.
Applied Environment: Azure App Service, Azure Active Directory.

5. Security Monitoring and Alerts

Description: Azure Security Center and Application Insights must be used to monitor for security anomalies such as unusual access patterns or attempted data breaches, with alerts sent to system administrators.
Applied Environment: Azure App Service, Azure Database for PostgreSQL.

# Non-Functional Requirements: Availability and Reliability
1. High Availability (HA)

Description: The application must maintain 99.95% uptime, ensuring high availability using Azure App Service’s availability zones and auto-scaling features to handle traffic spikes.
Applied Environment: Azure App Service.

2. Database Replication

Description: Azure Database for PostgreSQL must be configured with geo-redundant replication to ensure continuous availability in case of a regional failure.
Applied Environment: Azure Database for PostgreSQL.

3. Scheduled Maintenance Windows

Description: System maintenance must be scheduled during low-usage hours, between 2 AM and 4 AM UTC, minimizing impact on users while performing essential updates.
Applied Environment: Azure App Service.

4. Failover Mechanism

Description: The system must include an automatic failover mechanism to switch to a backup instance in case of primary instance failure, ensuring minimal service disruption.
Applied Environment: Azure App Service, Azure Database for PostgreSQL.

5. Monitoring of System Health

Description: Continuous monitoring of system health, including server load and response time, must be performed using Azure Monitor, ensuring quick response to potential issues.
Applied Environment: Azure App Service, Azure Database for PostgreSQL.

# Non-Functional Requirements: Recoverability
1. Database Backup

Description: Automated daily backups of the PostgreSQL database must be stored in geo-redundant storage, with the ability to restore to any point in time within the last 30 days.
Applied Environment: Azure Database for PostgreSQL.

2. Disaster Recovery Plan

Description: A disaster recovery plan must be in place to recover the system within 4 hours in case of catastrophic failure, using Azure Site Recovery for quick recovery of the application.
Applied Environment: Azure App Service, Azure Database for PostgreSQL.

3. Automated Failback

Description: After disaster recovery, the system must support automated failback to the original environment once it is restored and stable.
Applied Environment: Azure App Service.

4. RPO and RTO

Description: The Recovery Point Objective (RPO) must be set to 5 minutes, and the Recovery Time Objective (RTO) must be set to 1 hour, minimizing data loss and downtime during recovery.
Applied Environment: Azure Database for PostgreSQL.

5. Application Redundancy

Description: The application must maintain redundancy by using Azure’s availability zones to ensure quick recovery from hardware or software failures.
Applied Environment: Azure App Service.

# Non-Functional Requirements: Business Continuity
1. Continuous Operations During Disasters

Description: The system must be able to maintain critical business operations during a disaster, ensuring availability of essential services such as user authentication and balance inquiries.
Applied Environment: Azure App Service, Azure Database for PostgreSQL.

2. Data Integrity During Failures

Description: The system must ensure data integrity during failures by utilizing Azure’s geo-replication for databases, with no data loss during switchover to backup instances.
Applied Environment: Azure Database for PostgreSQL.

3. Communication During Disasters

Description: Users and stakeholders must be informed within 15 minutes of any major service disruptions, with regular updates provided during disaster recovery.
Applied Environment: Azure Monitor, Azure Notifications.

4. Regular Disaster Recovery Testing

Description: Regular disaster recovery drills must be conducted every 6 months to ensure system readiness and adherence to the disaster recovery plan.
Applied Environment: Azure App Service, Azure Database for PostgreSQL.

5. Minimal Downtime in Failover

Description: Failover to backup services must incur less than 10 minutes of downtime to minimize the impact on business operations.
Applied Environment: Azure App Service, Azure Database for PostgreSQL.

# Non-Functional Requirements: Cost Management
1. Resource Auto-scaling

Description: The system must automatically scale resources (compute, database) based on traffic demand to optimize costs, using Azure’s auto-scaling capabilities.
Applied Environment: Azure App Service.

2. Cost Alerts

Description: Cost alerts must be configured to notify administrators when monthly expenses approach 90% of the budgeted amount, allowing proactive budget management.
Applied Environment: Azure Cost Management.

3. Optimized Storage Plans

Description: The application must utilize tiered storage plans based on data access frequency, using hot, cool, and archive storage options to reduce storage costs.
Applied Environment: Azure Storage.

4. Serverless Computing

Description: Where possible, serverless computing must be used for intermittent workloads to reduce costs by only paying for execution time, instead of maintaining dedicated servers.
Applied Environment: Azure Functions.

5. Regular Cost Reviews

Description: Monthly cost reviews must be conducted to identify opportunities for cost optimization and eliminate unnecessary resource allocations.
Applied Environment: Azure Cost Management, Azure App Service.

# Non-Functional Requirements: System Maintenance and Support

1. Proactive Monitoring and Alerts

Description: Azure Monitor and Application Insights must be configured to proactively monitor system performance and provide real-time alerts for any issues.
Applied Environment: Azure App Service, Azure Database for PostgreSQL.

2. Automated Patching

Description: The system must support automated patching for both application servers and databases, ensuring that security vulnerabilities are patched promptly.
Applied Environment: Azure App Service, Azure Database for PostgreSQL.

3. SLA for Support Response Times

Description: Support requests must adhere to SLAs, with a maximum response time of 1 hour for critical issues and 24 hours for non-critical issues.
Applied Environment: Azure Support.

4. Regular Performance Audits

Description: Regular performance audits must be conducted monthly to ensure the system is operating within acceptable parameters, optimizing resource utilization and performance.
Applied Environment: Azure App Service, Azure Monitor.

6. Incident Resolution Tracking

Description: All incidents and support issues must be tracked in a ticketing system, with resolutions documented for future reference and knowledge sharing.
Applied Environment: Azure Support, ITSM integration.

# Software Modelling

## Use Case 1: Register User
Summary: A user registers on the platform to gain access to personalized services.

Basic Flow:
The user clicks on "Register".
The system prompts for username and password.
The user enters their desired credentials.
The system checks if the username is unique.
The system prompts for the user’s personal information (name, address, etc.).
The user fills out the form.
The system saves the user details and registers preferences.
The system logs the user in and displays a welcome message.

Alternative Flows:
Step 4: If the username is not unique, the system prompts the user to choose another.
Step 5: If required fields are not filled, the system prompts for missing data.
Preconditions: None.
Postconditions: The user can log in and access data based on their access level.
Sequence Diagram:

User clicks "Register".
System prompts for username and password.
User submits credentials.
System validates username.
System prompts for personal details.
User submits personal details.
System saves user and preferences, logs user in.

## Use Case 2: View Account Balance
Summary: A registered user views their account balance after logging in.

Basic Flow:
The user logs into their account.
The system verifies the user's credentials.
The system retrieves account details for the user.
The user requests to view their account balance.
The system displays the account balance on the dashboard.

Alternative Flows:
Step 2: If credentials are invalid, the system displays an error message and prompts the user to re-enter their credentials.
Preconditions: The user must have an active bank account.
Postconditions: The account balance is displayed on the user’s dashboard.

Sequence Diagram:

User submits login request.
System verifies credentials.
System retrieves account details.
User requests account balance.
System displays account balance.

## Use Case 3: Transfer Funds
Summary: A user transfers funds from one of their accounts to another account within the system.

Basic Flow:
The user logs into their account.
The user selects the "Transfer Funds" option.
The system prompts the user to select the source and destination accounts and enter the transfer amount.
The user fills in the required details and confirms the transfer.
The system verifies if the source account has sufficient funds.
The system processes the transfer.
The system displays a confirmation message.

Alternative Flows:
Step 5: If there are insufficient funds, the system displays an error message.
Preconditions: The user must have funds available in their source account.
Postconditions: The funds are transferred successfully, and both accounts are updated.

Sequence Diagram:
User logs in and selects "Transfer Funds".
System prompts for source/destination and amount.
User provides details.
System checks funds availability.
System transfers funds and updates accounts.
System shows confirmation.

# Software Quality Assurance (SQA) Requirements

## Test Plan Overview
The test plan will cover end-to-end testing of key user journeys, including registration, login, viewing account balance, and fund transfers. Each feature will be unit tested, integrated, and tested for system performance.

## Testing Approach:
Unit Testing: Individual components like user registration, authentication, and balance retrieval will be tested with mock data.
Integration Testing: Ensure proper interaction between the authentication, balance, and transaction subsystems.
System Testing: Simulate real-world scenarios where users register, log in, and interact with their bank accounts.
Performance Testing: Evaluate system responsiveness under normal and peak loads.

## Tests to be Performed:
User Registration Test: Verifies that new users can register with unique usernames.
Login Test: Validates user credentials and logs them into the system.
Balance Retrieval Test: Ensures that account balances are accurately displayed.
Fund Transfer Test: Tests that funds are correctly transferred between accounts.
Stress Test: Evaluates how the system handles high volumes of transactions.










