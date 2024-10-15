## Introduction
IE Bank Corp is a bank primarily used by students within the IE university community, which is a web-based basic bank account management system that needs improvement. The goal is to enhance and upgrade the system to better meet user needs while supporting key business objectives. This project will focus on both the frontend platform, where the user will interact, and the backend. The aim of this project is to include new features, requested by the business analyst, within this web application and subsequently deploy this application, improving both frontend and backend components, while ensuring smooth integration with the existing infrastructure.

The key features that are necessary to upgrade and apply to the web application, to improve the use and capability of the application, are as follows:
- To implement a homepage that is displayed when users access the root URL.
- Enable users to add a new field, specifically the country of residence, to the bank account data during account creation.
- Enhance testing requirements, monitoring capabilities, and proper documentation to ensure successful deployment before releasing to production.

Another key aspect of the project is the involvement of various stakeholders. Identifying these stakeholders is crucial, as it will shape how software managers and developers collaborate with both the business consultants and the IT director to ensure the project aligns with business objectives and technical requirements. The IT Director is in charge of overseeing the project and making sure that technical goals are met; developers are in charge of implementing new functionality and taking care of technical debt; end users—mainly students at IE University—interact with the enhanced features; and QA/testers ensure the system is functioning properly and meets quality standards prior to deployment.


### Software context

IE Corp Bank is currently using a web-based application to handle very basic inputs from users regarding bank management systems. However, as this is a university bank management system, the architecture must be updated to meet both security and scalability, which are extremely important factors for the environment. During the initial phase, there will be a limited number of users, around 100; however, the full extent of this application should sustain around 5,000 users, which can be scaled quickly using Azure.

The backend and the frontend must work seamlessly to create a full-stack web application. The backend will be structured using **Flask**, along with **Azure application insights**. Specifically, Azure Bicep, specifically an Infrastructure-as-Code tool, allows access to the platform to manage the SQL database schema and the API endpoints. 

The frontend will be built using **Vue.js version 2**, a common JavaScript framework for deployment, and is well-suited for the changes required by this project. Finally, the **GitHub workflow** will be used to streamline development and ensure version control, collaboration, and User Acceptance Testing (UAT), which is a critical part of testing. All of this will help ensure secure maintenance and a well-rounded development environment, ensuring a successful web development process.
To manage the development lifecycle, GitHub Workflow will be employed to streamline the version control process, collaboration, and ensure continuous integration/continuous deployment (CI/CD). The development process will include User Acceptance Testing (UAT) as a critical step, ensuring the application meets user requirements and expectations before release.

The architecture must highlight the security measures, such as data encryption, user authentication, and secure APIs, to protect sensitive user and financial information. Also, the system must be able to scale and maintain robust performance under higher user loads thus Azure’s scalable infrastructure will be used.

Finally, a well-rounded development environment will be established, incorporating automated testing, detailed logging, and regular updates to ensure the application remains secure, scalable, and efficient throughout its lifecycle. This approach will ensure a seamless and efficient user experience while maintaining the integrity of the bank management system.

### Assumptions

Assumptions are situations that the project cannot completely control, but their outcome positively impacts the project. Some assumptions within this project are:
1. Scalability Requirements:
The initial scale of this project will be around 100 users; however, the system must be able to accommodate this increase using Azure's scaling capabilities.

2. Stable Development Environment:
The team will have access to all the necessary tools to create this project and fulfill the requirements, including: Visual Studio Code,
Flask, Vue.js, GitHub, and Azure

3. Team Availability:
All team members—developers, business analysts, testers, and the IT director—will be available to meet the project timeline and work on the project.

4. Browser Compatibility:
It is assumed that users will access the system via modern web browsers (Chrome, Firefox, Safari, Edge), and the system will not need to support outdated browsers.

5. Continuous Internet Connectivity:
It is assumed that both development and production environments will have stable and uninterrupted internet access, as the system depends heavily on cloud-based services.

### Constraints

Constraints are factors that are not within the project's control, and they may negatively affect or limit the project's success. Some constraints in this project include:

1. Platform Standards:
The project backend and frontend must be deployed using Azure, Flask, and Vue.js. No other development platforms will be used, even if they are considered superior. Additionally, the use of the GitHub Flow for version control restricts the flow and progression of the project.

2. Security Requirements and Compliance:
As this project involves a banking system, security and user authentication are essential requirements. The system must comply with IT policies or regulations enforced by IE University, which may include restrictions on data storage, network access, and software tools used.

3. Development Schedule:
This project follows a strict schedule and deadline that must be adhered to. This includes the final deployment and User Acceptance Testing (UAT), which could take a significant amount of time.

4. Budget:
As this project operates on Azure, a pay-as-you-go platform, the solution must be cost-effective and align with the budgetary guidelines provided.

5. Potential Risks:
There are risks associated with the short timeline, scalability requirements, and the cost of Azure cloud services, which may impact the project's budget and success.

## Software Requirements

## Functional requirements

1. **View all accounts Information**:
   - **Engineering algorithms and business rules**:  
     Fetch and display account details for all existing accounts.
   - **Sources of inputs**:  
     Data found from the backend database, no manual data entry.
   - **Range of validity of input and validation**:  
     Ensure that only active accounts are displayed. Deleted or deactivated accounts should not be shown.
   - **Processing requirements**:  
     Execute queries to retrieve all account details. Implement error handling if the database is unreachable or not connected.
   - **Outputs**:  
     Display the following account information: Must be able to view the all the account information: name, account number, account balance, account currency, account status, actions

2. **Delete account**:
   - **Engineering algorithms and business rules**:  
     Delete the selected account from both the database and the frontend view.
   - **Sources of inputs**:  
     The account is selected by the user from the frontend (actions menu).
   - **Range of validity of input and validation**:  
     Ensure the account exists in both the database and frontend before attempting deletion.
   - **Processing requirements**:  
     Confirm the deletion with the user before proceeding. Check for any dependencies (e.g., outstanding balances). Implement error handling for failed deletion attempts.
   - **Outputs**:  
     Provide a confirmation message upon successful deletion or display an error message if deletion fails.

3. **Create User account**:
   - **Engineering algorithms and business rules**:  
     Insert a new account record into the database.
   - **Sources of inputs**:  
     Manual input variables provided by the user.
   - **Range of validity of input and validation**:  
     Ensure all required fields are filled and valid (e.g., currency should be ISO-compliant). Check for duplicate account numbers.
   - **Processing requirements**:  
     Validate all inputs, generate a unique account number, and store the account in the database.
   - **Outputs**:  
     Provide a confirmation message if the account is added successfully, or display an error message if account creation fails.

4. **Add country for account**:
   - **Engineering algorithms and business rules**:  
     Add the country field for an account that has just been created.
   - **Sources of inputs**:  
     User-provided, manually inputted country information.
   - **Range of validity of input and validation**:  
     The country must be a valid ISO 3166 country code and cannot be empty.
   - **Processing requirements**:  
     Insert the country for the account and handle validation errors if the country is invalid.
   - **Outputs**:  
     Display a success message or an error message if the update fails.

5. **Add currency for account**:
   - **Engineering algorithms and business rules**:  
     Add the currency field for an account that has just been created.
   - **Sources of inputs**:  
     User-provided, manually inputted currency information.
   - **Range of validity of input and validation**:  
     The currency must be a valid ISO 4217 currency code and cannot be empty.
   - **Processing requirements**:  
     Insert the currency for the account and handle validation errors if the currency is invalid.
   - **Outputs**:  
     Display a success message or an error message if an invalid currency is provided.

6. **Add name for account**:
   - **Engineering algorithms and business rules**:  
     Add the name field for an account that has just been created.
   - **Sources of inputs**:  
     User-provided, manually inputted name information.
   - **Range of validity of input and validation**:  
     The name must be valid and cannot be empty.
   - **Processing requirements**:  
     Insert the name for the account.
   - **Outputs**:  
     Provide a confirmation of successful update or display an error message if the update fails.

7. **Linking with backend database**:
   - **Engineering algorithms and business rules**:  
     Ensure all operations are properly linked to backend database queries.
   - **Sources of inputs**:  
     Data from user actions like creating, editing, and deleting accounts.
   - **Range of validity of input and validation**:  
     Ensure that database connectivity is established before any operation.
   - **Processing requirements**:  
     Real-time syncing between frontend and backend. Handle database downtime or failures.
   - **Outputs**:  
     Provide confirmation of successful operations or handle errors if the database is unreachable.

8. **View transaction history**:
   - **Engineering algorithms and business rules**:  
     Retrieve and display the history of transactions for a specific account.
   - **Sources of inputs**:  
     Manually using the Account ID selected by the user.
   - **Range of validity of input and validation**:  
     The system should only display the transactions made by the selected account.
   - **Processing requirements**:  
     Fetch transactions from the database.
   - **Outputs**:  
     Display the transaction history on the frontend.

9. **Search for Accounts**:
   - **Engineering algorithms and business rules**:  
     Implement search functionality to find accounts by name, account ID, or general criteria like country or currency.
   - **Sources of inputs**:  
     User search query.
   - **Range of validity of input and validation**:  
     Ensure that search terms are valid and correspond to existing account information (e.g., name, ID).
   - **Processing requirements**:  
     Search the database and handle errors if no matches are found.
   - **Outputs**:  
     Display search results or a message indicating no accounts found.

10. **Generate Financial Reports**:
    - **Engineering algorithms and business rules**:  
      Generate financial reports based on account data.
    - **Sources of inputs**:  
      Manually inputted by the user, such as the date range, account selection, or other criteria specified by the user.
    - **Range of validity of input and validation**:  
      Ensure that all inputs are valid and that the selected accounts exist.
    - **Processing requirements**:  
      Collect relevant data from the database, format it into a report, and handle any errors.
    - **Outputs**:  
      Provide downloadable financial reports in PDF or CSV format.

11. **Retrieve Account by ID**:
    - **Engineering algorithms and business rules**:  
      Retrieve account details based on a unique account ID.
    - **Sources of inputs**:  
      User-provided, manually inputted account ID.
    - **Range of validity of input and validation**:  
      Ensure the ID exists and belongs to an active account.
    - **Processing requirements**:  
      Fetch the account data from the backend, and handle errors if the ID is invalid.
    - **Outputs**:  
      Display account details or an error message if the account does not exist.

12. **Account Balance Inquiry**:
    - **Engineering algorithms and business rules**:  
      Retrieve and display the balance of a specific account.
    - **Sources of inputs**:  
      User-selected account.
    - **Range of validity of input and validation**:  
      Ensure the account is active and valid, searched by ID, name, or other valid inputs.
    - **Processing requirements**:  
      Query the database for the current balance, and handle errors if the account is invalid.
    - **Outputs**:  
      Display the current account balance.

13. **Check Account Status**:
    - **Engineering algorithms and business rules**:  
      Check if an account is active or inactive.
    - **Sources of inputs**:  
      Account ID.
    - **Range of validity of input and validation**:  
      Ensure the account exists and is valid.
    - **Processing requirements**:  
      Query the account status from the database.
    - **Outputs**:  
      Display the account’s current status.

14. **Make Transfers**:
    - **Engineering algorithms and business rules**:  
      Transfer funds between two accounts within the web application and database.
    - **Sources of inputs**:  
      Two user-provided account details and the amount to transfer (one to debit and one to credit).
    - **Range of validity of input and validation**:  
      Ensure sufficient balance and that both accounts exist and are active.
    - **Processing requirements**:  
      Deduct the amount from the sender’s account, add it to the receiver’s account, and handle errors if the transfer fails.
    - **Outputs**:  
      Confirmation of successful transfer or an error message if it fails.

15. **Account Creation and Validation**:
    - **Engineering algorithms and business rules**:  
      Ensure all required fields are filled and validated when creating an account.
    - **Sources of inputs**:  
      User-provided account details such as name, currency, and country.
    - **Range of validity of input and validation**:  
      Ensure all fields are valid before creating the account.
    - **Processing requirements**:  
      Validate input fields, create the account, and handle errors if validation fails.
    - **Outputs**:  
      Provide confirmation of successful account creation or an error message if creation fails.
16. **Make Deposits**:
    - **Engineering algorithms and business rules**:  
      Deposit funds into an account.
    - **Sources of inputs**:  
      User-provided account ID and deposit amount.
    - **Range of validity of input and validation**:  
      Ensure the account is valid and the deposit amount is positive.
    - **Processing requirements**:  
      Add the deposit amount to the account balance.
    - **Outputs**:  
      Provide confirmation of a successful deposit.

17. **Withdraw Funds**:
    - **Engineering algorithms and business rules**:  
      Withdraw funds from an account.
    - **Sources of inputs**:  
      User-provided account ID and withdrawal amount.
    - **Range of validity of input and validation**:  
      Ensure the account has sufficient funds and the withdrawal amount is valid.
    - **Processing requirements**:  
      Deduct the withdrawal amount from the account balance.
    - **Outputs**:  
      Provide confirmation of a successful withdrawal.

18. **Session Timeout**:
    - **Engineering algorithms and business rules**:  
      Log users out after a period of inactivity for security reasons.
    - **Sources of inputs**:  
      Session activity.
    - **Range of validity of input and validation**:  
      Set a timeout period of 15 minutes and ensure that users are logged out after inactivity.
    - **Processing requirements**:  
      Monitor user activity and automatically log them out after the timeout period.
    - **Outputs**:  
      Redirect users to the login page after session timeout.

19. **Sort and Filter Accounts**:
    - **Engineering algorithms and business rules**:  
      Allow users to sort and filter accounts by criteria such as balance, currency, and status.
    - **Sources of inputs**:  
      User-selected sorting and filtering criteria.
    - **Range of validity of input and validation**:  
      Ensure that valid criteria are selected.
    - **Processing requirements**:  
      Query the database and return accounts based on the selected criteria.
    - **Outputs**:  
      Display sorted and filtered account information.

20. **Check Currency Support**:
    - **Engineering algorithms and business rules**:  
      Provide a way to verify which currencies are supported by the account.
    - **Sources of inputs**:  
      Displaying a list of available currencies such as USD, EUR, GBP, etc., manually inputted by user selection.
    - **Range of validity of input and validation**:  
      Only currencies officially supported by the bank, as defined in the configuration file, should be shown.
    - **Processing requirements**:  
      Upon request, the system should display supported currencies from a configuration file and present them to the user.
    - **Outputs**:  
      Display a dropdown or list of valid currencies that the user can select from when creating an account.

## Requirements Traceability Matrix (RTM)

| **Req ID** | **Requirement**                | **Engineering Algorithms & Business Rules**                                                                                                 | **Sources of Inputs**                                                   | **Range of Validity of Input and Validation**                                                                  | **Processing Requirements**                                                                                                 | **Outputs**                                                                                |
|------------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| R1          | **View all accounts Information** | Fetch and display account details for all existing accounts.                                                                                 | Data from the backend database.                                          | Ensure only active accounts are displayed, no deleted or deactivated accounts.                                  | Retrieve account details from the database. Handle errors if the database is unreachable.                                     | Display account name, number, balance, currency, status, and actions.                      |
| R2          | **Delete account**               | Delete the account from the database and frontend.                                                                                           | User selection from the frontend.                                        | Ensure the account exists in the DB and frontend. Confirm before deletion, check dependencies like balances.    | Delete account from DB and frontend, handle errors for failures (e.g., outstanding balance).                                   | Success or failure message confirming deletion.                                           |
| R3          | **Create User account**          | Insert a new account record into the database.                                                                                               | Manually entered data (name, currency, country) by the user.             | Ensure all required fields are filled, no duplicates, and valid currency/country.                               | Generate unique account number and store it in the database. Handle validation errors.                                         | Confirmation of successful creation or error message if it fails.                         |
| R4          | **Add country for account**      | Add the country field to an account record.                                                                                                  | Manually entered country by the user.                                    | Must be a valid ISO 3166 country code. Ensure the country is not empty.                                         | Update the country field for the account. Handle validation errors for incorrect country codes.                                 | Success or failure message for country update.                                            |
| R5          | **Add currency for account**     | Add the currency field to an account record.                                                                                                 | Manually entered currency by the user.                                   | Must be a valid ISO 4217 currency code. Ensure the currency is not empty.                                       | Update the currency field for the account. Handle validation errors for incorrect currency codes.                               | Success or failure message for currency update.                                           |
| R6          | **Add name for account**         | Add the name field to an account record.                                                                                                     | Manually entered name by the user.                                       | Ensure name is valid, and not empty.                                                                            | Update the name field for the account. Handle validation errors for empty or invalid name inputs.                               | Confirmation of successful name update or error message.                                  |
| R7          | **Linking with backend database**| Ensure all operations are synced with the backend database.                                                                                  | Data from user actions (create, edit, delete accounts).                  | Ensure database connectivity is established before operations.                                                 | Real-time synchronization between frontend and backend, handle database failures.                                               | Success message for database connection or error if unreachable.                          |
| R8          | **View transaction history**     | Retrieve and display the history of transactions for an account.                                                                             | Selected account ID by the user.                                         | Show only transactions related to the selected account.                                                        | Fetch transaction data from the database, handle errors if account ID is invalid.                                                 | Display the list of transactions.                                                          |
| R9          | **Search for Accounts**          | Search accounts by name, account ID, country, or currency.                                                                                   | Search query entered by the user.                                        | Ensure valid search terms (name, ID, country, currency), validate they exist in the database.                   | Search database for matching accounts, handle errors if no matches are found.                                                    | Display search results or no matches found message.                                      |
| R10         | **Generate Financial Reports**   | Generate financial reports based on account data, including balances and transactions.                                                       | User-provided date range, account selection, and other criteria.         | Ensure valid inputs and account selections.                                                                    | Collect data from the database and format it into a report. Handle errors in report generation.                                  | Generate PDF or CSV reports for download.                                                 |
| R11         | **Retrieve Account by ID**       | Retrieve account details based on a unique account ID.                                                                                       | User-provided account ID.                                                | Ensure account ID exists and belongs to an active account.                                                     | Fetch account data from the backend, handle errors for invalid IDs.                                                              | Display account details or error message for invalid account.                            |
| R12         | **Account Balance Inquiry**      | Retrieve and display the current balance of an account.                                                                                      | User-selected account.                                                   | Ensure account is valid and active. Search by ID, name, or any valid input.                                     | Query the database for the account balance, handle errors for invalid accounts.                                                   | Display current balance of the account.                                                   |
| R13         | **Check Account Status**         | Check whether an account is active or inactive.                                                                                              | User-selected account ID.                                                | Ensure account exists and is valid.                                                                             | Query the database for account status, handle errors if the account is inactive or invalid.                                       | Display active or inactive account status.                                                |
| R14         | **Make Transfers**               | Transfer funds between two accounts.                                                                                                         | User-provided account details for the sender and recipient, amount.      | Ensure sufficient funds in sender's account, validate accounts are active.                                     | Deduct amount from sender, credit recipient, handle errors if transfer fails (e.g., insufficient funds).                        | Confirmation of successful transfer or error message for failures.                        |
| R15         | **Account Creation and Validation**| Validate all required fields are entered and valid during account creation.                                                                 | User-provided account data (name, currency, country).                    | Ensure fields are valid, such as non-empty and valid ISO-compliant codes.                                      | Validate inputs, create the account, handle errors if validation fails.                                                           | Success message for account creation or error message for failures.                       |
| R16         | **Make Deposits**                | Deposit funds into an account.                                                                                                               | User-provided account ID and deposit amount.                             | Ensure account is valid and deposit amount is positive.                                                        | Add the deposit amount to the account balance, handle errors if account ID is invalid.                                            | Confirmation of successful deposit or error message for failures.                         |
| R17         | **Withdraw Funds**               | Withdraw funds from an account.                                                                                                              | User-provided account ID and withdrawal amount.                          | Ensure sufficient balance in the account.                                                                      | Deduct the withdrawal amount from the account balance, handle errors for insufficient funds.                                      | Confirmation of successful withdrawal or error message for failures.                      |
| R18         | **Session Timeout**              | Log users out after a period of inactivity to ensure security.                                                                                | Session activity.                                                        | Set a timeout period (e.g., 15 minutes) and automatically log users out.                                       | Monitor user activity, automatically log out users after inactivity, handle errors.                                               | Redirect users to the login page after session timeout.                                   |
| R19         | **Sort and Filter Accounts**     | Allow users to sort and filter accounts based on criteria such as balance, currency, and status.                                              | User-selected sorting and filtering criteria.                            | Ensure valid criteria are selected, such as balance range, currency, or status.                                | Query the database for accounts based on the selected criteria, handle errors if no matches are found.                           | Display sorted and filtered account information.                                          |
| R20         | **Check Currency Support**       | Verify which currencies are supported by the account.                                                                                        | List of available currencies, displayed for user selection.              | Only display currencies supported by the bank (e.g., USD, EUR).                                                | Fetch supported currencies from the configuration file, handle errors if unsupported currencies are selected.                     | Display a list of supported currencies.                                                   |

## Non-functional requirements

### Security

1. **Data encryption**:
 All sensitive data should be encrypted both when the web application is at rest and when the data is in transit between databases, frontend (FE), and backend (BE), especially in a bank setting. This protects the user information to avoid data breaches. It should be in both the DEV, UAT, and PROD environments to ensure maximum security.
   - a. Data in the DB: Use AES-256 encryption to protect all data stored in the Azure Database for PostgreSQL. This is applied automatically by the Azure service.
   - b. When data is being communicated:Use TLS 1.2 or higher for securing communication between the web app (frontend/backend) and the database.

2. **Identity and Access control**:  
   There must be a strong Role-based Access control, and only authorised users in the application team and business team should have access to sensitive data, based on the assigned roles. This should mostly be in the PROD environment where the web application has access to more sensitive data.
   - a. Use Azure Active Directory (Azure AD) to manage multi-factor authentication.
   - b. Implement Azure RBAC to control which users have access to what.

3. **Network security and Firewall rules**:  
   Firewall and network security must be put in place to restrict unauthorised access, with trusted IP addresses. This should be done in the PROD environment.
   - a. Configure firewall rules for the Azure Database for PostgreSQL.
   - b. Use Azure App Service Environment (ASE) with isolated networks.

4. **Automated threat detection and monitoring**:  
   Automated service that continuously monitors to find suspicious activities on the network, or unusual patterns that might be linked to brute-force attacks. They should send alerts, and be implemented in all environments.
   - a. Enable Azure Security Center and Advanced Threat Protection (ATP) for both the web app and the database, as it looks for malicious activities.

5. **Backup and Recovery**:  
   Regular backups must be put in place in case of an issue or failure, protecting data integrity and ensuring that there is little to no downtime. In case of issues, the web application should recover quickly using backups.
   - a. Enable automated backups for the Azure Database for PostgreSQL, including point-in-time recovery, which allows for the database to be restored to any backup previously done.


### Availability and reliability

1. **High availability**:  
   The application must be available 90% of the time within a 30-day period at the start of the deployment. This helps to minimize the chances of failures, bugs, or connectivity issues. This requirement should be met in both UAT and PROD environments.  
   - a. Use **Azure App Service** configured with **Availability Zones**, ensuring that the system remains operational even if one data center fails.  
   - b. Set up **Azure Database for PostgreSQL Flexible Server** with high availability and scalability.

2. **System reliability, Downtime, and Failures**:  
   The web app should be designed to operate without failure for 90% of the time in a 30-day period. All maintenance should be scheduled during off-peak hours and continuously monitored.  
   - a. Implement **Azure Monitor** and **Azure Application Insights** to understand system performance and anomalies.  
   - b. Use **health probes** in the Azure App Service to detect and perform automatic restarts if the system encounters irregular behavior.

3. **Disaster recovery and Backup**:  
   Ensure that all systems can recover from disasters with near-zero data loss and minimal downtime.

4. **Scalability**:  
   Since this app has the potential to scale rapidly, the web app should be able to automatically scale based on the user load to avoid problems caused by traffic spikes. It should dynamically scale based on demand.  
   - a. Use **Azure App Service Autoscale** to automatically adjust the number of instances.  
   - b. Implement **Azure Load Balancer** to distribute traffic evenly across instances.

5. **Maintenance and Monitoring**:  
Regular maintenance windows should be communicated to users in advance, ensuring they can plan accordingly. Maintenance is essential for applying updates, patches, and addressing potential issues before they cause serious problems. 
   - a. Use **Azure Monitor** and **Azure Application Insights** to track system performance and detect issues early.

### Recoverability

1. **Backup and restoration**:  
   The system must have a good backup mechanism to allow for data restoration in case of a system failure. Backups should occur regularly, ensuring minimal data loss when a disaster strikes.  
   - Use **Azure Database for PostgreSQL's** automated backup features  
   - Regularly test the backup and restoration processes in UAT and PROD environments

2. **System failover**:  
   In case of failure, the system should be able to failover to a secondary location and instance to minimise downtime.  
   - Set up **Azure Site Recovery** for the web application to replicate  
   - Ensure that the **Azure Database for PostgreSQL Flexible Server** is configured properly

3. **Downtime minimization**:  
   In the event of a system failure, the downtime should be minimised to ensure that the application is back online.  
   - **Azure App Service Availability Zones** to replicate the application  
   - Automatic service restarts in case of failure detection

4. **Incident response and Recovery test**:  
   Regular testing of the system's disaster recovery plan must be done, so that in case of issue, the plan works and is effective.  
   - Conduct scheduled disaster recovery drills to act as if the plan needs to be tested  
   - Implement **Azure Monitor** and **Azure Application Insights** to track incidents

5. **Documentation and automation**:  
   Detailed disaster recovery documentation and automated processes, so in case there is an issue, it is processed and solved for next time this issue happens and will be integrated in the following recovery test.  
   - Document the complete recovery process, what was done to solve the error  
   - Automate aspects of the recovery process to reduce human error, and other errors. Do this by using **Azure Automation**


### Business Continuity

1. **Continuity of Operations**:  
   The system must be able to maintain the continuity of operations, ensuring that users are minimally affected and there is no disruption on the business functions. This can be done with the techniques I mentioned above.

2. **Communication and Incident reports**:  
   There must be an easy and fast way to communicate with different team members and stakeholders in case of an incident, to plan for the next steps.  
   - a. Azure Monitor to detect and alert key personnel of potential issues.

3. **Minimal impact on Customer facing services**:  
   The frontend of the application must face minimal disruptions during disasters, to keep face and portray confidence to the user, thus not impacting the business side.  
   - a.Use Azure Traffic Manager to route traffic to alternative servers or regions during service interruptions.

4. **Recovery Time Objective (RTO) and Recovery Point Objective (RPO)**:  
   The system must have a defined RTO and RPO to minimise downtime and data loss during a disaster. For this system, the RTO is set to 30 minutes, and the RPO is set to 15 minutes.

5. **Regular testing**:  
   Regular business continuity drills must be conducted to ensure that the organisation is prepared to handle disasters and can recover essential functions within the defined RTO and RPO.  
   - a.Schedule and perform business continuity tests every quarter to simulate disaster scenarios, ensuring that all systems can maintain essential operations and recover as expected.  
   - b.Use Azure Automation to streamline continuity processes.

### Cost management

1. **Cost optimization**:  
   The web application must be designed to optimise resource allocation based on traffic flow, ensuring that the cost is low, while trying to maintain performance. For example scaling down during periods of low usage to, expenses are decreased.  
   - a.Use **Azure App Service Autoscale**, which allows the system to scale dynamically based on the real-time demand on the web application.  
   - b.As the connection with **Azure**, and timing this should be employed in all Environment to control spending.

2. **Cost Monitoring and Alerts**:  
   Must keep an eye on the real-time cost, so that unexpected increases in cost can be managed accordingly. Having specific thresholds that must alert when surpassed with:  
   - a.**Azure Cost Management and Billing** should be used to provide detailed visibility into resource consumption and costs.  
   - b.Additionally, reporting tools within **Azure** should be used to review historical spending trends and adjust forecasts.

3. **Resource tagging for cost Allocation**:  
   To keep within budget and allow for cost tracking seeing exactly what is spent where, all resources should must be tagged.  
   - a. **Azure Resource Tagging** will allow granular tracking of expenses, providing insights into which parts of the business are consuming the most resources.

4. **Reserved instances and spot pricing**:  
   When you have known workloads that will be needed, reserved instances must be done, which is a cheaper way to get resources for long compared to pay-as-you-go methods.  
   - a. At times **Azure** sells unused resources for a lower price, within spot pricing.  
   - b. **Azure Reserved Instances** should be leveraged to lock in lower rates for long-term resource commitments.

5. **Regular Cost reviews**:  
   Periodic reviews should be done to better understand cost management of the project, performance, resource usage and analyse cloud spending. This can lead to finding ways to diminish the cost if a resource is not being used at its full capacity, adjusting based on traffic flow and adopting cost-saving measures.  
   - a. **Azure Advisor** should be used to identify all these changes.

### System maintenance and support

1. **Automated monitoring and Alerts**:  
   System must have automated alerting and monitoring to detect any issue in the application. Continuous checks to system health and if there are issues they are reported to the team instantly.  
   - a. **Log Analytics in Azure Monitor** allows for deep-dive diagnostics.  
   - b. **Azure Monitor** and **Azure Application Insights**.

2. **Patch management and system updates**:  
   Must have regular patches and updates applied to ensure the system remains secure, reliable, and performant. Making sure that system is up to date, with the latest patches and bug fixes. Schedule regular update windows, ideally during off-peak hours, to apply critical patches without interrupting service. This should be done on DEV and UAT as they are used to test patches before rolling them out to PROD.  
   - a. Use **Azure Update Management** to automate patching for both the app services and the underlying infrastructure, such as virtual machines and databases.

3. **Incident support**:  
   There should be an incident management process for when problems arise, they can be resolved quickly and efficiently, while building a report for future meetings.  
   - a. **Azure Service Health** provides personalised alerts and guidance when Azure service issues like outages affect your application.  
   -b.  **Azure Monitor Alerts** notify the support team.

4. **Performance Optimization and Scaling Support**:  
   The system must be capable of handling increased user demand, ensuring optimal performance without manual intervention. Keeps the system performance even during peak traffic periods, reducing the need for manual scaling and increasing user satisfaction.

5. **User Support and Documentation**:  
   Self-service tools and a chatbot for helpdesk and a robust support process to assist users with common system issues or inquiries. Used in a PROD environment.  
   - a. Provide an **Azure Knowledge Base** or FAQ section to document common issues, best practices, and troubleshooting steps for users.

## Software modelling

### Use Case and Sequential model

#### Use Case 1: View Account Information

| **Use Case Name**   | View Account Information                                                                                                                                         |
|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Summary**         | The user requests to view the details of their accounts, including balance, recent transactions, and other account details.                                        |
| **Basic Flow**      | 1. The user selects the "View Accounts" option. <br> 2. The system displays a list of all the user's accounts. <br> 3. The user selects an account to view details. <br> 4. The system retrieves and displays the account details, including balance, recent transactions, and account status. |
| **Alternative Flows** | - If no accounts exist for the user, the system displays a message indicating no accounts are available. <br> - If an error occurs while retrieving the details, the system prompts the user to try again later. |
| **Extension Points**| Retrieve Transaction History                                                                                                                                     |
| **Preconditions**   | The user must be logged in and have one or more active accounts.                                                                                                  |
| **Postconditions**  | The user can view detailed information for the selected account.                                                                                                  |
| **Business Rules**  | - Only active accounts can be viewed. <br> - The system must display accurate and up-to-date account details.                                                     |

<img width="594" alt="Screenshot 2024-10-14 at 21 14 30" src="https://github.com/user-attachments/assets/3648c912-84fe-44dd-8982-d168f9c15c10">


### Use Case 2: Delete Account

| **Use Case Name**     | Delete Account |
|-----------------------|----------------|
| **Summary**           | The user deletes an account, ensuring that the account exists and no active balance is remaining before the deletion. |
| **Basic Flow**        | 1. The user selects the option to delete an account.<br>2. The system requests the user to enter the account number of the account to be deleted.<br>3. The user enters the account number.<br>4. The system checks if the account exists and if the balance is zero.<br>5. If valid, the system deletes the account and updates the database.<br>6. The user is notified of the successful deletion. |
| **Alternative Flows** | - If the account does not exist, the system displays an error message and prompts the user to re-enter the account details.<br>- If the account has a non-zero balance, the system displays an error and prompts the user to transfer or withdraw the remaining balance. |
| **Extension Points**  | Validate Account |
| **Preconditions**     | The user must be logged in and have valid accounts. |
| **Postconditions**    | The account is deleted, and the account list is updated accordingly. |
| **Business Rules**    | - Only valid accounts can be deleted.<br>- The account balance must be zero before deletion. |

<img width="492" alt="Screenshot 2024-10-14 at 21 16 52" src="https://github.com/user-attachments/assets/380e8546-3d7a-427c-b522-b5204a078394">



#### Use Case3: Create User Account

| **Use Case Name**     | Create User Account |
|-----------------------|---------------------|
| **Summary**           | The user creates a new account, entering all necessary details, and the system stores the account information in the database after validation. |
| **Basic Flow**        | 1. The user selects the option to create a new account.<br>2. The system requests details such as account name, currency, and country.<br>3. The user provides the required information.<br>4. The system validates the inputs.<br>5. The system checks for duplicate account numbers.<br>6. If valid, the system generates a unique account number and stores the account in the database.<br>7. The user receives a confirmation message. |
| **Alternative Flows** | - If any required fields are missing or invalid, the system displays an error message and asks the user to re-enter the information.<br>- If the account number already exists, the system notifies the user and requests a different account name or currency. |
| **Extension Points**  | Validate Input |
| **Preconditions**     | The user must be authorized to create an account. |
| **Postconditions**    | A new account is created, and the system stores the information in the database. |
| **Business Rules**    | - All required fields must be valid and filled.<br>- Currency must be ISO-compliant.<br>- The system must generate unique account numbers.<br>- An error message should be displayed if account creation fails. |

<img width="476" alt="Screenshot 2024-10-14 at 21 19 02" src="https://github.com/user-attachments/assets/1698c796-4ede-4431-92d5-0c21f1995ffe">

### Entity relationship diagram
<img width="333" alt="Screenshot 2024-10-14 at 12 36 50" src="https://github.com/user-attachments/assets/6d28eaea-bdb9-4272-92a3-9b79a9cb2f2d">

### Data flow diagram

#### Data Flow Level 0 DFD (Context Diagram)
<img width="350" alt="Screenshot 2024-10-15 at 15 14 33" src="https://github.com/user-attachments/assets/feb59af5-6ae1-4b3f-b254-c1f6fbd5cbdf">


#### Data Flow Level 1 DFD (Decomposing the Main Process)
<img width="501" alt="Screenshot 2024-10-15 at 15 15 48" src="https://github.com/user-attachments/assets/fd00607e-241e-45e5-aeba-d69842a43204">


#### Data Flow Level 2 DFD (Explaining the processes)
<img width="526" alt="Screenshot 2024-10-15 at 15 15 00" src="https://github.com/user-attachments/assets/308ad6f2-e978-4287-92fa-7d842bc3dc3e">


<!-- TODO: Add a data flow diagram that represents the data flow of the system. -->

## Design

### Infrastructure Architecture design

<img width="1182" alt="Screenshot 2024-10-14 at 20 40 55" src="https://github.com/user-attachments/assets/4f68c133-ca46-45a5-b8f7-60f8077fb659">

### GUI mockups
<!-- TODO: Provide sketches of how the User Interface would be structured, along with any styling details(fonts, color palette, etc).

There should be a mockup for every different view in the application
-->
<img width="826" alt="Screenshot 2024-10-14 at 20 41 51" src="https://github.com/user-attachments/assets/916f6335-6e68-4f1d-97f7-fe8d0a27ccbf">

<img width="678" alt="Screenshot 2024-10-14 at 20 53 30" src="https://github.com/user-attachments/assets/992d5252-420d-48d0-b578-14851a8a488c">

The user interface of a bank application is shown in the mockups. A button on the homepage invites the user to "view accounts," and the accounts page shows account information in a table with options to "edit" and "delete." The blue colour enhances the visual identity and is compatible with the university's logo, and the font chosen (TIMES NEW ROMAN) build trust as it is serious and formal as this platform will be dealing with important and sensitive situations and information.   

### Environments design

The proposed system requires three main environments: local development environment, cloud development environment, and user acceptance test (UAT) environment.

#### Local Development Environment:
**Purpose:** Before sending changes to a shared environment, developers utilize this environment to implement, test, and debug code on their local computers.

**Components:**
- IDE (e.g., Visual Studio Code) for writing and debugging code.
- Local database (e.g., SQLite or MySQL).
- Local instances of the application’s services (e.g., backend APIs) for testing code and integration.
- Git for version control and branching strategies.

#### Cloud Development Environment (DEV):
**Purpose:** All code modifications are merged into this shared development environment, which is housed in the cloud. It's employed to guarantee that the system operates as planned in a cloud-based setting and enables engineers to collaborate on a single configuration.

**Components:**
- Cloud provider (e.g., AWS, Azure, GCP) where the application’s services and infrastructure are deployed.
- Continuous integration (CI) tools to automatically build and test code from various branches.
- Shared development databases and API services for integration testing across the team.

#### User Acceptance Test (UAT) Environment:
**Purpose:** The final code version is hosted in this pre-production environment. Before going live, it is used for client testing and validation to make sure all specifications are satisfied and the system operates as intended in production.

**Components:**
- Fully deployed application infrastructure, including frontend, backend, and databases.
- Connection to real or simulated production-level datasets.
- Monitoring tools to observe system performance and identify any potential issues before production.

### Release strategy

In order to guarantee a seamless deployment of the code and infrastructure across the three environments—local development, cloud development, and UAT environment—the release plan was created. Continuous Integration/Continuous Deployment (CI/CD) is handled via GitHub Actions, while updates and releases are managed using the GitHub Flow branching.

#### Stage 1: Development

A branch distinct from the main will be used to build the necessary modifications and additional features. Every time a new modification is made locally, it is pushed to the GitHub branch and committed. The code gets merged into the development branch after all feature developments are finished and all tests are successful.

**Tools:**

- GitHub Flow branching model: A separate branch is created for new changes/features to be committed to.
- Local development tools: IDE (e.g., Visual Studio Code), local database (e.g., SQLite), and Git for version control.
- Local Testing Tools: Unit tests and integration tests for frontend and backend functionality.

#### Stage 2: Deploying to Development Environment (DEV)

GitHub Actions is used to automatically deploy the code to the development environment when it has been committed to the development branch. Before entering the UAT environment, any problems or defects found during this phase are rectified.

**Tools:**

- GitHub Secrets and environment variables: To securely manage sensitive information.
- GitHub Actions: Automatically triggers deployments to the cloud development environment after successful commits to the development branch.
- Cloud Provider: Azure
- Cloud-based database: PostgreSQL
- Monitoring Tools

#### Stage 3: Deploying to UAT

A pull request is made to merge the modifications from the development branch into the main branch after the code has undergone extensive testing in the DEV environment. GitHub Actions automatically deploys the code to the UAT environment for last-minute testing and validation after the pull request is accepted and integrated into the main branch.

**Tools:**

- GitHub
- Code Review Process
- GitHub Actions
- Cloud Provider: Azure
- Cloud-based database

#### Stage 4: Validation Stage

End users, stakeholders, and business analysts will examine the code in the UAT environment to make sure all requirements are satisfied. Should any problems be discovered, they will be resolved and incorporated into the main branch, which will lead to another deployment to the UAT environment for additional verification.

**Tools:**

- Stakeholders and Business Analysts: Perform user acceptance testing (UAT) to ensure the features meet business requirements, and provide feedback or request changes if necessary.

#### Stage 5 (Final Stage): Release to Production

The code will be prepared for release into the production environment once all four phases have been successfully finished and authorised. The code will become live and usable when GitHub Actions initiates the final deployment.

**Tools:**

- GitHub Actions

## Software Quality Assurance (SQA) requirements

### Test plan

Testing is super important when looking at web applications, as they must be tested systematically, for maintenance, and with different environments to ensure security and scalability. The testing must focus on functionality and unit testing, and cover the frontend, backend, database, and the infrastructure. The main testing strategies that I employed are unit and functional testing, along with creating a UAT (User Acceptance Testing) environment.

### Testing Approaches

#### 1.Unit Testing

The first test strategy I explored and deployed is **unit testing**. I wrote multiple unit tests for specific instances within the model. For example, for the account model, these tests ensure that all the model properties are correctly set, loaded, deleted, or edited. The tests I created include:

- **Test Create Account**: Ensures that creating an account object sets the correct default values.
- **Test Account Number Generation**: Confirms that the account number generated is 20 digits long and unique.
- **Test Account Default Balance**: Checks that the default balance of a new account is zero.
- **Test Account Status**: Verifies that the default status of a newly created account is "Active".
- **Test `__repr__`**: Verifies that the `__repr__` method of the Account model outputs the expected string representation.

You can access all the unit tests [here](https://github.com/dianarubaga/ie-bank-be/blob/dianatestBE/tests/unit/test_model.py).

#### 2.Functional Testing

The second test strategy I explored and deployed is **functional testing**. I wrote multiple functional tests to cover large parts of the system, understanding and testing how different components interact with each other and ensuring the system as a whole works. I tested the API endpoints responsible for CRUD operations (Create, Read, Update, Delete) on the account models that were edited.

- **Test Home Page**: Checks that the home page of the application loads successfully.
- **Test GET Accounts**: Verifies that the `/accounts` endpoint retrieves a list of accounts.
- **Test POST Account**: Ensures that a new account can be successfully created via the API.
- **Test PUT Account**: Checks if an account can be updated.
- **Test DELETE Account**: Verifies that an account can be deleted and no longer exists in the system.

You can access all the functional tests [here](https://github.com/dianarubaga/ie-bank-be/blob/dianatestBE/tests/functional/test_routes.py).

##### Results for the tests unit and functional
To run the tests on the backend:
```bash
python -m pytest -v --cov=iebank_api
```
<img width="570" alt="Screenshot 2024-10-13 at 16 50 54" src="https://github.com/user-attachments/assets/f28e353a-5642-44f4-b4d4-73aaf65174b5">

### 3. The third test strategy I explored was DEV and UAT environment.

Firstly, the **DEV environment** is the development environment where the application is continuously developed and tested. I deployed the DEV environment to test new features and bug fixes, ensuring that everything worked correctly before promoting the code to UAT. Some of the tests I ran were:

- **Created an account:** Adding country, name, and currency to see if they worked.
- **Database check:** Checking if the accounts created, deleted, and edited were saved in the database.
- **Delete an account:** Checking if I can delete an account from the portal.
- **Edit an account:** Checking if I can edit an account from the portal.
- **Check if homepage API:** Seeing if the `/homepage` and `/accounts` endpoints work properly on both the frontend and the backend, and that they communicate with each other and the database.

Additionally, I updated and configured the **GitHub workflow conditions** to align with the **GitHub flow** and **Git feature branch** workflow strategies:

- The **Development environment** will run on any branch.
- The **UAT environment** will run on a pull request to the main branch and on the main branch itself.

I also included the ability to manually trigger workflows to ensure flexibility when testing is needed outside of these automatic conditions.

The **UAT environment** is used before the web application is deployed, allowing clients to verify that all requirements are met and test different functionalities. I deployed the UAT environment and ran multiple tests on functionalities expected in the final production stage. Some of the tests I ran were:

- **Created an account:** Adding country, name, and currency to see if they worked.
- **Database check:** Checking if the accounts created, deleted, and edited were saved in the database.
- **Delete an account:** Checking if I can delete an account from the portal.
- **Edit an account:** Checking if I can edit an account from the portal.
- **Check if homepage API:** Seeing if the `/homepage` and `/accounts` endpoints work properly on both the frontend and the backend, and that they communicate with each other and the database.

UAT Links where I ran the tests:

Using these links, you can test all the tests I ran, and they all worked:

- **Backend:** [didi-be-uat](https://didi-be-uat.azurewebsites.net)
- **Frontend:** [didi-fe-uat](https://didi-fe-uat.azurewebsites.net)

DEV Links where I ran the tests:

Using these links, you can test all the tests I ran, and they all worked:

- **Backend:** [didi-be-dev](https://didi-be-dev.azurewebsites.net)
- **Frontend:** [didi-fe-dev](https://didi-fe-dev.azurewebsites.net)

#### Tools used:

The main tools I used to perform these tests are:

- **Pytest:** Used for writing and running unit and functional tests.
- **Flask Testing Client:** Used to test HTTP endpoints of the Flask API.
